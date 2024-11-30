# 3DI (3D Model Format)

Novalogic's .3di format contains all information for both rendering a model and handling collisions. This page breaks down the various "chunks" in the .3di and also attempts to detail the encapsulating data structure.

At its core, the .3di file format is essentially a serialized scenegraph. 


## Data Records

The .3di file is made up of the following nodes. 

- [ROOT](#)
  - [INFO](#)
  - [GHDR](#)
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
      - [RMDL](#)
      - [VERT](#)
      - [INDX](#)
      - [STRP](#)
      - [ROBJ](#)
      - [PANM](#)
  - [OCCL](#)
    - [OVRT](#)
    - [OPLN](#)
    - [OFAC](#)
    - [OOBJ](#)
  - [LGHT](#)
  - [MTRX](#)

