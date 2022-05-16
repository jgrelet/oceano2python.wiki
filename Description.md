Description of important fields in the toml configuration file. We use [regex](https://fr.wikipedia.org/wiki/Expression_r%C3%A9guli%C3%A8re) to find pattern matches from the sentences in the file. 
Before using a regular expression, it is advisable to test it to see if it gives the expected result.
You can use the  [online](https://regex101.com/) or the regex-coach program.

## Get station or profile number

### Seabird CTD file

```
[ctd]
# extract profile/station number from fileName
station = 'fr29(\d{3})'
```

![image](https://user-images.githubusercontent.com/1359799/168453437-11d542ec-7eff-493e-8a76-a9fda6c57436.png)

If present in the table (or dictionary) [ctd], the station number will be extracted from the filename.
Here, for fr29001.cnv, the station number will be = 1

```
[ctd.header]
	isHeader = '^[*#]+\s+'
	endHeader = '^[*]END[*]'
	station = 'Station\s*:\s*\D*(\d*)'
```

If present and/or in the [ctd.header] table, the station number will be extracted from the line containing "** Station: 001", starting from the regular expression "station", i.e. 1:

```
** Cruise: PIRATA-FR29
** Ship: THALASSA
** Station: 001
** Bottom Depth: 4894
** Barometric pressure : 1013.5
** Temp Air: 23.8
** Operator: JG
** Comments:
```
### Sippican files

The file name for Sippican files can be:

- T7_00001.edf
- T4_00002.edf
- C4_00003.edf
- DB_00004.edf
- ...

The following regex match every cases:

```
[xbt]
station = '[CT]\d{1}_(\d{5})|DB_(\d{5})'
```

![image](https://user-images.githubusercontent.com/1359799/168600505-4bbc2002-bd90-4163-8ee0-959daa1a29ba.png)

## Encoding

Extracting a position containing the degree character "°" may not work depending on the file encoding:

```bash
$ file fr2900201.txt
fr2900201.txt: UTF-8 Unicode text, with CRLF line terminators

$ file dfr29001.cnv
dfr29001.cnv: exported SGML document, ISO-8859 text
```

These files use a different encoding, the default is ISO-8859 but you can specify encoding = "utf-8"

```
[rbr]
station = 'fr29(\d{5})'
separator = ","
encoding = "utf-8"
...
	[rbr.header]
	endHeader = 'Time'
	DATETIME = '(\d+)/(\d+)/(\d+)\s+(\d+):(\d+):(\d+)'
	LATITUDE = '(\d+)\D(\d+\.\d+)\s+([NS])'
	LONGITUDE = '(\d+)\D(\d+\.\d+)\s+([EW])'
```
```
09/04/2017 21:33:07 08°50.75848 S  034°43.69047 W 1143.4
Time,Conductivity,Temperature,Pressure,Chlorophyll a,Sea pressure,...
```