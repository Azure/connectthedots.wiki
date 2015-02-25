# Connect The Dots - Quick Start
The MS Open Tech ConnectTheDots.io project illustrates how to connect sensors and devices to the Microsoft Azure Cloud, and use Microsoft Azure to analyze and visualize the resulting data streams.

In a typical topology, sensors connect directly (when they support the necessary network and security stacks) or through a local gateway to a data ingestion service (Azure Event Hubs in our case). Once in the cloud, the data streams are fed into analytics, big data, machine learning services and dashboards.
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/ConnectTheDots%20architecture.png)

Microsoft Azure offers several such services like [Event Hubs](http://azure.microsoft.com/en-us/services/event-hubs/), [Stream Analytics](http://azure.microsoft.com/en-us/services/stream-analytics/), [HD Insight](http://azure.microsoft.com/en-us/services/hdinsight/), [Websites](http://azure.microsoft.com/en-us/services/websites/), [Machine Learning](http://azure.microsoft.com/en-us/services/machine-learning/) designed with IoT scenarios in mind.
The ConnectTheDots.IO project provides you with all the code and step-by-step instructions to build and deploy such an end-to-end solution.
In this project, you will find several scenarios using various types of hardware, services and websites/apps that you can adapt to your needs.

##Software prerequisites

In order to reproduce one of the ConnectTheDots.io scenarios, you will need the following tools and subscriptions:

1. Microsoft Azure subscription ([free trial subscription](http://azure.microsoft.com/en-us/pricing/free-trial/) is sufficient)
2. Access to the [Azure Streaming Analytics Preview](https://account.windowsazure.com/PreviewFeatures)
3. Visual Studio 2013 – [Community Edition](http://www.visualstudio.com/downloads/download-visual-studio-vs) or above

NOTE: Many of the scenarios in this example use AMQPS. The assigned IANA port for AMQP is 5672. If you are going through the examples in a place which uses aggressive networking filtering or firewalls, this port may be blocked and you will need to request that this is opened.

##Scenario 1: Temperature and Humidity monitoring

The first scenario we implemented is a simple temperature and humidity monitoring system using the following devices:
- Arduino boards with Weather Shield sensors attached to a Raspberry Pi gateway sending data to Azure Event Hubs
- .NET Micro Framework Gadgeteer board sending its sensors' data directly to Azure Event Hubs.
On the cloud side, we are showing how to use the near real-time analytics engine Azure Stream Analytics to generate temperature average and alerts across all devices. The real-time data streams, average, and alerts are then visualized in a Microsoft Azure Website, which can be viewed with any HTML5-capable browser. The high level architecture for this scenario is shown in the figure below.
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/ConnectTheDots%20Temp%20and%20Hmdt%20Architecture.png)

If you want to try this scenario, you can follow the [Step By Step](https://github.com/MSOpenTech/connectthedots/wiki/Temp-and-Humidity-Step-by-Step) guide.