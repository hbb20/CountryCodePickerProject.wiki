There are some scenarios where developers wants to handle ccp click manually. Option to override clickListener was introduced in v2.2.3. 

### To override default click add following to your code.

```java
        ccp.overrideClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                //your code here.....
                
                //using following code you can launch
                //ccp country selection dialog manually (if required)
                // ccp.launchCountrySelectionDialog();
            }
        });
```

***

### To remove override and switch back to the default clickListener, use

```java
     ccp.overrideClickListener(null); 
```
