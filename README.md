# Instructions for building GeoModelKernel library

## Build and Install CLHEP

CLHEP is the only external dependency of the GeoModelKernel library. If you already have CLHEP installed
on your system you can skip the rest of this section.

As a first step you either need to download CLHEP from http://proj-clhep.web.cern.ch/proj-clhep/index.html#download 
or clone its git repo from https://gitlab.cern.ch/CLHEP/CLHEP.git. The following example clones the git repository and
installs CLHEP at ${CLHEP_INSTALL_DIR}

``` bash
git clone https://gitlab.cern.ch/CLHEP/CLHEP.git clhep_src
mkdir clhep_build
cd clhep_build
cmake -DCMAKE_INSTALL_PREFIX=${CLHEP_INSTALL_DIR} ../clhep_src
make
make install
```

## Build and Install GeoModelKernel

This example shows how to build and install GeoModelKernel at ${GEOMODEL_INSTALL_DIR}.
It assumes that CLHEP is already installed on the system at ${CLHEP_INSTALL_DIR}

``` bash
git clone https://gitlab.cern.ch/GeoModelDev/GeoModelKernel.git geomodel_src
mkdir geomodel_build
cd geomodel_build
cmake -DCMAKE_INSTALL_PREFIX=${GEOMODEL_INSTALL_DIR} -DCLHEP_DIR=${CLHEP_INSTALL_DIR}/lib/CLHEP-<version> ../geomodel_src # e.g. <version>=2.4.0.4
make
make install
```
