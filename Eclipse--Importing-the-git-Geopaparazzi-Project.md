This assumes that you have used `git` to download the geopaparazzi project
* I store this in a directory called `geopaparazzi.eu`
   * from a terminal inside `geopaparazzi.eu`
      * `git clone https://github.com/geopaparazzi/geopaparazzi.git geopaparazzi-git`

---

At some point `Eclipse` was install on my machine, so how this was done cannot be described
* `which eclipse` shows: `/usr/bin/eclipse`

On a Ubuntu Gnome System it can also be found at : `Software Development/Eclipse`
* original `Software-Entwicklung`

---
***Note:*** I have never used `Eclipse` before, so really have no idea what I am doing here
* this may, however, be the best way to document these steps
   * assuming that others also have now idea where to start

---

When first starting, `Eclipse` asks for a `workspace`
* as default it suggest my home directory with a directory called `workspace`
   * this extremely non-descriptive name was changed to
      * the directory where I store the geopaparazzi projects 
         * `geopaparazzi.eu/eclipse`

---

`Welcome to Eclipse` 
* screen turns up
  * go to `Overview/Workbench basics`
     * the window uses ***VERY*** small icons
        * the text on the help pages ***ignores*** the Font/Size settings
           * in `Window/Preferences/General/Appearance/Colours and Fonts/`
              * all Fonts set to `Use System Font'
                 * with `Edit` the size can be changed
           * since the page design was designed for an eagle reading from a 1000 meters distance and
              * ***CANNOT***  be changed
                 * for me it is a to big of a strain on the eyes to be used often
        * `Workbench`, `Perspectives`and `Views` seem to be important
           * after coping the text to an editor, where I can read the text
              * not much smarter as to how to open an Project 

---
`Google is your friend:` search for: `android java Eclipse open a project`
* `http://stackoverflow.com/questions/11619790/how-to-open-existing-project-in-eclipse`
   * under the comment: `Unintuitive doesn't even begin to describe the Android/Eclipse SDK farce.` is:
      * <pre> It's the "Import existing project into workspace" option under Import->General.
See: http://help.eclipse.org/helios/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-importproject.htm
</pre>

This links opens the same help file (again for `eagles eyes only`)
* look for `Importing` at the end of the list on the right hand side
<pre> Importing existing projects
You can use the Import Wizard to import an existing project into workspace.
* From the main menu bar, select File > Import.... 
   * The Import wizard opens.
      * Select General > Existing Project into Workspace 
        * ![Eclipse_Import_Existing_Projects_01](images/eclipse/Eclipse_Import_Existing_Projects_01.png)
           * ***and click Next***.
           * Choose either ***Select root directory*** **or** Select archive file and 
              * click the associated Browse to locate the directory or file containing the projects.
                 * `geopaparazzi.eu/geopaparazzi`
                 * ![Eclipse_Import_Existing_Projects_02](images/eclipse/Eclipse_Import_Existing_Projects_02.png)
                 * Under Projects select the project or projects which you would like to import.
                    * `select all`
                    * ***do not*** select `Copy projects into workspace` [which is `off` by default]
                       * since any changes made must ***remain*** in the `git` repository area
                          * it is not known if the `git` command will still work
                          * in my case I desire that the only copy ***remain*** where I placed them
                    * Click Finish to start the import.
</pre>

After-which you should see this:

* ![Eclipse_Import_Existing_Projects_03](images/eclipse/Eclipse_Import_Existing_Projects_03.png)

---
*** Conclusions:***
* `Eclipse` has not `Project Files` as such 
   * which many other systems mostly have and therefore expected by many
* if the `Get ZIP` function of `git` is used:
   * the `file containing the projects` portion of `Import existing Projects` may work with this file
      * if anybody tries this, we would be interested
         * to know if it works
         * if the `git` functionality still works
         * if `Copy projects into workspace` is then `on` and the results in the given `workspace`

---
2014-01-15: Mark Johnson, Berlin Germany

---