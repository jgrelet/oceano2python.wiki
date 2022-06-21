For the definition of the physical parameters and the generation of the NetCDF file, the program uses the ROSCOP convention described in the CSV file code_roscop.csv.
We use the Excel spreadsheet to modify or update this CSV file. To do this, go to the roscop directory and open the Excel file code_roscop.xls. You can modify a variable, add a new one if it is not already present, or add a column that will correspond to a new attribute of this variable in the NetCDF file.

The first line defines the name of the attribute and the second the type (string or numeric). The first column defines the name of the variable, the second the numeric type, float32 or float64.

![image](https://user-images.githubusercontent.com/1359799/174770595-5242c697-bc28-4da0-833e-528e36cd86f9.png)

To save the file in CSV format, you just need to "Save as" in CSV format with separator ";" then copy the file either in the main directory or in a specific directory using oceano.py with the -c option (usually to define specific values for the FillValue.

![image](https://user-images.githubusercontent.com/1359799/174771923-e23ed995-40a2-46e6-a664-ceac2c7efa90.png)

It is possible to save this file in JSON format which is easier to read with the following command:

```bash
cd roscop
python excel2json.py 
```

   "PSA1": {
        "types": "float32",
        "long_name": "practical salinity primary sensor",
        "standard_name": "sea_water_salinity",
        "units": "PSS-78",
        "coordinates": "TIME DEPTH LATITUDE LONGITUDE",
        "valid_min": 33.0,
        "valid_max": 37.0,
        "format": "%6.3f",
        "_FillValue": 1e+36,
        "resolution": 0.001
    },

