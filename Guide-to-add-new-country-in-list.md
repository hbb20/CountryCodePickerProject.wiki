### How to add new country

Oh, CCP missing some country? sorry about that. But it can be added easily and can be helpful to other developers from all over the world.

Assume that we want to add japan
## Preparing assets
1. Get image file of flag (Generally 80 x 52 px flags are used. If ratio differs from 80x52 then use flag by keeping width = 80).
2. Name that file as flag_<country_name>.png . In case of the Japan, it will be "flag_japan.png".
3. CCP supports various languages. For that, we need to translate country name into all other languages. (List of languages can be found in this [file](https://github.com/hbb20/CountryCodePickerProject/blob/master/ccp/src/main/res/values/attrs.xml) under  ```<!--list of languages-->```. 
4. Get international phone code for the country. Here it's +81 for Japan. (If you are not sure, Google search with ```japan phone code``` will be helpful).
5. Get name code from the[official page](https://en.wikipedia.org/wiki/ISO_3166-2). It's "JP" for the Japan.

## Integrate with CCP
1. Add flag file to ```ccp/src/main/res/drawable-nodpi/``` folder. Here placing `flag_japan.png` in the folder will make `ccp/src/main/res/drawable-nodpi/flag_japan.png`. 
2. Now go to `/ccp/src/main/java/com/hbb20/Country.java`. Locate the method `static int getFlagResID(Country country)`.
3. Find the place for the country based on **alphabetical** index of **name code** of the country. For example, `jp` (Japan) will fit between `jo` (Jordan) and `ke` (Kenya).

