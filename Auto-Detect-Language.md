CCP can auto-detect Language.
---
- It can be enabled by adding XML property `app:ccp_autoDetectLanguage="true"` in CCP view
- Default value of app:ccp_autoDetectLanguage is FALSE 
- CCP supports set of languages. Check the latest list of supported languages at [here](https://goo.gl/8qgFtt) from ccp_defaultLanguage attribute.
- When auto detect language is enabled, if device language is one of the CCP supported languages, then CCP and selection will be set to that language. Otherwise, it will switch to configured [Default Language](https://github.com/hbb20/CountryCodePickerProject/wiki/XML-Properties#appccp_defaultlanguagefrench-default--english-).
- The language is detected at the runtime, so it can not be shown in the Android Studio preview of the layout.