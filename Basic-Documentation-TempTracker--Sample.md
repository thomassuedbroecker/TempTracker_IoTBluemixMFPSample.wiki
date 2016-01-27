#TempTracker a IoT, Bluemix and MFP Sample!

***

## 1. Sample Application Information sources
On YouTube: IoT Cloud, Bluemix and MobileFirst ... trying to understand
https://www.youtube.com/playlist?list=PLUte4WEyMEjU83oQIjqOKIPm35q9I1eZd

## 2. Topics to run the sample
* Connect your Sensor to IoT Cloud
* Create Bluemix Application and add services
* Configure the cloudant database
* Configure the MFPStarter container in Bluemix
* Setup local MobileFirst Server and upload the App

***
## 2. Additional Information
 
* Cloudant Database Configurations in 'tempTrackerCloudantConfiguration'

To use the search as a option for the Clouding database these must be configured like this.
For understanding background you can take a look here:
https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

***
## 3. Framework and Tool Versions used for the Mobile Application

### MobileFirst
-  MobileFirst CLI 7.1
-  mfp cordova -v 7.1.0.00.20151114-1621

### Cordova
* Node version: v0.10.36
* Cordova version: 5.0.0
* Plugins:
   com.ibm.mqa, (not in use!)
   cordoval-plugin-camera,
   cordova-plugin-file-opener2,
   cordova-plugin-inappbrowser,
   cordova-plugin-mfp,
   cordova-plugin-spinner-dialog,
   org.apache.cordova.device,
   org.apache.cordova.dialogs,
   org.apache.cordova.file,
   org.apache.cordova.file-transfer,
   org.apache.cordova.geolocation,
   org.apache.cordova.globalization,
   org.apache.cordova.inappbrowser,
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

_The needed files are zipped and be divided in **two zip files called [filename].zip and [filename].01**._
_They must be extracted into plugins and platforms._
_These files are in the folder tempTrackerToBeExtractedFiles._
this command was used to create the zip files: **"zip -r -s 64 platfroms.zip platforms/"**.

* help: http://www-01.ibm.com/support/knowledgecenter/SSFRDS_6.3.0/com.ibm.mqa.uau.doc/mqa630_welcome.html

Plugin Folder for iOS can not fully be uploaded, because of the file size of plugin //tempTracker/plugins/com.ibm.mqa/src/ios/Q4M.framework/Q4M is 120MB.
Platforms  Folder iOS can not fully be uploaded, because of the file size of /tempTracker/platforms/ios/TempTracker/Plugins/com.ibm.mqa/Q4M.framework/Q4M is 120MB.