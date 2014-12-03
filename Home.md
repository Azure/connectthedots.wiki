# Connect The Dots - Quick Start
The MS Open Tech ConnectTheDots.io project illustrates how to connect sensors and devices to the Microsoft Azure Cloud, and use Microsoft Azure to analyze and visualize the resulting data streams.

In a typical topology, sensors (here several Arduino Uno R3 boards with Arduino Weather Shields) connect to one or more local IoT Gateways (here Raspberry PI devices), which relay the data to Microsoft Azure Event Hubs. Once in the cloud, the data streams are fed into a web dashboard and to near real-time analytics engines (here Microsoft Azure Stream Analytics, in this case to generate averages and alerts across all devices). The real-time data streams, average, and alerts are then visualized in a Microsoft Azure Website, which can be viewed with any HTML5-capable browser. The high level architecture for the ConnectTheDots.IO project is shown in the figure below.
![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/Architecture.png)
The ConnectTheDots.IO project provides you with all the code and step-by-step instructions to build and deploy such an end-to-end solution.

If you want to try the project you will need to first look at the [prerequisites](https://github.com/MSOpenTech/connectthedots/wiki/Prerequisites) and then follow the [Step By Step](https://github.com/MSOpenTech/connectthedots/wiki/Step-By-Step) guide.