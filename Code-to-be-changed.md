# Code to be changed

***

## Node-RED 

* NODE NAME: "_**(Show Geo WebSite with Sensor Cloudant Data)**_"

     `<!-- *****     CHANGES  ***** -->`
     `<!-- Insert YOUR BLUEMIX URL  -->`
     `<div id="header">`
     `<p>Hello this is the Cloudant Sensor Geo Data Site ... </p> <a href="http://YOUR BLUEMIX URL/cloudant">Go to Senosor Data Page</a>`
     `</div>`

* NODE NAME: "_**(Show Sensor Cloudant Data on WebSite)**_"

     `<!-- *****     CHANGES  ***** -->`
     `<!-- Insert YOUR BLUEMIX URL  -->`
     `<div id="header">`
     `<p>Hello this is the Cloudant Sensor Data Site ... </p> <a href="http://YOUR BLUEMIX URLt/map">Go to Senosor Data Page</a>`
     `</div>`

***

## Mobile App Code

***

### MobileFirst Client

***

* FILENAME: TempTracker_IoTBluemixMFPSample/tempTracker/config.xml

  - config.xml

     `<preference name="mfpServerUrl" value="http://ACTUAL_IP:ACTUAL_PORT" />`
     `<preference name="mfpServerRuntime" value="ACTUAL_RUNTIME" />`
     `<preference name="displayName" value="temptracker" />`
     `<preference name="mfpManualInit" value="false" />`

* FILENAME: TempTracker_IoTBluemixMFPSample/tempTracker/**www**/index.html

  - index.html

    `<!-- ++++++++++++++++ -->`
    `<!-- Google Maps Libs -->`
    `<!-- ++++++++++++++++ -->`
    `<script src="http://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_HTTP_API_KEY&sensor=true"></script>`

* FILENAME: TempTracker_IoTBluemixMFPSample/tempTracker/www/**templates**/watsonbrowseroutput.html

  - watsonbrowseroutput.html

    `<a class="item" href="#" onclick="window.open('http://YOUR_BLUEMIXURL/audio', '_system', 'location=no'); return false;">`
     `Get Live Messages`
     `</a>`
     `<a class="item" href="#" onclick="window.open('http://YOUR_BLUEMIXURL/cloudant', '_system', 'location=no'); return false;">`
      `Get Sensor Data Server Page`
      `</a>`
      `<a class="item" href="#" onclick="window.open('http://YOUR_BLUEMIXURL/map', '_system', 'location=no'); return false;">`
      `Get Sensor Geo Data Server Page`
      `</a>`
      `<a class="item" href="#" onclick="window.open('http://YOUR_MOBILE_FIRST_STARTER_URL:YOUR_MOBILE_FIRST_STARTER_PORT', '_system', 'location=no'); return false;">`
                `Get to IBM MobileFirstServer`
      `</a>`
      `<a class="item" href="#" onclick="window.open('http://YOUR_BLUEMIXURL.mybluemix.net/red', '_system', 'location=no'); return false;">`
      `Get to IBM Bluemix Node-Red`
      `</a>`

* FILENAME: TempTracker_IoTBluemixMFPSample/tempTracker/www/**js**/ctrl-realtime-data-output.js
   
    ' // **********************************
     //       CONNECT TO SOCKET
     // **********************************
     .state('realtime', {
      url: '/realtime',
      cache: false,
      controller: 'RealtimeOutputCtrl',
      templateUrl: 'templates/detailsrealtimecloudant.html'
     }) '

***

### MobileFirst Server

* FILENAME: TempTracker_IoTBluemixMFPSample/tempTrackerServer/**adapters**/CloudantAdapter/CloudantAdapter.xml

  - CloudantAdapter.xml

     `<domain>YOUR_BLUEMIX_CLOUDANT_DOMAIN-bluemix.cloudant.com</domain>`
     `<port>443</port>`
     `<connectionTimeoutInMilliseconds>30000</connectionTimeoutInMilliseconds>`
     `<socketTimeoutInMilliseconds>30000</socketTimeoutInMilliseconds>`
     `<maxConcurrentConnectionsPerNode>4</maxConcurrentConnectionsPerNode>`
     `<authentication>`
     `<basic/>`
     `<serverIdentity>`
     `<username>YOUR_USERNAME-bluemix</username>`
     `<password>YOUR_PASSWORD</password>`
     `</serverIdentity>`
     `</authentication>`

## Cloudant Database Configuration

  * Cloudant Database Configurations in 'tempTrackerCloudantConfiguration' To use the search as a option for the Cloudant database these must be configured like this. For understanding background you can take a look here: https://developer.ibm.com/answers/questions/208950/node-red-cloudant-search-index-configuration-retur.html#answer-248075

  * Follow this steps: https://github.com/thomassuedbroecker/TempTracker_IoTBluemixMFPSample/blob/master/tempTrackCloudantConfiguration/search_index_function.txt