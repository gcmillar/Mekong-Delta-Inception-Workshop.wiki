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

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

# Participatory Design Studio: Serious Gaming

<p align="center">
<img src="images/sculpting_4.jpg" height="350">
<img src="images/specimen_planting_3.jpg" height="350">
</p>

**Course description**
In this studio you will design and develop serious games
that explore the challenges of coastal change
for the town of Jean Lafitte in Jefferson Parish, Louisiana.
These games will use
[Tangible Landscape](http://tangible-landscape.github.io/) -
a tangible interface for GIS -
to model, simulate, and visualize alternative future scenarios.
The games will address the impact of coastal change -
of storm surge, flooding, erosion, and land-loss -
on Jean Lafitte.
The games will explore how methods for defense or adaptation
such as evacuation, levee construction, elevated buildings, floating buildings,
and bioretention wetlands
perform in simulated storms.
You will  run a serious gaming workshop
for the community in Jean Lafitte
and another for the LSU College of Art and Design.

**Syllabus** | [Spring 2018](syllabus-2018.pdf)

**Assignments** | [Projects](projects.md)

**Software** |
[Installation guide](software.md) |
[GRASS GIS](https://grass.osgeo.org/) |
[Tangible Landscape](https://github.com/tangible-landscape/grass-tangible-landscape) |
[Python](https://www.python.org/) |
[Blender](https://www.blender.org/) |
[Rhino](https://www.rhino3d.com/) |
[RhinoCAM](https://mecsoft.com/rhinocam-software/) |
[Adobe Photoshop](http://www.adobe.com/products/photoshop.html) |
[Adobe Illustrator](http://www.adobe.com/products/illustrator.html) |
[Adobe InDesign](http://www.adobe.com/products/indesign.html)

**Libraries** | [Xfrog](http://xfrog.com/)

**Tutorials** |
[lecture.lsu.edu/](https://lecture.lsu.edu/)

**Readings**
* [Jefferson Parish Hazard Mitigation Plan](http://www.jeffparish.net/modules/showdocument.aspx?documentid=9772)
* [Jean Lafitte Resiliency Plan](https://www.townofjeanlafitte.com/town-plan/)
* [Coastal Protection Restoration Agency (CPRA), Coastal Masterplan 2017](http://coastal.la.gov/our-plan/2017-coastal-master-plan/)
* [Dutch National Coastal Strategy](http://rijksoverheid.minienm.nl/nvk/NationalCoastalStrategy.pdf)
* [World Bank, Cities and Flooding](https://openknowledge.worldbank.org/handle/10986/2241)
* [Acquatecture](https://www.amazon.com/Aquatecture-Buildings-Designed-Live-Water/dp/1859465315/)

**Mapping**
* [Design for Information](https://www.amazon.com/dp/B00MG18BXO/)
* [Else/Where Cartographies](https://www.amazon.com/Else-Where-Cartographies-Networks-Territories/dp/0972969624)
* [Cartographic Grounds](https://www.amazon.com/Cartographic-Grounds-Projecting-Landscape-Imaginary/dp/161689329X/)
* [The Agency of Mapping](http://www.siteations.com/courses/edgeops2014/readings/wk12/corner-agency_of_mapping.pdf)

**Resources**
* [Geospatial data sources](data.md)
* [Precedents](precedents.md)
* [CPRA Masterplan Viewer](https://cims.coastal.louisiana.gov/masterplan/)
* [CPRA Factsheet](https://cims.coastal.louisiana.gov/meta_docs/gis_refs/mp2017_Project_Factsheets/JEF.02N.pdf)
* [Surging Seas: Risk Zone Map](https://ss2.climatecentral.org/)
* [Surging Seas: Fact Sheet](https://riskfinder.climatecentral.org/place/jean-lafitte.la.us)
* [NOAA Digital Coast Sea Level Rise Viewer](https://coast.noaa.gov/digitalcoast/tools/slr)

**Study area** | Jean Lafitte, Jefferson Parish, Louisiana
<p align="center">
<img src="images/jean_lafitte_elevation_2013.png" height="900">
</p>

<p align="center">
<img src="images/flooding_50cm.png" height="900">
</p>


## Network Drive
Access the class network drive
at `\\desn-knox.lsu.edu\Landscape-Classes\LA-7061` on Windows
or `smb://desn-knox.lsu.edu/Landscape-Classes/LA-7061` on Mac.

## License
Open educational materials licensed CC BY-SA 4.0 by Brendan Harmon :monkey_face:. The license does not apply to logos, fonts, linked material, quotations, or reprinted images by other authors, which may have different licenses. The fonts used in this repository are licensed under the SIL Open Font License by their authors. The syllabus is based on a latex template by Kieran Healy hosted at https://github.com/kjhealy/latex-custom-kjh.
