##Description

This scenario implements a simple temperature and humidity monitoring system using the following devices:
- Arduino boards with Weather Shield sensors attached to a Raspberry Pi gateway sending data to Azure Event Hubs
- .NET Micro Framework Gadgeteer board sending its sensors data directly to Azure Event Hubs.
On the cloud side, we are showing how to use the near real-time analytics engine Azure Stream Analytics to generate temperature average and alerts across all devices. The real-time data streams, average, and alerts are then visualized in a Microsoft Azure Website, which can be viewed with any HTML5-capable browser. The high level architecture for this scenario is shown in the figure below.
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/ConnectTheDots%20Temp%20and%20Hmdt%20Architecture.png)

##Try it yourself!

In order to reproduce this scenario, you will need to go through the following steps:

1. Clone or download the ConnectTheDots.io project on your machine.
2. Setup the Azure services following [these instructions](https://github.com/MSOpenTech/connectthedots/blob/master/Azure/CloudDeploy/ConnectTheDotsCloudDeploy/Docs/Temp%20and%20Humidity%20Azure%20setup.md) 
3. [Build and publish the website](https://github.com/MSOpenTech/connectthedots/blob/master/Azure/WebSite/ConnectTheDotsWebSite/Docs/Temp%20and%20Humidity%20Website%20setup.md)
4. Set up the devices
    - If you are planning to use the Raspberry Pi + Arduino combination, read the instructions for setting up the [Raspberry Pi Gateway](https://github.com/MSOpenTech/connectthedots/blob/master/Devices/Gateways/RaspberryPi/RaspberryPiGateway/Docs/Raspberry%20Pi%20Gateway%20setup.md) and the [Arduino board](https://github.com/MSOpenTech/connectthedots/blob/master/Devices/GatewayConnectedDevices/Arduino/Docs/Arduino%20and%20Weather%20Shield%20setup.md)
	- If you want to try the .NET Microframework code on a Gadgeteer kit, read [these instructions](https://github.com/MSOpenTech/connectthedots/blob/master/Devices/DirectlyConnectedDevices/NETMF/ConnectTheDotsGadgeteer/Docs/NETMF%20Gadgeteer%20setup.md).

##Run the scenario

Once you have setup the services, published the site, provisioned and connected your devices, you will see data coming up on your website at the URL you chose when deploying the site.

You should see average temperature measurements showing up in the web browser every 20 seconds.

If you select “All”, you should see raw readings from the device coming in every second.
If the temperature exceeds 75 degrees (F), you should see an alert showing in the alerts table, once every 20 seconds while the temperature on any of the devices exceeds 75 degrees (F).
If you cover the shield, you will see an alert telling you the light is turned off.

![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/WebSiteCapture.png)

Now you are all done with this sample, you can check out additional things to try such as adding more devices, using multi-environment deployment, running without hardware or change the alert threshold. Read more in the [Things to try](https://github.com/MSOpenTech/connectthedots/wiki/Things-to-Try) section of the wiki.
If you want to learn more about the source code running on the various devices and services, check out the [walkthrough section](https://github.com/MSOpenTech/connectthedots/wiki/Walkthrough-of-the-code) of the wiki.