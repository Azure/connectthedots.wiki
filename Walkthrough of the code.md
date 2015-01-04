# Arduino: Temperature Sensor
The Arduino code (Devices\Arduino\WeathershieldJson.ino) is essentially SparkFun’s [sample sketch](https://learn.sparkfun.com/tutorials/weather-shield-hookup-guide), which reads the sensors every second and writes the data to the serial port. The primary modification is to send the data in JSON format instead of the original CSV-like format. In addition, a sequence number and the current time in “millis” are sent, as well as the secondary temperature reading from the humidity sensor:
```c
  MYSERIAL.print("{");
  MYSERIAL.print("\"millis\":");
  MYSERIAL.print(millis());
  MYSERIAL.print(",\"seqno\":");
  MYSERIAL.print(sequenceNumber++);
  MYSERIAL.print(",\"winddir\":");
  MYSERIAL.print(winddir);
…
  MYSERIAL.print(light_lvl, 2);
  MYSERIAL.println("}");
```
This makes parsing of the data on the Raspberry PI Gateway more generic.
In addition to the sensors data, we wanted to identify the source of the information at the sensor level itself, hence the DeviceDisplayName and DeviceGUID added to the JSON message.
```c
  MYSERIAL.print("\"dspl\":"); 
  MYSERIAL.print("\""); 
  MYSERIAL.print(DeviceDisplayName); 
  MYSERIAL.print("\""); 
  MYSERIAL.print(",\"Subject\":"); 
  MYSERIAL.print("\""); 
  MYSERIAL.print(SensorSubject); 
  MYSERIAL.print("\""); 
  MYSERIAL.print(",\"DeviceGUID\":"); 
  MYSERIAL.print("\""); 
  MYSERIAL.print(DeviceGUID); 
  MYSERIAL.print("\""); 
```

# Raspberry Pi: Gateway
The Gateway reads the sensor data from a serial port and sends it to Azure Event Hub using the AMQP protocol. The Gateway could have used HTTP as well, but AMQP is more efficient for higher data volumes, and also allows for commands to be sent back from the Cloud to the device over the same connection (the sample does not implement a backchannel, however).

The Gateway code (Devices\RaspberryPiGateway\Program.cs) is a console application and is written in C#. It uses the Mono runtime on the Raspberry PI, but can also be run on Windows to ease development/debugging.

During initialization:
- We read application settings such as Azure connection information from a configuration file
- We establish a secured connection with Azure Event Hubs using the AMQPs protocol
- We start the main routine

The Gateway supports the hot plug and play of several sensors on USB connectors. The main routine scans the Serial Ports available and starts a listening thread for each of the valid serial ports. If a Serial Port is no longer available, the main routine aborts the listening thread that was starting to monitor this specific Serial Port. 

The listening threads open a valid serial port and loop on the ReadLine() function. Each time a new message is received, they extract the data (which is in the JSON format) and call the SendAmqpMessage function (see description below).
To make the thread more robust, we are allowing the closing and reopening of the serial port if an exception was triggered when reading on the port. The main routine of the Gateway is responsible of checking the validity of the Serial Port and will kill the threads listening a serial port no longer valid.
```c#
public static void ListeningForSensors(string port) 
         { 
             string serialPortName = port; 
             SerialPort serialPort = null; 
 
             // We want the thread to restart listening on the serial port if it crashed 
             while (MAINSWITCH) 
             { 
                 logger.Info("Starting listening loop for serial port {0}", serialPortName); 
                 try 
                 { 
                     serialPort = new SerialPort(serialPortName, 9600); 
                     serialPort.DtrEnable = true; 
                     serialPort.Open(); 
                     while (MAINSWITCH) 
                     { 
                         Debug.WriteLine("Reading from Serial Port"); 
                         var valuesJson = serialPort.ReadLine(); 
                         Debug.WriteLine("Read Data from Serial Port: {0}", valuesJson); 
                         try 
                         { 
                             // Send JSON message to the Cloud 
                             SendAmqpMessage(valuesJson); 
                         } 
                         catch (Exception e) 
                         { 
                             logger.Error("Error parsing and sending data from serial port {2} : {0}, Data: {1}", e.Message, valuesJson, serialPortName); 
                         } 
                     } 
                 } 
                 catch (Exception e) 
                 { 
                     logger.Error("Error processing data from serial port: {0} ", e.Message); 
                 } 
                 // When we are reaching this point, that means whether the COM port reading failled or the sensors has been disconnected 
                 // we will try to close the port properly, but if the device has been disconnected, this will trigger an exception 
                 try 
                 { 
                     if (serialPort.IsOpen) serialPort.Close(); 
                     if (serialPort != null) serialPort = null; 
                 } 
                 catch (Exception e) 
                 { 
                     logger.Error("Error when trying to close the serial port: {0} ", e.Message); 
                 } 
                 // We restart the thread if there has been some failure when reading from serial port 
                 Thread.Sleep(800); 
             } 
         } 
```
The SendAmqpMessage function is called to send JSON data to Azure Event Hubs. It converts the JSON message into an AMQP message, and adds additional information like 
-	A message type (called “Subject” to match the name of the corresponding AMQP header), which identifies the message as a “weather” record and can be used by consumers to differentiate it from other sensor types that may be added in the future,
-	a UTC date time stamp (the Arduino doesn’t have a clock) and
-	Device ID and Device Name (so that the Arduino code can remain the same on all sensors),
-	A partition key that is used by Azure Event Hub to ensure that all messages from a gateway go into the same Event Hub partition (preserves order, and can allow for more processing by backend systems that need to aggregate data from specific devices).
As the function can be called concurrently by the several threads listening on Serial Ports, we protect the resource (AMQP sender object) using Thread.Interlocked.

```c#
        public static void SendAmqpMessage(string valuesJson) 
         { 
             // If there is no value passed as parameter, do nothing 
             if (valuesJson == null) return; 

             // Deserialize Json message 
             var sample = JsonConvert.DeserializeObject<Dictionary<string, object>>(valuesJson); 
             if (sample == null) 
             { 
                 logger.Info("Error parsing JSON message {0}", valuesJson); 
                 return; 
             } 

             // Convert JSON data in 'sample' into body of AMQP message 
             // Only data added by gateway is time of message (since sensor may not have clock)  
             deviceId = Convert.ToString(sample["DeviceGUID"]);      // Unique identifier from sensor, to group items in event hub 
 
             Message message = new Message(); 
             message.Properties = new Properties() 
             { 
                 Subject = Convert.ToString(sample["Subject"]),              // Message type (e.g. "wthr") defined in sensor code, sent in JSON payload 
                 CreationTime = DateTime.UtcNow, // Time of data sampling 
             }; 
             message.MessageAnnotations = new MessageAnnotations(); 
             // Event Hub partition key: device id - ensures that all messages from this device go to the same partition and thus preserve order/co-location at processing time 
             message.MessageAnnotations[new Symbol("x-opt-partition-key")] = deviceId; 
             message.ApplicationProperties = new ApplicationProperties(); 
             message.ApplicationProperties["time"] = message.Properties.CreationTime; 
             message.ApplicationProperties["from"] = deviceId; // Originating device 
             message.ApplicationProperties["dspl"] = sample["dspl"];      // Display name for originating device defined in sensor code, sent in JSON payload 
 
             if (sample != null && sample.Count > 0) 
             { 
 #if! SENDAPPPROPERTIES 
                 var outDictionary = new Dictionary<string, object>(sample); 
                 outDictionary["Subject"] = message.Properties.Subject; // Message Type 
                 outDictionary["time"] = message.Properties.CreationTime; 
                 outDictionary["from"] = deviceId; // Originating device 
                 outDictionary["dspl"] = sample["dspl"];      // Display name for originating device 
                 message.Properties.ContentType = "text/json"; 
                 message.Body = new Data() { Binary = Encoding.UTF8.GetBytes(JsonConvert.SerializeObject(outDictionary)) }; 
 #else 
                 foreach (var sampleProperty in sample) 
 				{ 
 					message.ApplicationProperties [sample.Key] = sample.Value; 
 				} 
 #endif 
             } 
             else 
             { 
                 // No data: send an empty message with message type "weather error" to help diagnose problems "from the cloud" 
                 message.Properties.Subject = "wthrerr"; 
             } 
 
             // Send to the cloud asynchronously 
             // Obtain handle on AMQP sender-link object 
             if (0 == Interlocked.Exchange(ref sendingMessage, 1)) 
             { 
                 sender.Send(message, SendOutcome, null); 
                 Interlocked.Exchange(ref sendingMessage, 0); 
             } 
         } 
```
The AMQP message duplicates key information into the message’s ApplicationProperties. This allows for native routing and filtering in AMQP messaging systems like Azure Event Hub (not actually done in this sample). The main message is placed as JSON into the message body (which is opaque to AMQP messaging systems). [ Note: an alternate approach that is implemented under #ifdef is to place all properties as ApplicationProperties and not use a message body at all. However, many consumers – like Azure Streaming Analytics) – only process the message body. ]

# Azure Event Hubs
There is no code required here (other than for creation of the Event Hubs, see deployment tool section below). The sample uses two Event Hubs:
-	ehdevices: for the sensor data sent from the Gateways
-	ehalerts: for alert and aggregate data generated by the Streaming Analytics queries.

While it is possible to use a single Event Hub for both data, using two Event Hubs is simpler and more efficient: it avoids the need for filtering in the queries, and also allows for applications to only consume the reduced throughput alert/aggregate event streams rather than the high-volume raw data stream.

Access to the Event Hubs is secured using [SAS (Shared Access Signature)](http://msdn.microsoft.com/en-us/library/azure/dn789974.aspx) Keys. Given the small number of devices targeted in the sample, each device gets its own SAS key (called D1, … D4 respectively). (Note: Event Hubs only support a limited number of SAS keys. For larger number of devices, [SAS Tokens](http://msdn.microsoft.com/en-us/library/azure/dn789974.aspx) should to be used).
Each consumer of Event Hub data also gets their own SAS key (called WebSite and StramingAnalytics).

The device keys only have Send permission, the consumer key for the WebSite only has Listen permission (Streaming Analytics in the [preview](http://azure.microsoft.com/en-us/documentation/articles/stream-analytics-limitations/) requires management permission).

Each Event Hub is created with 8 partitions (the minimum) and devices are implicitly assigned to a partition via the device id (as indicated by the Gateway via the x-opt-partition-key annotation, see code sample above).

# Azure Streaming Analytics Queries
Azure Streaming Analytics can natively consume data from Azure Event Hubs. Al that is needed it to configure the inputs and output (as described above).

Two very simple queries (Azure\StreamingAnalyticsQueries) are used in this sample: One to generate aggregates across all connected devices (min, max, average temperature) and one to generate alerts if the temperature for any one of the devices exceeds a critical threshold (75 degrees F in this scenario).
Most notable is the use of
-	the `TIMESTAMP BY time` expression, which indicates which of the fields in the JSON message carries time information and
-	the `TumblingWindow(Minute, 1)` group by statement, which aggregates the incoming data into consecutive 1 minute time windows.

Refer to [Stream Analytics Query Language Reference](http://msdn.microsoft.com/en-us/library/dn834998.aspx) for more information on.

# Web Site
The Web Site consumes both device data and aggregated data from the Event Hubs. It caches all the data in memory for at least 10 minutes (which is possible given the small number of supported devices), to ensure that browser clients can efficiently reload the data they are displaying.

The Web Site  (Azure\ConnectTheDotsWebSite) uses the [Event Hub Processor Host](http://msdn.microsoft.com/en-us/library/azure/microsoft.servicebus.messaging.eventprocessorhost.aspx) (see [here](http://msdn.microsoft.com/en-us/library/azure/dn789972.aspx) for an overview) to consume data from all Event Hub partitions. It uses the Checkpoint feature ([PartitionContext.CheckPointAsync](http://msdn.microsoft.com/en-us/library/azure/dn818720.aspx)), to ensure it can re-read at least 10 minutes of data in the event that it restarts or crashes. It does so by only check pointing data that is at least 10 minutes old.
```c#
…
if (eventForNextCheckpoint != null
    && eventForNextCheckpoint.EnqueuedTimeUtc + bufferTimeInterval < now
    && lastCheckPoint + maxCheckpointFrequency < now)
{
    await context.CheckpointAsync(eventForNextCheckpoint);
    …
}
```
[ Note that in addition the code checkpoints no more frequently than once every 5 seconds per partition, because checkpoints are relatively costly. ]

The Event Hub Processor Host creates a `WebSocketEventProcessor` instance for each of the 8 partitions. 

Each `WebSocketEventProcessor` instance maintains its own cache of device messages (each message is a Dictionary of name/value pairs):
```c#
public List<IDictionary<string, object>> bufferedMessages …
```
Note that the `ProcessEventsAsync` method gets invoked sequentially for each partition, so there is no risk of write contention on this list as data is received. However, access to the cache is protected via a lock as browser client threads will read from the cache when they first connect, i.e.
```c#
lock (bufferedMessages)
{
    bufferedMessages.Add(messagePayload);
}
```
And on the client thread side:
```c#
public static IEnumerable<IDictionary<string, object>> GetAllBufferedMessages()
{
    var allMessages = new List<IDictionary<string, object>>();
    lock (g_processors)
    {
        foreach (var processor in g_processors)
        {
            lock (processor.bufferedMessages)
            {
                allMessages.AddRange(processor.bufferedMessages);
            }
        }
    }
    return allMessages;
}
```
The other part of the Web Site handles browser clients, primarily in the `MyWebSocketHandler` class in Azure\ConnectTheDotsWebSite\WebSocketHandler.cs. As clients connect, a `MyWebSocketHandler` instance is created:
```c#
public class WebSocketConnectController : ApiController
{
    // GET api/<controller>
    public HttpResponseMessage Get(string clientId)
    {
        HttpContext.Current.AcceptWebSocketRequest(new MyWebSocketHandler());
        return Request.CreateResponse(HttpStatusCode.SwitchingProtocols);
    }
}
```
On first connect, the `MyWebSocketHandler` then returns any data from the device data cache:
```c#
public override void OnOpen()
{
   _clients.Add(this);
    ResendDataToClient();
}
public void ResendDataToClient()
{
    var bufferedMessages = WebSocketEventProcessor.GetAllBufferedMessages();
    this.Send(JsonConvert.SerializeObject(new Dictionary<string, object> 
        { 
            { "bulkData", true }
        }
    ));
    foreach (var message in bufferedMessages)
    {
        this.SendFiltered(message);
    }
    this.Send(JsonConvert.SerializeObject(new Dictionary<string, object> 
        { 
            { "bulkData", false}
        }
    ));
}
```
Note that it first indicates to the client that a bulk update is starting, so that clients can avoid refreshing the UI during initialization.

Each client can indicate for which device it wants to receive live data. This selection is kept in `MyWebSocketHandler.DeviceFilter`:
```c#
public override void OnMessage(string message)
{
    try
    {
        var messageDictionary = (IDictionary<string, object>)
            JsonConvert.DeserializeObject(message, typeof(IDictionary<string, object>));

        if (messageDictionary.ContainsKey("MessageType"))
        {
            switch (messageDictionary["MessageType"] as string)
            {
                case "LiveDataSelection":
                    DeviceFilter = messageDictionary["DeviceName"] as string;
                    break;
                default:
                    Trace.TraceError("Client message with unknown message type: {0} - {1}", messageDictionary["MessageType"], message);
                    break;
            }
        }
        else
        {
            Trace.TraceError("Client message without message type: {0}", message);
        }
    }
    catch (Exception e)
    {
        Trace.TraceError("Error processing client message: {0} - {1}", e.Message, message);
    }
    ResendDataToClient();
}
```
The filter is applied here: 
```c#
public void SendFiltered(IDictionary<string, object> message)
{
    if (   !message.ContainsKey("dspl")
        || (this.DeviceFilter != null 
            && (
                String.Equals(this.DeviceFilter, "all", StringComparison.InvariantCultureIgnoreCase))
                || String.Equals(this.DeviceFilter, message["dspl"])))
    {
        this.Send(JsonConvert.SerializeObject(message));
    }
}
```
On the browser client, a chart and a table control handle most of the UI. Code in Azure\ConnectTheDotsWebSites\js\connectthedots.js receives the real-time data from the web site through the web socket, and applies it to the controls, i.e.
```javascript
websocket.onmessage = function (event)
{
    try
    {
        var eventObject = JSON.parse(event.data);
    }
    catch (e)
    {
        $('#messages').prepend('<div>Malformed message: '+event.data+"</div>");
    }

    try
    {
        if (eventObject.alerttype != null)
        {
            var table = $('#alertTable').DataTable();

…
                table.row.add([
                    eventObject.alerttype+' '+ eventObject.dsplalert,
                    startTime,
                    endTime,
                    eventObject.tempmax,
                    eventObject.tempavg,
                    eventObject.tempmin,
                ]).draw();
            }
        }
        else
        {
            if (eventObject.tempavg != null)
            {
                AddPointToChartSeries(myChart, 0, eventObject.time, eventObject.tempavg);
            }
…
        }
    }
    catch (e)
    {
        $('#messages').prepend('<div>Error processing message: ' + e.message + "</div>");
    }
}
```
# Deployment Tool
The deployment tool (Azure\ConnectTheDotsDeploy\Program.cs) creates (some of) the Azure Resources that are needed for ConnectTheDots. To do so, it needs 
a)	Management credentials to an Azure subscription (in the form of a management cert embedded in a .publishsettings file).
b)	A unique name (prefix) to be used for the Azure resources.

It uses the Azure Management SDK and underlying REST APIs to create a Service Bus namespace, Event Hubs as well as SAS keys:
```c#
// Obtain management via .publishsettings file from https://manage.windowsazure.com/publishsettings/index?schemaversion=2.0
var creds = new CertificateCloudCredentials(SubscriptionId, ManagementCertificate);

// Create Namespace
var sbMgmt = new ServiceBusManagementClient(creds);
…
// Get the namespace connection string 
var nsDescription = sbMgmt.Namespaces.GetNamespaceDescription(SBNamespace);
var nsConnectionString = nsDescription.NamespaceDescriptions.First(
    (d) => String.Equals(d.AuthorizationType, "SharedAccessAuthorization")
    ).ConnectionString;
// Create EHs + device keys + consumer groups (WebSite) + consumer keys (WebSite*)
var nsManager = NamespaceManager.CreateFromConnectionString(nsConnectionString);
var ehDescriptionDevices = new EventHubDescription(EventHubNameDevices)
{
    PartitionCount = 8,
};
ehDescriptionDevices.Authorization.Add(new SharedAccessAuthorizationRule("D1", new List<AccessRights> { AccessRights.Send }));
…
ehDescriptionDevices.Authorization.Add(new SharedAccessAuthorizationRule("WebSite", new List<AccessRights> { AccessRights.Listen }));
ehDescriptionDevices.Authorization.Add(new SharedAccessAuthorizationRule("StreamingAnalytics", new List<AccessRights> { AccessRights.Manage, AccessRights.Listen, AccessRights.Send }));

EventHubDescription ehDevices = null;
…
        ehDevices = nsManager.CreateEventHubIfNotExists(ehDescriptionDevices);
…
nsManager.CreateConsumerGroupIfNotExists(EventHubNameDevices, "WebSite");
nsManager.CreateConsumerGroupIfNotExists(EventHubNameDevices, "WebSiteLocal");

…
// Create Storage Account for Event Hub Processor
var stgMgmt = new StorageManagementClient(creds);
    var resultStg = stgMgmt.StorageAccounts.Create(
        new StorageAccountCreateParameters { Name = StorageAccountName.ToLowerInvariant(), Location = Location, AccountType = "Standard_LRS" });

…
var keyResponse = stgMgmt.StorageAccounts.GetKeys(StorageAccountName.ToLowerInvariant());
…
var storageKey = keyResponse.PrimaryKey;
```
The tool displays the most important credentials, and also adds them to the web.config file for the Web Site. The tool can be re-run in case of failure (it detects which resources already exist) as well as to retrieve credentials for an already existing set of resources.

# Troubleshooting tips:
Raspberry Pi:
-	Diagnostics logs: tail /home/RaspberryPiGateway/RaspberryPiGateway.log
-	You can run the gateway exe manually, i.e.
```
cd /home/pi/RaspberryPiGateway
mono RaspberryPiGateway.exe -forever -deviceid C8CA5B13-A550-4FF0-B823-46D8A2640880 -devicename "R-PI 001" -address amqps://D1:xxxxxxxx@yyyyyyyy.servicebus.windows.net -target ehdevices -tracelevel information
```	
Additional options: 
    -	-**tracelevel verbose**: logs/shows more details
    -	-**tracelevel error**: logs/shows only errors (use this if you plan to run your Gateway for a long time, otherwise your SD Card will fill up)
    -	-**serial** `<port>`: use a different port than the default /dev/ttyACM0, i.e. -serial /dev/ttyACM1 (or -serial COM10 for use on Windows).
    -	-**frequency** `<milliseconds>`: send data to the cloud at a different time interval. Default: 1000 (1 second). 

If you want to “stress test” your Raspberry PI/network connection, uncomment “`#define LOG_MESSAGE_RATE`” Devices\RaspberryPIGateway\Program.cs and use –frequency 0 (you may also want to un-define the TRACE symbol in VS build options, or use -tracelevel error, or you may be measuring the speed of your SD Card). [ ad hoc observations: expect ~200-400 msg/s on a R-PI B+. EventHub will throttle at 1000 msg/s per partition. ].

-	Make sure autorun.sh does not have Windows line endings (CR/LF). It will only run with Unix line endings (LF). See [here](http://www.microhowto.info/howto/convert_the_line_endings_in_a_text_file_from_unix_to_dos_format.html) for some tips.
-	To stop the gateway program: `killall mono`
    * To see if it’s running: `ps -C mono`

Azure:
-	Failure while running ConnectTheDotsCloudDeploy.exe or forgot to save device or management connection strings: Just rerun the tool. It will only create missing resources, and obtain connection strings.
-	No data coming into browser: make sure WebSockets are enabled in Azure Web Services (see above).
-	Verify if data comes into Event Hub either from the devices or Azure Streaming Analytics: Use [Service Bus Explorer](https://code.msdn.microsoft.com/windowsazure/Service-Bus-Explorer-f2abca5a), connect with the management connection string returned by ConnectTheDotsCloudDeploy.exe:
```
D:\Source\Repos\connectthedots\Azure\ConnectTheDotsCloudDeploy\bin\Debug> 
ConnectTheDotsCloudDeploy.exe –n ctdtest1 –ps d:\temporary\MarkusHMSDN.publishsettings
Creating Service Bus namespace ctdtest1-ns in location Central US
…
Service Bus management connection string (i.e. for use in Service Bus Explorer):
Endpoint=sb://ctdtest1-ns.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=zzzzzzz

…
```
-	View web site trace logs: Server Explorer, Azure, Web Site, right-click on the site and click “View streaming logs”). You should see error and informational traces that can help you pinpoint issues.
-	Run the web site locally (just hit “F5” in VS) and observe the debug output window for any error or informational traces [You can safely run locally even while you are running a site in the cloud. The local site uses different Event Hub consumer groups. ]
