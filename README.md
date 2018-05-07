# Instructions for building GeoModelKernel library

## Build and Install GeoGenericFunctions

### GeoGenericFunctions

- Clone it (https://gitlab.cern.ch/GeoModelDev/GeoGenericFunctions.git)
- Compile:
  * `mkdir build_gf`
  * `cd build_gf`
  * `cmake -DCMAKE_INSTALL_PREFIX=../install ../GeoGenericFunctions`
  * `make`
  * `make install`

- `mkdir build_gm`
- `cd build_gm`
- `cmake -DCMAKE_INSTALL_PREFIX=../install -DGeoGenericFunctions_DIR=../GeoGenericFunctions ../GeoModelKernel`
- `make`
- `make install`
