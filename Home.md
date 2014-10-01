# Welcome to the pyGeoNet wiki!

This page will document the test cases how to use GRASS GIS and pygeonet together.

There are three main files to be used to run pygeonet

`import pygeonet_defaults as defaults`

`import pygeonet_prepare as Parameters`

`pygeonet_processing` is the main file that calls the defaults and Parameters.

***
### Prerequisites for pygeonet
***
Download GRASS GIS:
This version of the pygeonet is tested on WinGRASS-7.0.0svn-r61281-1030-Setup (64 bit)
Upon installation of the GRASS GIS we need to set up some environment variables to call GRASS GIS modules outside GRASS environment.