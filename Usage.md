Usage:

* CTD:

```
$ python oceano.py data/CTD/cnv/dfr2900?.cnv -i CTD -k PRES DEPTH ETDD TEMP PSAL DOX2 DENS SVEL FLU2 FLU3 TUR3 NAVG
PROFILE
processing...
Reading file: data/CTD/cnv/dfr29001.cnv
Reading file: data/CTD/cnv/dfr29002.cnv
Reading file: data/CTD/cnv/dfr29003.cnv
Reading file: data/CTD/cnv/dfr29004.cnv
Reading file: data/CTD/cnv/dfr29005.cnv
Reading file: data/CTD/cnv/dfr29006.cnv
Reading file: data/CTD/cnv/dfr29007.cnv
Reading file: data/CTD/cnv/dfr29008.cnv
Array sizes: 8 x 4059
PIRATA-FR29  THALASSA  IRD  SBE911+  09P1263  BOURLES
00001  02/03/2019 15:20:02  02/03/2019 15:21:04  12°29.5700 N  023°20.5600 W  4894.0    20.0   dfr29001.cnv
00002  03/03/2019 20:26:29  03/03/2019 20:29:26  08°59.9200 N  020°07.0500 W  3603.0    22.0   dfr29002.cnv
00003  06/03/2019 22:00:42  06/03/2019 22:02:47  00°00.6300 N  009°51.0000 W  5168.0    18.0   dfr29003.cnv
00004  07/03/2019 11:31:31  07/03/2019 11:32:37  00°00.2800 N  009°50.0100 W  5166.0    43.0   dfr29004.cnv
00005  08/03/2019 17:09:40  08/03/2019 18:21:29  00°00.0400 N  006°00.0400 W  5012.0  4062.0   dfr29005.cnv
00006  10/03/2019 16:42:09  10/03/2019 16:55:22  00°01.0600 N  000°01.0500 E  4904.9   505.0   dfr29006.cnv
00007  11/03/2019 00:52:13  11/03/2019 01:31:12  01°00.0700 N  000°00.0100 E  4893.7  2026.0   dfr29007.cnv
00008  11/03/2019 06:19:27  11/03/2019 07:01:22  00°29.9500 N  000°00.0400 E  4902.1  2022.0   dfr29008.cnv
writing header file: ascii/PIRATA-FR29.ctd done...
writing data   file: ascii/PIRATA-FR29_ctd done...
writing netCDF file: netcdf/OS_PIRATA-FR29_CTD.nc
Writing Global attributes
Writing variable : PROFILE
Writing variable : TIME
Writing variable : LATITUDE
Writing variable : LONGITUDE
Writing variable : BATH
Writing variable : PRES
Writing variable : DEPTH
Writing variable : ETDD
Writing variable : TEMP
Writing variable : PSAL
Writing variable : DOX2
Writing variable : DENS
Writing variable : SVEL
Writing variable : FLU2
Writing variable : FLU3
Writing variable : TUR3
Writing variable : NAVG
done...
```

