# Use Cases: Ferritic–Martensitic (FM) Steels

**Ferritic–martensitic steels** (e.g. **Eurofer97**, **F82H**, **T91** class) are reduced-activation structural candidates for fusion and fission components. Their microstructures are **hierarchical**: prior austenite grains (PAGs) → packets → blocks → laths/sub-blocks, with **Kurdjumov–Sachs (KS)** orientation relationships and optional **retained austenite**.

UPXO implements this hierarchy in **`upxo.pxtal.fm_steel_3d`**: a chainable 3D pipeline from a labelled grain image (LFI), plus a multi-page GUI and Abaqus mesh export.

There is **no** class named `FMSteelGenerator`. Start from **`FMSteel3DBase`**.

---

## What this use case is for

| Need | How UPXO helps |
|---|---|
| Synthetic hierarchical martensite RVE | PAG → block → (sub-block) chain with KS orientations |
| Retained austenite at PAG scale | Phase IDs: martensite vs retained austenite |
| FE mesh with hierarchy ELSETs | `MeshExporter3D` (C3D8/C3D4/C3D20/C3D10) |
| Interactive parameter exploration | FM Steel 3D GUI (Voronoi/MC base, PAG technique, mesh, ensembles) |
| Visual checks | IPF / PAG maps, block morphology, pole figures |

---

## Pipeline (API)

Each stage returns a **new** object (chain), not silent in-place mutation of the previous type.

| Stage | Class | Adds |
|---|---|---|
| 1 | `FMSteel3DBase` | LFI + physical size, neighbours, optional small-grain cleanup |
| 2 | `FMSteel3DWithPAGs` | PAG clustering; PAG orientations; retained-austenite selection |
| 3 | `FMSteel3DWithBlocks` | Martensitic **blocks** (slab slicing on habit geometry) |
| 4 | `FMSteel3DWithOrientations` | **KS** block orientations + hierarchy stats / viz entry points |
| 5 | `FMSteel3DWithSubBlocks` | **Sub-blocks / laths** + intra-block orientation scatter |

Workers: `BlockGenerator3D`, `SubBlockGenerator3D`, `OrientationAssigner3D`, `MeshExporter3D`.  
Viz workers: `GrainStructureViz3D`, `OrientationViz3D`, `DataViz3D`.

### Phases

| Phase ID | Name | Geometry | Orientation |
|---|---|---|---|
| `2` | Martensite (`PHASE_MARTENSITE`) | Full PAG → packet → block (→ sub-block) | BCC, KS-derived from parent PAG FCC |
| `1` | Retained austenite (`PHASE_RETAINED_AUSTENITE`) | **Whole PAG only** (no packets/blocks/laths) | FCC = PAG orientation |

Defined in `fm_steel_3d/phases_3d.py`. Other phases (delta-ferrite, bainite, …) are **out of scope** until a dedicated path is added.

### Hierarchy geometry (conceptual)

1. **Base grains** — LFI from Monte Carlo or Voronoi (or any 3D label field).  
2. **PAGs** — cluster base grains (BFS / technique levers in GUI); assign PAG orientations (random / texture / fixed).  
3. **Packets** — up to **4** packets per PAG from crystallographic **{111}γ** habit planes (not arbitrary cuts).  
4. **Blocks** — slab-slicing along habit normals; thickness from a user range; **24 KS variants** grouped **6 per packet**; selection random-per-block (adjacency-aware options) or custom.  
5. **Sub-blocks** — finer slabs within blocks; small orientation scatter about the parent block KS variant.

Slab algorithm (blocks and sub-blocks): project voxels onto the slicing normal → random slab thicknesses in range → connected components per slab.

### Minimal API example

```python
import numpy as np
from upxo.pxtal.fm_steel_3d import FMSteel3DBase, MeshExporter3D

# lfi: 3D labelled grain image from MCGS3D / Voronoi / other
fm = FMSteel3DBase.from_lfi(
    lfi,
    physical_dimensions=(100.0, 100.0, 100.0),
    voxel_size=1.0,
    connectivity=6,           # 6 / 18 / 26
    min_grain_nvoxels=-1,     # >=0 enables cleanup
    random_seed=42,
)

fm_pag = fm.generate_pag_clusters(
    pag_size_distribution={'sizes': [3, 4, 6], 'probs': [0.25, 0.5, 0.25]},
    pag_grain_fraction=0.8,
    random_seed=42,
)
fm_pag.assign_pag_orientations(pag_ori_mode='random', random_seed=42)

fm_blk = fm_pag.generate_blocks(
    block_thickness_range=(2.0, 5.0), random_seed=42
)
fm_ori = fm_blk.assign_orientations(
    ks_variant_selection='random_per_block', random_seed=42
)
# Optional laths:
# fm_sub = fm_ori.generate_subblocks(
#     subblock_thickness_range=(0.5, 1.5), random_seed=42
# )

fm_ori.visualize_block_ipf_map()
fm_ori.plot_pag_map_pyvista()

exporter = MeshExporter3D(verbosity=1)
exporter.export_c3d8(fm_ori, folder_name='fm_steel_export')
```

Full generation context: [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation). Export layout: [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO).

---

## Base grain generation

The hierarchical pipeline **does not invent** the first grain map; you supply an LFI.

| Method | Entry | Notes |
|---|---|---|
| Monte Carlo 3D | `mcgs` + dashboard `dim=3` | Algorithms 300a / 300b / 301 / 302 |
| Voronoi 3D | `gtess3d` | Seeds / lattices / extrusion ensembles |
| GUI | Voronoi and MC pages in FM wizard | Includes cleaning page before PAG stage |

2D MC/Voronoi can feed related studies, but **`fm_steel_3d` is 3D**.

---

## Parameters users typically set

There are **no published Eurofer97 / F82H / T91 calibrated presets** in the package. Users supply targets from EBSD, literature, or lab calibration.

| Area | Examples |
|---|---|
| Domain | Physical Lx,Ly,Lz; voxel size; NX,NY,NZ |
| Base GS | MC: Q, MCS, kT, algorithm; Voronoi: seed count, spacing, connectivity |
| PAG | Size distribution (grains per PAG), grain fraction clustered, technique/lever, max packets (≤4 crystallographically) |
| Retained austenite | Target fraction of PAGs left untransformed |
| PAG texture | Random / component texture / fixed; optional HAGB constraints between PAGs |
| Blocks | Thickness range (µm), connectivity, KS variant mode |
| Sub-blocks | Thickness range, thin-block handling, orientation scatter (°) |
| Mesh | Element type C3D8/4/20/10; voxel-count limits (`assets/mesh_limits.json`) |

GUI **advisories** check whether requested block/sub-block thicknesses are plausible for the actual grain sizes before committing to expensive generation.

---

## GUI application

**Windows (recommended):** double-click  
`guiLaunchers/Launch_FM_Steel_GUI.bat`  
in a clone of the repository (finds a Python with `upxo` installed). See [GUI Applications](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GUI-Applications).

**Python API:**

```python
from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui
launch_gui()
# equivalent: from upxo.pxtal.fm_steel_3d.gui import launch_gui
```

Conceptual page flow (modules under `fm_steel_3d/gui/`):

| Area | Content |
|---|---|
| Welcome / global config | Output folders, session paths |
| Reference data | Optional statistical / ref configuration |
| Base grains | Method selection; Voronoi; MC; grid; generate; **clean** |
| PAG | Advisor, technique/lever, clustering (retained austenite) |
| Hierarchy | Block generation; sub-block generation |
| Viz | Visualization settings; pole figures (per hierarchy level) |
| Mesh | Mesh generation; element sets |
| Ensemble | Multi-instance seed configuration |
| Completion | Finish / close |

Supports centralized output directories and ensemble seed configs for multi-RVE studies.

---

## Demo and data

| Resource | Location |
|---|---|
| Reference notebook | `src/upxo/demos/FMSteel3D/block_level_01.ipynb` |
| Example Abaqus trees | `data/ABQInputFiles/fm_steel_blk*/`, `data/FmSteels/` |
| Morphology distribution tables | `data/distributions/fm_steel_*` |
| Session JSON examples | `data/sessions/FM Steels/`, `data/FmSteels/.../sessions/` |

---

## Typical workflows

**1 — Hierarchical RVE for structural FE**  
Generate base LGI → PAG clusters + orientations → blocks + KS → optional sub-blocks → `MeshExporter3D` → edit stub step/interaction files → Abaqus.

**2 — Retained-austenite sensitivity**  
Same chain with varying retained-austenite PAG fraction; compare hierarchy statistics and mesh phase ELSETs.

**3 — Interactive design**  
FM GUI from domain setup through mesh; use pole-figure and viz pages to check KS consistency before export.

**4 — Ensemble of RVEs**  
GUI ensemble seed config / multi-instance base generation for statistical FE campaigns (see also multi-instance Voronoi under general 3D generation).

---

## Source map

| Path | Role |
|---|---|
| `src/upxo/pxtal/fm_steel_3d/` | Pipeline, phases, mesh export, viz, GUI |
| `src/upxo/pxtal/fm_steel_3d/phases_3d.py` | Phase IDs |
| `src/upxo/demos/FMSteel3D/` | Notebooks |
| `src/upxo/ggrowth/mcgs.py` | MC base LGI |
| `src/upxo/pxtal/vortess3d.py` | Voronoi base LGI |
| `tests/fm_steel_3d/` | Backend / PAG / GUI tests |

---

## Status notes

- Package version string in module: **`0.0.1-alpha`** — API is usable and tested, but treat as evolving.  
- **`MeshExporter3D`** is implemented (not merely deferred): `export_c3d8` / `c3d4` / `c3d20` / `c3d10`. Interaction and step INP files are **stubs** with warnings.  
- **EBSD-driven hierarchical refinement** (building PAG/block structure *from* experimental maps end-to-end) is **not** a complete first-class path comparable to the twin OFHC EBSD notebooks; base LFI + synthetic hierarchy is the supported route. Generic EBSD import still works via `EBSDReader` for characterisation targets.  
- No alloy-specific material cards for Eurofer/F82H/T91 inside UPXO — geometry and orientation export only.  
- Cite the UPXO SoftwareX paper (see [Use Cases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases)); no separate FM-steel validation paper is referenced in-repo yet.
