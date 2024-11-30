# 3DI (3D Model Format)

Novalogic's .3di format contains all information for both rendering a model and handling collisions. This page breaks down the various "chunks" in the .3di and also attempts to detail the encapsulating data structure.

At its core, the .3di file format is essentially a serialized scenegraph. 

## Data structure

TODO accessing the nodes below

## Data Records

Each data record is detailed below

- [ROOT](#)
  - [INFO](#)
  - [GHDR](https://github.com/taylorfinnell/opennova/wiki/GHDR)
  - [USRP](#)
  - [CTRL](#)
  - [MTRL](#)
  - [CDTA](#)
    - [CMDL](#)
    - [CVRT](#)
    - [CNRM](#)
    - [CFAC](#)
    - [BPLN](#)
    - [BVOL](#)
    - [COBJ](#)
    - [CXLT](#)
  - [RDTA](#)
    - [RLOD](#)
      - [RMDL](https://github.com/taylorfinnell/opennova/wiki/RMDL)
      - [VERT](https://github.com/taylorfinnell/opennova/wiki/VERT)
      - [INDX](https://github.com/taylorfinnell/opennova/wiki/INDX)
      - [STRP](https://github.com/taylorfinnell/opennova/wiki/STRP)
      - [ROBJ](https://github.com/taylorfinnell/opennova/wiki/ROBJ)
      - [PANM](https://github.com/taylorfinnell/opennova/wiki/PANM)
  - [OCCL](#)
    - [OVRT](#)
    - [OPLN](#)
    - [OFAC](#)
    - [OOBJ](#)
  - [LGHT](#)
  - [MTRX](#)

