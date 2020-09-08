### Latest Update
## Option 1: Using [Android Country Picker](https://github.com/hbb20/AndroidCountryPicker) library
If you are just looking for a Country Picker then you might wanna consider [Android Country Picker](https://github.com/hbb20/AndroidCountryPicker) library. It is a kotlin-first, flexible and powerful library for Country Picker use case.

<a href="https://github.com/hbb20/AndroidCountryPicker"><img width=500 src="https://user-images.githubusercontent.com/4918760/90301130-32916100-de5b-11ea-8238-3f1e03ef325c.png"/></a>



## Option 2: Using Country Code Picker (this) library

All you will need to do is:
1. Use full-width layout using `android:layout_width="match_parent"`.
2. Show full name using `app:ccp_showFullName="true"`.
3. Remove phone code using `app:ccp_showPhoneCode="false"`.
4. Remove name code using `app:ccp_showNameCode="false"`. (Optional)
5. Done! Your country selector / country spinner is ready.

```
<com.hbb20.CountryCodePicker
   android:id="@+id/ccp"
   android:layout_width="match_parent"
   android:layout_height="wrap_content"
   app:ccp_showFullName="true"
   app:ccp_showPhoneCode="false"
   app:ccp_showNameCode="false"/>
```
this will turn your phone selector into country selector.

<img src="https://farm5.staticflickr.com/4493/37409809052_a187160c02_b.jpg" width="300"> 

By default, the text gravity of the name will be "CENTER".
You can change it using `app:ccp_textGravity="LEFT"` or `app:ccp_textGravity="RIGHT"`.

<img src="https://farm5.staticflickr.com/4498/37440733741_247bdc9fe1_b.jpg" width="300"> 
<img src="https://farm5.staticflickr.com/4502/36770556523_2cb90a6f17_b.jpg" width="300"> 


Now your selection dialog will not show phone code. 

<img src="https://farm5.staticflickr.com/4384/37440899521_d19781dc52_b.jpg" width="300"> 



### Note
- Make sure your layout has enough space to accommodate full name.