For this I am using the `fix_sqlite_ids` branch, which may not be completed yet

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
* ![20140114.Andrea_Javadoc](images/eclipse/20140114.Andrea_Javadoc.png)
* Question: how to show the `javadoc` Tab under the source
   * ***or*** `adding Tabs` in general 
      *  to see the javadoc view, you just need to go in window->show view->Javadoc, it will open the javadoc view. 
         * ![Eclipse_Generate_Javadoc_03](images/eclipse/Eclipse_Generate_Javadoc_03.png)
      * From that moment on, you just place the cursor on a method and it will show the javadoc for it.
         * ![Eclipse_Generate_Javadoc_04](images/eclipse/Eclipse_Generate_Javadoc_04.png)
   * ***or*** do they have to be created, because the final version has not been added to the project yet
         * it seems this is ***not*** the case

---

Generate Javadoc

Menu: `project/Generate Javadoc`
* a Wizard opens up
   * select all projects
   * `Use standard doclet` - whatever a `doclet` may be
      * since I have no idea of what this will do I have selected a new directory outside the `git` project
         * `geopaparazzi.eu/javadoc`
   * ![Eclipse_Generate_Javadoc_01](images/eclipse/Eclipse_Generate_Javadoc_01.png)
   * Click Finish 
      * the `Do you want to update the Javadoc location for 'GeoPaparazzi' ....` popped up here
         * `No idea whatsoever` is of course not an offered option ...
         *  not sure what to do here, since this may effect the `git` settings
            * pressed `Yes To All` after first try `Yes`, which then asked for the next project portion
   * after receiving `100 errors 6 warnings`
      * none of which make any sense to me, I am left on my own with no results in `geopaparazzi.eu/javadoc`
      * ![Eclipse_Generate_Javadoc_02](images/eclipse/Eclipse_Generate_Javadoc_02.png)
      * the `fix_sqlite_ids branch` should have syntax errors in eclipse due to the rules I am applying. I will definitely make them more relaxed to make life easier, but for now I am using them to cleanup everything.

---
2014-01-15: Mark Johnson, Berlin Germany

---