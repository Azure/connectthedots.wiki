Before jumping into the Step-By-Step guide below, make sure you have read the [perequisites](https://github.com/MSOpenTech/connectthedots/wiki/Prerequisites) and have all software installed.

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

# Create Azure resources for Event Hub:

1. Download publishsetting file from Azure. This will contain information about your current subscription and be used to configure other components of your solution.
    * Go to https://manage.windowsazure.com/publishsettings/index?client=powershell) and save to local disk <publishsettingsfile> (contains keys to manage all resources in your subscriptions, so handle with care). Save this to the same folder as the ConnectTheDotsDeploy.exe file is found (Either Azure\ConnectTheDotsCloudDeploy\bin\Release directory (or \Debug directory, depending upon how you built the solution.)
    * **If you have access to multiple subscriptions, make sure the file only contains the subscription that you want to use. Otherwise, edit and remove the other XML elements for the other subscriptions**.
1. Run ConnectTheDotsCloudDeploy from an elevated command prompt (“Run as administrator”) , passing a name to be used for all cloud resources, and the publishsetting file
    * Chose a <name> that has only letters and numbers – no spaces, dashes, underlines, etc. (If the publishsettingsfile filename has spaces in it, you will get an error saying the file cannot be found. Surround just the publishsettingsfile with quotation marks and re-run ConnectTheDotsCloudDeploy.exe.)

`cd ConnectTheDotsCloudDeploy\bin\debug\`

`ConnectTheDotsCloudDeploy.exe –n <name> -ps <publishsettingsfile>`

1. Note the device connection strings displayed by the tool, highlighted below, as you will need them to provision the devices later. You might copy and paste into Notepad for easy retrieval.

**_WORKINPROGRESS_**