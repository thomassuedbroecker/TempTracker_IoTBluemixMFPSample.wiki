#TempTracker a IoT, Bluemix and MFP Sample!

***

## 1. Sample Application Information sources
On YouTube: IoT Cloud, Bluemix and MobileFirst ... trying to understand
https://www.youtube.com/playlist?list=PLUte4WEyMEjU83oQIjqOKIPm35q9I1eZd

## 2. Topics to run the sample
* Connect your Sensor to IoT Cloud
  Posible Information source: 
  - Connect to the IoT Foundation Registered Service using an iOS Device
  https://developer.ibm.com/recipes/tutorials/connect-a-cc2650-sensortag-to-the-iot-foundations-quickstart/
  -> more or less the same with android

* Create Bluemix Application and add services
  Posible Information source:
  - (Boilerplates) Internet of  Things Foundation Starter
  https://console.ng.bluemix.net/catalog/
  
  - Play audio from the IBM Watson Text to Speech service
  http://flows.nodered.org/flow/69782a1b2e814ac5e57d

  - Handle cloudant data
  Erase all documents in a Cloudant database
  http://flows.nodered.org/flow/7d4b5c1189c8f5df3a1f

* Configure the cloudant database
  Posible Information source:
  - Using Search index in node red
  https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

* Configure the MFPStarter container in Bluemix
  Posible Information source:
   - Getting started with the ibm-mobilefirst-starter image for Bluemix
   https://www.ng.bluemix.net/docs/images/mobilefirst/index.html

* Setup local MobileFirst Server and upload the App
  Posible Information source:
   - Get the MFP Developer Commandline Edition
   https://developer.ibm.com/mobilefirstplatform/install/
   - Using CLI to create, build, and manage MobileFirst project artifacts
   https://developer.ibm.com/mobilefirstplatform/documentation/getting-started-6-3/advanced-client-side-development/using-cli-create-build-manage-project-artifacts




***
## 4. Additional Information
 
* Cloudant Database Configurations in 'tempTrackerCloudantConfiguration'

To use the search as a option for the Clouding database these must be configured like this.
For understanding background you can take a look here:
https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

***
## 5. Frameworks and Tool Versions used for the Mobile Application

### MobileFirst
-  MobileFirst CLI 7.1
-  mfp cordova -v 7.1.0.00.2015XXXX

### Cordova
* Node version: v0.10.36
* Cordova version: 5.0.0
* Plugins: 
   com.ibm.mqa (not longer in use!)
   cordova-plugin-mfp contains
    -> "org.apache.cordova.device"
    -> "org.apache.cordova.dialogs"
    -> "org.apache.cordova.geolocation"
    -> "org.apache.cordova.globalization"
    -> "org.apache.cordova.inappbrowser"
    -> "org.apache.cordova.network-information"
   cordoval-plugin-camera,
   cordova-plugin-file-opener2,
   cordova-plugin-spinner-dialog,
   org.apache.cordova.file,
   org.apache.cordova.file-transfer,
   org.apache.cordova.media,
   org.apache.cordova.network-information

### Ionic
* Ionic version: 1.1.0
* Ionic CLI is out of date: Locally installed version: 1.7.10

### AngularJS 
* AngularJS v1.4.8

### ngCordova
* ngCordova v0.1.23-alpha

## Chart.js
* Chart.js Version: 1.0.2 http://chartjs.org/

## MQA Bluemix (6.3.0) -> REMOVED IN THIS SAMPLE!!!