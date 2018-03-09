**Goals**:
* [General Android Documentation links](#OriginalDOC)
* [How to install a development environment for Android](#AndroidSDK)
   * samples of setting environment variables in `.bashrc` 
      * at the end of the page is a complete summery of the added commands
* [Creation of a `keystore` to install a `release` version](#Keystore)
* [Download and compile the `geopaparazzi` application](#Geopaparazzi)
   * some `gradle` usage samples and the format of the `ant.properties` file
* [List of some of the errors received before everything worked](#Errors)
* [Installation of the Android NDK, to compile c/c++ librarys](#AndroidNDK)
   * not strictly needed for `geopaparazzi` 
* [Usage of Ant for Android Projects](#Ant)
   * no longer practical for `geopaparazzi` 

**Assumptions**:
* these instruction are based on a installation on a **Ubuntu** machine (as of `2013-12-22`)
   * that before had no Android development environment
   * this is a *64 bit* Machine, which needed the 32 bit Library’s [see Errors - 01](#Errors)
   * Java JDK was installed on this machine but the `JAVA_HOME` was not properly set [see Errors - 02](#Errors)

**Updates**:
* We will attempt to keep this up to date, so the page will change from time to time
   * we will gladly add other experiences (Errors and their Solution) 

***
# <a name="OriginalDOC"/> Original Documentation Links

* [An introduction page for Developers](http://developer.android.com/develop/index.html)
* [Android SDK Original page Installing Bundle](http://developer.android.com/sdk/installing/bundle.html) 
* [Android SDK Download page](http://developer.android.com/sdk/index.html#download)
* [Android NDK Download page](http://developer.android.com/tools/sdk/ndk/index.html)
* [Signing Your Applications](http://developer.android.com/tools/publishing/app-signing.html)
* [Using Ant to Automate Building Android Applications](http://www.androidengineer.com/2010/06/using-ant-to-automate-building-android.html)

***
# <a name="AndroidSDK"/> Android SDK / ADT-Bundle

`wget` command to directly download the ADT-Bundle package:

   * `wget http://dl.google.com/android/adt/adt-bundle-linux-x86_64-20131030.zip`
   * for other versions, see the [[ADT download site | http://developer.android.com/sdk/index.html]]

* download this file and unpack it in a directory of your choice, here I will use:
* `gnu_source/adt-bundle-linux`
   * for simplicity renaming the original directory that was extracted to `adt-bundle-linux` (was: `adt-bundle-linux-x86_64-20131030`)
      * inside the `adt-bundle-linux` (or whatever you renamed it to) you should find the following.
         * `eclipse/`
         * `sdk/`

***
To call SDK programs you must set the sdk-path to the environment variable: `ANDROID_HOME`
* open `/home/user/.bashrc` [replace '**user**' with your user-name]
   * add the following 2 lines using YOUR path to the `sdk/`folder:
      * `export ANDROID_BASE=~/gnu_source/adt-bundle-linux`
         * replacing my specific path `~/gnu_source/adt-bundle-linux` with your path
            * `~` will always be your home directory
      * `export ANDROID_HOME=$ANDROID_BASE/sdk`
      * `export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools`

**Note:** changes in `.bashrc` are effective only in Terminals (re-) started after the change has been made
* open a new Terminal:
  * and type in: `android sdk &`
     * `&` : will call the command without blocking the terminal [i.e. leaving the Terminal free for other commands]
     * if this call fails, re-check the paths you set in .bashrc and make sure you have java runtime installed (see error help, below).
     * this will open the `Android SDK Manager`
        * with this program you can install all needed `Android NDK`, SDK-Tools and anything else that may be needed

***

The command to list the `Android targets` that have been installed on your machine, call the following in the Terminal:
* `android list`
   * no `&` is needed
   * when newly install, you should have the latest android API version:
      * `id: 1 or "android-19"`
   * if you need other API Versions, the can be installed with the `Android SDK Manager`
      * (Geopaparazzi works more seamlessly with Eclipse when android-10 and android-16 are installed)
      * after they have been installed, they should then show up with the `android list` command

***
# <a name="Geopaparazzi"/> Geopaparazzi

`geopaparazzi` needs, as of `2013-12-22`, the `android-19` version to compile correctly

***
Assuming you have `git` installed, you can then download the `geopaparazzi` project:
[install git with `sudo apt-get install git`]
* open a Terminal in the directory where the code should be installed:
   * `git` will create a `geopaparazzi` directory inside that directory with the following command:
      * `git clone git@github.com:geopaparazzi/geopaparazzi.git`
      * [alternate command structure: `git clone git://github.com/geopaparazzi/geopaparazzi`]

Inside the `geopaparazzi` directory, you should now see something like this:
`ls -1`
*  <pre>
extras
geopaparazzi.app
geopaparazzilibrary
geopaparazzilibrarytests
geopaparazzimapsforge
geopaparazzimarkerslib
geopaparazzispatialitelibrary
gradle
gradlew
gradlew.bat
LICENSE
README.md
settings.gradle
</pre>

***
`geopaparazzi` uses a build system called `gradle`
* from inside the `geopaparazzi` directory call:
   * `./gradlew assemble `
* when called the first time, everything that `gradle` needs will be downloaded and installed
   * it will also compile the Application, but will fail to create a `release` version due to a missing
      * `geopaparazzi/geopaparazzi.app/ant.properties` file

To `sign` an android package for installation on a machine, you must store your **private** `keystore` information
*  in the `ant.properties` file and must look something like this:
   * <pre>replace with your **personal** settings</pre>
      * **do not** use `~`, it must be a full path (`/home/user/`)

*  <pre>
key.store=/home/**yourname**/**000_links/gnu_source**/adt-bundle-linux/**yourname_keystore**/**yourname**.keystore
key.store.password=**your_password**
key.alias=**yourname**
key.alias.password=**your_password**
</pre>  

***
# <a name="Keystore"/> Keystore
If you do not have a `keystore` already, you must create one:
* Documentation: [[ Signing Your Applications | http://developer.android.com/tools/publishing/app-signing.html]]
* create a directory in `adt-bundle-linux`
   * '**ỳourname**_keystore' 
      * open a terminal in this directory
        * **replacing** <pre>**yourname** with your user-name and **your_password** with your desired password</pre>
        * execute the following command:
           * <pre>keytool -genkey -v -keystore **ỳourname**.keystore -alias **ỳourname** -keypass **your_password** -keyalg RSA -keysize 2048 -validity 10000</pre>
* After answering a lot of questions, you should now have a new file in:
   * <pre>~**/gnu_source**/adt-bundle-linux/**yourname_keystore**/**yourname**.keystore</pre>
      * I also store my filled out `ant.properties` file in this directory, for quick compiles of other projects

* from inside the `geopaparazzi` directory call:
   * `./gradlew assemble`

* Theoretically this will be everything you will need to do
   * you should now have in:
      * `geopaparazzi/geopaparazzi.app/build/apk`
          * `GeoPaparazzi_3.9.0RC1.apk` (as of `2013-12-22`)

**Note:** Android supports only one version of an Application
   * if you already have `geopaparazzi` installed (i.e. `signed` by someone else)
      * then you must de-install that version before attempting to install the created `.apk`
         * the user data should not be effected by this

**Note:** Gradle errors after switching from one branch to another
   * `git` will replace known source files when switching branches, but not the created object code
      * `./gradlew clean`
         * will remove these, after-which `./gradlew assemble` should run correctly

After resolving the **Errors** below, it worked
* now it is time to go to `Hobbit 2`. Ciao ...

***
# <a name="Errors"/> Errors
   * `aapt: error while loading shared libraries: libz.so`
      * http://stackoverflow.com/questions/17020298/android-sdks-build-tools-17-0-0-aapt-error-while-loading-shared-libraries-libz

         *  <pre>
Android SDK is compiled for a 32-bit GNU/Linux system, and your system is a 64-bit system. 
To solve this error, install the 32-bit versions of all the most commonly used libraries, 
by installing the ia32-libs package </pre>
            * `sudo apt-get install ia32-libs`
               * this is a very big package, since a lot of 32 bit librarys are being installed

   * <pre>Cannot find System Java Compiler. 
Ensure that you have installed a JDK (not just a JRE) and 
configured your JAVA_HOME system variable to point to the according directory.
</pre>
      * `OpenJDK`
         * `sudo apt-get install openjdk-7-jdk`
         * add the following line in `.bashrc`
            * `export JAVA_HOME=/usr/lib/jvm/default-java`
            * or `java-1.7.0-openjdk-amd64` if `default-java` does not work

**Note**: changes in `.bashrc` are effective only in Terminals (re-) started after the change has been made

   * <pre>Execution failed for task ':geopaparazzi.app:mergeDebugResources'. 
Error: Failed to run command: ***bla_bla_bla***/adt-bundle-linux-x86-20131030/sdk/build-tools/android-4.4/aapt s -i /home/***bla_bla_bla***/geopaparazzi.app/build/exploded-bundles/Geopaparazzi_git_manualGeopaparazzimarkerslibUnspecified.aar/res/drawable-xhdpi/overflow.png 
-o /home/***bla_bla_bla***/geopaparazzi.app/build/res/all/debug/drawable-xhdpi/overflow.png 
Error Code: 132</pre>
      * ***possible*** cause: `data-transfer error while downloading the project`
         * `pngcheck -vtf image.png`
            * this command ***could** shows the cause:
               * `:  EOF while reading chunk type`
               * size of image: ' File: hdpi.image_error.png (3944 bytes)`
               * `  chunk IEND at offset 0x00f5c, length 0` = 3932 decimal
               * ` additional data after IEND chunk`:  2 bytes extra
               * `:  EOF while reading chunk type` : chunk-type is 4 bytes
                  * **Note**: this error does ***not*** cause this error and will be replaced by one that does
         * When such errors occur, then a `Download Zip` should be done
            * from `https://github.com/geopaparazzi/geopaparazzi`
            * replacing the offending image with the version inside the zip

**Note**: we have not yet determined if this will really ***resolve*** the problem

***
# <a name="AndroidNDK"/> Android NDK
* [**n**ative-**c**ode languages **K**it]
   * not strictly needed for `geopaparazzi`

[[Android NDK Download page|http://developer.android.com/tools/sdk/ndk/index.html]]

The latest version (as of `2018-03-09`) from `adt-bundle-linux/archive` directory :
   * `wget https://dl.google.com/android/repository/android-ndk-r16b-linux-x86_64.zip`
* from `adt-bundle-linux` directory:
   * `unzip android-ndk-r16b-linux-x86_64.zip -d ../ndk`

* you should now have, in the ndk/ directory a :
   * `adt-bundle-linux/android-ndk-r16b` directory
* now we must tell the system which ndk version is to be used (I have 4 of them):
   * add the following line in `.bashrc`
      * `export PATH=$PATH:$ANDROID_BASE/ndk/android-ndk-r16b`
   * `which ndk-build` should bring:
      * `/home/mj10777/gnu_source/adt-bundle-linux/ndk/android-ndk-r16b/ndk-build`

**Note**: changes in `.bashrc` are effective only in Terminals (re-) started after the change has been made

* `ndk-build` is used when compiling the [[libjsqlite-spatialite-android | https://github.com/geopaparazzi/libjsqlite-spatialite-android]] project

***
# <a name="Ant"/> Ant
* Ant can be used to compile many Android projects, if you (as I) don't want to use Eclipse
   * no longer practical for `geopaparazzi`, since `Gradle` is used to automate many tasks that formerly had to be done manually
* [[Ant Download page|http://ant.apache.org/bindownload.cgi]]

`wget` command to directly download the Ant package:
   * `wget http://apache.lehtivihrea.org//ant/binaries/apache-ant-1.9.2-bin.tar.bz2`
   * from `adt-bundle-linux` directory: (assuming you have have stored this in `adt-bundle-linux/archive/`)
      * `tar xvjf archive/apache-ant-1.9.2-bin.tar.bz2`
       * whereby I renamed the original directory to `apache-ant` (was: `apache-ant-1.9.2`)
         * add the following lines in `.bashrc`
            * `export ANT_HOME=$ANDROID_BASE/apache-ant`
            * `export PATH=$PATH:$ANT_HOME/bin`
         * `ant -version` should bring:
            * `Apache Ant(TM) version 1.9.2 compiled on July 8 2013`

**Note**: changes in `.bashrc` are effective only in Terminals (re-) started after the change has been made

* for `ant` to work properly, it needs a `build.xml`in each portion of the project
   * an Application Directory and/or the included Library’s
      * these are created with the android tool `android`
         * which was installed with the `Android SDK`
      * <pre>
# copy 'ant.properties' into geopaparazzi/geopaparazzi.app ; from the geopaparazzi directory:
android update project --subprojects --name "GeoPaparazzi" --target "android-10" --path geopaparazzi.app
android update project --subprojects --target "android-10" --path geopaparazzi.mapdirmanager
android update project --subprojects --target "android-10" --path geopaparazzilibrary
android update project --subprojects --target "android-10" --path geopaparazzispatialitelibrary
</pre>
         * please **DO NOT** use __&uArr; this &uArr;__ for `geopaparrazi` anymore
   * to compile the project:
      * since this a project with an Application *AND* Library's, the compile action must be done in the Application Directory 
      * <pre>
cd geopaparazzi.app
ant release
</pre>
      * after-which you then should have a `.apk` file in
         * `geopaparazzi/geopaparazzi.app/bin`

**Practical Sample:**
* [[Ringdroid project | https://code.google.com/p/ringdroid/]] 
   * Ringdroid is an Android application for recording and editing sounds, and creating ringtones, directly on the handset.
      * this is nice little Application
         * I use it to extract and install ring-tones from music that I like, so then when mail arrives
            * it sounds different from everyone elses
         * I also studied it and used their gui logic for the MapsDirManager-TreeView-Items

   * download with `svn` 
      * `svn checkout http://ringdroid.googlecode.com/svn/trunk/ ringdroid-read-only` 
      * you should now have a `ringdroid-read-only` directory
      * copy a `ant.properties` file into the `ringdroid-read-only` directory
         * you can use the same one as used in the `geopaparazzi` project
      * open a Terminal in the `ringdroid-read-only` directory
         * `android update project --name ringdroid  --target "android-17" --path .` 
            * if you get something like this:
               * `Error: Target id 'android-17' is not valid. Use 'android list targets' to get the target ids.`
                  * use `android list` to see what you have
                     * use `android sdk &` : to install 'android-17' **or**
                     * use `android-19` instead of `android-17`
            * you should now have a `build.xml` file (and a `proguard-project.txt`, what ever that may be)
         * `ant release`
            * `acker ... acker ... acker ...` : BUILD SUCCESSFUL - Total time: 12 seconds
            * `ringdroid-release.apk` should now be in `ringdroid-read-only/bin`
               * try to install this on your machine to make sure that the `keystore` works correctly

* When playing around (i.e. changing the api with update) you may get something like this:
   * <pre>
It seems that there are sub-projects. If you want to update them please use the --subprojects parameter.
</pre>
      * `ant clean`
         * this will clean up the project, then `ant release` should run correctly

***
* This is how the `.bashrc` looks after all of the above additions have been made:
   * I place these at the end of the file:
      * <pre>
export ANDROID_BASE=~/gnu_source/adt-bundle-linux
export ANDROID_HOME=$ANDROID_BASE/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_BASE/android-ndk-r9c
export JAVA_HOME=/usr/lib/jvm/default-java
export ANT_HOME=$ANDROID_BASE/apache-ant
export PATH=$PATH:$ANT_HOME/bin
</pre>


***
That should then be everything in my `bag of tricks` on how these things are done.

***
* 2013-12-23: Mark Johnson, Berlin Germany

***

