This program works on both Linux and Windows, but if you are on Windows, it is strongly recommended that you install [WSL](https://us191.ird.fr/spip.php?article77) (Windows Subsystem for Linux) and [CRDAP](https://forge.ird.fr/us191/crdap) (Cruise Repository for Data Acquisition and Processing) in order to be able to use the aliases defined in the cruise initialization file, which is located in local/etc/skel.

## Prerequisites

You must install the following tools:

- Visual Studio Code (<https://code.visualstudio.com/>)
- Git (<https://git-scm.com/downloads>)
- miniconda3 (<https://docs.conda.io/en/latest/miniconda.html>)

### For Windows

- chocolatey (<https://chocolatey.org/install>) and install GNU Make package (<https://community.chocolatey.org/packages/make>)
- optionally install [Task](https://taskfile.dev/installation/) to use the `Taskfile.yml` shortcuts

## Installation from scratch with conda

The program works under Windows (terminal) or Git bash as well as under Linux. It is recommended to install miniconda and to create a virtual environment oceano2python.

``` bash
conda create -n oceano2python python=3.9
conda activate oceano2python
conda install -c conda-forge netCDF4 toml matplotlib xarray seawater PyInstaller pysimplegui
pip install notanorm
```

## Installation based on an YAML environment file

``` bash
conda env create -f environment.yml -n <new_env_name>
```

example:

``` bash
conda env create -f environment-windows.yml -n oceano2python
```

## Clone the project

Change the current working directory to the location where you want the cloned directory.

``` bash
git clone https://github.com/jgrelet/oceano2python.git
```

## Export your environment

Duplicate your environment on another machine, just export it to a YAML file, replace "OS" with linux or windows:

``` bash
conda env export --no-builds > environment-<OS>.yml
```

## Configuration

As the project consists of several files (modules), it is necessary to define the access path to the program in the environment variables PYTHONPATH and PATH.
For example, under Linux:

### Update your PATH in your ~/.profile

``` bash
if [ -d "/mnt/c/git/Python/oceano2python" ] ; then
   PATH="/mnt/c/git/Python/oceano2python:$PATH"
fi
```

### Add this line in your ~/.bashrc

``` bash
export PYTHONPATH=/mnt/c/git/Python/oceano2python
```

and restart your shell.

## Build and run

To run tests, build the standalone executable, or launch the example workflows, you can use either `make` or `task`.

### With task

The repository includes a `Taskfile.yml`. You can list the available tasks with:

``` bash
task
```

Typical commands are:

``` bash
task test
task ctd
task xbt
task ladcp
task btl
task rbr
task mvp
task colcor
task tsg
task casino
task casino-fr33
task all
```

`task all` runs the standard set of example workflows defined for the repository.

### With make

If you prefer GNU Make, the historical commands are still available:

``` bash
make test
make build
make ctd
make xbt
make ladcp
make btl
make rbr
make mvp
make colcor
make tsg
make casino
make ctd OPT=-g
make ctd OPT=-d
```

or:

``` bash
make all
```

## Continuous integration and release builds

The repository uses GitHub Actions for automated validation and binary builds.

- `CI` runs the automated test suite and the standard example commands on Linux, Windows and macOS.
- `Release` builds standalone PyInstaller binaries for the supported platforms when a version tag is pushed, and publishes the generated archives as workflow artifacts and release assets.

Workflow runs can be inspected from the GitHub repository:

- <https://github.com/jgrelet/oceano2python/actions>
