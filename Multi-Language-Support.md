- Supported languages:  ARABIC, BENGALI, CHINESE_SIMPLIFIED, CHINESE_TRADITIONAL, ENGLISH, FRENCH, GERMAN, GUJARATI, HEBREW, HINDI, INDONESIA, ITALIAN, JAPANESE, KOREAN, PORTUGUESE, RUSSIAN, SPANISH, TURKISH, UKRAINIAN.
- Support for more languages can be added over time. Check latest list of supported languages at [here](https://goo.gl/8qgFtt) from ccp_defaultLanguage attribute.
- Developer can enable [Auto-Detect Language](https://github.com/hbb20/CountryCodePickerProject/wiki/Auto-Detect-Language) feature of CCP.
- Also, developer might want enable [Auto-Detect Country](https://github.com/hbb20/CountryCodePickerProject/wiki/Auto-detect-country) feature.
- <img src="https://farm6.staticflickr.com/5444/30960801252_34b573e938_z.jpg" width="300"> 
- Language will be applied in country selection dialog.
- <img src="https://farm6.staticflickr.com/5738/30736274420_213808d03b_z.jpg" width="300"> 
   
  - #### Set through xml
       - add app:ccp_defaultLanguage="JAPANESE" to xml layout

	       ````xml
	        <com.hbb20.CountryCodePicker
	         android:id="@+id/ccp"
	         android:layout_width="wrap_content"
	         android:layout_height="wrap_content"
	         app:ccp_defaultLanguage="JAPANESE"  />
	      ````
  
  - #### Programmatically
       - Use ```` changeDefaultLanguage()```` method.

### Contribution
- Google translator was used to translate the name of countries. These translations might not be accurate. If you find any mistake please report an [issue](https://github.com/hbb20/CountryCodePickerProject/issues/new) to correct it or send a pull request.
- If you did not find your language, you can add your language easily and help other developers all around the world. [Follow few simple steps](https://github.com/hbb20/CountryCodePickerProject/wiki/Add-New-Language-Support) to add new language.