Before jumping into the Step-By-Step guide below, make sure you have read the [prerequisites](https://github.com/MSOpenTech/connectthedots/wiki/Prerequisites) and have all software installed.

# Download and Build “ConnectTheDots”:
* Download or clone the “ConnectTheDots” solution from https://github.com/MSOpenTech/connectthedots. Save it to a directory near the root of your drive, e.g. c:\software, as the subsequent build might fail if you bury it too far down and the pathnames are too long. 
* Open ConnectTheDots.sln in Visual Studio and build the solution. This will create three separate sets of programs – one for the Arduino, one for the Raspberry, and one for the Azure website, as well as some additional files to help configure the various components. 
If you get build errors showing that the AMQP.Net Lite NuGet package cannot be found (it has not been published as of this writing), you will need to build it yourself:

    * Download or clone from http://amqpnetlite.codeplex.com
    * In the directory where you saved AMQPLite, open Amqp.Net.nuspec for editing. To avoid errors when you build the ConnectTheDots solution, comment out or remove all `<file>` elements for platforms for which you don’t have tooling, that is, comment or delete all except for “bin\Release\Amqp.Net\*.*” in Amqp.Net.nuspec:
```xml
<files>
    <file src="bin\Release\Amqp.Net\*.*" target="lib\net" />
    <!--<file src="bin\Release\Amqp.NetCF39\*.*" target="lib\netcf39" />
    <file src="bin\Release\Amqp.NetMF42\*.*" target="lib\netmf42" />
    <file src="bin\Release\Amqp.NetMF42\le\*.p*" target="lib\netmf42\le" />
    <file src="bin\Release\Amqp.NetMF42\be\*.p*" target="lib\netmf42\be" />
    <file src="bin\Release\Amqp.NetMF43\*.*" target="lib\netmf43" />
    <file src="bin\Release\Amqp.NetMF43\le\*.p*" target="lib\netmf43\le" />
    <file src="bin\Release\Amqp.NetMF43\be\*.p*" target="lib\netmf43\be" />
    <file src="bin\Release\Amqp.Store\*.*" target="lib\windows8" />
    <file src="bin\Release\Amqp.WP\*.*" target="lib\windowsphone8" />-->
</files>
xml
```   
    * Open a Developer Command Prompt for VS2013, and run build.cmd from the directory in which you saved AMQPLite. You should now see AMQPNetLite.0.1.0-alpha.nupkg in the build/packages folder.
    * Back in Visual Studio, add this folder as a private NuGet location:

        * Open Tools, Options, NuGet Package Manager, Package Sources and add “`<youramqpnetlitepath>`\Build\Packages” as a new package source.
    * Build the ConnectTheDots.sln solution again. 

# Create Azure resources for Event Hub:

* Download publishsetting file from Azure. This will contain information about your current subscription and be used to configure other components of your solution.
    * Go to https://manage.windowsazure.com/publishsettings/index?client=powershell) and save to local disk `<publishsettingsfile>` (contains keys to manage all resources in your subscriptions, so handle with care). Save this to the same folder as the ConnectTheDotsDeploy.exe file is found (Either Azure\ConnectTheDotsCloudDeploy\bin\Release directory (or \Debug directory, depending upon how you built the solution.)
    * **If you have access to multiple subscriptions, make sure the file only contains the subscription that you want to use. Otherwise, edit and remove the other XML elements for the other subscriptions**.
* Run ConnectTheDotsCloudDeploy from an elevated command prompt (“Run as administrator”) , passing a name to be used for all cloud resources, and the publishsetting file
    * Chose a `<name>` that has only letters and numbers – no spaces, dashes, underlines, etc. (If the publishsettingsfile filename has spaces in it, you will get an error saying the file cannot be found. Surround just the publishsettingsfile with quotation marks and re-run ConnectTheDotsCloudDeploy.exe.)
```
cd ConnectTheDotsCloudDeploy\bin\debug\
ConnectTheDotsCloudDeploy.exe –n <name> -ps <publishsettingsfile>
```
* Note the device connection strings displayed by the tool, highlighted below, as you will need them to provision the devices later. You might copy and paste into Notepad for easy retrieval.
```
C:\MyProjectLocation\connectthedots\Azure\ConnectTheDotsCloudDeploy\bin\Debug> 
ConnectTheDotsCloudDeploy.exe -n ctdtest1 -ps C:\MyTempFolder\MyAzureSubscription.publishsettings
Creating Service Bus namespace ctdtest1-ns in location Central US
Namespace cdttest1-ns in state Activating. Waiting...
Namespace cdttest1-ns in state Activating. Waiting...
Namespace cdttest1-ns in state Activating. Waiting...
Creating Event Hub EHDevices
Creating Consumer Group WebSite on Event Hub EHDevices
Creating Consumer Group WebSiteLocal on Event Hub EHDevices
Creating Event Hub EHAlerts
Creating Consumer Group WebSite on Event Hub EHAlerts
Creating Consumer Group WebSiteLocal on Event Hub EHAlerts
Creating Storage Account cdttest1storage in location Central US

Service Bus management connection string (i.e. for use in Service Bus Explorer):
Endpoint=sb://ctdtest1-ns.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=zzzzzzz

Device AMQP address strings (for Raspberry Pi/devices):
amqps://D1:xxxxxxxx@yyyyyyyy.servicebus.windows.net
amqps://D2:xxxxxxxx@yyyyyyyy.servicebus.windows.net
amqps://D3:xxxxxxxx@yyyyyyyy.servicebus.windows.net
amqps://D4:xxxxxxxx@yyyyyyyy.servicebus.windows.net

Web.Config saved to C:\MyProjectLocation\connectthedots\Azure\ConnectTheDotsWebSite\web.config
```
As you can see above, the ConnectTheDotsCloudDeploy command created two Event Hubs, EHDevices and EHAlerts, also shown in the ConnectTheDots.IO architecture (on the home page of the wiki). It also created four endpoints for AMQP connections from up to four Raspberry Pi devices. If you did not copy the output above to the a file and closed the window, you can retrieve the endpoint strings by 

1. launching http://manage.windowsazure.com
2. selecting Service Bus in the left nav menu
3. picking your Namespace 
4. select Event Hubs from the top menu
5. select ehdevices
6. select Connection Information tab at the bottom


# Create three Azure Stream Analytics (ASA) jobs

* Make sure you have access to the  ASA preview> If you don’t, sign up at https://account.windowsazure.com/PreviewFeatures 
* Create the first job
    * Open the Azure Management Portal, and create a new job “Aggregates”:
        * "+” in lower left corner -> Data Services -> Stream Analytics -> Quick Create -> Job name “Aggregates”.
    * Create an input
        * Select the Inputs tab in the Aggregates job.
            * Inputs tab -> Add an Input -> Data Stream, Event Hub
        * Input Alias: “DevicesInput”
        * Subscription: “Use Event Hub from Current Subscription”
        * Choose the namespace `<name>`-ns, where `<name>` is the name you created when running the ConnectTheDotsDeploy to create the Event Hubs previously.
        * Event Hub “ehdevices”
        * Policy Name: “StreamingAnalytics”
        * Serialization: JSON, UTF8
    * Create a query 
        * Select the Query tab in the Aggregates job
        * Copy/paste contents “Aggregates.sql” found in the \Azure\StreamingAnalyticsQueries folder in Windows Explorer
        * Save
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/AzureStreamAnalyticsQuery.png)
    * Create an output
        * Select the Output tab in the Aggregates job
            * Output tab -> Add an Output, Event Hub,
        * Choose the namespace <name>-ns, 
        * Event Hub “ehalerts”
        * Policy name “StreamingAnalytics”
        * Serialization “JSON”, UTF8
    * Start the Job
        * Dashboard, Start
* Create a second job “Alerts”: as above, but use “alert.sql” contents for the query
* Create a third job “LightSensor”: as above, but use “lightsensor.sql” contents for the query

# Publish the Azure Website 

* In VS: Right-click on Azure\ConnectTheDotsWebSite, Publish.
* Select Azure Web Sites, create new one. 
    * Site name: <pick something unique>
    * Region: <pick same region as you used for Stream Analytics>
    * Database server: no database
    * Password: <leave suggested password>
* Publish [You might need to install WebDeploy extension if you are having an error stating that the Web deployment task failed. You can find WebDeploy here). 
* Enable WebSockets for the new Azure Web site
    * Browse to https://manage.windowsazure.com and select your Azure Web Site.
    * Click on the Configure tag. Then set WebSockets to  On
* Open the site in a browser to verify it has deployed correctly. 
    * At the bottom of the page you should see “Connected.”. If you see “ERROR undefined” you likely didn’t enable WebSockets for the Azure Web Site (step d above).

# Provision the Raspberry Pi:

* Connect the Raspberry Pi to a power supply, keyboard, mouse, monitor, and Ethernet cable (or Wi-Fi dongle) with and Internet connection.
* Get a Raspbian NOOBS SD Card or download a NOOBS image as per the instructions on http://www.raspberrypi.org/downloads/
* Boot the NOOBS SD Card and choose Raspbian (see http://www.raspberrypi.org/help/noobs-setup/ for more information).
* Connect to the Raspberry Pi from your laptop, either via a USB-Serial adapter or via the network via SSH (enable once as per these instructions while booting via a monitor on HDMI and a USB keyboard). To connect using SSH:
    * For Windows, download PuTTY and PSCP from [here] (http://www.putty.org/).
    * Connect to the Pi using the IP address of the Pi.
* Once you have connected to the Pi, install on it the Mono runtime and root certs required for a secure SSL connection to Azure:
    * Run the following from a shell (i.e. via SSH). 
Note: Especially steps 1 and 2 can take a long time to download/un-compress.
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install mono-complete
mozroots --import --ask-remove
```
* Create a directory /home/pi/ RaspberryPiGateway. [NOTE: directory names on the Raspberry are CASE SENSITIVE, so raspberrypigateway is not the same as RaspberryPiGateway]:
```
mkdir /home/pi/RaspberryPiGateway
```
* Using Visual Studio on your PC, update Devices\RaspberryPiGateway\scripts\autorun.sh with any one of the four amqp address strings returned by ConnectTheDotsCloudDeploy.exe, i.e. amqps://D1:xxxxxxxx@yyyyyyyy.servicebus.windows.net:
```
…
#!/bin/bash
echo "Running CloudDemo..."
#sudo -u pi /usr/bin/mono /home/pi/RaspberryPiGateway/RaspberryPiGateway.exe -forever -deviceid C8CA5B13-A550-4FF0-B823-46D8A2640880 -devicename "R-PI 001" -address amqps://D1:xxxxxxxx@yyyyyyyy.servicebus.windows.net -target ehdevices -tracelevel information >> /home/pi/RaspberryPiGateway/RaspberryPiGateway.log &
…
```
You can also change the –devicename from “R-PI 001” if you like. This is the device name that will show up in the website.

Note: Make sure you use an editor that preserves UNIX line end (Visual Studio does by default, Notepad does NOT). Otherwise the autorun.sh file will not execute on the Raspberry Pi. 
* Copy the required files from Devices\RaspberryPiGateway\bin\Debug to Raspberry’s /usr/pi/RaspberryPiGateway/: 
    * RaspberryPiGateway.exe
    * Amqp.Net.dll
    * Newtonsoft.Json.dll
    * scripts/autorun.sh

You can copy directly to the SD card, or use  the scprpi.cmd file found in \devices\RaspberryPiGateway\scripts\scprpi.cmd to copy via SSH. To use the .CMD file, you will need to 
        * Remove the "REM" and update the IP address
        * Change the Putty and Project directories in the .CMD file as necessary
        * Change bin\Debug or bin\Release to reflect whether you built the solution to Debug or Release. 

* Log in to the Raspberry Pi via PuTTY, and make /home/pi/RaspberryPiGateway/autorun.sh executable:
```
sudo chmod 755 /home/pi/RaspberryPiGateway/autorun.sh
```
* On the Raspberry Pi, modify /etc/rc.local by adding one line to start the gateway program on every boot (OK to skip this if you prefer to run manually after every reboot via /autorun.sh from a shell/SSH session):
```
Sudo nano /etc/rc.local
```
When you are in the nano editor, insert or change the reference to autorun.sh to be the following:
```
/home/pi/RaspberryPiGateway/autorun.sh &
```
To exit the nano editor use Ctrl-x. To have the new settings take effect, reboot the Raspberry Pi by cycling the power or by issuing the command 
```
Sudo reboot
```

# Prepare the Arduino Uno R3:

* Connect the Arduino Uno R3 directly to your computer with the USB cable
* Install and run the Arduino IDE (we recommend the 1.5.8 version, with the Windows Installer).
* If necessary, install the Windows device drivers for the Arduino on your computer, following the instructions here.
* Download the Weather Shield libraries from here (as per the instruction in the Weather Shield Hookup guide).
    * Extract all files from the ZIP file to a temporary location, then import the two folders (HTU21D_Humidity and MPL3115A2_Pressure) in the Arduino IDE by clicking Sketch, Import Library, Add Library and selecting the folder (once for each folder).
* In the Arduino IDE open Devices\Arduino\WeathershieldJson.ino (it is modified from the original Spark fun sample to send data in JSON format) 
* Compile and upload the Weather Shield sketch to the Arduino: File/Upload or Crtl-U or press the Right Arrow. 
* Open the serial monitor (shift-ctrl-m). You should now see temperature and other data on the serial monitor. Note the format of the data being sent out the serial port of the Arduino – in the next section you’ll see the same data being read from the serial port of the Raspberry Pi:
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/ArduinoCOMCapture.png)
* Disconnect the Arduino from your computer

# Run Raspberry Pi + Arduino

* Plug Arduino’s USB cable into one of the Raspberry Pi USB ports:
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/PiAndArduinoPhoto.jpg)

Note/Tip: The R-Pi in the picture uses a WIFI dongle instead of Ethernet. Look here for tips to configure your SSID/keys.
* (Re-)start Raspberry Pi

If you look at the RaspberryPiGateway.Log file on the Raspberry, you will see the same JSON formatted data being read from the serial port o the Raspberry as you saw being sent from the serial port of the Arduino:
```
Parsed data from serial port as: 
":0,"windgustmph_10m":0.0,"windgustdir_10m":0,"hmdt":44.9,"temp":73.1,"tempH":23.6,"rainin":0.0,"dailyrainin":0.0,"prss":100432.75,"batt":4.39,"lght":0.74}
```
Shortly later in the log file you will see “Message sent” meaning that same data was sent over AMQPS to Azure.

You should now also see average temperature measurements showing up in the web browser every minute.

If you select “All”, you should see raw readings from the device coming in every second.
If the temperature exceeds 75 degrees (F), you should see an alert showing in the alerts table, once every 20 seconds while the temperature on any of the devices exceeds 75 degrees (F).
If you cover the shield, you will see an alert telling you the light is turned off.

![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/WebSiteCapture.png)

Now you are all done with this sample, you can check out additional things to try such as adding more devices, using multi-environment deployment, running without hardware or change the alert threshold. Read more in the [Things to try](https://github.com/MSOpenTech/connectthedots/wiki/Things-to-Try) section of the wiki.
If you want to learn more about the source code running on the various devices and services, check out the [walkthrough section](https://github.com/MSOpenTech/connectthedots/wiki/Walkthrough-of-the-code) of the wiki.