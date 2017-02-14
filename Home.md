#Indoor Navigation with Xamarin for iOS

#Data Prep
 - CAD data gets put into ArcGIS, get link from Craig to documentation
 - Data is separated into base layers vegetation, buildings, walkways) and feature layers (rooms and walls)
 - Base layers are symbolized and published as a vector tile package
 - Locators are created for each of the features to be searched. [Read about locator styles](http://pro.arcgis.com/en/pro-app/help/data/geocoding/commonly-used-locator-styles.htm) and pick one that fits your data. For the demo app, the locators are General—Single Field locators set on the Employee Name and Room Number fields. 
 - Composite locator is created to contain all the previously created locators
 - Network is set in the map
 - In a new map, ad the feature layers, vecotr tiles, locators and network and create mmpk. Make sure all your layers, basemaps and locators are in the same spatial reference. 
 - Upload mmpk to Portal

#Customizing the Indoor Navigation App
 - Once the mmpk is published, in the AppSettings.cs, change the PortalItemID and PortalItemName to the new values

#Enabling current location
In Xamarin Studio, open Info.plist
Click on the Source tab at the bottom
Add new entry at the bottom of the file and select Location When In Usage Description
Add a description that fits your needs

#Deploying to test devices
[https://developer.xamarin.com/guides/ios/getting_started/installation/device_provisioning/#Add_a_Device](https://developer.xamarin.com/guides/ios/getting_started/installation/device_provisioning/#Add_a_Device)

#Licensing app 
https://developers.arcgis.com/net/latest/wpf/guide/license-your-app.htm