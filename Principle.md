The data can be sorted into three categories:

- Profiles
- Trajectories
- Time series

In the profile category, we have the Seabird CTD and carousel data, CTD RBR, SIPPICAN bathythermograph, LADCP acoustic Doppler current profiler.
The ADCP hull data are considered as profile data.

The trajectory data correspond to the data acquired by the vessel during its voyage: Thermosalinograph for salinity and surface temperature, and meteorological data.

Let's take the data from a Seabird CTD as an example. From the raw files (.hex, .xmlcon, .btl), after processing and conversion by the Sbe-dataProcessing chain, we will obtain a .cnv file which will contain the following information:

In the header in which we find the following information:

```
* Sea-Bird SBE 9 Data File:
* FileName = C:\SEASOFT\PIRATA-FR29\data\fr29001.hex
* Software Version Seasave V 7.26.7.107
* Temperature SN = 6083
* Conductivity SN = 4509
* Number of Bytes Per Scan = 42
* Number of Voltage Words = 3
* Number of Scans Averaged by the Deck Unit = 1
* Append System Time to Every Scan
* System UpLoad Time = Mar 02 2019 15:20:03
* NMEA Latitude = 12 29.57 N
* NMEA Longitude = 023 20.56 W
* NMEA UTC (Time) = Mar 02 2019 15:20:02
* Store Lat/Lon Data = Append to Every Scan
** Cruise: PIRATA-FR29
** Ship: THALASSA
** Station: 001
** Bottom Depth: 4894
** Barometric pressure : 1013.5
** Temp Air: 23.8
** Operator: JG
** Comments:
* System UTC = Mar 02 2019 15:20:03
# nquan = 25
# nvalues = 4073                        
# units = specified
# name 0 = scan: Scan Count
# name 1 = timeJ: Julian Days
# name 2 = prDM: Pressure, Digiquartz [db]
# name 3 = depSM: Depth [salt water, m]
# name 4 = t090C: Temperature [ITS-90, deg C]
# name 5 = t190C: Temperature, 2 [ITS-90, deg C]
# name 6 = c0S/m: Conductivity [S/m]
# name 7 = c1S/m: Conductivity, 2 [S/m]
# name 8 = sbeox0V: Oxygen raw, SBE 43 [V]
# name 9 = sbeox1V: Oxygen raw, SBE 43, 2 [V]
# name 10 = sbox0dV/dT: Oxygen, SBE 43 [dov/dt]
# name 11 = sbox1dV/dT: Oxygen, SBE 43, 2 [dov/dt]
# name 12 = CStarTr0: Beam Transmission, WET Labs C-Star [%]
# name 13 = flECO-AFL: Fluorescence, WET Labs ECO-AFL/FL [mg/m^3]
# name 14 = flC: Fluorescence, Chelsea Aqua 3 Chl Con [ug/l]
# name 15 = sbox0Mm/Kg: Oxygen, SBE 43 [umol/kg], WS = 2
# name 16 = sbox1Mm/Kg: Oxygen, SBE 43, 2 [umol/kg], WS = 2
# name 17 = sal00: Salinity, Practical [PSU]
# name 18 = sal11: Salinity, Practical, 2 [PSU]
# name 19 = sigma-é00: Density [sigma-theta, kg/m^3]
# name 20 = sigma-é11: Density, 2 [sigma-theta, kg/m^3]
# name 21 = svCM: Sound Velocity [Chen-Millero, m/s]
# name 22 = svCM1: Sound Velocity, 2 [Chen-Millero, m/s]
# name 23 = nbin: number of scans per bin
# name 24 = flag: flag
....
# file_type = ascii
*END*
        -33  61.638908      3.000      2.972    24.0121    24.0112   5.330446 
        123  61.638981      4.000      3.982    24.0094    24.0086   5.330163 
        779  61.639297      5.000      4.982    24.0072    24.0070   5.329957 
```
In a Sippican file (XBT profile), we will find:

```
// This is a MK21 EXPORT DATA FILE  (EDF)
//
Date of Launch:  03/01/2019
Time of Launch:  16:03:40
Sequence #    :  1
Latitude      :  16 1.39587N
Longitude     :  24 43.61646W
Serial #      :  00000000
T°surf_(dd.d)::  
fond (mmmmm)::  
T°air_sec(dd.d)::  
T°air_hum(dd.d)::  
TNMG::  
vent_(ddd/mm)::  
houle_(ddd/ss)::  
P_atm(pppp.p)::  
//
// Here are the contents of the memo fields.
//
//
// Here is some probe information for this drop.
//
Probe Type       :  T-7
Terminal Depth   :  900 m
Depth Equation   :  Standard
Depth Coeff. 1   :  0.0
Depth Coeff. 2   :  6.691
Depth Coeff. 3   :  -0.00225
Depth Coeff. 4   :  0.0
Pressure Pt Correction:  100.0%
//
Raw Data Filename:  E:\XBT\Data\PIRATAFR29\T7_00001.RDF
//
Display Units    :  Metric
//
// This XBT export file has not been noise reduced or averaged.
//
// Sound velocity derived with assumed salinity: 34.10 ppt
//
Depth (m) - Temperature (°C) - Sound Velocity (m/s)
0.0	22.26	1526.54
0.7	22.22	1526.44
1.3	22.19	1526.39
2.0	22.20	1526.41
```

We see that the headers are different, the formats of the date, position are not identical. That the variables do not have the same names, etc....

The principle will consist of:

- isolate the data header
- extract useful information for the station from the header, we will use regular expressions (regex) for this
- associate the column number of each variable that you want to extract from the file

For this last point, we will use the ROSCOP convention which defines about 370 variables which are used in oceanography, variables which are described in a [code_roscop.csv](https://github.com/jgrelet/oceano2python/blob/master/code_roscop.csv) file. In this file, we will also find the definition of the variable attributes which are used in the NetCDF files.

Extract from config.toml file to extract header information and data:

```
[ctd]
# extract profile/station number from fileName
station = 'fr29(\d{3})'
titleSummary  = "CTD profiles processed during PIRATA-FR29 cruise"
typeInstrument   = "SBE911+"
instrumentNumber  = "09P1263"
dateTimeFormat = "%d/%b/%Y %H:%M:%S"
julianOrigin = 1

	[ctd.header]
	isHeader = '^[*#]+\s+'
	endHeader = '^[*]END[*]'
	station = 'Station\s*:\s*\D*(\d*)'
	DATETIME = 'System UpLoad Time\s*=\s*(\w+)\s+(\d+)\s+(\d+)\s+(\d+):(\d+):(\d+)'
	LATITUDE = 'NMEA\s+Latitude\s*[:=]\s*(\d+)\s+(\d+\.\d+)\s+(\w)'
	LONGITUDE = 'NMEA\s+Longitude\s*[:=]\s*(\d+)\s+(\d+.\d+)\s+(\w)'
	DATE = 'Date\s*:\s*(\d+)/(\d+)/(\d+)'
	TIME = '[Heure|Hour]\s*:\s*(\d+)[:hH](\d+):(\d+)'
	BATH = 'Bottom Depth\s*:\s*(\d*\.?\d+?)\s*\S*'
	operator = 'Operator\s*:\s*(.*)'
	type = 'Type\s*:\s*(.*)'

	[ctd.split]
	# column start at 0
	# SCAN = 0
	ETDD = 1
	PRES = 2
	DEPTH = 3
	TEMP = 4
	PSAL = 17
```

Configuration for Sippican file:

```
[xbt]
station = '[CT]\d+_(\d{5})'
typeInstrument   = "SIPPICAN+"
instrumentNumber  = "N/A"
acquisitionSoftware = "WinMK21"
acquisitionVersion = "2.10.1" 
processingSoftware = ""
processingVersion = ""
dateTimeFormat = "%d/%m/%Y %H:%M:%S"
type           = "SIPPICAN"
sn             = "01150"
title_summary  = "XBT profiles processed during PIRATA-FR29 cruise"
comment        = "Extract from .edf files"

	[xbt.header]
	endHeader = '^Depth\s*\(m\)'
	station = 'Sequence\s*#\s*:\s*(\d*)'
	TIME = 'Time of Launch\s*[:=]\s*(\d+):(\d+):(\d+)'
	DATE = 'Date of Launch\s*[:=]\s*(\d+)/(\d+)/(\d+)'
	DATETIME = 'System UpLoad Time\s*=\s*(\w+)\s+(\d+)\s+(\d+)\s+(\d+):(\d+):(\d+)'
	LATITUDE = 'Latitude\s*[:=]\s*(\d+)\s+(\d+\.\d+)(\w)'
	LONGITUDE = 'Longitude\s*[:=]\s*(\d+)\s+(\d+.\d+)(\w)'

	[xbt.split]
	DEPTH = 0
	TEMP = 1
	SVEL = 2	
```

