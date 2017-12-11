# Instructions

## Dependencies

### CLHEP

- Download CLHEP (http://proj-clhep.web.cern.ch/proj-clhep/index.html#download) or clone it (https://gitlab.cern.ch/CLHEP/CLHEP.git)
- Compile:
  * `mkdir build_cl`
  * `cd build_cl`
  * `cmake -DCMAKE_INSTALL_PREFIX=../install ../CLHEP`
  * `make`
  * `make install`

## Compilation of GeoModelKernel

- `mkdir build_gm`
- `cd build_gm`
- `cmake -DCMAKE_INSTALL_PREFIX=../install ../GeoModelKernel`
- `make`
- `make install`
