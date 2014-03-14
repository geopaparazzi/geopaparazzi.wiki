These are the first Test results in the first Version of Geometries-Label support for Geopaparazzi.
* it is intended to be used as a source for analyzing to determine what further work needs to be done  

---

The following Geometries are being used:
* `Polygons`
   * Borders of Sub-Districts and Postal-Code Border in Berlin
      * Sub-Districts: Red Lines - 94 Polygons
      * Postal-Code: Blue Lines - 457 Polygons
*  `Linestrings`
   * Street Intersections
      * Light-Green Lines - 40970 Linestrings
         * these are short Linestring that start and end at each Street Intersection
            * Samples are needed still for long Linestrings
*  `Points`
   * House-Numbers
      * Red Stars - 579909 Points

   * Each table has a field-name call `name`
     * The font size used is 20

---

This Activity uses a designing element from the `ringdroid` project found at:
* `http://code.google.com/p/ringdroid/`
   * Ringdroid uses an item formatting that looks like this:
      * ![Ringdroid Item](images/FileDirectoryTreeView/Ringdroid_Item.png)
   * MapsDirTreeViewList uses an item formatting (based on the above)  that looks like this:
      * ![MapsDirTreeViewList Item](images/geometry_labels_version_01/20140314.1910.Borders.Streets.Housenumbers.png)

      * this is defined in : `geopaparazzi.mapsforge/res/layout/mapsdir_treeview_item_fields.xml`

---