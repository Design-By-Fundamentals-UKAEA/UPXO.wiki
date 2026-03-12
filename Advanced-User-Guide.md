You can UPXO as a high level grain structure scripting research environment for the following applications I have concieved.

**APLICATION-1: csutom grain growth studies**. Include your custom Monte-Carlo Simulation algorithms here [Algorithms](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/tree/main/src/upxo/algorithms). Make sure to not override any existing modules here. You would need to have a function signature as 
```Python
run(uisim, uiint, uidata, uigrid, rsfso, xgr, ygr, zgr, px_size, _a, _b, _c, S, AIA0, AIA1, display_messages): ...
# Where, _a, _b, _c are top, middle and bottom rows of the non-localinteraction strength defining matrix (NLM)
NLM_00, NLM_01, NLM_02 = _a  # Unpack 3 colms of 1st row
NLM_10, NLM_11, NLM_12 = _b  # Unpack 3 colms of 2nd row
NLM_20, NLM_21, NLM_22 = _c  # Unpack 3 colms of 3rd row
NLM = np.array([[NLM_00, NLM_01, NLM_02],
                [NLM_10, NLM_11, NLM_12],
                [NLM_20, NLM_21, NLM_22] ])
```
**APPLICATION-2: use geometric objects to work with introducing custom features inside existing UPXo GS features such as grains. You can access them as in the examples,
```Python
from upxo.geoEntities.point2d import Point2d
from upxo.geoEntities.mulsline2d import MSline2d
```
which shos how to import a UPXO POint 2D object and a Multi-Straight line object in 2D. You may use appropriately for other avaiable objects.