To add **more devices**, you can modify the parameters to RaspberryPiGateway.exe in autorun.sh before copying the file to additional Raspberry PI: generate a new GUID as the device id, chose a new device display name and chose one of the other AMQP connection strings (so can turn off rogue devices in the cloud later). [Currently only the device display name really needs to be different between devices.].

Multi-environment deployment (i.e. test, demo, production): Use ASP.Net Web.config transforms to keep separate settings for each of your deployments. You can associate a transform with each publisher profile, and the deployment tool will generate a transform file if you specify the -transform command line parameter, and use the profile name as the -n parameter, i.e.
```
cd ConnectTheDotsCloudDeploy\bin\debug\
ConnectTheDotsCloudDeploy.exe –n <name> -ps <publishsettingsfile> -transform
```

**Running without hardware**: The RaspberryPiGateway is a C# console application that can also run on Windows. Specify a COM port in the RaspberryPiGateway.exe.config configuration file, using the format "COMx" where x is the COM Port number you can see displaying in the Devices Manager in Windows when connecting the Arduino to your PC) and you can receive serial data from an Arduino Uno. Here is how the line would look like in the configuration file if the COM port # is 4:
```xml
<add key ="serialPortName" value ="COM4" />
```

If you do not have an Arduino or Weather Shield, you can compile the RaspberryPiGateway to generate random temperature data by uncommenting the following line in Devices\RaspberryPiGateway\Program.cs:

```csharp
#define SIMULATEDATA
```

**Change the alert threshold**: The threshold of 75 is in the Azure Streaming Analytics query (Alerts.sql).
