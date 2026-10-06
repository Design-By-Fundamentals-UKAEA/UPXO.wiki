# Data I/O

UPXO moves data in three main directions: **user control files in** (Excel dashboards), **experimental microstructure in** (EBSD), and **synthetic structures / meshes out** (arrays, CTF, VTK/VTI, Abaqus `.inp`, Excel tables). Most of this lives under `src/upxo/interfaces/` and `src/upxo/_sup/`, with FE export also in meshing and the FM/twin packages.

Optional extras (see [Dependencies](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Dependencies)):

| Extra | Needed for |
|---|---|
| `pip install upxo[ebsd]` | DefDAP-backed EBSD import (`.ctf` / `.crc`) |
| `pip install upxo[mesh]` | Voronoi/tet backends used before some mesh exports |
| Core | NumPy, pandas, openpyxl, xlrd, PyVista (VTK/VTI helpers) |

HDF5 export via `ArrExp2d` needs **`h5py`** installed separately (not a declared UPXO extra today).

---

## Excel dashboards (simulation control)

Monte Carlo (and related) runs are driven by Excel control files, not by long Python config objects.

```python
from upxo.interfaces.user_inputs.gather_user_inputs import load_uidata
from upxo.ggrowth.mcgs import mcgs

# Same path pattern as mcgs(input_dashboard=...)
uidata = load_uidata('path/to/input_dashboard.xls')
# uidata keys: uigrid, uisim, uigsc, uiint, uigsprop, uigeorep, uimesh

pxt = mcgs(input_dashboard='path/to/input_dashboard.xls')
```

| Piece | Role |
|---|---|
| `gather_user_inputs.load_uidata` | Read first sheet key/value pairs with **xlrd**, build typed UI blocks |
| `uidata_mcgs_*.py` | Per-block parsers (grid, sim, characterisation, intervals, props, geom, mesh) |
| `excel_commons.py` | Low-level `read_excel_range` / `write_array_to_excel` |
| Templates | `src/upxo/interfaces/user_inputs/*.xls` (e.g. `input_dashboard.xls`, `demo_3d_*.xls`) |

**Libraries:** `xlrd` for classic `.xls` dashboards; `openpyxl` for `.xlsx` table I/O elsewhere.

Interactive notebook widgets for twin/repr property selection live in `interfaces/user_inputs/nbWidgets.py` (not file I/O, but user-input related).

---

## EBSD import (DefDAP)

**Primary module:** `upxo.interfaces.defdap.ebsd_reader` — not `viz/ebsdviz` (that module only **plots**).

Formats (via DefDAP):

| Extension | DefDAP `data_type` |
|---|---|
| `.ctf` | `OxfordText` |
| `.crc` | `OxfordBinary` |

```python
from upxo.interfaces.defdap.ebsd_reader import EBSDReader

# Load + grain detect in one step
rdr = EBSDReader.from_file('scan.ctf', min_grain_size=10, misori_tol=10)

# Or split load / detect for interactive retuning without re-parsing
rdr = EBSDReader.load('scan.ctf')
rdr.detect_grains(min_grain_size=10, misori_tol=10)
rdr.detect_grains(min_grain_size=25, misori_tol=5)  # reuse DefDAP map

print(rdr.shape, rdr.step_size)   # (ny, nx), microns
print(rdr.lfi_ebsd.shape)         # grain labels
print(rdr.euler_ebsd.shape)       # (ny, nx, 3) Bunge radians
print(rdr.quat_ebsd.shape)        # (ny, nx, 4)
```

**Label conventions in `lfi_ebsd`:** `>=1` grain ID; `0` non-indexed; `-1` boundary remnant; `-2` grain below `min_grain_size`.

Useful helpers on the same module / class:

| API | Role |
|---|---|
| `EBSDReader.from_file_subsampled(...)` | Subsample CTF then load |
| `write_subsampled_ctf(src, dst, stride_x, stride_y)` | Write a valid smaller `.ctf` |
| `rdr.crop(region=...)` | Spatial crop |
| `rdr.rechar_lfi(connectivity=...)` | Re-characterise LFI after edits |
| `rdr.plot_grain_map` / `plot_euler_maps` / … | Thin wrappers into visualisation |

Legacy class `upxo.interfaces.defdap.importebsd.ebsd_data` still exists (`load_ctf`, DefDAP map unpacking) for older demos; **new code should use `EBSDReader`**.

Requires **`pip install upxo[ebsd]`** (DefDAP). Without it, imports raise cleanly at use time.

Two further helpers feed a real EBSD map into geometrification/meshing/Abaqus export: `rdr.split_disconnected_grains(connectivity=4)` (a grain id spread across spatially disconnected pixels — most often from `crop()` slicing an irregular grain — is relabelled so every id is one connected region) and `rdr.grain_average_euler_deg()` (`{grain_id: (phi1, Phi, phi2)}` in degrees, from a per-grain mean of `quat_ebsd`). Full pipeline: [EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D).

---

## Generic array / table export (`ArrExp2d`)

Extension-dispatched exporter for NumPy arrays:

```python
from upxo.interfaces.io.expop import ArrExp2d as arex2
import numpy as np

arex2.save(lfi, 'grain_labels.npy')
arex2.save(lfi, 'grain_labels.npz', compression=True)
arex2.save(lfi, 'grain_labels.csv')
arex2.save(lfi, 'grain_labels.xlsx')
arex2.save(lfi, 'grain_labels.vti')   # via PyVista ImageData
arex2.save(lfi, 'grain_labels.png', mode='visual', cmap='tab20')
# Optional: .mat (scipy), .h5/.hdf5 (h5py), raw images (Pillow)
```

| Extension | Backend | Notes |
|---|---|---|
| `.npy` / `.npz` | NumPy | `compression=True` → compressed npz |
| `.csv` / `.txt` | `np.savetxt` | `delimiter`, `fmt` kwargs |
| `.xlsx` | pandas | No header/index |
| `.mat` | `scipy.io.savemat` | `var_name` kwarg |
| `.h5` / `.hdf5` | h5py | **Optional install**; `dataset_name`, `mode` |
| `.vtk` / `.vti` | PyVista | 2D arrays as single-layer ImageData |
| `.png` / `.jpg` / `.tif` / … | matplotlib (`visual`) or Pillow (`raw`) | |

Used in bulk by `surrModelOps.SModelJobs.mcgs2d_Surrogate` to dump labelled grain fields per simulation / time slice for ML datasets.

---

## Excel property tables

```python
from openpyxl import Workbook
from upxo._sup.excel_inout import write_to_excel, read_from_excel

wb = Workbook()
write_to_excel(wb, {'areas': area_array, 'meta': 1.0}, 'props.xlsx')
data = read_from_excel('props.xlsx', sheet_names=['areas', 'meta'])
```

Representativeness assessors also export property tables via their own `prop_to_excel`-style methods ([Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment)).

---

## CTF export (synthetic → EBSD-like text)

Oxford-style **`.ctf`** can be written from synthetic 2D grain structures so DefDAP / other tools can read them back.

- Writer core: `upxo._sup.export_data.ctf` (`write_ctf_file`, `write_ctf_file_ORIX`, header templates under `src/upxo/_writer_data/`)
- Grain-structure method: `mcgs2_grain_structure.export_ctf(folder, fileName, …)`

```python
# After MCGS2D simulate + detect + characterisation as required by export_ctf
gs = pxt.gs[tslice]
gs.export_ctf(r'path/to/export_folder', 'synthetic_map')
# Produces synthetic_map.ctf (path rules depend on pathFinding argument)
```

Round-trip demo pattern (export CTF → `EBSDReader` / legacy `ebsd_data.load_ctf`) appears in demos under [`confMesh/`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/tree/dev/confMesh) and `interfaces/defdap` docstrings.

---

## VTK / VTI / PyVista

| Path | Role |
|---|---|
| `ArrExp2d.save(..., '.vti'/'.vtk')` | 2D array → ImageData file |
| `gsviz.make_pvgrid` + `pvgrid.save('x.vti')` | 3D LGI → VTI ([Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation)) |
| `mcgs2_grain_structure.export_vtk2d` | 2D VTK export helper on GS object |
| `mcgs3_grain_structure.export_vtk3d` | 3D VTK export with field dicts |

ParaView is the usual external consumer of `.vti` / `.vtk`.

---

## Abaqus `.inp` export

Several **real, maintained** writers produce partitioned Abaqus keyword files (master + `*INCLUDE` parts). They are **not** the empty package stubs under `interfaces/damask` / `moose` / `dream3d`.

### 1. Twinned FCC — `AbaqusExporter3D`

```python
from upxo.pxtal.twinned_simple_3d.abaqus_exporter_3d import AbaqusExporter3D

exporter = AbaqusExporter3D(
    lgi=lgi_with_twins,
    twin_role=twin_role,
    twin_parent_of=twin_parent_of,
    all_quats=all_quats,
    twinmake=twin_gen,       # optional variant ELSETs
    voxel_size_um=1.0,
)
exporter.write(out_dir='twinned_fcc_export')
```

Layout: `model_master.inp`, `01_nodes.inp`, `02_elements.inp`, role/family ELSETs, materials with Bunge Euler, BC node sets. Default example output root under the repo: `data/ABQInputFiles/ofhcCu/`.  
`07_interactions.inp` / `08_steps_output.inp` are **stubs** (edit before running a job).

### 2. FM steel — `MeshExporter3D`

```python
from upxo.pxtal.fm_steel_3d import MeshExporter3D

exporter = MeshExporter3D(verbosity=1)
exporter.export_c3d8(fm_state, folder_name='fm_steel_export')
# Also: export_c3d4, export_c3d20, export_c3d10
```

Element types: **C3D8 / C3D4 / C3D20 / C3D10**. ELSETs for PAG / packet / block / sub-block hierarchy; materials as `*User Material` stubs with Euler angles. Voxel-count soft/hard limits live in `fm_steel_3d/assets/mesh_limits.json`. Interaction/step files are stubs with explicit warnings.

### 3. Conformal tet mesh

**Voxel-interface (`d3v2p0`)** — after `mesh_voxels` / Gmsh stages:

```python
from upxo.meshing.gbconformant.d3v2p0.abaqus_export import export_tets_abaqus

export_tets_abaqus(mesh, directory)  # partitioned C3D4, grn_<id> ELSETs
```

Details: [GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D).

**SurfaceNets (`confMesh3d`)** — after surface nets → gmsh tets:

```python
from upxo.meshing.confMesh3d import export_conformal_mesh

export_conformal_mesh(gmsh_result, all_quats, voxel_size=1.0)
```

Same partitioned `.inp` convention as the twin exporter. Hub: [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing).

### 4. Other Abaqus-related code

| Location | Status / role |
|---|---|
| `meshing/writer_ABQ.py` | Low-level `.inp` writers (nodes, elems, elsets); `export_confmesh2d_inp(material_format='bunge_euler', ...)` writes one `*Material`/`*User Material` per grain from a grain-averaged Bunge-Euler orientation dict — see [EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D) |
| `meshing/mesher_2d.export_abaqus_inp_file` | 2D mesh → single `.inp` |
| `interfaces/abaqus/upxo_aba.py` | **Abaqus/CAE Python script** (uses `from part import *`, etc.) — runs **inside Abaqus**, not as a normal `import upxo` library module |

---

## Raster / polygon I/O

Label-map polygonisation (pixel grid → per-grain Shapely polygons) is `upxo._sup.raster_polygonize` (`polygonize_labels`, `polygonize_label`), pure NumPy/Shapely. It replaced `rasterio.features.shapes` in `pxtal/geometrification.py` and `pxtal/pxtal_ori_map_2d.py`. Output has the same `(geometry, value)` structure `rasterio.features.shapes` returned. `upxo._sup.raster_islands.find_island_regions` detects grains fully enclosed by another grain ahead of polygonisation. Details: [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification).

**`rasterio` is not a UPXO dependency.** The `[io]` extra that installed it has been removed; no code path in the package imports it.

**Not** the raster path: `imageOps/voids.py` (`transTemporalGSSLICEVoids`) is a void-mapping concept class whose `__init__` currently raises **`NotImplementedError`**.

---

## Session / path helpers

`upxo.interfaces.os.osops` provides path resolution (`get_path_UPXOsrcDIR`, writer-data dirs), `load_file` / `load_files`, and a `FileManager` with CSV export helpers. Useful when packaging demos that must find template dashboards or `_written_data` relative to the install.

MATLAB helper scripts (misorientation lookup tables, mesh notes) live under `interfaces/matlab/` for offline MATLAB workflows — not imported by the Python package runtime.

---

## Format cheat sheet

| Direction | Format | Entry point |
|---|---|---|
| In | Excel dashboard `.xls` | `load_uidata` / `mcgs(input_dashboard=…)` |
| In | EBSD `.ctf` / `.crc` | `EBSDReader.from_file` / `.load` |
| In/Out | Excel tables `.xlsx` | `excel_inout`, `ArrExp2d`, assessor exporters |
| Out | NumPy `.npy`/`.npz` | `ArrExp2d.save` |
| Out | CSV / text | `ArrExp2d`, `FileManager.export_csv` |
| Out | HDF5 `.h5` | `ArrExp2d` + **h5py** |
| Out | Images | `ArrExp2d` (png/jpg/tif) |
| Out | CTF | `gs.export_ctf` / `export_data.ctf` |
| Out | VTK/VTI | `ArrExp2d`, `export_vtk*`, `pvgrid.save` |
| Out | Abaqus `.inp` | Twin / FM / `d3v2p0` / `confMesh3d` exporters |
| Out | meshio formats | Optional branch of conformal export |

---

## Source map

| Path | Role |
|---|---|
| `interfaces/user_inputs/` | Dashboards + `load_uidata` |
| `interfaces/defdap/ebsd_reader.py` | EBSD import |
| `interfaces/defdap/importebsd.py` | Legacy EBSD wrapper |
| `interfaces/io/expop.py` | `ArrExp2d` multi-format array export |
| `interfaces/os/osops.py` | Paths and file helpers |
| `interfaces/abaqus/upxo_aba.py` | In-CAE Abaqus script |
| `interfaces/damask/`, `moose/`, `dream3d/`, `c/` | **Empty package stubs** (no implemented I/O yet) |
| `_sup/export_data.py` | CTF writer class |
| `_sup/excel_inout.py` | Dict of arrays ↔ multi-sheet Excel |
| `pxtal/twinned_simple_3d/abaqus_exporter_3d.py` | Twin Abaqus export |
| `pxtal/fm_steel_3d/mesh_exporter_3d.py` | FM steel Abaqus export |
| `meshing/gbconformant/d3v2p0/abaqus_export.py` | Voxel-interface tets → partitioned C3D4 |
| `meshing/confMesh3d/export.py` | SurfaceNets conformal tet → Abaqus (+ meshio) |
| `meshing/writer_ABQ.py`, `mesher_2d.py` | Lower-level / 2D mesh INP |
| `surrModelOps/SModelJobs.py` | Batch LFI dump for surrogate training data |

---

## Status notes (verified against current source)

- **DAMASK, MOOSE, Dream.3D, and `interfaces/c` packages are empty `__init__.py` stubs.** Marketing/docs that list them as ready exporters overstate current code. Prefer the Abaqus writers and VTK/NumPy paths above.  
- **HDF5 array export already exists** in `ArrExp2d` (needs `h5py`); it is not “coming soon,” but there is no high-level ensemble-HDF5 schema beyond raw datasets.  
- **Direct Abaqus `.odb` result mapping is not implemented.**  
- EBSD **import** = `EBSDReader`; EBSD **plots** = `viz/ebsdviz` ([Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation)).  
- Abaqus **interaction/step** include files from the 3D exporters are intentional stubs — edit before submitting FE jobs.  
- `interfaces/abaqus/upxo_aba.py` only runs in the Abaqus Python environment.  
- `rasterio` is not a UPXO dependency; the `[io]` extra was removed. Polygonisation is `raster_polygonize`, pure NumPy/Shapely. Do not point users at `imageOps/voids` as a working I/O API.
