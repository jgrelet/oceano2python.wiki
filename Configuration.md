The configuration file is written in [TOML](https://toml.io/en/).

This page gives not only examples, but also the practical grammar expected by `oceano.py` when it parses a configuration file.

The capitalized variables are mandatory and necessary to correctly decode the information and create the NetCDF file.

When date and time are not available on a single line, variable `DATETIME` will be automatically calculated from the date (variable `DATE`) and the time (variable `TIME`) by possibly using the format defined by `dateTimeFormat` when it is not standard.

## General structure

A configuration file usually contains:

- one `[global]` section
- one `[cruise]` section
- one section per instrument, for example `[ctd]`, `[btl]`, `[xbt]`, `[ladcp]`, `[rbr]`, `[mvp]`, `[colcor]`, `[tsg]`, `[casino]`
- nested subsections such as `[ctd.header]`, `[ctd.split]`, `[colcor.format]`

The parser does not use a formal schema language, but it expects a stable naming convention:

- `[instrument]` contains metadata and parsing options
- `[instrument.header]` contains regular expressions used to extract metadata from headers or text lines
- `[instrument.format]` is used mainly for trajectory-like formats where date/time/position are parsed from data lines
- `[instrument.split]` maps variable names to zero-based column indices in the data table

## Minimal grammar by section

### `[global]`

This section defines application-wide behavior.

Common keys are:

- `codeRoscop`: path to the ROSCOP/CF variable dictionary
- `defaultEncoding`: default file encoding
- `ASCII`, `NETCDF`, `odv`: output directories; if empty, the corresponding writer is skipped
- `title`, `history`, `institution`, `source`, `comment`, `references`: metadata reused by outputs

Typical example:

```toml
[global]
author = "jgrelet IRD March 2019 PIRATA-FR29 cruise"
codeRoscop = "code_roscop.csv"
defaultEncoding = "ISO-8859-1"
ASCII = "ascii"
NETCDF = "netcdf"
odv = "odv"
title = ""
history = ""
institution = "IRD"
source = ""
comment = ""
references = ""
```

### `[cruise]`

This section defines cruise metadata shared by every output.

Important keys:

- `CYCLEMESURE`
- `PLATEFORME`
- `INSTITUTE`
- `TIMEZONE`
- `PI`
- `CREATOR`

Typical example:

```toml
[cruise]
CYCLEMESURE = "PIRATA-FR29"
PLATEFORME = "THALASSA"
INSTITUTE = "IRD"
TIMEZONE = "GMT"
PI = "BOURLES"
CREATOR = "Jacques.Grelet@ird.fr"
```

### `[instrument]`

This section contains metadata and parsing options specific to one instrument family.

Frequently used keys:

- `station`: regular expression used to extract a station/profile identifier from the file name
- `typeInstrument`
- `instrumentNumber`
- `dateTimeFormat`: Python `datetime.strptime` format string
- `separator`: column separator for data lines
- `encoding`: override of the global encoding
- `julianOrigin`: origin used when the instrument stores Julian day values starting at `1` instead of `0`
- `skipLineWith`: marker used to ignore lines in some tabular formats

Example:

```toml
[ctd]
station = "fr29(\\d{3})"
typeInstrument = "SBE911+"
instrumentNumber = "09P1263"
dateTimeFormat = "%d/%b/%Y %H:%M:%S"
julianOrigin = 1
```

## Header grammar

The section `[instrument.header]` is a dictionary of named regular expressions.

The parser does not interpret all names in the same way. Some names are special and trigger specific behavior:

- `isHeader`: identifies lines that belong to the header
- `endHeader`: identifies the transition from header to data
- `station`: extracts the station/profile identifier
- `DATETIME`: extracts a complete date-time from one expression
- `DATE`: extracts a date
- `TIME`: extracts a time
- `LATITUDE`: extracts latitude
- `LONGITUDE`: extracts longitude
- `BATH`: extracts bottom depth

Example:

```toml
[ctd.header]
isHeader = "^[*#]+\\s+"
endHeader = "^[*]END[*]"
station = "Station\\s*:\\s*\\D*(\\d*)"
DATETIME = "System UpLoad Time\\s*=\\s*(\\w+)\\s+(\\d+)\\s+(\\d+)\\s+(\\d+):(\\d+):(\\d+)"
LATITUDE = "NMEA\\s+Latitude\\s*[:=]\\s*(\\d+)\\s+(\\d+\\.\\d+)\\s+(\\w)"
LONGITUDE = "NMEA\\s+Longitude\\s*[:=]\\s*(\\d+)\\s+(\\d+.\\d+)\\s+(\\w)"
DATE = "Date\\s*:\\s*(\\d+)/(\\d+)/(\\d+)"
TIME = "[Heure|Hour]\\s*:\\s*(\\d+)[:hH](\\d+):(\\d+)"
BATH = "Bottom Depth\\s*:\\s*(\\d*\\.?\\d+?)\\s*\\S*"
```

## Regular-expression conventions

The most important point is not only to match a line, but to return the captured groups in the order expected by the code.

### Date and time

`DATETIME` generally returns six groups:

- textual month, day, year, hour, minute, second

Example:

```toml
DATETIME = "System UpLoad Time\\s*=\\s*(\\w+)\\s+(\\d+)\\s+(\\d+)\\s+(\\d+):(\\d+):(\\d+)"
```

`DATE` returns three groups. The order depends on the file format:

- most profile-like formats use month/day/year or day/month/year, combined with `dateTimeFormat`
- some trajectory-like formats use year-month-day

Examples:

```toml
DATE = "Date\\s*:\\s*(\\d+)/(\\d+)/(\\d+)"
DATE = "(\\d+)-(\\d+)-(\\d+)"
```

`TIME` usually returns:

- hour, minute, second

Example:

```toml
TIME = "(\\d+):(\\d+):(\\d+)"
```

### Latitude and longitude

Three main grammars are supported by the current parser:

1. Degrees + decimal minutes + hemisphere at the end

```toml
LATITUDE = "(\\d+)\\s+(\\d+\\.\\d+)\\s+(\\w)"
LONGITUDE = "(\\d+)\\s+(\\d+\\.\\d+)\\s+(\\w)"
```

Captured groups:

- degrees
- minutes
- hemisphere

2. Hemisphere first, then degrees and decimal minutes

```toml
LATITUDE = "([NS]),(\\d+),(\\d+\\.\\d+)"
LONGITUDE = "([EW]),(\\d+),(\\d+\\.\\d+)"
```

Captured groups:

- hemisphere
- degrees
- minutes

3. Signed decimal coordinates

```toml
LATITUDE = "Latitude\\s*[:=]\\s*([-+]?\\d+\\.\\d+)"
LONGITUDE = "Longitude\\s*[:=]\\s*([-]?\\d+\\.\\d+)"
```

Captured groups:

- signed decimal value

Decimal commas are also accepted in some trajectory-like formats:

```toml
LATITUDE = "([NS]) (\\d+)° (\\d+\\,\\d+)"
LONGITUDE = "([EW]) (\\d+)° (\\d+\\,\\d+)"
```

## Split grammar

`[instrument.split]` maps variable names to columns in the data table.

Important rule:

- column numbering starts at `0`

Example:

```toml
[ctd.split]
ETDD = 1
PRES = 2
DEPTH = 3
TEMP = 4
PSAL = 17
DENS = 19
SVEL = 21
DOX2 = 15
FLU2 = 13
FLU3 = 14
TUR3 = 12
NAVG = 23
```

The keys used in `[instrument.split]` must be compatible with:

- the names requested on the command line with `-k`
- the variable definitions present in `code_roscop.csv`

## Optional parsing keys

Some keys are optional but useful depending on the instrument:

- `separator`: for CSV, tab-separated, or custom delimited data
- `encoding`: for example `utf-8` or `ISO-8859-1`
- `julianOrigin`: useful when the instrument stores Julian day values starting at `1`
- `skipLineWith`: skip table rows containing a specific marker

Examples:

```toml
[rbr]
separator = ","
encoding = "utf-8"
```

```toml
[btl]
julianOrigin = 1
skipLineWith = "(sdev)"
```

## Practical design rules

When creating or adjusting a TOML file, the most useful workflow is:

1. Identify the metadata lines you need from the source file header.
2. Write one regex per metadata field in `[instrument.header]` or `[instrument.format]`.
3. Check the order of the captured groups carefully.
4. Identify the tabular data columns.
5. Map each selected variable to a zero-based index in `[instrument.split]`.
6. Verify that every variable name exists in `code_roscop.csv`.
7. Run a small command on one file first before launching a full workflow.

To bootstrap this work, you can use `make_config_template`, which generates a commented TOML template from one or more sample ASCII files. It is especially useful to start a new instrument definition and to speed up the tuning of the regular expressions before refining the final parser configuration by hand.

## Typical examples

### CTD profile

```toml
[ctd]
station = "fr29(\\d{3})"
typeInstrument = "SBE911+"
instrumentNumber = "09P1263"
dateTimeFormat = "%d/%b/%Y %H:%M:%S"
julianOrigin = 1

[ctd.header]
isHeader = "^[*#]+\\s+"
endHeader = "^[*]END[*]"
station = "Station\\s*:\\s*\\D*(\\d*)"
DATETIME = "System UpLoad Time\\s*=\\s*(\\w+)\\s+(\\d+)\\s+(\\d+)\\s+(\\d+):(\\d+):(\\d+)"
LATITUDE = "NMEA\\s+Latitude\\s*[:=]\\s*(\\d+)\\s+(\\d+\\.\\d+)\\s+(\\w)"
LONGITUDE = "NMEA\\s+Longitude\\s*[:=]\\s*(\\d+)\\s+(\\d+.\\d+)\\s+(\\w)"
DATE = "Date\\s*:\\s*(\\d+)/(\\d+)/(\\d+)"
TIME = "[Heure|Hour]\\s*:\\s*(\\d+)[:hH](\\d+):(\\d+)"
BATH = "Bottom Depth\\s*:\\s*(\\d*\\.?\\d+?)\\s*\\S*"

[ctd.split]
ETDD = 1
PRES = 2
DEPTH = 3
TEMP = 4
PSAL = 17
```

### Trajectory-like format

```toml
[colcor]
separator = ","
typeInstrument = "SBE21"
instrumentNumber = "3199"

[colcor.header]
isHeader = "^#"
isData = "PIFM,TSCOR"

[colcor.format]
TIME = "(\\d+):(\\d+):(\\d+)"
DATE = "(\\d+)/(\\d+)/(\\d+)"
LATITUDE = "([NS]),(\\d+),(\\d+\\.\\d+)"
LONGITUDE = "([EW]),(\\d+),(\\d+\\.\\d+)"

[colcor.split]
SSJT = 18
SSTP = 19
SSPS = 21
```

## Validation and tests

The repository contains tests that help document the expected configuration grammar in practice:

- [tests/test_config.py](https://github.com/jgrelet/oceano2python/blob/master/tests/test_config.py)

Recent versions of the code also validate some configuration errors earlier at runtime, for example:

- missing `[global]`, `[cruise]`, or instrument sections
- missing `[instrument.header]` or `[instrument.split]`
- missing `split` entries for requested variables

In practice, the configuration file is both:

- a metadata file for outputs
- a parsing grammar describing how to recognize headers and decode tabular data

That second role is the most important one when adapting the software to a new instrument export format.
