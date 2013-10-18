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

Note: for .mapurl extension:
  * these files are simple text files that tell geopaparazzi how to communicate with a
    * tile-server (local or remote)
    * wms-server
  * each file can support only 1 server
  * the format used for the parser is:
    * `parm=value`
    * `#` : can be used as comment for that line and must the first character
  * possible parameters are:
    * `url=http://fbinter.stadt-berlin.de/fb/wms/senstadt/plz?LAYERS=0,1&FORMAT=image/png&SERVICE=WMS&VERSION=1.1.1`
      `&REQUEST=GetMap&STYLES=visual&SRS=EPSG:4326&BBOX=XXX,YYY,XXX,YYY&WIDTH=256&HEIGHT=256`
      * mandatory parameter
      * all external/remote servers MUST start with 'http://' [otherwise a directory in the sdcard/maps is assumed]
      * placeholders:
         * XXX : x tile for tile-servers or x-min/max position for wms servern
         * YYY : y tile for tile-servers or y-min/max position for wms servern
         * ZZZ : zoom-level for tile servers (not used by wms-servern)
            * there is no placeholder for 'revolving' servers such as :
              * http://mt1.google.com/vt/lyrs=s,h&z=ZZZ&x=XXX&y=YYY
                 * whereby '1' would be a 'revolving' server
              * SSS : may,someday, be used for this, but at the moment it is not
         * the order of the ZZZ,XXX,YYY is no longer important as it was in former versions
    * `type=wms`
      * mandatory parameter
      * possible values:
         * wms [x_min,y_min,x_max,y_max]
         * tms [y-position starts in the South and ends in the North]
         * google [y-position starts in the North and ends in the South]
             * known as  'Slippy Map' notation used in OpenStreetMap
    * `minzoom=10`
      * optional parameter [but should be set, based on what the server supports]

    * `maxzoom=17`
      * optional parameter [but should be set, based on what the server supports]

    * `bounds=13.0512 52.3246 13.7785 52.6935`
      * optional parameter [but should be set, otherwise 180.0 -85.05113 180.0 85.05113 will be assumed]
      * geopaparazzi will now move to centre of this area if the map, when loading, is outside of these bounds
         * if the present zoom-level is outside the min/max zoom - the nearest zoom (min or max) will be used

    * `center=13.37771496361961 52.51628011262304`
    * `# Brandenburger Tor, Berlin`
      * optional parameter [but should be set, otherwise centre of bounds will be assumed]
        * this must not be the centre of the map, but can be a chosen point [the point above is the Brandenburger Gate in Berlin]
      * geopaparazzi will now move to this point, when loading the map and the Map is outside of these bounds
         * if the present zoom-level is outside the min/max zoom - the nearest zoom (min or max) will be used

    * `mbtiles=stadt-berlin.de/berlin_postleitzahlen.mbtiles`
      * optional parameter
      * starting with version 3.7.0, a mbtiles file can be used to store the retrieved tiles
      * the given directory must be inside the sdcard/maps directory
         * if the directory does not exist, it will be created
         * if the mbtiles files does not exist, it will be created
           * all the needed tables and views (also for, the not-used, grid-tables) will be created
           * the metadata-table default values will be set, many from those used in the .mapurl file
      * Note: when images are being retrieved by the application, it will first look in the given mbtiles file
         * if found: the image will be returned
         * if not found: the normal request to the wms or tile-server will be done
             * when the image has been retrieved, it will be stored into the mbtiles file
    * `name=Berliner Postleitzahlen ; 1:5000 ;1:10000`
      * optional parameter, mandatory for mbtiles metadata
    * `description=Darstellung der Postleitzahlengebiete und deren Postleitzahlen.`
      * optional parameter, mandatory for mbtiles metadata
    * `defaultzoom=17`
      * optional parameter
      * Note: together with the `center=` parameter, the mbtiles.metadata field will be created
         * `center=13.37771496361961,52.51628011262304,17`
         * this is a 'tillmill' specific parameter and NOT part of the mbtiles specification
             * useful when you have many files of the same area and want to use a common starting point
    * `format=jpg`
      * optional parameter
      * which image format should the tiles be stored in [jpg,png]
      * Note: jpg is the default. 
        * in my experience mbtiles files with jpg are about 70% small that those with png.

***

Tips: for .mapurl creation:
  * possible restrictions of tile / wms servers
      * the Application User should be aware that some tile / wms servers have restrictions of usage terms
         * some do not permit the local storage of their tiles
         * some only permit the usage for non-commercial purposes
            * please take this into consideration when using the `mbtiles=` parameter  
         * some only permit the usage when they are named as the original source
            * please use the `description=` parameter for this
  * for wms servern retrieve the 'GetCapabilities' Information:
      * `wget 'http://fbinter.stadt-berlin.de/fb/wms/senstadt/plz?&SERVICE=WMS&REQUEST=GetCapabilities' -O Berliner_Postleitzahlen.txt`
         * search for : 'LatLonBoundingBox'
            * `<LatLonBoundingBox minx="13.0512" miny="52.3246" maxx="13.7785" maxy="52.6935" />`
               * use these values for the bounds:   `bounds=13.0512 52.3246 13.7785 52.6935`
         * search for : '`<SRS>EPSG:4326</SRS>`'
            * geopaparazzi can only retrieve data from servers that support EPSG:4326 [Wsg84]


