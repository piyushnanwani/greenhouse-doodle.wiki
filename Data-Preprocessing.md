## Why data preprocessing?

* Data preprocessing is a very important step in Data Analytics and Visualisations. It includes data cleaning to remove null, garbage values or values that are not important, renaming certain headers (or field or columns), replacing long repeated names with shorter ones.  

* Such preprocessing is required to ensure that corrupt data is removed which if not removed can result in unexpected bugs. And can also help in having performance and memory benefits.

## How was Data preprocessing done in this project?
1. First data to analyze i.e raw data was downloaded from [Kaggle](https://www.kaggle.com/unitednations/international-greenhouse-gas-emissions) . This data was originally in CSV format
2. This was converted to JSON format which is although less compact than CSV. But since JavaScript is more JSON friendly. So this can be done by running this [script](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/utils/data-cleaning/init.js). This script does the following tasks: 
* converts CSV to JSON
* replaces long names like ''carbon_dioxide_co2_emissions_without_land_use_land_use_change_and_forestry_lulucf_in_kilotonne_co2_equivalent'' with "CO2"
* generates a file with the list of all countries in our dataset. This list will be required in our App. 
3. So, after running the above script **init.js** using the following command will generate 2 more files in our [data directory](https://github.com/piyushnanwani/greenhouse-doodle/tree/main/src/data). 

    `node init.js`
