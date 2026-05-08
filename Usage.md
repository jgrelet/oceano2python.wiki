By default, the program uses the configuration file config.toml.

When starting a new configuration, `make_config_template` can help generate an initial commented TOML template from sample ASCII files before you fine-tune the parser settings manually.

## Task shortcuts

The project also provides a `Taskfile.yml` to simplify common commands.
You can use either [`task`](https://taskfile.dev/) or `make` to run the common workflows.

If `task` is not installed yet, see the official installation guide:

- <https://taskfile.dev/installation/>

List the available tasks:

``` bash
task
```

Run the automated tests:

``` bash
task test
```

Run one example workflow:

``` bash
task ctd
task xbt
task ladcp
task btl
task rbr
task mvp
task colcor
task casino
task tsg
```

Run the full standard example set:

``` bash
task all
```

If you prefer GNU Make, the equivalent workflow can also be run with `make`, as documented in the installation page.

These shortcuts are only wrappers around `python oceano.py ...` commands. The actual parsing behavior still depends on the selected instrument and the TOML configuration file used for that dataset.

``` bash
cd /mnt/c/cruises/PIRATA/PIRATA-FR32/data-processing/CTD
oceano.py data/cnv/dfr320*.cnv -c ../config.toml  -i CTD -k PRES DEPTH ETDD TEMP PSAL DENS SVEL DOX2 FLU2 FLU3 TUR3 NAVG
oceano.py data/btl/fr320*.btl -c ../config.toml  -i BTL  -k PRES DEPTH TE01 TE02 PSA1 PSA2 DO11 DO12 DO21 DO22 FLU2

cd /mnt/c/cruises/PIRATA/PIRATA-FR32/data-processing/CELERITE
oceano.py data/XBT*.edf -c ../config.toml -i XBT -k DEPTH TEMP SVEL

cd /mnt/c/cruises/PIRATA/PIRATA-FR32/data-processing/LADCP
oceano.py profiles/*.lad -c ../config.toml -i LADCP -k DEPTH EWCT NSCT

cd /mnt/c/cruises/PIRATA/PIRATA-FR32/data-processing/THERMO
oceano.py data/*.COLCOR -c ../config.toml -i TSG -k SSJT SSTP SSPS

cd /mnt/c/cruises/PIRATA/PIRATA-FR32/data-processing/CASINO
oceano.py data/*.csv -c ../config.toml -i CASINO -k LATITUDE LONGITUDE BATH SSJT SSTP SSPS
```

This program read multiple ASCII file, extract physical parameter following ROSCOP codification at the given column, fill arrays, write header file.

``` bash
$ python oceano.py -h
usage: 
python oceano.py data/CTD/cnv/dfr2900[1-3].cnv -i CTD -d
python oceano.py data/CTD/cnv/dfr2900[1-3].cnv -i CTD -k PRES TEMP PSAL DOX2 DENS
python oceano.py data/CTD/cnv/dfr29*.cnv -i CTD -d
python oceano.py data/XBT/T7_0000*.EDF -i XBT -k DEPTH TEMP SVEL
python oceano.py data/LADCP/*.lad -i LADCP -k DEPTH EWCT NSCT
python oceano.py data/CTD/btl/fr290*.btl -i BTL -k BOTL PRES DEPTH ETDD TE01 TE02 PSA1 PSA2 DO11 DO12 DO21 DO22 FLU2        

This program read multiple ASCII file, extract physical parameter following ROSCOP codification at the given column, fill   
arrays, write header file

positional arguments:
  files                 ASCII file(s) to parse

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           display debug informations
  --demo [{CTD,XBT,LADCP,RBR,COLCOR,TSG,CASINO,BTL}]
                        specify the commande line for instrument, eg CTD, XBT, TSG, LADCP
  -c CONFIG, --config CONFIG
                        toml configuration file, (default: config.toml)
  -i [{CTD,XBT,LADCP,RBR,COLCOR,TSG,CASINO,BTL}], --instrument [{CTD,XBT,LADCP,RBR,COLCOR,TSG,CASINO,BTL}]
                        specify the instrument that produce files, eg CTD, XBT, TSG, LADCP
  -r [ROSCOP], --roscop [ROSCOP]
                        specify location and ROSCOP file name, (default: C:\git\Python\oceano2python/code_roscop.csv)       
  -k KEYS [KEYS ...], --keys KEYS [KEYS ...]
                        display dictionary for key(s), (default: None)
  --database            save sqlite3 database in test.db instead of memory

J. Grelet IRD US191 - March 2019 / Feb 2020

  ```

The user must describe in the TOML configuration file the metadata and the structure of the files to be read, see [tests/test.toml](https://github.com/jgrelet/oceano2python/blob/master/tests/test.toml)

## CTD:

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

## BTL:

```
$ python oceano.py data/CTD/btl/fr290*.btl -i BTL -k BOTL PRES DEPTH TE01 TE02 PSA1 PSA2 DO11 DO12 DO21 DO22 FLU2
PROFILE
processing...
Reading file: data/CTD/btl/fr29001.btl
Reading file: data/CTD/btl/fr29002.btl
Reading file: data/CTD/btl/fr29003.btl
Reading file: data/CTD/btl/fr29004.btl
Reading file: data/CTD/btl/fr29005.btl
Reading file: data/CTD/btl/fr29006.btl
Reading file: data/CTD/btl/fr29007.btl
Reading file: data/CTD/btl/fr29008.btl
Reading file: data/CTD/btl/fr29009.btl
Reading file: data/CTD/btl/fr29010.btl
Array sizes: 10 x 20
PIRATA-FR29  THALASSA  IRD  SBE32 standard 24 Niskin bottles  unknown  BOURLES
00001  02/03/2019 15:20:02  12°29.5700 N  023°20.5600 W  4894.0    20.0   fr29001.btl
00002  03/03/2019 20:26:29  08°59.9200 N  020°07.0500 W  3603.0    20.0   fr29002.btl
00003  06/03/2019 22:00:42  00°00.6300 N  009°51.0000 W  5168.0    20.0   fr29003.btl
00004  07/03/2019 11:31:31  00°00.2800 N  009°50.0100 W  5166.0     5.0   fr29004.btl
00005  08/03/2019 17:09:40  00°00.0400 N  006°00.0400 W  5012.0    20.0   fr29005.btl
00006  10/03/2019 16:42:09  00°01.0600 N  000°01.0500 E  4904.9    11.0   fr29006.btl
00007  11/03/2019 00:52:13  01°00.0700 N  000°00.0100 E  4893.7    20.0   fr29007.btl
00008  11/03/2019 06:19:27  00°29.9500 N  000°00.0400 E  4902.1    20.0   fr29008.btl
00009  11/03/2019 11:18:47  00°00.0500 S  000°00.1400 W  4905.0    20.0   fr29009.btl
00010  11/03/2019 16:54:50  00°29.9100 S  000°00.0900 W  4879.0    20.0   fr29010.btl
writing header file: ascii/PIRATA-FR29.btl done...
writing data   file: ascii/PIRATA-FR29_btl done...
writing netCDF file: netcdf/OS_PIRATA-FR29_BTL.nc
Writing Global attributes
Writing variable : PROFILE
Writing variable : TIME
Writing variable : LATITUDE
Writing variable : LONGITUDE
Writing variable : BATH
Writing variable : BOTL
Writing variable : PRES
Writing variable : DEPTH
Writing variable : TE01
Writing variable : TE02
Writing variable : PSA1
Writing variable : PSA2
Writing variable : DO11
Writing variable : DO12
Writing variable : DO21
Writing variable : DO22
Writing variable : FLU2
done...
```

## TSG:

```
$ python oceano.py data/TSG/COLCOR/*.COLCOR -i TSG -k SSJT SSTP SSPS
TRAJECTORY
processing...
Reading file: data/TSG/COLCOR/20190301-103803-TS_COLCOR.COLCOR
Reading file: data/TSG/COLCOR/20190302-120333-TS_COLCOR.COLCOR
Reading file: data/TSG/COLCOR/20190303-120333-TS_COLCOR.COLCOR
Reading file: data/TSG/COLCOR/20190304-120333-TS_COLCOR.COLCOR
Reading file: data/TSG/COLCOR/20190305-120333-TS_COLCOR.COLCOR
Array sizes: 1427
writing file: ascii/PIRATA-FR29.tsg done...
writing file: ascii/PIRATA-FR29_tsg done...
writing netCDF file: netcdf/OS_PIRATA-FR29_TSG.nc
Writing variable : DAYD
Writing variable : LATITUDE
Writing variable : LONGITUDE
Writing variable : SSJT
Writing variable : SSTP
Writing variable : SSPS
Writing Global attributes done...
```
