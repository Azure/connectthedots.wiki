# Intro
The MS Open Tech ConnectTheDots.io project illustrates how to connect sensors and devices to the Microsoft Azure Cloud, and use Microsoft Azure to analyze and visualize the resulting data streams.

In a typical topology, sensors (here several Arduino Uno R3 boards with Arduino Weather Shields) connect to one or more local IoT Gateways (here Raspberry PI devices), which relay the data to Microsoft Azure Event Hubs. Once in the cloud, the data streams are fed into a web dashboard and to near real-time analytics engines (here Microsoft Azure Stream Analytics, in this case to generate averages and alerts across all devices). The real-time data streams, average, and alerts are then visualized in a Microsoft Azure Website, which can be viewed with any HTML5-capable browser. The high level architecture for the ConnectTheDots.IO project is shown in the figure below.
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/Architecture.png)
The ConnectTheDots.IO project provides you with all the code and step-by-step instructions to build and deploy such an end-to-end solution.
# Prerequisites:
1. Microsoft Azure subscription ([free trial subscription](http://azure.microsoft.com/en-us/pricing/free-trial/)is sufficient)
1. Access to the [Azure Streaming Analytics Preview](https://account.windowsazure.com/PreviewFeatures)
1. Visual Studio 2013 – [Community Edition](http://www.visualstudio.com/downloads/download-visual-studio-vs)

# Hardware:
2. [Raspberry Pi B/B+](http://www.raspberrypi.org/products/model-b-plus/) with Internet access
2. [Arduino Uno R3](http://arduino.cc/en/Main/ArduinoBoardUno)
2. [Sparkfun Weather Shield](https://www.sparkfun.com/products/12081)for Arduino (make sure you also have the required headers etc. as specified on the SparkFun site)
Note: Only the models above have been tested. The Weather Shield sample code from Sparkfun, for example, may need to be modified before it will work reliably on Arduino Due or Arduino Uno R2.
