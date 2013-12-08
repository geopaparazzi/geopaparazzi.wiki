General Information about the sdcard/maps Directory and how it is used in geopaparazzi
* until version 3.6.2, geopaparazzi had no sub-directory support
* starting with version 3.7.0, all supported files can (but must not be) placed in sub-directories
* since it is assumed that other Application will also use this directory for the reading of maps
  *  no assumptions are made as to the name of a sub-directory or in which directory a file has been placed

***
to every general rule, there are, of course, exceptions:
* since 3.7.0 geopaparazzi creates a `defaulttiles` directory
  *  here the tiles from the default online services (mapnik and opencycle) will be stored as .mbtiles files
     *  `_mapnik.mbtiles` and `_opencycle.mbtiles`

***

geopaparazzi will search all sub-directories inside sdcard/maps for supported file-types
* file types can be:
  * Offline Maps
      * .map                       [mapsforge,openandmaps]
      * .mbtiles                   [mapbox | https://github.com/mapbox/mbtiles-spec]
      * .sqlite or .db             [geopackage databases]
  * Geometries
      * .sqlite or .db             [spatialite Geometries]
  * Custom tiles based maps (local and remote) and wms-servern
      * .mapurl                    [geopaparazzi specific description file}

***

Note: for .mbtiles,.sqlite and .db extensions:
  * .mbtiles
    * mbtiles files will ONLY be read if the file has the .mbtiles extension
  * .sqlite and .db 
    * geopaparazzi will read these files and determine if it a 
      * geopackage database or a collection of spatialite Geometries [or both]
  * for all 3 files types: these files will only show up if the files are considered to be valid

***
---
*View [[`.mapurl extension`|MapsDirTreeViewList]] a general explanation on how it works and pictures of how it looks.* 
