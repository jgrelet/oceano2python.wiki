There is a wide variety of measuring instruments used in oceanography, each providing data in a different format. These data are usually provided as ASCII (text) files which can be complex and difficult to decode for a scientific user.

The structure of the files may change depending on the type of sensors installed on the instrument. The names used to define the variables (physical parameters) often depend on the conventions used by the manufacturer and may vary for the same measurement from one instrument to another. 

To characterize the measurements, it is important to provide metadata, which may or may not be provided in the file headers.

Scientists have been using the [NetCDF](https://www.unidata.ucar.edu/software/netcdf/) format since the late 1990s.

All formats are "self-describing". This means that there is a header that describes the layout of the rest of the file, in particular, the data tables with their dimensions, as well as the metadata of the file in the form of name/value attributes. The format is platform-independent. The data are stored in binary form, which reduces the file size and speed of access.

Full backward compatibility is provided to access older NetCDF files and the use of numerous libraries via the C and Fortran APIs allows NetCDF files to be read and written in the most widely used languages: Python, R, Matlab, Golang, and others.

The project is also validated automatically with GitHub Actions on Linux, Windows and macOS, and tagged releases can be used to generate standalone binaries.

The generated NetCDF files can then be used directly by the companion project [Python-plots](https://github.com/jgrelet/Python-plots), which provides graphical outputs for the data processed by oceano2python. This tool can generate profiles, sections and scatter plots for instruments such as CTD, XBT, ADCP and TSG, making it easier to inspect and validate the scientific results visually.

On ships or research vessels, it is very important to check and control in near real-time the quality of the data acquired in order to be able to act quickly in the event of a problem.

For this, we have set up in recent years an information system called [CRDAP](https://forge.ird.fr/us191/crdap) for Cruise Repository for Data Acquisition and Processing. This repository allows you to create all the directories and scripts for processing data acquired at sea during an oceanographic cruise.
