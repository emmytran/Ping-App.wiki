Welcome to the FS-CSCI150-F22-Team4 wiki!

In case the library are not properly install when merge. These are some of the command to run in the terminal to add the correct library to run the code correctly. 

The library code for Contact, SMS, and Permission command: 
SMS:
npm install cordova-sms-plugin --force
npm install @awesome-cordova-plugins/sms --force

Contact Sync: 
npm i save @capacitor-community/contacts --force

Android Permissions:
npm i cordova-plugin-android-permissions --force  
npm install @ionic-native/android-permissions --force

The library command for Geolocation, Push Notification, and Authentication.
Geolocation:
npm install firebase @angular/fire

Firebase Auth: 
ng add @angular/fire

Push Notification: 
npm install @capacitor/push-notifications
npm install @ionic-native/fcm

SQL Database:
npm install @capacitor-community/sqlite
npm install @ionic-native/sqlite @ionic-native/sqlite-porter
ionic cordova plugin add cordova-sqlite-storage


