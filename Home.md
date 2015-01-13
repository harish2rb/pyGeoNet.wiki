# Welcome to the pyGeoNet wiki!

This page will document the test cases how to use GRASS GIS and pygeonet together.

There are three main files to be used to run pygeonet

`import pygeonet_defaults as defaults`

`import pygeonet_prepare as Parameters`

`pygeonet_processing` is the main file that calls the defaults and Parameters.

***
### Prerequisites for pyGeoNet
***
#Download GRASS GIS:
This version of the pygeonet is tested on WinGRASS-7.0.0svn-r61281-1030-Setup (64 bit)
Upon installation of the GRASS GIS we need to set up some environment variables to call GRASS GIS modules outside GRASS environment.

Not sure if we will need all of them, but you can try all the combinations below.

`GISBASE C:\GRASSGIS7SVN`
`GISRC  C:\Users\Harish\Documents\.grass7`

`GRASS_SH C:\GRASSGIS7SVN\mysys\bin\sh.exe`

`LD_LIBRARY_PATH C:\GRASSGIS7SVN\lib`

`PYTHON_INCLUDE C:\Python27\include`
`PYTHON_LIB C:\Python27\libs\Python27.lib`

`PYTHONLIB C:\GRASSGIS7SVN\Python27`
`PYTHONPATH C:\GRASSGIS7SVN\etc\python`

The .grass7 file should be as below:

`GISDBASE: C:\Users\Harish\Documents\grassdata`

`LOCATION_NAME: geonet`

`MAPSET: geonetuser`

`GRASS_DB_ENCODING: ascii`

#Dependencies
Like many open-source programs, pyGeoNet depends on the work of many others in the form of libraries and uses those libraries to achieve the goal. Please install the below libraries before running the `pygeonet_processing.py file`

##Essential packages


Upon setting up the environment, start `pygeonet_processing.py`
Use `execfile('pygeonet_processing.py')` ---if running from python64bit windows command line