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

* Each table has a field-name called `name`
  * The font size used is 20

---

The following Maps are being used:
* `1867 Liebenow` - 'Situations-Plan von der Haupt- und Residenz-Stadt Berlin und Umgebung'
   * this is the first major detailed Map of Berlin and surrounding area
   * it was create 5 years after the `Hobrecht-Plan` was developed
      * which was the first major Street-Planing developed for the Berlin area
* `1910 Straube` - 'Julius Straubes Übersichtsplan von Berlin (1910)'
   * this is the first high detailed (1:4000) Map of the, then city, of Berlin
      * this was the base of the 1:4000, later 1:5000 used today
* `2011 Aerial Pictures of Berlin` - 'Digitale Orthophotos für das gesamte Berliner Stadtgebiet mit einer Bodenauflösung von 0,20 m im Blattschnitt 2 km x 2 km.'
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

This is the 1910 Straube Plan
* `Brandenburg Gate - Pariser Platz`
   * the Street Numbering then is often different than now
   * west / left of the Brandenburg Gate
      * there are Sub-District/Postal Code Boundaries
      * ![1910 Straube Borders, Streets and Housenumbers](images/geometry_labels_version_01/20140314.1910.Borders.Streets.Housenumbers.png)

---

This is the 1867 Liebenow Plan
* `Tiergarten / Schöneberg (North)`
   * Zoom 15 (Strees and Numbers are off)
   * to the top/right is the Brandenburg Gate
      * there are Sub-District/Postal Code Boundaries
      * ![1910 Straube Borders, Streets and Housenumbers](images/geometry_labels_version_01/20140314.1867.Streets.Borders.png)



---
2014-03-14 - mj10777
---