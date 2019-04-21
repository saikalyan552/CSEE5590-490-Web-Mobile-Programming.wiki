# **Earthquake Info App**

**Name:** Vytla Sai Kalyan
**Student ID:** 31


* We need to create a mobile App which should display a list of information regarding earthquakes and on clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information regarding earthquakes.

### **Step-1:** 

 In QueryUtil.java we first create a URL from requestURL string and make a GET request to it.
**url = new URL(requestUrl);**

### **Step-2:**

Next, we read from the Url Connection and store it as a string(jsonResponse).

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/ICP10/Screen%20Shot%202019-04-21%20at%205.14.27%20PM.png)

### **Step-3:**

Then, Parse the JSON response string obtained in step 2 above into JSONObject to extract the values of "mag", "place", "time","URL"for every earthquake and create corresponding Earthquake objects with them add each earthquake object to the list(earthquakes) and return it.

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/ICP10/Screen%20Shot%202019-04-21%20at%205.19.34%20PM.png)

### **Step-4:**

And also create a new intent to view the earthquake URI. Send the intent to launch a new activity

**Intent eqIntent = new Intent(Intent.ACTION_VIEW, earthquakeUri);
                startActivity(eqIntent);**


### **Step-5:**

In Andriod manifest file we add permissions i.e 
**uses-permission android:name="android.permission.INTERNET"**

OUTPUT:

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/ICP10/Screen%20Shot%202019-04-21%20at%205.54.49%20PM.png)

![](https://github.com/saikalyan552/CSEE5590-490-Web-Mobile-Programming/blob/master/ICP10/Screen%20Shot%202019-04-21%20at%205.55.03%20PM.png)
    






