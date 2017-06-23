How to integrate in your project
--------------

   1. Add this to your gradle file and sync 

      ````groovy
        dependencies {
          compile 'com.hbb20:ccp:1.8'
        }
      ````
      _Check latest version from readme file._

   2. Add ccp view to xml layout
   
      ````xml
        <com.hbb20.CountryCodePicker
          android:id="@+id/ccp"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content" />
      ````

   3. Add ccp object in Activity / Fragment
   
      ````
        CountryCodePicker ccp;
      ````

   4. Bind ccp from layout
   
      ````
        ccp = (CountryCodePicker) findViewById(R.id.ccp);
      ````

   5. That's it. Run the project and see the results.
