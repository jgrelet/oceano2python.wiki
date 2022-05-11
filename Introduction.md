

There is a wide variety of measuring instruments used in oceanography, each providing data in a different format. These data are usually provided as ASCII (text) files which can be complex and difficult to decode for a scientific user.

The structure of the files may change depending on the type of sensors installed on the instrument. The names used to define the variables (physical parameters) often depend on the conventions used by the manufacturer and may vary for the same measurement from one instrument to another. 

To characterize the measurements, it is important to provide metadata, which may or may not be provided in the file headers.

Scientists have been using the NetCDF format since the late 1990s.

All formats are "self-describing". This means that there is a header that describes the layout of the rest of the file, in particular the data tables with their dimensions, as well as the metadata of the file in the form of name/value attributes. The format is platform independent. The data are stored in binary form, which reduces the file size and speed of access.

Full backward compatibility is provided to access older NetCDF files and the use of numerous libraries via the C and Fortran APIs allows NetCDF files to be read and written in the most widely used languages: Python, R, Matlab, Golang, and others.

On ships or research vessels, it is very important to check and control in near real time the quality of the data acquired in order to be able to act quickly in the event of a problem.

For this, we have set up in recent years an information system called [CRDAP](https://forge.ird.fr/us191/crdap) for Cruise Repository for Data Acquisition and Processing. This repository allows you to create all the directories and scripts for processing data acquired at sea during an oceanographic cruise.

The method consists for each type of instrument, to read the data files, to extract the information according to the available variables and to restore them in a single file in different formats, ASCII for the inputs and the data, NetCDF and ODV, using the same conventions for the description of physical parameters all types of instruments.

Until now, this task was performed by one Perl script per instrument, with an .ini configuration file describing the cruise metadata and the variables to be extracted. A second generic Perl script allowed the transformation of ASCII or XML files into NetCDF for profile or trajectory type data.

The generic Python oceano.py software aims to replace all the Perl scripts with a single generic program that extracts and converts data to one ASCII and NetCDF file in a single pass. The description of the files and data to be extracted is described in a single configuration file in TOML format.

