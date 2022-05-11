The method consists for each type of instrument, to read the data files, to extract the information according to the available variables and to restore them in a single file in different formats, text (ASCII) for the header files and the data in ODV format, NetCDF for binary files, using the same conventions for the description of physical parameters for all types of instruments.

Until now, this task was performed by one Perl script per instrument, with an .ini configuration file describing the cruise metadata and the variables to be extracted. A second generic Perl script allowed the transformation of ASCII or XML files into NetCDF for profile or trajectory type data.

The method consists for each type of instrument, to read the data files, to extract the information according to the available variables and to restore them in a single file in different formats, ASCII for the inputs and the data, NetCDF and ODV, using the same conventions for the description of physical parameters all types of instruments.

Until now, this task was performed by one Perl script per instrument, with an .ini configuration file describing the cruise metadata and the variables to be extracted. A second generic Perl script allowed the transformation of ASCII or XML files into NetCDF for profile or trajectory type data.

The generic Python oceano.py software aims to replace all the Perl scripts with a single generic program that extracts and converts data to one ASCII and NetCDF file in a single pass. The description of the files and data to be extracted is described in a single configuration file in TOML format.

The generic Python oceano.py software aims to replace all the Perl scripts with a single generic program that extracts and converts data to one ASCII and NetCDF file in a single pass. The description of the files and data to be extracted is described in a single configuration file in TOML format.

