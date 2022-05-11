Important fields in the configuration file toml. Use use [regex](https://fr.wikipedia.org/wiki/Expression_r%C3%A9guli%C3%A8re) to find pattern matching from sentences in the file. See [online](https://regex101.com/) tool.

## Station or profile number:

```
[ctd]
# extract profile/station number from fileName
station = 'fr29(\d{3})'
```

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

## Encoding

Extracting a position containing the degree character "°" may not work depending on the file encoding:

```bash
$ file fr2900201.txt
fr2900201.txt: UTF-8 Unicode text, with CRLF line terminators
$ file dfr29001.cnv
dfr29001.cnv: exported SGML document, ISO-8859 text
```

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