## Overview
_Overview text on workshop here_

## Schedule
_Add links to each_
* Day 1
  * Introduction
    * Welcome & intro to workshop
  * Participatory planning
    * Intro to study region
    * Ideation
    * Co-develop plans using Tangible Landscape
  * Review
    * Present participants' designs
  * Discussion
    * Discussion of planning process
* Day 2
  * Training sessions
    * Intro to GRASS GIS
    * Python for GRASS GIS
    * Setting up Tangible Landscape
    * Application development for Tangible Landscape
* Day 3
  * Design charrette
    * Regional presentations
    * Regional scoping and analysis
    * Application design
    * Interaction and experience design
    * Application presentations
    * Wrap-up discussion

## Introduction
_Add introductory information / material on:_
* Inception workshop overview:
  * The purpose of this Inception Workshop session, held in Vietnam, is to socialize the concept of using an open-source tangible geospatial interface powered by GRASS GIS--[Tangible Landscape](http://tangible-landscape.github.io/).
  * We will use an example from settings similar to that of the Mekong Delta (e.g. Mississippi delta) to highlight issues of storm surge, sea level rise, flooding, land loss, saltwater intrusion, and upstream-downstream interactions.
  * By participating in this workshop, you will: 
    1. Use GRASS GIS
    2. Write Python scripts for geospatial analysis and modeling
    3. Set up the open-source Tangible Landscape equipment
    4. Engage in relevant environmental games for tangible interaction and spatial decision making
  * The skills and knowledge you learn during this workshop will be applied later on to develop an application of Tangible Landscape for the Mekong Delta to illustrate key issues and options.
* GRASS GIS
* Python scripting 
* Tangible Landscape system equipment
* Scenario / tangible interaction development

## GRASS GIS
### Introduction
_Overview text here._

### Software
[GRASS GIS](https://grass.osgeo.org)

### Data
Download the [complete North Carolina sample dataset](https://grass.osgeo.org/sampledata/north_carolina/nc_spm_08_grass7.zip)

_Update this data to reflect any changes / additions made to activities_

### Setup
You need to create a GRASS database we will use for the tutorial. Please download the [sample dataset](https://grass.osgeo.org/sampledata/north_carolina/nc_spm_08_grass7.zip) for the workshop, noting where the files are located on your local directory. 

Now, create a directory named _grassdata_ (the GRASS database) in your home folder (or Documents), unzip the downloaded data into this directory. You should now have a Location _nc_spm_08_grass7_ in _grassdata_. Start GRASS GIS in Mapset _user1_.

### Lessons / Assignments?
. . . 

## Tangible Landscape
### Introduction
Tangible Landscape is an open-source disruptive technology that links a physical landscape model with a
geographic information system (GIS) and 3D modeling platform through a real-time cycle of interaction, 3D scanning, geospatial computation, and 3D rendering. This easy-to-use 3D tool, enables rapid design and scenarios testing for people with different backgrounds and computer knowledge, and support for decision-making.

Tangible Landscape has been used for a variety of applications supported by the extensive set
of geospatial analysis and modeling tools. With this technology, modeled to the Mekong Delta
context, technical specialists and researchers from a range of relevant sectors, as well as provincial level counterparts, and communities can collaboratively explore design alternatives in land and water use through an iterative process of intuitive ideation, geo-computational analysis, realistic rendering, and critical analysis.

<p align="center">
<img src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/BHI_game_hunt.png" height="250px">
</p>

_Edit TL overview text_

### Setting up the Tangible Landscape system & equipment:
* [[Parts]]
* [[Setup]]
* [Software installation instructions](https://github.com/tangible-landscape/grass-tangible-landscape/blob/master/README.md) (in the README file)
* [[Calibration]]

### User guide:
* [[Using the system]]
* Tangible Landscape plugin
  * [[Tangible Landscape plugin: Scanning]]
  * [[Tangible Landscape plugin: Output]]
  * [[Tangible Landscape plugin: Analyses]]
* [[Running analyses and developing workflows]]
* [[Working with Activities]]
* [[Troubleshooting]]

### Data preparation:
* [[Data sources]]
* [[DEM preparation]]

### Making models:
* [[Model making]]
_Find better location / ordering for this section / page_

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Introduction to Serious Gaming

<p align="left">
<img src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/sculpting_4.jpg" height="250px">
<img src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/specimen_planting_3.jpg" height="250px">
</p>

**Description**
_Explain serious gaming here_

### Structured Tasks for Learning Hydrology & Ecological Design

**1. Water Flow | Drain**

<p align="left">
<video data-autoplay class="stretch" controls muted loop>
  <source src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/drain.mp4" type="video/mp4">
</video>
</p>

As a landscape contractor you are assigned to find appropriate sites for constructing several villas across a mountainous territory. Two criteria should be met when locating the villas:
   1. They should be placed on the highest location possible to benefit from the overviews.
   2. The water runoff from the villa’s roof should be directed to the designated treatment ponds located on the foothills.
If the villa is placed strategically, the runoff can flow into the ponds using the landscape’s natural topography. 

The main objective of this task is to locate the villa on the highest location from which water can naturally drain into the treatment ponds.

You can place each villa, using the wooden markers. The blue circle indicates the location of the treatment pond. As soon as you place the marker, a blue line will emerge, indicating the water flow path, so you will if the released water drains into the pond or not. Remember, the higher you place the villa, the higher the score you will see. The elevation contours and colors can guide you to find the right place. 

Once you are satisfied with the location, remove your hands and push the yellow button to see the correct answer indicated as a green circle and to proceed to placing the next villa. There are 7 villas in total. Let’s see how many of them you can build in 10 minutes.

*The water flow path is simulated using the module r.drain (drain direction) 

**2. Ponding**

<p align="left">
<video data-autoplay class="stretch" controls muted loop>
  <source src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/ponding_gif.mp4" type="video/mp4">
</video>
</p>

You will be given a limited amount of sand to build a damn on a stream to impound the maximum volume of water. You may use your hands or a sculpting knife to make dams or depressions in the landscape. The surface water area and impounded water volume will be projected as a changing bar chart next to the model.
   1. Best solution
      * Large volume of water is retained
   2. Good solution
      * Medium volume of water is retained
   3. Bad solution
      * Small volume of water is retained

_Note. The ponding is simulated using the module r.fill.dir and projected on the model._

**3. Planting for Ecological Design**

_Need material on this_


### Coastal Modeling: A Serious Game for Coastal Change
**Description**
In this section of the workshop you will design and develop serious games that explore the challenges of coastal change for the town of Jean Lafitte in Jefferson Parish, Louisiana. These games will use Tangible Landscape to model, simulate, and visualize alternative future scenarios. The games will address the impact of coastal change - of storm surge, flooding, erosion, and land-loss - on Jean Lafitte and help you explore how methods for defense or adaptation such as evacuation, levee construction, elevated buildings, floating buildings, and bioretention wetlands perform in simulated storms. 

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
<p align="left">
<img src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/jean_lafitte_south_elevation_2013.png" height="350px">
<img src="https://raw.githubusercontent.com/gcmillar/participatory-design-studio/master/images/flooding_50cm.png" height="350px">
</p>

## License
Open educational materials licensed CC BY-SA 4.0 by Brendan Harmon :monkey_face:. The license does not apply to logos, fonts, linked material, quotations, or reprinted images by other authors, which may have different licenses. The fonts used in this repository are licensed under the SIL Open Font License by their authors. The syllabus is based on a latex template by Kieran Healy hosted at https://github.com/kjhealy/latex-custom-kjh.