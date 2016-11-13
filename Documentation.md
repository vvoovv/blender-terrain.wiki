## Introduction
The addon imports digital elevation model data from files in the SRTM format (_.hgt_). Either new custom properties _latitude_ and _longitude_ are set for the active Blender scene or previous values of the custom properties _latitude_ and _longitude_ are kept. In either case the Blender scene is said to be [[georeferenced | Georeferenced-Blender-Scene]].

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-srtm/images/import_srtm_03.png)

## Installation
Download the latest version of the addon [io_import_scene_srtm.py](https://raw.githubusercontent.com/vvoovv/blender-srtm/master/io_import_scene_srtm.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_

## Preparation
* Download _.hgt_ files for the area of interest from the [USGS server](http://dds.cr.usgs.gov/srtm/version2_1/SRTM3/).
<br>Each _.hgt_ file covers one degree by one degree in latitude and longitude. Sample spacing for individual data points is 3 arc-seconds in latitude and longitude. The latitude and longitude in the name of a _.hgt_ file refer to the longitude and latitude of the lower-left (southwest) corner of the file area. Documentation with all information related to _.hgt_ files can downloaded [here](http://dds.cr.usgs.gov/srtm/version2_1/Documentation/SRTM_Topo.pdf).
* Unzip all downloaded _.hgt_ files
<br>All _.hgt_ files must be in the same directory.
* It makes sense to increase far clipping distance of the 3D View camera and the camera used for rendering.

## Usage
* _File → Import → SRTM (.hgt)_
* Find the directory with the _.hgt_ files in your file system
* If necessary change import options described below
* Depending on the import options, select a _.hgt_ file
* Press _Import SRTM_ button


## Donations
If you find the addon useful, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NNQBWQ6TH2N7N)


## Import options
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-srtm/images/import_srtm_01.png)
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-srtm/images/import_srtm_02.png)

If the active scene does not have custom properties _latitude_ and _longitude_ or if _Ignore existing georeferencing_ checkbox is checked, custom properties _latitude_ and _longitude_ are set for the active scene. They correspond to the center of the imported terrain area.

If the active scene does have custom properties _latitude_ and _longitude_ and _Ignore existing georeferencing_ checkbox is unchecked, the custom properties _latitude_ and _longitude_ are used as the center for the import. In other words, the newly imported terrain area will be placed correctly with respect to previously imported terrain areas.

If the active scene does have custom properties _latitude_ and _longitude_ and _Use selected objects as extent_ checkbox is checked, the bounding box of the selected Blender objects is calculated. The coordinates of the bounding box are converted from the Blender global coordinate system to the geographical coordinates. The resulting extent is used for the import. A specific _.hgt_ file can be omitted for this option. If the specific file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.

By default a quad is used as the mesh primitive for the imported terrain. Alternatively a triangle can be set as the mesh primitive in the _Mesh primitive type_ option.

If _Use manually set extent_ checkbox is checked, the manually set extent is used for the import. The coordinates of the extent are entered in the special panel as shown on the image above. A specific _.hgt_ file can be omitted for this option. If the specific file is still specified, it will be ignored. Only the directory where all required _.hgt_ files are located must be specified.

Use _Operator Presets_ to save import settings for future use and to load them later.

## Details
The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.

SRTM data may contain occassional voids. Any void is replaced with zero by the addon.

