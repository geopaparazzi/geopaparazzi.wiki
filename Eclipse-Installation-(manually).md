This is for a manually instalment of `Eclipse`
* which may ***not*** advisable for everyone
   * an automatic instalment of the newest version was not possible on my machine

--- 

* remove possible older versions:
   * Ubuntu Eclipse Version 3.7.2-1
      * `apt-get autoremove eclipse`

--- 

* Download site:
   * `http://www.eclipse.org/downloads/`
      * `Eclipse Standard 4.3.1, 197 MB`
         * `eclipse-standard-kepler-SR1-linux-gtk-x86_64.tar.gz`
            * unpack archive and rename `eclipse` to `eclipse.4.3.1`
              * I am doing this in the `/opt/eclipse.4.3.1` directory
            * create an `eclipse.desktop` file
               * <pre>[Desktop Entry]
Encoding=UTF-8
Name=Eclipse
Comment=Eclipse IDE
Exec=eclipse
Icon=/opt/eclipse/icon.xpm
Terminal=false
Type=Application
Categories=Application;Development;
StartupNotify=true
</pre>
            * install the `eclipse.desktop` file
               * `sudo desktop-file-install eclipse.desktop`
                  * you should now have an icon in the menu: `Development/`
            * move the directory to its final directory:
               * `sudo mv eclipse.4.3.1 /opt/`
            * create a calling script [there may be an old one from the previous installation]
               * `sudo gedit /usr/bin/eclipse`
                  * <pre>
#!/bin/sh 
export ECLIPSE_HOME="/opt/eclipse.4.3.1"
$ECLIPSE_HOME/eclipse $@
</pre>

---
* call Eclipse using the menu: `Development/Eclipse`
   * you will again be asked about a `workspace`
      * I supplied mine from yesterday
         * everything was taken over

---
2014-01-16: Mark Johnson, Berlin Germany

---
