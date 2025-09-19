# Installation of NCrystal library

Ants3 gives access to [NCrystal](https://github.com/mctools/ncrystal) library which enables simulations of thermal neutrons in crystals and other materials. The access is provided using the [NCrystal-Geant4](https://github.com/mctools/ncrystal-geant4) interface.

NCrystal support in Ants3 is optional (not enabled by default). In order to enable it, the following steps have to be taken:

## Installation of NCrystal library

* wget https://github.com/mctools/ncrystal/archive/refs/heads/main.tar.gz
* tar xf main.tar.gz
* rm -f main.tar.gz

* optionally, to speed up compilation using more cores: export CMAKE_BUILD_PARALLEL_LEVEL=12

* cd $HOME/NCrystal/ncrystal/ncrystal-main

* cmake -S ./ncrystal_core -B ncrystal_build -DCMAKE_INSTALL_PREFIX=./ncrystal_install -DNCRYSTAL_ENABLE_DATA=EMBED
* cmake --build ./ncrystal_build --target install --config Release

## Modify .bashrc file in home directory

* add lines after modifying the pathToNCrystal:

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/pathToNCrystal/NCrystal/ncrystal/ncrystal-main/ncrystal_install/lib
export PATH=$PATH:/pathToNCrystal/NCrystal/ncrystal/ncrystal-main/ncrystal_install/bin

## Enable NCrystal in Ants3

* In g4ants3.pro file, uncomment the following line by removing the starting '#' character:
CONFIG += ants3_NCrystal   # Requires installation of NCrystal

* Similarly, in g4inspector.pro file, uncomment the following line by removing the starting '#' character:
CONFIG += ants3_NCrystal   # Requires installation of NCrystal

## Recompile Ants3

* In QtCreator, using the "Build" menu, start "Run qmake" and then "Rebuild" for the g4ants3 and g4inspector sub-projects (if in doubts, recompile the entire project)


   



