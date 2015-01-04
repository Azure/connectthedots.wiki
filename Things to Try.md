When implementing the solution using the Arduino and Raspberry Pi combination, you can connect **multiple sensors** to a single gateway and you can also setup **multiple gateways**. The device information (its display name and GUID are defined in the Arduino code which you need to adapt for each of the sensor boards editing the WeatherShieldJson.ino file.
```c
char DeviceDisplayName[] = "Weather Shield 01"; 
char DeviceGUID[] = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"; 
```
The Gateway also add their own name in the AMQP message, so if you are willing to implement multiple Gateways you can modify the parameters to RaspberryPiGateway.exe in autorun.sh before copying the file to additional Raspberry PI: chose a new device display name and chose one of the other AMQP connection strings (so can turn off rogue devices in the cloud later).

Multi-environment deployment (i.e. test, demo, production): Use ASP.Net Web.config transforms to keep separate settings for each of your deployments. You can associate a transform with each publisher profile, and the deployment tool will generate a transform file if you specify the -transform command line parameter, and use the profile name as the -n parameter, i.e.
```
cd ConnectTheDotsCloudDeploy\bin\debug\
ConnectTheDotsCloudDeploy.exe –n <name> -ps <publishsettingsfile> -transform
```

**Running without hardware**: The RaspberryPiGateway is a C# console application that can also run on Windows. The code will monitor for valid serial ports independently of the platform (Windows or Linux) it is running on. No need to specify a specific COM port. You can also plug several sensors into the RaspberryPi gateway
If you do not have an Arduino or Weather Shield, you can compile the RaspberryPiGateway to generate random temperature data by uncommenting the following line in Devices\RaspberryPiGateway\Program.cs:

```csharp
#define SIMULATEDATA
```

**Change the alert threshold**: The threshold of 75 is in the Azure Streaming Analytics query (Alerts.sql).
