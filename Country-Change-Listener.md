To get a call back when the selected country is changed, you need to add OnCountryChangeListener from java file.
   
	
   ```java 
	   ccp.setOnCountryChangeListener(new CountryCodePicker.OnCountryChangeListener() {
		            @Override 
		            public void onCountrySelected() {
			                    Toast.makeText(getContext(), "Updated " + ccp.getSelectedCountryName(), Toast.LENGTH_SHORT).show();
           	    }
       	});
   ```