These are the first Test results in the first Version of Geometries-Label support for Geopaparazzi.
* it is intended to be used as a source for analyzing to determine what further work needs to be done  

---
First a small introduction of the Geometries and maps used to understand better what is being shown.

---

The following Geometries are being used:
* `Polygons`
   * Borders of Sub-Districts and Postal-Code Border in Berlin
      * Sub-Districts: Red Lines - 94 Polygons
         * Min-Zoom 15 - Max-Zoom 22
      * Postal-Code: Blue Lines - 457 Polygons
         * Min-Zoom 16 - Max-Zoom 22
*  `Linestrings`
   * Street Intersections
      * Light-Green Lines - 40970 Linestrings
         * these are short Linestrings that start and end at each Street Intersection
            * Samples are needed still for long Linestrings
      * Min-Zoom 17 - Max-Zoom 22
*  `Points`
   * House-Numbers
      * Red Stars - 579909 Points
      * Min-Zoom 18 - Max-Zoom 22

* Each table has a field-name call `name`
  * The font size used is 20

---

The following Maps are being used:
* `1867 Liebenow`
   * this is the first major detailed Map of Berlin and surrounding area
   * it was create 7 years after the `Hobrecht-Plan` was developed
      * which was the first major Street-Planing developed for the Berlin area
* `1910 Straube`
   * this is the first high detailed (1:4000) Map of the, then city, of Berlin
      * this was the base of the 1:4000, later 1:5000 used today
* `2011 Aerial Pictures of Berlin`
   * 20 cm resolution
      * no street names

---
The intention is the following:
   * assuming the User has knowledge about local Boundaries / Street names and numbers
      * to be able to orientate themselves using
         * historical map where present day known object are missing
         * where the map has no Street names etc. 
   * the use of so may Geometries is intentional
      * so that a `worst case scenario` can be used during further development and fine tuning
---

This Activity uses a designing element from the `ringdroid` project found at:
* `http://code.google.com/p/ringdroid/`
   * Ringdroid uses an item formatting that looks like this:
      * ![Ringdroid Item](images/FileDirectoryTreeView/Ringdroid_Item.png)
   * MapsDirTreeViewList uses an item formatting (based on the above)  that looks like this:
      * ![MapsDirTreeViewList Item](images/geometry_labels_version_01/20140314.1910.Borders.Streets.Housenumbers.png)

      * this is defined in : `geopaparazzi.mapsforge/res/layout/mapsdir_treeview_item_fields.xml`

---