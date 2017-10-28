You might want to do something specific when the CCP dialog is launched, dismissed or canceled. Once the [integration](https://github.com/hbb20/CountryCodePickerProject/wiki/How-to-integrate-into-your-project) is completed, you can add a listener.

```java
countryCodePicker.setDialogEventsListener(new CountryCodePicker.DialogEventsListener() {
            @Override
            public void onCcpDialogOpen(Dialog dialog) {
                //your code
            }

            @Override
            public void onCcpDialogDismiss(DialogInterface dialogInterface) {
                //your code
            }

            @Override
            public void onCcpDialogCancel(DialogInterface dialogInterface) {
                //your code
            }
        });
```