# Latest tested software versions

* 27 June 2024 --> Ubuntu 24.04 Mate, Qt 6.6.3, Root 6.32.02 and Geant4 11.2.2
    * Do not use Qt version 6.7, there is a feature in Python interface disabling normal use of the scripting

---

# Installation of ants3 on Ubuntu 24.04 Mate

If you plan to set up a virtual machine, give it at least 50 Gb of disc space!

It is recommended to set up your keyboard according to your true location (e.g. Portuguese), but set your location as UK (e.g. London), otherwise you will have to configure decimal separator to "." yourself!

### General libraries and updates

Copy and run the following commands line by line:

sudo su    
   * Enter your password

apt -y update && apt -y upgrade

apt -y dist-upgrade

apt -y install git wget

apt -y install build-essential cmake

apt -y install libtbb-dev

apt -y install libeigen3-dev

apt -y install x11-apps

apt -y install libgl2ps-dev liblz4-dev

apt -y install python3-dev

apt -y install libxerces-c-dev freeglut3-dev libmotif-dev tk-dev libxpm-dev libxmu-dev libxi-dev

### Qt

It is recommended to install not as a superuser: start a new terminal for Qt installation!

Download online installer: go to https://www.qt.io/download and select "Community user" version (do not go for free trial version!)

* Allow execution for the downloaded file (there is a checkbox in the file context menu accessible by right mouse button click)
* Start it
* You will have to create an account to use the installer
* Select "Custom installation"
    * QtCreator and the tools will be automatically selected, you only need to selected the Qt version
    * For example, in Qt 6.6.3, you have to select only:
      * Desktop gcc 64-bit
      * Install additional libraries
          * For Qt version > 6.8
              * Additional libraries / Qt WebSockets
              * Additional libraries / Qt Positioning 
              * Extensions / Qt WebChannel (select the corresponding Qt version, only "Desktop" is needed)
          * For Qt version < 6.8
              * Additional libraries / QWebSockets
              * Additional libraries / QWebEngine
      * Uncheck "Qt Design Studio" (one of the top level menus), it is not needed
    * Optional step, needed only if you also plan to use ants2 or Geant4's Qt-based GUI (in October 2024 Geant4's GUI still requires Qt5)
      * Install the following:
        * Qt 5.15.2 (it can be found if you active "Archive" checkbox and click "Filter")
           * Desktop gcc 64-bit
           * Qt Script

### CERN ROOT

sudo su

* Check for the newest version numbers at https://root.cern/ and modify the line below

export VERSION=6.32.02

export ROOTTGZ=root_v$VERSION.Linux-ubuntu24.04-x86_64-gcc13.2.tar.gz

wget https://root.cern.ch/download/$ROOTTGZ

mkdir /opt/root$VERSION

tar -xzf $ROOTTGZ -C /opt/root$VERSION

chmod +x /opt/root$VERSION/root/bin/thisroot.sh

rm $ROOTTGZ

### Geant4

* Check for the newest version numbers at https://geant4.web.cern.ch/ and modify the line below

export VERSION=11.2.2

wget https://github.com/Geant4/geant4/archive/v$VERSION.tar.gz

tar -xzf v$VERSION.tar.gz -C /opt

rm v$VERSION.tar.gz

mkdir /opt/geant4-$VERSION-build

cd /opt/geant4-$VERSION-build

#### Geant4 without Qt visualisation support (if you do not plan to run Geant4 standalone, see Qt section above)

cmake -DCMAKE_INSTALL_PREFIX=/opt/geant4-$VERSION-install -DGEANT4_USE_GDML=ON -DCMAKE_BUILD_TYPE=Release -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_XM=ON -DGEANT4_USE_QT=OFF -DGEANT4_BUILD_MULTITHREADED=OFF -DCMAKE_CXX_STANDARD=17 /opt/geant4-$VERSION

#### Geant4 with Qt visualisation support (in July 2024 still requres Qt5, see Qt section above)

* Modify the path to Qt ("pathToQt" in the line below)

cmake -DCMAKE_INSTALL_PREFIX=/opt/geant4-$VERSION-install -DGEANT4_USE_GDML=ON -DCMAKE_BUILD_TYPE=Release -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_XM=ON -DGEANT4_USE_QT=ON -DGEANT4_BUILD_MULTITHREADED=OFF -DCMAKE_PREFIX_PATH=/pathToQt/Qt/5.15.2/gcc_64/lib/cmake -DCMAKE_CXX_STANDARD=17 /opt/geant4-$VERSION

#### The next steps are the same for both options

make -j8           
   * Note that the number 8 in the line above is the number of cores used during compilation, modify considering your CPU

make install

rm -rf /opt/geant4-$VERSION-build

rm -rf /opt/geant4-$VERSION

* For some Geant4 version, there seems to be a bug which prevents Geant4 from finding its own datasets (there will be a complaint during execution about environmental variables).
   * To fix this problem, open the file /opt/geant4-11.2.2-install/bin/geant4.sh (modify the path according to the version) and uncomment all the lines with the environmental variables for the datasets, for example 
      * export G4NEUTRONHPDATA=$GEANT4_DATA_DIR/G4NDL4.7

### ANTS3 source code

* Create a directory for ants3 and open a terminal inside
* git clone https://github.com/andrmor/ANTS3bundle
   * for dev version, use:
     * git clone --branch dev https://github.com/andrmor/ANTS3bundle

### Setting up the environment

* If you have used Portugal as the location, you have to change the decimal separator to ".". The simplest way to accomplish it is 
    sudo update-locale LC_NUMERIC="en_GB.UTF-8"
* If still not done so, exit the sudo mode or start a new terminal
* With a text editor open .bashrc file located in the home directory (it is invisible by default, use menu to enable showing hidden files) and scroll to the end of the file
* Add the following two lines after adjusting the paths according to the root and geant4 versions:
   * . /opt/root63006/root/bin/thisroot.sh
   * . /opt/geant4-11.2.2-install/bin/geant4.sh
* Add alias to start the QtCreator (adjust the path!)
   * alias qt="/pathToQt/Qt/Tools/QtCreator/bin/qtcreator"
* Add the following two lines:
   * export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:/usr/local/lib
   * export PATH=\$PATH:/usr/include
* Only if you also installed Qt5 add the following line after adjusting the path for the Qt directory:
   export LD_LIBRARY_PATH=/pathToQt/Qt/5.15.2/gcc_64/lib:\$LD_LIBRARY_PATH
* Save changes and close the file editor

### Next steps

* Open a new terminal (important!) and type qt to start QtCreator
   * only in this way the environmental variables will be configured properly
* Click "Open project..." and select meta.pro file in the ANTS3 source directory (ANTS3bundle/ants3bundle/meta.pro)
* Click "Configure project" button
* To begin the compilation (and start ANTS3 when it is done), click the green triangular button in the lower-left corner of the QtCreator window
