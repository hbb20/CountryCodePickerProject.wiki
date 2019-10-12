Along with country and phone code selection, CCP offers all features which are required to support full number.

1. [Setup](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#1-setup)
2. [Auto-Formatting](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#2-auto-formatting)
3. [Number Validation](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#3-number-validation)
4. [Number Validity Change Listener](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#4-number-validity-change-listener)
5. [Load Full Number](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#5-load-full-number)
6. [Read Full Number](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#6-read-full-number)

**Full Number is concatenation of country code and carrier number**
i.e. if the country code is _+1_ and carrier number is _469 663 1766_ then the full number will be _+14696631766_ or _14696631766_.

## 1. SETUP

   1. Add this to your Gradle file and sync 

      ````groovy
        dependencies {
          compile 'com.hbb20:ccp:X.Y.Z'
        }
      ````
      _*Check latest version from [README file](https://github.com/hbb20/CountryCodePickerProject/blob/master/README.md)._

   2. Add CCP view and editText of carrier number to XML layout
   
      ````xml
                        <LinearLayout
                            android:layout_width="match_parent"
                            android:layout_height="wrap_content"
                            android:gravity="center_vertical">
                            
                            <com.hbb20.CountryCodePicker
                                android:id="@+id/ccp"
                                android:layout_width="wrap_content"
                                android:layout_height="wrap_content"
                                app:ccp_countryPreference="us,in"
                                />

                            <EditText
                                android:id="@+id/editText_carrierNumber"
                                android:layout_width="match_parent"
                                android:layout_height="wrap_content"
                                android:editable="false"
                                android:hint="phone"
                                android:inputType="phone"
                                android:singleLine="true" />
                        </LinearLayout>
      ````

   3. Add CCP object in Activity / Fragment
   
      ````
        CountryCodePicker ccp;
        EditText editTextCarrierNumber;
      ````

   4. Bind CCP and Carrier Number editText from layout
   
      ````
        ccp = (CountryCodePicker) findViewById(R.id.ccp);
        editTextCarrierNumber = (EditText) findViewById(R.id.editText_carrierNumber);
      ````

   5. Attach CarrierNumber editText to CCP.
      ````
         ccp.registerCarrierNumberEditText(editTextCarrierNumber);
      ````

## 2. Auto Formatting

Auto formatting will keep carrier number formatted for selected country standerd. When you select country US (+1) and type _4696641777_ in Carrier Edit Text, it will be formatted for US number format _(469) 664-1777_ as you type in.

By default, auto formatting is enabled for registered carrier number editText. So after successful [setup](https://github.com/hbb20/CountryCodePickerProject/wiki/_new#1-setup) , number in _editTextCarrierNumber_ will be auto formatted as you type or load fullNumber in CCP.

To disable auto-formatting, add `app:ccp_autoFormatNumber="false"` property to CCP XML entry or call `ccp.setNumberAutoFormattingEnabled(false);`.


## 3. Number Validation
Once the [setup](https://github.com/hbb20/CountryCodePickerProject/wiki/_new#1-setup) is completed, you can validate entered full-number using `ccp.isValidFullNumber();`. Using this, a developer can keep end user from submitting wrong phone or invalid phone number. This function will return the validation status at the time of calling it. So this can be used when you want to check if valid phone number is entered before submitting the form.

## 4. Number Validity Change Listener
Validity Change Listener will get callBack every time validity of entered number changes. 

```
ccp.setPhoneNumberValidityChangeListener(new CountryCodePicker.PhoneNumberValidityChangeListener() {
            @Override
            public void onValidityChanged(boolean isValidNumber) {
               // your code
            }
        });
````

## 5. Load Full Number
After [setup](https://github.com/hbb20/CountryCodePickerProject/wiki/_new#1-setup), if you need to load existing full number, i.e. Edit Profile screen where you already have user's full phone number, then `ccp.setFullNumber(existingFullNumber);` should be used. This will auto-detect country & carrier number from full number and load in CCP & carrier number editText.

"+" in beginning of _existingFullNumber_ is optional. "14696641766" or "+14696641766", both will set _US +1_ in CCP and _469-664-1766_ in carrier number edittext.

## 6. Read Full Number
After successful [setup](https://github.com/hbb20/CountryCodePickerProject/wiki/Full-Number-Support#1-setup) when the user has entered a number, you can read that full number in 3 different versions.

```
//get formatted number i.e "+1 469-664-1766"
ccp.getFormattedFullNumber();

//get unformatted number i.e. "14696641766"
ccp,.getFullNumber();

//get unformatted number with prefix "+" i.e "+14696641766"
ccp.getFullNumberWithPlus();
```


