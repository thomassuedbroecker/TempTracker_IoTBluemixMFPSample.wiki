## Source Folder content description
***
### Basic UML Documentation

* _**TempTracker_IoTBluemixMFPSample/tempTrackerDocumentation**_

This folder contains a basic documentation with a UML Model including some diagrams.

***
### Bluemix - Node-RED Implementation

* _**TempTracker_IoTBluemixMFPSample/tempTrackerNodeRedImplemtations**_

This folder contains the Node-Red implementation.
The file _ClipboardNodeRed-containsAllNodes.txt_ includes the the whole **Node-RED** implementation you can import to your Node-Red in Bluemix.

The other folders _"templates and functions"_ do contain the "pure" code for some nodes. Just to provide a **more readable** format for you.

***
### Bluemix - Coudant configuration

* _**TempTracker_IoTBluemixMFPSample/tempTrackCloudantConfiguration**_

This folder contains the needed code and information to build the search index which will be used by the MobileApp TempTracker to search for Device ID, Status, Date and Temperature.

***
### MobileFirst Server and  Client App Configuration and Implementation

*  _**TempTracker_IoTBluemixMFPSample/tempTracker**_

This folder contains a MobileFirst Project with the MobileApp "MobileFirst Client" code, based on MobileFirst Cordova Ionic.
The App will run on Android and iOS.
In the config.xml you can define to which MobileServer the Client will connect LOCAL and BLUEMIX CONTAINER.

* **_TempTracker_IoTBluemixMFPSample/tempTrackerServer_**

This folder contains a MobileFirst Project with the Local MobileFirst Development Server configuration and adapters.
Here is the place you define the configuration for your adapter and later you will upload the adapter to your MobileFirst Server in the Container on Bluemix.

