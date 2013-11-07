General information on the way the mbtiles class was implemented according to the mbtiles specification

***

* this implementation is based on the following specification: [https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md]
    * this class, upon creation, will also create all 'grid*' tables and views
       * it does not however use them in any way
* the 'MBTilesDroidSpitter', 'MbTilesMetadata' and 'MbTilesSQLite' classes are based on the original work of:
    *  Simon Thépot aka djcoin `<simon.thepot@gmail.com, simon.thepot@makina-corpus.com>`
    *  the original project source can be found at `https://github.com/djcoin/MBTilesDroidSpitter`

***

Note: the mbtiles specification only requires a table 'tiles'
* it does NOT specify the use of a view that references an image and map table
   * the 'view' logic used here is based on the TileMill sample:
       * geography-class.mbtiles
         * `http://a.tiles.mapbox.com/mapbox/download/geography-class.mbtiles`
   * when this application creates a mbtiles file it will have
       * a view `tiles` that will reference 2 tables:
         * `images` where the images are stored [`tile_data`] and a unique id [`tile_id`]
         * `maps` where the z,x,y values are referenced to the unique id [`tile_id`] of the image to use
   * for an application reading a mbtiles file it is not important 
       * whether `tiles` is a view or table
   * for an application writing to a mbtiles file [inserting an image]
       * it is important whether `tiles` is a view or table
          * this application checks whether `tiles` is a view or table
             * if none of both: it is considered invalid
             * if valid: the insert image function will
                 * if `tiles` is a table
                     * insert the image into `tiles`
                     * there is no checking for duplicate images
                 * if `tiles` is a view
                     * it will check if the image is 'blank'
                     * will set `tile_id`  based on the z,x,y value (or if 'blank') the rgb value
                        * insert the image into `images` using `tile_id`
                        * insert the z,x,y values into `map` using `tile_id`

***

   * further checks if the `mbtiles` file is valid 
       *  `tiles` : do the fields `zoom_level` [z], `tile_column` [x], `tile_row` [y] and `tile_data` exist
         * both as 'view' or 'table' must have these fields
       *  when `tiles` is a view:
         * `map` : do the fields `zoom_level` [z], `tile_column` [x], `tile_row` [y] and `tile_id` exist
             * this table should also have a `grid_id` [but not needed for this implementation]
         * `images` : do the fields `tile_data` and `tile_id` exist
       *  with these checks, reading / writing should always work
       * 2013-11-07: implemented in MBTilesDroidSpitter.check_type_tiles()
         * will be called once when metadata is first retrieved
             * `isValid()` : will return true if valid

***

when reading or upon creation the file extension must be: `.mbtiles` 
   * any other extension will be replaced
       * if `blombo.db` was given as input : it will be changed to: `blombo.mbtiles`
         * if `blombo.mbtiles` is not found : it will be considered as an invalid input

***

this mbtiles implementation is based on the idea/concept: that, where possible, duplicate images should to be avoided
* that is why there are 2 major tables and one view for the administration of images
    * `images` [table] - this table will store (the hopefully unique) images 
       * tile_data - the `jpg` or `png` image
       * tile_id - a unique string to identifies this image
          * the naming convention used by this class:
              * `z-x-y.???`
                 * `z` = zoom_level 
                 * `x` = tile_column 
                 * `y` = tile_row
                 * `.???` = notation type for y/tile_row
                     * `.tms` [default]
                     * `.osm` [not advised]
                 * for the Position : Zoom 8 '13.37771496361961 52.51628011262304' the 'tile_id' is:
                        * `8-137-172.tms` with tms-notation
                        * `8-137-83.osm` with osm-notation
                        * `7065cefee839e101560d398cdfc2b110` in geography-class.mbtiles
             * `R-G-B.rgb`
                 * for usage with 'blank' images
                    * 'blank' is when all 256*256 pixels have the same rgb value
                        * the value will be given in lowercase hex [`9d-e7-9c.rgb`]
    * `map` [table] - this table 'connects' the specific z/x/y values to a 'tile_id'
    * `tiles` [view] - this view 'brings together [map,images] what belongs together'
    * `metadata` [table] - holds information for the reading/writing application how to deal with this file

***
