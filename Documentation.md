## Introduction
The addon imports digital elevation model (DEM) data from files in the SRTM format (_.hgt_). The open terrain data set used by the addon provides global coverage. The data are prepared by [Mapzen](https://mapzen.com) company and hosted at [Amazon Web Services](https://aws.amazon.com). Sample spacing for individual data points is 1 arc-second (roughly 30 meter) in latitude and longitude. Further information about the terrain data can found [here](https://aws.amazon.com/public-datasets/terrain/).

Please note, that the data license requires attribution as described [here](https://mapzen.com/documentation/terrain-tiles/attribution/).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-terrain/images/import_srtm_03.png)

## [blender-osm](https://gumroad.com/l/blender-osm)
Take look at the addon [blender-osm](https://gumroad.com/l/blender-osm). It provides one click download and import of OpenStreetMap and terrain for Blender. Buildings from OpenStreetMap are placed on the terrain automatically.

## Installation
[Download](https://github.com/vvoovv/blender-terrain/archive/master.zip) the latest version of the addon and install it via the usual Blender way (do not unpack the downloaded zip archive!):
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_


## Preparation
* Create a directory in your file system to store the downloaded terrain files.
* It makes sense to increase far clipping distance of the 3D View camera and the camera used for rendering.


## Donations
If you find the addon useful, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NNQBWQ6TH2N7N)


## Usage
* _File → Import → Terrain (.hgt)_
* Find the directory with the _.hgt_ files in your file system
* Set extent for your area of interest on the right side panel (left side panel in Blender 2.79).
The extent is defined by the minimum and maximum longitude and by the minimum and maximum latitude. Use _Operator Presets_ to save import settings to load them later.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-terrain/images/import_srtm_01.png)

You can use the main OpenStreetMap [website](https://www.openstreetmap.org/export) to find the coordinates for the extent. Zoom the map on to your area of interest. Press _Manually select a different area_ to select the area of interest interactively. Copy the coordinates of your area to the related fields in the Blender panel.

* Press _Import Terrain_ button.  Note, that you don't need to select a specific _.hgt_ file. If the specific _.hgt_ file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.
* Required terrain data will be downloaded automatically.
* Enjoy the imported terrain. You may want to activate the top view and ortho mode to find the imported terrain mesh.
* To use a custom map projection defined by a SRID (e.g. _EPSG:3857_) or by PROJ.4 parameters (e.g. _+proj=tmerc +a=6378137 +b=6378137 +lat_0=55.752 +lon_0=37.618 +k_0=1 +x_0=0 +y_0=0 +units=m_) install and activate the [bpyproj](https://github.com/JeremyBYU/bpyproj/releases/download/v1.0.3/bpyproj.zip) addon. Extra GUI fields will appear in the directory selection dialog. To return the default projection simply deactivate the _bpyproj_ addon. See the _bpyproj_ [documentation](https://github.com/JeremyBYU/bpyproj/blob/master/README.md) for additional details.


## Other import options

If the active scene does not have custom properties _lat_ and _lon_ or if _Ignore existing georeferencing_ checkbox is checked, custom properties _lat_ and _lon_ are set for the active scene. They correspond to the center of the imported terrain area.

If the active scene does have custom properties _lat_ and _lon_ and _Ignore existing georeferencing_ checkbox is unchecked, the custom properties _lat_ and _lon_ are used as the center for the import. In other words, the newly imported terrain area will be placed correctly with respect to previously imported terrain areas.

If the active scene does have custom properties _lat_ and _lon_ and _Use selected objects as extent_ checkbox is checked, the bounding box of the selected Blender objects is calculated. The coordinates of the bounding box are converted from the Blender global coordinate system to the geographical coordinates. The resulting extent is used for the import. A specific _.hgt_ file can be omitted for this option. If the specific file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.


## Details
The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size of distortion in the vicinity of the central meridian.

