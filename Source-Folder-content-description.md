# Source Folder content description

## TempTracker_IoTBluemixMFPSample/tempTrackCloudantConfiguration

This folder contains the needed code and information to build the search index which will be used by the MobileApp TempTracker to search for Device ID, Status, Date and Temperature.

## TempTracker_IoTBluemixMFPSample/tempTracker

This folder contains a MobileFirst Project with the MobileApp "MobileFirst Client" code, based on MobileFirst Cordova Ionic.
The App will run on Android and iOS.
In the config.xml you can define to which MobileServer the Client will connect LOCAL and BULIMIX CONTAINER.

## TempTracker_IoTBluemixMFPSample/tempTrackerServer

This folder contains a MobileFirst Project with the Local MobileFirst Development Server configuration and adapters.
Here you first define the configuration in your adapter and later you will upload the adapter to your MobileFirst Server in Bluemix.

## TempTracker_IoTBluemixMFPSample/tempTrackerNodeRedImplemtations

This folder contains a the Node-Red implementation.
The file _ClipboardNodeRed-containsAllNodes.txt_ includes the the whole Node Red implementation you can import to your Node-Red in Bluemix.

The other folders _"templates and functions"_ do contain the "pure" code for some nodes. Just to provide a more readable format for you.

## TempTracker_IoTBluemixMFPSample/tempTrackerDocumentation

This folder contains a basic documentation with a UML Model some diagrams.