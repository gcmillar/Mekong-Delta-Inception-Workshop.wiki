## Introduction
Learn about scripting, graphical, and tangible interfaces for GRASS GIS, the powerful desktop GIS and geoprocessing backend. 

We will start with the Python interface and finish with [Tangible Landscape](http://tangible-landscape.github.io/), a new tangible interface for GRASS GIS.

Python is the primary scripting language for GRASS GIS. We will demonstrate how to use Python to automate your geoprocessing workflows with GRASS GIS modules and develop custom algorithms using a Pythonic interface to access low level GRASS GIS library functions.

We will also review several tips and tricks for parallelization.

Tangible Landscape is an example of how the GRASS GIS Python API can be used to build new, cutting edge tools and advanced applications. Tangible Landscape is a collaborative 3D sketching tool which couples a 3D scanner, a projector and a physical 3D model with GRASS GIS. The workshop will be a truly hands-on experience – you will play with Tangible Landscape, using your hands to shape a sand model and drive geospatial processes.

## Using GRASS GIS
### Software
[GRASS GIS](https://grass.osgeo.org)
### Data
Download the [complete North Carolina sample dataset](https://grass.osgeo.org/sampledata/north_carolina/nc_spm_08_grass7.zip)

### GRASS GIS introduction
You need to create a GRASS database we will use for the tutorial. Please download the [sample dataset](https://grass.osgeo.org/sampledata/north_carolina/nc_spm_08_grass7.zip) for the workshop, noting where the files are located on your local directory. 

Now, create a directory named _grassdata_ (the GRASS database) in your home folder (or Documents), unzip the downloaded data into this directory. You should now have a Location _nc_spm_08_grass7_ in _grassdata_. Start GRASS GIS in Mapset _user1_.

## Setting up the Tangible Landscape system & equipment:
* [[Parts]]
* [[Setup]]
* [Software installation instructions](https://github.com/tangible-landscape/grass-tangible-landscape/blob/master/README.md) (in the README file)
* [[Calibration]]

## User guide:
* [[Using the system]]
* Tangible Landscape plugin
  * [[Tangible Landscape plugin: Scanning]]
  * [[Tangible Landscape plugin: Output]]
  * [[Tangible Landscape plugin: Analyses]]
* [[Running analyses and developing workflows]]
* [[Working with Activities]]
* [[Troubleshooting]]

## Data preparation:
* [[Data sources]]
* [[DEM preparation]]

## Making models:
* [[Model making]]

## Notes for specific setups:
* [[Coastal game]]
* [[GAPS]]

## Historical pages:
* [[Technical notes]]
