You might need a country selector instead of country phone code selector. You can do it easily using CCP. 

All you will need to do is:
1. Use full-width layout using `android:layout_width="match_parent"`.
2. Show full name using `app:ccp_showFullName="true"`.
3. Remove phone code using `app:ccp_showPhoneCode="false"`.
4. Remove name code using `app:ccp_showNameCode="false"`. (Optional)

```
<com.hbb20.CountryCodePicker
   android:id="@+id/ccp"
   android:layout_width="match_parent"
   android:layout_height="wrap_content"
   app:ccp_showFullName="true"
   app:ccp_showPhoneCode="false"
   app:ccp_showNameCode="false"/>
```

All the other ccp properties are also available to modify.

* Make sure your layout has enough space to accommodate full name.