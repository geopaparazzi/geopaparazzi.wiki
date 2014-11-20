**RELEASE NOTES AND DOWNLOADS ARE NOW HANDLED DIRECTLY FROM THE RELEASES AREA**

[RELEASE AREA](https://github.com/geopaparazzi/geopaparazzi/releases)


***

***

***

***

***

***


## version 3.9.7 (released 2014-05-21) 

* added localization for Greek
* fix for zoom levels blocked at 14
* fix for scrambled WMS tiles in high resolution mode

## version 3.9.6 (released 2014-05-13) 

* fix for database upgrade that caused crash
* fix for mapurl imports failing on too large results

## version 3.9.5 (released 2014-05-09) 

* handling of OSM tile resolution to be readable on high resolution devices
* added Polish localization
* new tile sources tree view with filters
* gps is now used as a service
* fixes in the rendering system to fix problems:
 * position on map wrong due to map bounds
 * move to bookmark not working
 * center on gps not working
* fix for recently added *.map files not appearing

## version 3.9.4 (released 2014-04-08) 

* log analysis tool added
* automatic center on gps is now also on map mennu
* timestamp on log details in local time (was UTC)
* fix for logging sometimes interrupting without apparent reason
* fix for geopaparazzi not able to deliver SMS on android 4.4.2

## version 3.9.3 (released 2014-04-01) 

* simple labels for spatialite layers
* wms tanto service
* better support for osm and gmap urls
* GPX now with name and description
* new high resolution icons
* quicker access to gps log

## version 3.9.2 (released 2014-02-06) 

Fix for two nasty bugs:
* TMS tile map source not working
* form text resets on rotation 

## version 3.9.1 (released 2014-02-03) 

* language updates
* fix for gpx export time bug
* fix for image notes problem
* fix zoom "jumping" 
* fix for spatialite info tool
* several enhancements

## version 3.9.0 (released 2014-01-05) 

* user interface enhancements
* option to insert note both in gps or mapcenter position
* added min/max visualization zooms for spatialite
* added dash pattern for vector styles
* import of different bookmarks files
* enhanced support for setting sdcard path
* interactive comboboxes in forms
* integer numbers in forms
* context menu now on actionbar for compatibility
* mapview slider remembers last status
* gpx export fix for time
* fixes in map centering and zooming
* fix for spatialite data queries
* moved build system to gradle

## version 3.8.0 (released 2013-11-16) 

New languages:

  * Portuguese (Brazil)
  * Russian

Enhancements:
  * review the add note workflow 
  * zoom to start and end points of logs 
  * gps log should show the start and end points 
  * picture form view should not show the paths 
  * remove automatic keyboard popup in forms 
  * integrate with markers 
  * add share button 
  * change tags.json 
  * make webproject responses more flexible 
  * enable ACRA for the project 

Bugs:
  * map screenshot doesn't contain overlay items 
  * webproject authentication sent even if no user and passwd available 
  * add mock locations check to avoid crash in demo mode 
  * gpx import fails if a route is in the file

## version 3.7.0 (released 2013-10-11) 

 * various new translations
 * new WMS backed by mbtiles support
 * enhanced tiles list view
 * enhanced notes and bookmarks list 
 * support for imperial units in preferences

More here: http://www.slideshare.net/moovida/geopaparazzi-state-of-the-art

## version 3.6.2 (released 2013-08-21) 

 * new Norwegian translation
 * support for tilemill exported mbtiles
 * fix for form labels not updating in the map view
 * updated translations

## version 3.6.0 (released 2013-08-15) 

New features:

 * created a list view for notes and bookmarks to zoom to and edit them
 * created a db based logging system to check traces 	 
 * added available satellites num while trying to get fix
 * added mbtiles support 	 
 * added labels for notes 	 
 * added option to use smaller notes instead of icons
 * made cross in mapview customizable 	 
 * added option to use a user inserted path as external storage 	 
 * added demo mode for in-room demos 	 
 * added a secret view!!!!

Fixes:

 * fix for: gps looses fix sometimes when user standing still + odd gps behaviour
 * fix for: delete notes doesn't delete image notes 	 
 * fix for: sketch note from gps not inserted 	 
 * fix for: simbols are not places exactly on spatialite layers
 * fix for: notes removal should remove any type of note 	 
 * fix for: sketch view sometimes crashing

## version 3.5.1 (released 2013-06-28) 

 * language packs aupdate
 * Hungarian translation added

## version 3.5.0 (released 2013-05-27) 

 * map buttons layout for low resolution phones
 * gps status as colored line at bottom of map view
 * completely remove afreechart since depending on non free piece of lib
 * preference to scale OSM map text
 * preference to keep the screen on
 * fix for kmz export with images and sketches

## version 3.4.0 (released 2012-12-09) 

 * spatialite vector data support!!!
 * support for NFC reading through forms and activity
 * fix for "Buffer not large enough for pixels - on Nexus 7"
 * various fixes


## version 3.3.0 (released 2012-11-10) 

 * added sketch pad for forms
 * added textarea for forms
 * move export folder outside of geopap folder
 * fixed OSM notes info
 * sms are now sent through the system app
 * better geocoding
 * better about window

## version 3.2.7 (released 2012-10-13) 

 * bugfix on kmz export not supporting some special characters

## version 3.2.6 (released 2012-10-11) 
 
 * fix on gps handler

## version 3.2.5 (released 2012-10-09) 
 
 * added French translation
 * updated Italian translation

## version 3.2.4 (released 2012-10-09) 

 * added lat/long info to notes
 * added start and end timestamp to logs info
 * fixed merge of logs bug
 * fixed GPS stability problems

## version 3.2.1 (released 2012-09-21) 

 * removed unused contacts permission 
 * added possibility to move app to sdcard

## version 3.2.0 (released 2012-09-20) 
 
 * huge enhancement of forms with support for multiple tabs, fragments for tablets, images and map screenshots, date widgets...
 * integration of forms with kmz export
 * style enhancements on kmz export
 * send simple notes and bookmarks info via sms
 * geocoding via google services
 * osm routing via http://openrouteservice.org
 * measure tool is back
 * opening of geoSMS by geopaparazzi in offline mode
 * editing mode for geonotes with forms
 * support for rendering themes through style maps for offline maps
 * battery level visible in map mode
 * gps connection status visible in map mode
 * several bugfixes

Known issues: exif tags are not properly handled.


## version 3.1.1 (released 2012-06-12) 

 * fix for android camera duplicating geopaparazzi taken pictures also in default media folder. On some phones it would create them only in the default media folder
 * better handling of missing tiles in custom tilesets

## version 3.1.0 (released 2012-06-08) 

 * fix for crashing on position to mapcenter in mapsforge
 * fix for Android 4 not downloading OSM tags
 * OSM tags notifications only when network is available
 * selecting GPS icon opens GPS settings

## version 3.0.0 (released 2012-06-04) 

 * migration to mapsforge rendering engine
 * vector maps support (also cycle maps)
 * custom map tiles for GIS datasets
 * fixed memory issues
 * improved OSM tools

[Full feature description here.](http://jgrasstechtips.blogspot.it/2012/06/geopaparazzi-3-is-out-explained-through.html)

## version 2.6.0 (released 2012-02-12) 

 * support for OSM points and their syncronization with an online account
 * integration with mixare augmented reality engine
 * support for OGC GeoSMS. In sending with Panic/Status messages, but also in parsing and visualizing of incoming GeoSMS
 * possibility to load extra bookmarks from a bookmarks.csv in the application folder
 * enhancement in the charting of gps paths
 * the project has been split in a library project and application project
 * the map tiles are no longer deleted from the disk (happened in certain low memory situation)

## version 2.5.0 (released 2011-11-19... yes really, same day... I got lost in the code) 

 * pictures are now referenced in the database
 * pictures can now be viewed as overlay on the map
 * notes workflow has been unified: both from the main and map view a notes view opens with both simple image/text notes and form based notes

## version 2.4.3 (released 2011-11-19) 

Exif Gps data are now put inside the images.

## version 2.4.2 (released 2011-11-17) 

Fix for missing menu button on tablets.

## version 2.3.4 - 2.4.1 (released 2011-11-06) 

Support for tablets in market.

## version 2.3.4 (released 2011-10-25) 

Enhancement:
  * large icons for tablets

New Localization:
  * added Japanese translation

## version 2.3.3 (released 2011-08-30) 

This version basically upgrades to use osmdroid 3.0.5.


## version 2.3.2 (released 2011-04-26) 

New features:
  * compass on map view (from osmdroid)

Enhancements:
  * use of internal camera for taking pictures

Fixes:
  * fix for not finding gps compass even if installed


## version 2.3.1 (released 2011-03-24 and a bunch of minutes) 

Released to fix a very bad typo in one of the menus.

## version 2.3.0 (released 2011-03-24) 

New features:
  * integration of the osmdroid project (brings multitouch, minimap, scalebar, enhanced rendering, multiple tile sources...)
  * enhanced tools in slider over map 
  * support for bookmarks

Enhancements:
  * enhanced handling of gps status icon
  * updated documentation at: www.geopaparazzi.eu
  * icons now are properly created for various densities
  * possibility to delete notes and bookmarks on the visible map
  * better contrast color for chart viewer
  * labels properties for better overlay of poi layers
  * select/unselect all on data lists

Fixes:
  * fix for logs not showing up on map at logging start
  * new project was landing in backed up folder
  * proper distance calculation in 3d
  * gpx support also for gpx 1.0, not ony 1.1

## version 2.2.0 (the big bad unreleased one) 

While preparing the 2.2 release I decided to integrate the osmdroid engine for the mapping part. 2.2 was ready to roll out, but then we decided to stop that and concentrate on a 2.3 containing osmdroid. There is a tag available for the 2.2, so it maes sense to keep the number, even if there is no official release.

## version 2.1.4 (released 2011-03-08) 

Bugfixes:
  * crashes when trying to search for projects in folders without permission
  * freezing on use of the camera multiple times in a row

Enhancements:
  * possibility to take multiple pictures from the same preview panel

## version 2.1.3 (released 2011-03-07) 

New features:
  * added 'start new project' and 'load project' functions

Enhancements:
  * phone numbers for status update now picked in contacts

Fixes:
  * Crashes on export of large kmz files

## version 2.1.2 (released 2011-02-15) 

New features:
  * possibility to backup the data and restart with a new project from scratch in one click
  * zoom in and out buttons on zoombar, that help to select particular zoomlevels
  * decimation of rendering points are now in the preferences


## version 2.1.1 (released 2011-01-31) 

New features:
  * new support for gpx routes, better support for tracks and waypoints

Fixes:
  * Spanish translation update

## version 2.1.0 (released 2011-01-24) 

New features:
  * zoom bar on map view to choose the zoomlevel
  * compass view now links to the [http://eclipsim.com/gpsstatus/ Gps Status Application]

Fixes:
  * lots of enhancements on the data decimating and rendering performance, fixing crashes and freezes
  * .nomedia file in the maps cache folder to stop scanner from browsing it

## version 2.0.0 (released 2010-12-28) 

New features:
  * complete new graphical interface rewrite following the google design guidelines
  * support for customized json forms
  * actionbar also in mapview
  * better navigation buttons in mapview
  * panic button and send position button are now split
  * moved the maps cache out of the geopap folder for better reuse

Fixes:
  * tons of code revies and tweaks
  * moved all hardcoded guis to xml
  * much better interaction in maps lists
  * logs now have proper end timestamp

## version 1.2.0 (released 2010-11-17) 

New features:
  * audio recording button
  * the panic button (send sms with position update to a preconfigured phone number)
  * added gps exif tags into the pictures taken

New Localization:
  * added Sinhala translation

Fixes:
  * sms catcher was crashing when application not in foreground


## version 1.1.1 (released 2010-11-02) 

New features:
  * SMS catcher for finding surveyor through an sms
  * better handling of gps log names
  * better note insertion gui

New Localization:
  * added Spanish translation (thanks Camilla Archetti)
  * added Finnish translation (thanks Juha Valtanen)
  * added German translation (thanks Matthias Lendholt)

Fixes:
  * fixed small delay in getting the old gps data on screen rotation
  * gps log list sorted to have most recent on top


## version 1.1.0 

This version now needs 1.6 (Donut) Android as minimum OS, since that is needed to support multiple screens.

New features:
  * optimized OSM tiles gathering for small screens and enough tiles for large screens
  * support for small screens (ex HTC Wildfire)
  * measurement info activity added
  * added camera snap button in photo view for devices without action and snap button (ex. Samsung Tab)

New Localization:
  * added Italian translation

Fixes:
  * better togglebutton for the gps log
  * better layout depending on portrait/landscape mode and in general better orientation toggle support
  * same background color for all views