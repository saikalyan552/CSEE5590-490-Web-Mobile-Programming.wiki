**Name:** Vytla Sai Kalyan
**Class ID:** 31

**Name:** Bala Vignan Reddy
**Class ID:** 9

**Name:** Ugandhar Reddy
**Class ID:** 24

## ## Youtube Link
1. Code:https://youtu.be/UAQZfkD6G8g
2. Demo:https://youtu.be/F3SEG3RNPJg


## **Introduction**

In this lab, we add two hardware features like location and Camera. For the location, we use Google-Maps service in Google Cloud Platform. Then, we used API related to Machine Learning like Image Detection. Here, we used IBM-Watson API and for storage firebase Authentication to validate Sign-in and Sign-up.

## **Objectives**

To design an Android App using Following Features:

1. Service: Use at least two hardware features like location or Sensors or Media or Camera etc...

2. API: Use any of the Machine Learning/ Social Media related API (Except the one used in ICP3).

3. Storage: Use either firebase or open SQLite or file storage.

4. Layout: Use at least one grid Layout.

## **Approaches/Methods**

### **Step-1**

First, we create a Login & register page using firebase Authentication. For that, we need to create a project in firebase, sync the dependency and connect to the firebase. We create XML files for login and register.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/firabase1.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/firebase2.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/login%20xml.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/register%20xml.png)

Then, In register activity, we write the code for register where E-mail and passwords are stored in the firebase.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/register%20java.png)


Later, In Login activity, we write the code for login where E-mail and passwords are validated and compared with values in the firebase

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/login%20java.png)

### **Step-2**

Next, we create XML files for MAP and Camera and in Map activity, we create an onMapReady function to check permissions and will call for the current location of the device.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/camera%20xml.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/map.png)

Then, onRequestPermissionsResult will call once the user selects the permission either allow or deny and when the permission is allowed they are initializing the map.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/1.png)

Later,getLocationDetails will call when the user clicks on display info button and checkLocationPermission() will check the location permission.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/2.png)

Last, getCurrentLocation() will get the current location details and updateLocation we will update the marker and latitude and longitude details.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/3.png)

### **Step-3**

In-camera activity, we add API-key for visual-recognization and classify the images and get results as options and in which the highest percentage is the final output.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/1%20a.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/1%20b.png)


## **Parameters**

a. Login

b. Register

c.Camera

d. Map


## **OUTPUT**

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/WhatsApp%20Image%202019-05-03%20at%209.53.49%20AM.jpeg)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/WhatsApp%20Image%202019-05-03%20at%209.53.49%20AM%20(1).jpeg)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/WhatsApp%20Image%202019-05-03%20at%209.53.49%20AM%20(2).jpeg)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/WhatsApp%20Image%202019-05-03%20at%209.53.49%20AM%20(3).jpeg)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/Lab-4/doc/WhatsApp%20Image%202019-05-03%20at%209.53.49%20AM%20(4).jpeg)

### **Conclusion**

Here we design a simple android application that can have features like Location search and image recognization using API keys. 



 