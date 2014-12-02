# Download and Build “ConnectTheDots”:
1. Download or clone the “ConnectTheDots” solution from https://github.com/MSOpenTech/connectthedots. Save it to a directory near the root of your drive, e.g. c:\software, as the subsequent build might fail if you bury it too far down and the pathnames are too long. 
1. Open ConnectTheDots.sln in Visual Studio and build the solution. This will create three separate sets of programs – one for the Arduino, one for the Raspberry, and one for the Azure website, as well as some additional files to help configure the various components. 
If you get build errors showing that the AMQP.Net Lite NuGet package cannot be found (it has not been published as of this writing), you will need to build it yourself:

    * Download or clone from http://amqpnetlite.codeplex.com
    * In the directory where you saved AMQPLite, open Amqp.Net.nuspec for editing. To avoid errors when you build the ConnectTheDots solution, comment out or remove all <file> elements for platforms for which you don’t have tooling, that is, comment or delete all except for “bin\Release\Amqp.Net\*.*” in Amqp.Net.nuspec:

![](https://github.com/MSOpenTech/connectthedots/blob/master/Wiki/Images/PublishSettings.png)

    * Open a Developer Command Prompt for VS2013, and run build.cmd from the directory in which you saved AMQPLite. You should now see AMQPNetLite.0.1.0-alpha.nupkg in the build/packages folder.
    * Back in Visual Studio, add this folder as a private NuGet location:
        * Open Tools, Options, NuGet Package Manager, Package Sources and add “<youramqpnetlitepath>\Build\Packages” as a new package source.
    * Build the ConnectTheDots.sln solution again. 
