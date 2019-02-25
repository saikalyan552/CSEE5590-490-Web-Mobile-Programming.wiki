# **Find restaurant && translate text using angular**

name: Vytla Sai Kalyan

Student No: 31

## **YouTube link**

**Step-1**:
I create an angular project using the terminal and opened in the webstorm, in the src:app: header we write the HTML code in the component.html and typescript code in component.ts.

**Step-2**: Next, update the code in the home folder and as below.

**Step-3**: Now, we write the main code i.e restaurant in which we write the HTML code in component.html and which we used http://maps.google.com/maps for displaying the map of restaurants near us and same with the translate app.

Step-4** Then, we pass the query i.e restaurant and place using recipe and place and pass that values to API key i.e "https://api.foursquare.com/v2/venues/search" + "?client_id=3PPNMTIKJJNDVYPFOBGSHHV2PR5A2P05PYHXDN2MKSKTTBSX" +"&client_secret=0QPHT0F5RS043F4TB4KKPQSHKSAXKE5ZNOYGB5KL2MBDYAG4" +"&v=20160215&limit=5, we get the response "name","id","location" and then in terminal we run **ng serve**. In translate we pass from_lang ,to_lang and text and we get to_lang text to https://translate.yandex.net/api/v1.5/tr.json/translate?key.



