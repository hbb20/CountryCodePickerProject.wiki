   1. Add this to your Gradle file and sync 

      ````groovy
        dependencies {
          implementation 'com.hbb20:ccp:2.2.4'
        }
      ````

      For gradle version < 3.0.0
      ````groovy
        dependencies {
          compile 'com.hbb20:ccp:2.2.4'
        }
      ````
      _*this version might not the latest version. Check latest version from [README file](https://github.com/hbb20/CountryCodePickerProject/blob/master/README.md) and use it instead of this._

   2. Add CCP view to XML layout
   
      ````xml
        <com.hbb20.CountryCodePicker
          android:id="@+id/ccp"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content" />
      ````

   3. Add CCP object in Activity / Fragment
   
      ````
        CountryCodePicker ccp;
      ````

   4. Bind CCP from layout
   
      ````
        ccp = (CountryCodePicker) findViewById(R.id.ccp);
      ````

   5. That's it. Run the project and see the results.

   6. To blend CCP with your project's theme style, you can modify [CCP Theme](https://github.com/hbb20/CountryCodePickerProject/wiki/CCP-Theme-Customization) and [CCP Dialog Theme](https://github.com/hbb20/CountryCodePickerProject/wiki/CCP-Dialog-Theme-Customization)

