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
         * Min-Zoom 16 - Max-Zoom 22 (Zoom 15 was turned on for this sample)
         * this table will cause problems, since records have been provide for the historical geometries
            * this when shown the labels will `overwrite` each other
               * this would be a good sample to develop a logic that would avoid this
               * it will also be a good sample for the use of spatial-views
*  `Linestrings`
   * Street Intersections
      * Light-Green Lines - 40970 Linestrings
         * these are short Linestrings that start and end at each Street Intersection
            * A Sample has been added for long Linestrings (Magenta Lines) 
      * Min-Zoom 17 - Max-Zoom 22
*  `Points`
   * House-Numbers
      * Red Stars - 579909 Points
      * Min-Zoom 18 - Max-Zoom 22

* Each table has a field-name called `name`, which are the first `TEXT` field of the tables.
  * The font size used is 20

* this database can be downloaded from here:
   * [ berlin_geometries.db - 335 MB](http://www.mj10777.de/public/download/geodb_berlin/berlin_geometries.db "berlin_geometries.db - 335 MB")

---

The following Maps are being used:
* `1867 Liebenow` - 'Situations-Plan von der Haupt- und Residenz-Stadt Berlin und Umgebung'
   * this is the first major detailed Map of Berlin and surrounding area
   * it was create 5 years after the `Hobrecht-Plan` was developed
      * which was the first major Street-Planing developed for the Berlin area
   * [ 1867.Berlin_Liebenow.mbtiles - 385 MB ] ( http://www.mj10777.de/public/download/mbtiles/1867.Berlin_Liebenow.mbtiles  "1867.Berlin_Liebenow.mbtiles - 385 MB")
* `1910 Straube` - 'Julius Straubes Übersichtsplan von Berlin (1910)'
   * this is the first high detailed (1:4000) Map of the, then city, of Berlin
      * this was the base of the 1:4000, later 1:5000 used today
   * [ 1870.Berlin_Umgebung.2_gb.mbtiles - 2.1 GB ] ( http://www.mj10777.de/public/download/mbtiles/1870.Berlin_Umgebung.2_gb.mbtiles  "1870.Berlin_Umgebung.2_gb.mbtiles - 2.1 GB")
* `2011 Aerial Pictures of Berlin` - 'Digitale Orthophotos für das gesamte Berliner Stadtgebiet mit einer Bodenauflösung von 0,20 m im Blattschnitt 2 km x 2 km.'
   * 20 cm resolution
      * no street names
   * [ berlin_luftbilder_2011.mbtiles - 981 MB ] (http://www.mj10777.de/public/download/mbtiles/berlin_luftbilder_2011.mbtiles "berlin_luftbilder_2011.mbtiles - 981 MB")

---
The intention is the following:
   * assuming the User has knowledge about local Boundaries / Street names and numbers
      * to be able to orientate themselves using
         * historical maps where present day known objects are missing
         * where the map has no Street names etc. 
   * the use of so many Geometries is intentional
      * the idea being that a `worst case scenario` can be used during further development and fine tuning

---

This is the 1910 Straube Plan
* `Brandenburg Gate - Pariser Platz`
   * Zoom 18 (Streets and Numbers are on)
      * the Street Numbering then is often different than now
      * multiple Street names are caused because they are Street-Segments and is correct
   * west / left of the Brandenburg Gate
      * there are Sub-District/Postal-Code Boundaries
         * I do not see them here
            * Left: `Tiergarten` and `10557` (North of Blue Line) `10785` (South of Blue Line) should bee seen
            * Right: `Mitte` and `10117`  should be seen
  ![1910 Straube Borders, Streets and Housenumbers](images/geometry_labels_version_01/20140314.1910.Borders.Streets.Housenumbers.png)

---

This is the 1910 Straube Plan
* `Unter den Linden - Staatsbibliothek / Humboldt Universität / Neue Wache `
   * Zoom 18 (Streets and Numbers are on)
      * the Street Numbering then is often different than now
      * multiple Street names are caused because they are Street-Segments and is correct
   * east / right of Image
      * there are District Boundaries (Magnette colour)
         * that intersect south of Unter den Linden
            * Top: `Friedrichswerder,Dorotheenstadt (Innen)` towards top is relatively short
            * direction West / South: are long linestrings, where the lable does not show
               * `Dorotheenstadt (Innen),,Friedrichstadt` and
               * `Friedrichswerder,Friedrichstadt` should be seen
   * as with the Polygons, the Lables of the Linestring seem to be set at the center of the Geometry
      * it does not take into consideration whether that portion can be seen on the screen
  ![1910 Straube Long Line Strings](images/geometry_labels_version_01/20140316.1910.long_linestrings.png)

---

This is the 1867 Liebenow Plan
* `Tiergarten / Schöneberg (North)`
   * Zoom 15 (Streets and Numbers are off)
   * to the top/right is the Brandenburg Gate
      * there are Sub-District/Postal-Code Boundaries
         * here the Postal-Codes Labels overwrite each other
         * of the 7 sub-district, only 3 show up
            * to the right of the Brandenburg Gate should be `Mitte' 
            * south of that is `Kreuzberg` (the red line is overwritten by the blue Postal-Code line)
            * `Schöneberg` is missing (Area of Gps-Signal)
            * Left of `Schöneberg` should be `Charlottenburg` (North) and `Wilmersdorf` (South) of red intersection
            * Lower/Right should be `Tempelhof`
      * ![1867 Liebenow Borders only](images/geometry_labels_version_01/20140314.1867.Streets.Borders.png)

---

This is the 1867 Liebenow Plan
* `Motzstraße / Nollendorfplatz - Schöneberg`
   * Zoom 18 (Streets and Numbers are on)
   * to the top/right is the Brandenburg Gate
      * there are Sub-District/Postal-Code Boundaries
         * none of the Sub-District/Postal-Code labels are showing
      * some of the Linestring Labels are cut off `ollendorf` would be `Nollendorfplatz`
      * some of the Linestring Labels are upside down `Nollendorfplatz` and `Kleiststraße`
         * both in the top/left of Gps-Signal area
 ![1867 Liebenow Borders, Streets and Housenumbers](images/geometry_labels_version_01/20140314.1867.Borders.Streets.Housenumbers.png)

---
This is the 2011 Aerial Pictures of Berlin
* `Motzstraße / Nollendorfplatz - Schöneberg` - a bit further south
   * Zoom 18 (Streets and Numbers are on)
   * there are Postal-Code Boundaries only
      * complicated borders areas (top area)
      * Labels do not show up
   * vertical/horizontal overwriting of Street-names and numbers (Left-side of Gps-Signal)
 ![2011 Aerial Pictures of Berlin Borders, Streets and Housenumbers](images/geometry_labels_version_01/20140314.2011.Borders.Streets.Housenumbers.png)


---
Label-Configuration:
* Default Label-Field
   * in `SpatialVectorTable`.`setFieldsList`
      * the first `TEXT` field of the table is determined and saved in `labelField`
         * in these samples `name`
      * if no `TEXT` field is present, the first field is set
   * in `SpatialVectorTable`.`setStyle`
      * the existing (when new: default values) is made known to the class
         * this happens after `setFieldsList`
            * here `getStyle().labelfield` should be set with the value of `labelField`
               * if `getStyle().labelfield` is empty
                  * in this way the first `TEXT` field will already be pre-selected 
                     * which I believe is a realistic default value

---
2014-03-14 - mj10777

---