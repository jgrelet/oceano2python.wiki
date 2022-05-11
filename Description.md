Important fields in the configuration file toml. Use use [regex](https://fr.wikipedia.org/wiki/Expression_r%C3%A9guli%C3%A8re) to find pattern matching from sentences in the file. See [online](https://regex101.com/) tool.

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