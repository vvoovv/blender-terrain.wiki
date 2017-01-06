## Introduction
The addon imports digital elevation model data from files in the SRTM format (_.hgt_). The open terrain dataset used by the addon provides global coverage. The data are prepared by [Mapzen](https://mapzen.com) company and hosted at [Amazon Web Services](https://aws.amazon.com). Sample spacing for individual data points is 1 arc-second (roughly 30 meter) in latitude and longitude. Further information about the terrain data can found [here](https://aws.amazon.com/public-datasets/terrain/).

Please note, that the data license requires attribution as described [here](https://mapzen.com/documentation/terrain-tiles/attribution/).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-srtm/images/import_srtm_03.png)

## Installation
[Download](https://github.com/vvoovv/blender-srtm/archive/master.zip) the latest version of the addon and install it via the usual Blender way (do not unpack the downloaded zip archive!):
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_


## Preparation
* Download _.hgt_ files for the area of interest from the [USGS server](http://dds.cr.usgs.gov/srtm/version2_1/SRTM3/).
<br>Each _.hgt_ file covers one degree by one degree in latitude and longitude. Sample spacing for individual data points is 3 arc-seconds in latitude and longitude. The latitude and longitude in the name of a _.hgt_ file refer to the longitude and latitude of the lower-left (southwest) corner of the file area. Documentation with all information related to _.hgt_ files can downloaded [here](http://dds.cr.usgs.gov/srtm/version2_1/Documentation/SRTM_Topo.pdf).
* Unzip all downloaded _.hgt_ files
<br>All _.hgt_ files must be in the same directory.
* Create a directory in your file system to store the downloaded terrain files.
* It makes sense to increase far clipping distance of the 3D View camera and the camera used for rendering.


## Donations
If you find the addon useful, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NNQBWQ6TH2N7N)


## Usage
* _File → Import → SRTM (.hgt)_
* Find the directory with the _.hgt_ files in your file system
* Set extent for your area of interest in the panel on the left.
The extent is defined by minimum and maximum longitude and be minimum and maximum latitude. Use _Operator Presets_ to save import settings for future use and to load them later.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-srtm/images/import_srtm_01.png)

You can use the main OpenStreetMap [website](https://www.openstreetmap.org/export) to find the coordinates for the extent. Zoom the map on to your area of interest. Press _Manually select a different area_ to select the area of interest interactively. Copy the coordinates of your area to the related fields in the Blender panel.

* Press _Import SRTM_ button
* The error messages appear if you don't have _.hgt_ files for your area of interest in the selected directory.
The error messages contain URLs of missing _.hgt_ files you need to download. To copy a URL change the area type to _Info_, select a line with the URL by pressing the right mouse button and copy the text in the line to the clipboard. Download each terrain file listed in the error messages und unzip them.
* Go to the first step above where you select the directory with _.hgt_ files.

* Enjoy the imported terrain


## Other import options

If the active scene does not have custom properties _lat_ and _lon_ or if _Ignore existing georeferencing_ checkbox is checked, custom properties _lat_ and _lon_ are set for the active scene. They correspond to the center of the imported terrain area.

If the active scene does have custom properties _lat_ and _lon_ and _Ignore existing georeferencing_ checkbox is unchecked, the custom properties _lat_ and _lon_ are used as the center for the import. In other words, the newly imported terrain area will be placed correctly with respect to previously imported terrain areas.

If the active scene does have custom properties _lat_ and _lon_ and _Use selected objects as extent_ checkbox is checked, the bounding box of the selected Blender objects is calculated. The coordinates of the bounding box are converted from the Blender global coordinate system to the geographical coordinates. The resulting extent is used for the import. A specific _.hgt_ file can be omitted for this option. If the specific file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.


If _Use manually set extent_ checkbox is checked, the manually set extent is used for the import. The coordinates of the extent are entered in the special panel as shown on the image above. A specific _.hgt_ file can be omitted for this option. If the specific file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.


## Details
The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.

SRTM data may contain occassional voids. Any void is replaced with zero by the addon.

