# Code to be changed

***

## Node-Red 

* Show Geo WebSite with Sensor Cloudant Data

     `<!-- *****     CHANGES  ***** -->`
     `<!-- Insert YOUR BLUEMIX URL  -->`
     `<div id="header">`
     `<p>Hello this is the Cloudant Sensor Geo Data Site ... </p> <a href="http://YOUR BLUEMIX URL/cloudant">Go to Senosor Data Page</a>`
     `</div>`

* Show Sensor Cloudant Data on WebSite

     `<!-- *****     CHANGES  ***** -->`
     `<!-- Insert YOUR BLUEMIX URL  -->`
     `<div id="header">`
     `<p>Hello this is the Cloudant Sensor Data Site ... </p> <a href="http://YOUR BLUEMIX URLt/map">Go to Senosor Data Page</a>`
     `</div>`

***

## Mobile App Code

# MobileClient

* TempTracker_IoTBluemixMFPSample/tempTracker/config.xml

  - config.xml

     `<preference name="mfpServerUrl" value="http://ACTUAL_IP:ACTUAL_PORT" />`
     `<preference name="mfpServerRuntime" value="ACTUAL_RUNTIME" />`
     `<preference name="displayName" value="temptracker" />`
     `<preference name="mfpManualInit" value="false" />`

* TempTracker_IoTBluemixMFPSample/tempTracker/www/index.html

  - index.html

    `<!-- ++++++++++++++++ -->`
    `<!-- Google Maps Libs -->`
    `<!-- ++++++++++++++++ -->`
    `<script src="http://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_HTTP_API_KEY&sensor=true"></script>`

# MobileServer

