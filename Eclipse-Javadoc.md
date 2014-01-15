---

In javadoc the first line should be a short description of not more than one line (used in summarizing parts of the javadoc).
* After that one empty line would be good.
* And for the lists you would need something a bit more verbose, that comes from html:

<pre>
    /**
      * Constructor MbtilesDatabaseHandler
      *
      * &lt;ul&gt;
      *  &lt;li&gt;if the file does not exist, a valid mbtile database will be created</li>
      *  &lt;li&gt;if the parent directory does not exist, it will be created</li>
      * &lt;/ul&gt;
      *
      * @param s_mbtiles_path full path to mbtiles file to open
      * @param mbtiles_metadata list of initial metadata values to set upon creation [otherwise can be null]
      */
</pre>

I always have the javadoc view open in eclipse, which then shows me:
* Question: how to show the `javadoc` Tab under the source
   * or `adding Tabs` in general 

---
2014-01-15

---