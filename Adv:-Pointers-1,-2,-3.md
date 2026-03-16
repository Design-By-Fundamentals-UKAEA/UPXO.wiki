* Pointer - 1
//includign csutom Monte-Carlo simulation algorithms
Include your custom Monte-Carlo Simulation algorithms here [Algorithms](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/tree/main/src/upxo/algorithms). Make sure to not override any existing modules here. You would need to have a function signature as (demonstrated below for 2D)
```Python
run(uisim, uiint, uidata, uigrid, rsfso, xgr, ygr, zgr, px_size, _a, _b, _c, S, AIA0, AIA1, display_messages): ...
# Where, _a, _b, _c are top, middle and bottom rows of the non-localinteraction strength defining matrix (NLM)
NLM_00, NLM_01, NLM_02 = _a  # Unpack 3 colms of 1st row
NLM_10, NLM_11, NLM_12 = _b  # Unpack 3 colms of 2nd row
NLM_20, NLM_21, NLM_22 = _c  # Unpack 3 colms of 3rd row
NLM = np.array([[NLM_00, NLM_01, NLM_02],
                [NLM_10, NLM_11, NLM_12],
                [NLM_20, NLM_21, NLM_22] ])
# Returns the below.
gs  # UPXO 2D Grain structure object
fully_annealed  # 
```
The ```gs``` can be created using below technique
```Python
from upxo.pxtal.mcgs2_temporal_slice import mcgs2_grain_structure as GS2d
gs = GS2d(m=m,  # Temporal slice
          dim=uigrid.dim,  # DImensionality. 
          uidata=uidata,  # UPXO user input dataset object
          px_size=px_size,  # Pixel size
          S_total=uisim.S,  # Number of MC states used
          xgr=xgr,  # X-coordinate grid, M x N
          ygr=ygr,  # Y-coordinate grid, M x N
          uigrid=uigrid,  # UPXO grid object
          )
```

***

* Pointer - 2
//use UPXO geometric objects
Use use geometric objects to work with introducing custom features inside existing UPXo GS features such as grains. You can access them as in the examples,
```Python
from upxo.geoEntities.point2d import Point2d
from upxo.geoEntities.mulsline2d import MSline2d
```
which shos how to import a UPXO POint 2D object and a Multi-Straight line object in 2D. You may use appropriately for other avaiable objects.

Example - 1. To extract all points of a multi-stright-line-2D object, as a neat UPXO multi-point object, use the code
```Python
UPXO_multiLine.dbbuild_mpoint()
# Data aceess (UPXO V1.0):
UPXO_multiLine.mpoint
```
***

* Pointer - 3
//Module: using grid_ops for operations concerning grain structure image (pixel/voxel form) manipulations.
