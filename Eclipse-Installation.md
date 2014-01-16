* remove possible older versions:
   * Ubuntu Eclipse Version 3.7.2-1
      * `apt-get autoremove eclipse`

--- 

* Download site:
   * `http://www.eclipse.org/downloads/`
      * `Eclipse Standard 4.3.1, 197 MB`
         * `eclipse-standard-kepler-SR1-linux-gtk-x86_64.tar.gz`
            * unpack archive and rename `eclipse` to `eclipse.4.3.1`
              * I am doing this in my `adt-bundle-linux` directory
            * create an `eclipse.desktop` file
               * <pre>[Desktop Entry]
Name=Eclipse 
Type=Application
Exec=eclipse
Terminal=false
Icon=eclipse
Comment=Integrated Development Environment
NoDisplay=false
Categories=Development;IDE;
Name[en]=Eclipse
</pre>
            * install the `eclipse.desktop` file
               * `sudo desktop-file-install eclipse.desktop`

