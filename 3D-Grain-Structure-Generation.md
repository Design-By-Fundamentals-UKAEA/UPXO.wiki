# 3D Grain Structure Generation

UPXO supports two primary methods for generating 3D polycrystalline grain structures.

---

## Monte Carlo Grain Structure (MCGS3D)

MCGS3D extends the Potts model to three dimensions. The simulation produces a 3D voxelated grain structure evolving over Monte Carlo steps.

**Key parameters:**
- Grid size (nx, ny, nz)
- Number of grain orientations (Q)
- Number of Monte Carlo steps (MCS)
- Temperature (kT)
- Sampling intervals (time slices)

**Entry point:** `src/upxo/demos/gschar/gschar2.ipynb`

**Custom algorithms:** Custom growth rate functions can be implemented and passed to the MC engine. See `ggrowth/make3d.py` and `algorithms/` for reference implementations.

---

## Voronoi Tessellation (VTGS3D)

3D Voronoi grain structures are generated from seed points using `pyvoro`. The resulting grain structure can be exported directly to FE mesh formats.

**Entry point:** `src/upxo/pxtal/vortess3d.py`

---

## Hierarchical Microstructure: Ferritic-Martensitic Steels

3D hierarchical lath-based microstructures are supported via the `pxtal/fm_steel_3d/` module suite. This includes:

- Prior austenite grain (PAG) generation with optional clustering
- Packet subdivision from crystallographic {111} habit planes
- Block and sub-block (lath) generation via slab-slicing with KS orientation variants
- Retained austenite modeling
- Texture-guided orientation assignment

**Entry point:** `from upxo.pxtal.fm_steel_3d import FMSteelGenerator`

**GUI Application:** Interactive wizard available via `upxo.pxtal.fm_steel_3d.gui_launcher`

**Learn more:** [Use Cases: FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels)

---

## Twinned FCC Microstructure

3D twin-lamella structures are supported via the `pxtal/twinned_simple_3d/` module suite, enabling:

- Spatial-dispersal-aware twin host allocation (MIS algorithm)
- Sigma-3 twin embedding with configurable thickness and density
- Texture-guided orientation assignment via EBSD ODF
- EBSD microstructure import and integration
- Twin artifact removal and cleaning

**Entry point:** `from upxo.pxtal.twinned_simple_3d import TwinnedSimple3DBase`

**GUI Application:** Interactive wizard available via `upxo.pxtal.twinned_simple_3d.gui_launcher`

**Learn more:** [Use Cases: CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu)

---

## Coming Soon

- 3D spatial gradient grain structures
- EBSD-guided hierarchical structure refinement
- Multi-variant twin systems beyond Sigma-3
