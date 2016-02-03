#TempTracker a IoT, Bluemix and MFP Sample!

***
## 0. Introduction to the Topic

Monitor sensible ware (goods, food, electronics, etc. ) temperature – ware which is stored in special containers that have sensors for location and temperature control.

* **Questions:**
  - Is the Temperature in critical condition?
  - How can I notify the closest service operator or the driver in case of emergency?

* **Objective:**
Monitor the state of the container and notify on emergency
Report a problem if needed with Picture / Comment
Get a list of currently available drivers to check the situation

* **Solution:**
The temperature sensors can be connected and managed over the Bluemix IoT cloud service
monitored over a mobile application having the backend running on Bluemix.
The mobile application allows feedback (comments and picture)
Notifications can be sent via SMS, Twitter, email, voice, etc.

***
**The Objective of the TempTracker sample**

The objective is to help to understand how the integration technical works between:

  1. Sensor
  2. IoT Cloud
  3. Bluemix
  4. Bluemix Services
  5. Bluemix Container
  6. MobileFirst

***
## 1. TempTracker Sample Application - Information sources

On YouTube: IoT Cloud, Bluemix and MobileFirst ... trying to understand
https://www.youtube.com/playlist?list=PLUte4WEyMEjU83oQIjqOKIPm35q9I1eZd

## 2. Topics to understand to run the sample
* How to connect your **Sensor** to **IoT Cloud**?

  - Connect to the IoT Foundation Registered Service using an iOS Device
  https://developer.ibm.com/recipes/tutorials/connect-a-cc2650-sensortag-to-the-iot-foundations-quickstart/
  -> more or less the same with android

*  How to create **Bluemix Application**, add **services** and use **Node-RED**?

  - (Boilerplates) Internet of  Things Foundation Starter
  https://console.ng.bluemix.net/catalog/
  
  - Play audio from the **Watson** Text to Speech service
  http://flows.nodered.org/flow/69782a1b2e814ac5e57d

  - Handle **Cloudant** data
  Erase all documents in a Cloudant database
  http://flows.nodered.org/flow/7d4b5c1189c8f5df3a1f

* How to configure the Cloudant database?
  Possible Information source:
  - Using Search index in **Node-RED**
  https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

* How to configure the **"MobileFirstStarter" container** in Bluemix?

   - Getting started with the ibm-mobilefirst-starter image for Bluemix
   https://www.ng.bluemix.net/docs/images/mobilefirst/index.html

* How to setup a local MobileFirst Server and upload the MobileApp ?
   - Get the MFP Developer Commandline Edition
   https://developer.ibm.com/mobilefirstplatform/install/
   - Using CLI to create, build, and manage MobileFirst project artifacts
   https://developer.ibm.com/mobilefirstplatform/documentation/getting-started-6-3/advanced-client-side-development/using-cli-create-build-manage-project-artifacts
   - Very good source to learn MobileFirst is using http://mfp.help

***

## 4. Environment Prerequisites to use the full TempTracker sample

Here are the prerequisites you need to setup the environment, to run the full "TempTracker" sample.

* Get the TI Sensor and connect to IoT Cloud ( https://developer.ibm.com/recipes/tutorials/connect-a-cc2650-sensortag-to-the-iot-foundations-quickstart/ )
* Get a Bluemix Account (https://console.ng.bluemix.net)
* Instantiate IoT Foundation Starter + add Text2Speech service (https://console.ng.bluemix.net/catalog/starters/internet-of-things-foundation-starter/) (https://console.ng.bluemix.net/catalog/services/speech-to-text/)
* Get a Google Maps JavaScript API Key (https://www.google.com/work/mapsearth/)
* Instantiate "ibm-mobilefirst-starter Container – Small 1 GB" (https://www.ng.bluemix.net/docs/images/mobilefirst/index.html)
* Install MobileFirstPlatform CLI on your machine (https://developer.ibm.com/mobilefirstplatform/install/ )
* Install Android SDK(http://developer.android.com/sdk/installing/index.html)
* Install a Editor or IDE on your machine (https://atom.io)
* Install Google Chrome browser to take the advantage of the developer tools (https://developer.chrome.com/devtools)

***
## 5. Additional Information
 
* Cloudant Database Configurations in 'tempTrackerCloudantConfiguration'

To use the search as a option for the Cloudant database these must be configured like this.
For understanding background you can take a look here:
https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

***
## 6. Frameworks and Tool Versions used for the Mobile Application

If you want to learn the MobileFirstPlatform usage, a very good option is **[MFP.HELP]( http.//mfp.help).**
Also the topics Ionic, Cordova ... are covered there.

### MobileFirst
-  MobileFirst CLI 7.1
-  mfp cordova -v 7.1.0.00.2015XXXX

### Cordova
* Node version: v0.10.36
* Cordova version: 5.0.0 ( https://cordova.apache.org/ )
* Plugins: 
   - com.ibm.mqa (not longer in use!)
   - cordova-plugin-mfp contains
   -  -> "org.apache.cordova.device"
   -  -> "org.apache.cordova.dialogs"
   -  -> "org.apache.cordova.geolocation"
   -  -> "org.apache.cordova.globalization"
   -  -> "org.apache.cordova.inappbrowser"
   -  -> "org.apache.cordova.network-information"
   - cordoval-plugin-camera,
   - cordova-plugin-file-opener2,
   - cordova-plugin-spinner-dialog,
   - org.apache.cordova.file,
   - org.apache.cordova.file-transfer,
   - org.apache.cordova.media,
   - org.apache.cordova.network-information

### Ionic
* Ionic version: 1.1.0 (http://ionic.io/)
* Ionic CLI: Locally installed version: 1.7.10

### AngularJS 
* AngularJS v1.4.8 ( https://angularjs.org/ )

### ngCordova
* ngCordova v0.1.23-alpha ( http://ngcordova.com/ )

## Chart.js
* Chart.js Version: 1.0.2 ( http://chartjs.org/ )

## MQA Bluemix (6.3.0) -> REMOVED IN THIS SAMPLE!!!