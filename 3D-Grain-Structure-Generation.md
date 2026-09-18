# 3D Grain Structure Generation

UPXO generates 3D polycrystalline grain structures by four main routes:

1. **Monte Carlo grain growth (MCGS3D)** — Potts model on a voxel lattice  
2. **Voronoi tessellation (VTGS3D)** — seed-based geometric partition  
3. **Hierarchical FM steel** — PAG → packet/block → sub-block (lath) pipeline  
4. **Twinned FCC** — host allocation + Σ3 twin lamellae (Cu / CuCrZr / OFHC-Cu)

MCGS and Voronoi produce a **base** labelled grain image (LGI/LFI). The FM-steel and twinned pipelines **start from** such a base structure (or from an EBSD-derived label field) and add hierarchy, crystallography, or twins.

There is no separate “3D-only” Monte Carlo class: the same `mcgs` class used in 2D runs 3D when the Excel dashboard sets `dim = 3`. For 2D, see [2D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation).

---

## Monte Carlo Grain Structure (MCGS3D)

### What it does

MCGS3D is the 3D Potts model: each voxel holds a spin (orientation index). Spins flip under a Boltzmann criterion that favours fewer unlike-spin neighbours, so grains coarsen over Monte Carlo steps (MCS). Saved MCS values are **time slices** (`tslice` / keys in `pxt.m`). After `detect_grains()`, each slice is an `mcgs3_grain_structure` with a 3D labelled grain image `lgi`.

### Entry point and pipeline

```python
from upxo.ggrowth.mcgs import mcgs

# dim=3 must be set in the dashboard (not by choosing a different class)
pxt = mcgs(input_dashboard='path/to/demo_3d_01.xls')
pxt.simulate()
pxt.detect_grains()

tslice = pxt.m[-1]
gs = pxt.gs[tslice]          # mcgs3_grain_structure
lgi_3d = gs.lgi              # 3D integer array of grain IDs
print(lgi_3d.shape, gs.n)
```

Optional constructor flags match 2D: `study`, `input_dashboard`, non-locality flags, aspect-ratio bias (`AR_factor` / `AR_GrainAxis`), `display_messages`.  
`simulate()` accepts `rsfso`, `user_LIWM` / `LIWM` (default 3×3×3 ones in 3D), and `verbose`.

Slice visualisation (quick check without PyVista):

```python
import matplotlib.pyplot as plt
mid_z = lgi_3d.shape[2] // 2
plt.imshow(lgi_3d[:, :, mid_z], cmap='tab20')
plt.title(f'MCGS3D — Z={mid_z}, n={gs.n}')
plt.show()
```

### Excel dashboards (3D)

Dashboards are loaded by `upxo.interfaces.user_inputs.gather_user_inputs.load_uidata`. 3D examples under `src/upxo/interfaces/user_inputs/`:

| File | Typical use |
|---|---|
| `demo_3d_01.xls` … `demo_3d_05.xls` | General 3D demos |
| `demo_3d_06_20x20x20Q10M100.xls` | Small test domain |
| `demo_3d_06_100x100x100Q16M100.xls` | Larger domain |
| `gschar2.xls` (with notebook) | Characterisation entry path |
| `demo3d1.xls` (under `demos/gsgen/`) | Generation notebook companion |

Key knobs: full 3D grid (`xmin…zinc`, `dim=3`), Q / state count, MCS and save intervals, Boltzmann / temperature settings, and **`mcalg`** for the 3D kernel.

### 3D algorithms (`algorithms/`)

`simulate()` → `start_algo3d_without_hops` dispatches on `uisim.mcalg`:

| `mcalg` | Module | Notes |
|---|---|---|
| `300a` | `upxo.algorithms.alg300a` | 3D MC iterations (variant a) |
| `300b` | `upxo.algorithms.alg300b` | 3D MC iterations (variant b) |
| `301.0` | `upxo.algorithms.alg301` | ALG-301 |
| `302.0` | `upxo.algorithms.alg302` | ALG-302 (uses `rsfso`) |

2D kernels (`200` / `201` / `202`) are not used on this path. Multi-algorithm “hops” may be parsed from the dashboard into `algo_hops`, but the simulation sets `algo_hop = False` and only **`start_algo3d_without_hops` is defined** — multi-hop 3D switching is not a supported path.

### After simulation: `mcgs3_grain_structure`

Class: `upxo.pxtal.mcgs3_temporal_slice.mcgs3_grain_structure`.

Useful capabilities (see module docstring and demos):

- `lgi`, `n`, state field `s`  
- `char_morphology_of_grains` — 3D morphology, voxel locations, spatial bounds  
- `char_lgi_slice_morpho` — morphology of a 2D cut through `lgi`  
- Neighbours, ellipsoid fits, cleaning (`clean_gs_GMD_by_source_erosion_v*`)  
- `export_vtk3d`, PyVista grid helpers, subdomain extraction  
- Twin-host helpers used by the FCC pipeline  

Recommended characterisation notebook: **`src/upxo/demos/gschar/gschar2.ipynb`**.

### Demo notebooks (MCGS3D)

| Notebook | Location | Role |
|---|---|---|
| **gschar2.ipynb** | `src/upxo/demos/gschar/` | **Recommended start** — 3D MC + char + viz |
| gschar3d-1 / gschar3d-sssr-01 | `src/upxo/demos/gschar/` | 3D characterisation / surface–subsurface |
| mcgs3d01.ipynb | `src/upxo/demos/gsgen/` | Compact generation |
| mcgs3d04 / mcgs3d05 | `src/upxo/demos/gschar/` | Further 3D MC workflows |

### Related: 2D stack → 3D voxels

`upxo.ggrowth.make3d.voxel_from_pixel` rebuilds a 3D state / LFI stack from 2D slice stacks for visualisation (PyVista). It is **not** the primary MCGS3D generator; full 3D Potts uses `mcgs` with `dim=3`.

### Representativeness of MC time slices (3D)

`upxo.repgen.repgen3dmcgs.repgen3d` ranks 3D MC temporal slices against a reference (same role as `repgen2d` in 2D). See [Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment).

---

## Voronoi Tessellation (VTGS3D)

### What it does

VTGS3D places seed points in a 3D box and builds a Voronoi polycrystal. Primary implementation class: **`gtess3d`** in `upxo.pxtal.vortess3d` — there is **no** class named `Voronoi3D`.

Bounds must be shape **`(3, 2)`**: `[[xmin, xmax], [ymin, ymax], [zmin, zmax]]`. A flat 6-tuple raises `ValueError`.

### Primary construction from seed coordinates

```python
import numpy as np
from upxo.pxtal.vortess3d import gtess3d

np.random.seed(42)
seed_points = np.random.uniform(0, 100, size=(50, 3))
bounds = [[0, 100], [0, 100], [0, 100]]

vor3d = gtess3d.from_seed_points(seed_points, bounds=bounds)

# Instance 1 (multi-instance ensembles are supported by other constructors)
print(vor3d.tprop[1]['ncells'])
print(vor3d.bounds['bbox'])
print(vor3d.sp['coords'][0].shape)
```

Periodic flags on selected axes:

```python
vor3d_p = gtess3d.from_seed_points(
    seed_points, bounds=bounds, periodic=(True, True, False)
)
```

`from_seed_points` accepts raw `(N, 3)` arrays or an `MPoint3d`; raw arrays are wrapped via `MPoint3d.from_custom_seeds` and then `from_mpoint3d` (PyVista-backed seed structure, optional Delaunay).

### Constructors

| Constructor | Role |
|---|---|
| `gtess3d.from_seed_points(seed_points, **kwargs)` | Convenience over `from_mpoint3d` |
| `gtess3d.from_mpoint3d(seed_points, bounds=..., periodic=..., …)` | Canonical path from `MPoint3d` |
| `gtess3d.from_seed_point_extrusion(...)` | Multi-instance generation with extrusion-based PDS/dart sampling and optional `repr_prop` on **mean grain volume** |
| `gtess3d.from_regular_lattice(...)` | Structured lattices: `sc`, `fcc`, `bcc`, `hcp`, `dc` |
| `gtess3d.from_seed_point_random(...)` | Random seeds + representativeness loop (implementation is incomplete / unfinished in source — prefer `from_seed_points` or extrusion) |

Important `from_mpoint3d` kwargs: `bounds` `(3,2)`, `periodic` (bool or length-3), `block_size`, `phid`, `metadata`, `make_delaunay`, `alpha`.

Important `from_seed_point_extrusion` knobs: `xbound`/`ybound`/`zbound`, `nsp`, `n_instances`, `gr_tech` (`pds` / `random`), `smp_tech` (`bridson1` / …), `char_length`, `repr_prop` (volume mean ± dev), `periodic`, iteration controls (`ntrials`, `k_char_length_inc/dec`).

### Hierarchy levels (feature naming)

`gtess3d` documents hierarchical **gslevels** for features layered on a base Voronoi structure, e.g. `base`, `tw` (twins), `pap` / `pap.bl` / … (prior-austenite packet hierarchy), `base.bz`, `base.ppt`. Full hierarchical **generation** for steels and twins is implemented in the dedicated packages below; `gtess3d` is the geometric base / multi-feature container.

### Demo notebooks (VTGS3D)

| Notebook / script | Location |
|---|---|
| vtess3d01.ipynb, vtess3d02.ipynb | `src/upxo/demos/gsgen/` |
| voro3d_01.py | `src/upxo/demos/gsgen/` |

---

## Hierarchical microstructures: Ferritic–Martensitic steels

Package: `upxo.pxtal.fm_steel_3d`  
**There is no class named `FMSteelGenerator`.** The public pipeline is a **chain of types**; each stage returns a **new** object (not in-place mutation).

### Pipeline chain

| Stage | Class | What it adds |
|---|---|---|
| 1 | `FMSteel3DBase` | Base LFI + physical size, neighbours, optional small-grain cleanup |
| 2 | `FMSteel3DWithPAGs` | Prior-austenite grain (PAG) clustering |
| 3 | `FMSteel3DWithBlocks` | Martensitic blocks (slab-slicing) |
| 4 | `FMSteel3DWithOrientations` | Kurdjumov–Sachs (KS) orientations |
| 5 | `FMSteel3DWithSubBlocks` | Sub-blocks / laths + orientation scatter |

Workers: `BlockGenerator3D`, `SubBlockGenerator3D`, `OrientationAssigner3D`, `MeshExporter3D`.  
Viz: `GrainStructureViz3D`, `OrientationViz3D`, `DataViz3D`.

### Minimal API example

```python
import numpy as np
from upxo.pxtal.fm_steel_3d import FMSteel3DBase

# lfi: 3D labelled grain image from MCGS3D, Voronoi, or another generator
fm = FMSteel3DBase.from_lfi(
    lfi,
    physical_dimensions=(100.0, 100.0, 100.0),
    voxel_size=1.0,
    connectivity=6,          # 6 / 18 / 26
    min_grain_nvoxels=-1,    # >=0 enables small-grain cleanup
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
# optional:
# fm_sub = fm_ori.generate_subblocks(
#     subblock_thickness_range=(0.5, 1.5), random_seed=42
# )

print(fm_ori.n_grains, fm_ori.n_blocks)
fm_ori.visualize_block_ipf_map()
fm_ori.plot_pag_map_pyvista()
```

Crystallography and phase modelling (packets on {111} habit planes, KS variants, retained austenite) are described in detail on [Use Cases: FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels).

### Demo

- `src/upxo/demos/FMSteel3D/fm_steel_3d_bas0.ipynb` — full pipeline walkthrough: MC base GS → PAG clustering → blocks → KS orientations → visualization → raw export → Abaqus mesh export → ensemble seed config
- `src/upxo/demos/FMSteel3D/fm_steel_3d_bas1.ipynb` — same span, annotated, with a Quick-Demo Mode toggle for a faster first pass
- `src/upxo/demos/FMSteel3D/block_level_01.ipynb` — older reference, stops at Block Generation

---

## Twinned FCC microstructures

Package: `upxo.pxtal.twinned_simple_3d`  
Public API:

| Class | Role |
|---|---|
| `TwinnedSimple3DBase` | Wrap 3D LGI; morphology; twin-host allocation |
| `TwinGenerator3D` | Primary / secondary Σ3 twin introduction |
| `OrientationAssigner3D` | Conflict-free / EBSD-sampled orientations |
| `StructureCleaner3D` | Spike removal and lobe splitting |
| `RepresentativenessValidator3D` | Morphological / crystallographic slice validation |

### Host structure and host allocation

```python
from upxo.pxtal.twinned_simple_3d import TwinnedSimple3DBase, TwinGenerator3D

# From an existing 3D labelled grain image
twin_base = TwinnedSimple3DBase(lgi=lgi_3d, voxel_size=1.0, rng_seed=42)

# Or from a completed mcgs run (characterises morphology if lgi missing):
# twin_base = TwinnedSimple3DBase.from_mcgs(pxt, tslice_key=pxt.m[-1], rng_seed=42)

# Spatial-dispersal-aware hosts (MIS-style; preferred for non-adjacent hosts)
twin_base.allocate_twin_hosts_spatial(
    target_hosting_fraction=0.3, seed=42
)
# Alternative: twin_base.allocate_twin_hosts(...)

twin_gen = TwinGenerator3D(
    base=twin_base,
    n_lamellae_per_host=2,
    twin_nucleation_site='random_gb',
    meshing_route='conformal',
    rng_seed=42,
)
```

Full twin insertion (`TwinGenerator3D.introduce_primary_twins(...)`) needs **EBSD-derived** twin thickness and twin volume fraction targets (`twin_thickness`, `tvf`), not arbitrary placeholders. After twins: `StructureCleaner3D.clean(...)`, then optional `RepresentativenessValidator3D`.

### Steps automation package

`src/upxo/pxtal/twinned_simple_3d/steps/` holds one thin wrapper module per pipeline stage (14 modules — `steps_start`, `steps_ebsd_analysis_1`, `steps_self_repr_1`, `steps_ebsd_analysis_2`, `steps_base_grain_structure_mc`, `steps_repr_assessment_qualification`, `steps_transformations`, `steps_host_allocation`, `steps_pre_twin_validation`, `steps_orientation_assignment`, `steps_twin_generation`, `steps_post_twin_validation`, `steps_distribution_viewer`, `steps_subsetting`, `steps_visualization_export`, plus `steps_temporal_slice_sweep` as an advanced-tier extension run at the end), mirroring the lettered "Parts" (A–O) of the Twinned FCC walkthrough notebooks. Each module exposes plain functions (e.g. `steps_start.open_pipeline_report`, `steps_host_allocation.allocate_hosts`, `steps_twin_generation.generate_twins`) that call the same `twinned_simple_3d` classes described above, for scripting/automating the pipeline outside a notebook. Importable directly: `from upxo.pxtal.twinned_simple_3d.steps import steps_start`. Backs all six `twinned_fcc_*` demo notebooks below.

### Demos

| Notebook | Location | Focus |
|---|---|---|
| twinned_fcc_bas0.ipynb | `src/upxo/demos/Twinned3D/` | Minimal walkthrough: full pipeline (EBSD → mesh export), reduced plotting |
| twinned_fcc_bas1.ipynb | `src/upxo/demos/Twinned3D/` | Same scope as bas0, annotated with per-stage purpose notes and a `QUICK_DEMO` toggle |
| twinned_fcc_int0.ipynb | `src/upxo/demos/Twinned3D/` | Full pipeline with validation diagnostics, result plots, host-allocation/twin-generation parameters as named variables |
| twinned_fcc_int1.ipynb | `src/upxo/demos/Twinned3D/` | int0 plus grain-role property comparison (stratified by non-hosting/host/twin) and a results scorecard |
| twinned_fcc_adv0.ipynb | `src/upxo/demos/Twinned3D/` | int1 plus extended tuning parameters (twin-thickness measurement, temporal-slice ranking tolerances, validation acceptance thresholds) |
| twinned_fcc_adv1.ipynb | `src/upxo/demos/Twinned3D/` | adv0 plus orientation-assignment mapping optimization (best-of-N against an EBSD pole-figure reference) and a concluding temporal-slice sweep |
| repOFHCCu3d_ebsdVf.1.0.ipynb | `src/upxo/demos/Twinned3D/` | Older, non-modular reference — EBSD-measured twin volume fraction |
| repOFHCCu3d_probVf.1.0.ipynb | `src/upxo/demos/Twinned3D/` | Older, non-modular reference — probability-weighted TVF |
| repgen3mcgs1 / repgen3mcgs2 | `src/upxo/demos/Twinned3D/` | MC host + repgen workflows |
| mcgs3d02 (twins) | `src/upxo/demos/twins/` | MC-grown host + twins |

Monte Carlo is the base-structure method covered by the `twinned_fcc_*` notebooks; the Voronoi and image-import base-structure paths are not covered there.

Material context: [Use Cases: CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu).

---

## Choosing a 3D path

| Need | Start with |
|---|---|
| Equiaxed growth kinetics / time series | **MCGS3D** (`mcgs`, `dim=3`) |
| Instant convex grains / ensembles / lattices | **VTGS3D** (`gtess3d`) |
| Eurofer / F82H-style hierarchy | Base GS → **`FMSteel3DBase` chain** |
| Annealing twins in Cu-family FCC | Base GS → **`TwinnedSimple3DBase`** |
| Match EBSD morphology / MDF | Base + [Representativeness](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment) + EBSD notebooks |

Typical coupling:

```text
MCGS3D or VTGS3D  →  LGI
        ├─→ FMSteel3DBase.from_lfi(...)
        └─→ TwinnedSimple3DBase(lgi=...) / from_mcgs(...)
```

---

## Downstream of a 3D structure

1. **Characterise** — morphology, neighbours, intercepts ([Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation))  
2. **Clean / edit** — GMD erosion, small-grain merge, grid ops  
3. **Assess representativeness** — `repgen3d`, `repqual`, twin validator  
4. **Mesh** — voxel-interface tets in `upxo.meshing.gbconformant.d3v2p0` ([GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D)); SurfaceNets path remains `upxo.meshing.confMesh3d` ([Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing))  
5. **Export** — Abaqus exporters in FM / twin packages; other I/O ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO))  
6. **Visualise** — PyVista / matplotlib ([Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation))  

Annotated scripts: Sphinx **Workflows** — https://design-by-fundamentals-ukaea.github.io/UPXO/workflows.html (Parts 2–4).

---

## Source map (3D generation)

| Path | Role |
|---|---|
| `src/upxo/ggrowth/mcgs.py` | Shared `mcgs`; 3D dispatch and algorithms |
| `src/upxo/algorithms/alg300a.py` … `alg302.py` | Active 3D Potts kernels |
| `src/upxo/pxtal/mcgs3_temporal_slice.py` | `mcgs3_grain_structure` |
| `src/upxo/pxtal/vortess3d.py` | `gtess3d` |
| `src/upxo/pxtal/fm_steel_3d/` | Hierarchical FM steel |
| `src/upxo/pxtal/twinned_simple_3d/` | Twinned FCC |
| `src/upxo/pxtal/twinned_simple_3d/steps/` | Per-stage wrapper functions backing the `twinned_fcc_*` notebooks (see Twinned FCC section above) |
| `src/upxo/ggrowth/make3d.py` | 2D-stack → voxel volume helper |
| `src/upxo/interfaces/user_inputs/demo_3d_*.xls` | 3D MC dashboards |
| `src/upxo/demos/gschar/`, `gsgen/`, `FMSteel3D/`, `Twinned3D/` | Runnable demos |
| `src/upxo/repgen/repgen3dmcgs.py` | Rank 3D MC slices vs reference |

---

## Status notes (verified against current source)

- **Entry class for FM steels** is `FMSteel3DBase` (chain), not `FMSteelGenerator` (that name does not exist).  
- **VTGS3D class** is `gtess3d`, not `Voronoi3D`.  
- **3D algorithm hops** are not implemented as a usable path (`start_algo3d_with_hops` is called only if `algo_hop` is true, which the current `simulate()` path does not enable; only `start_algo3d_without_hops` exists).  
- **`gtess3d.from_seed_point_random`** looks incomplete in source; use `from_seed_points` / `from_mpoint3d` / `from_seed_point_extrusion`.  
- **Spatial temperature-gradient** scripts under `demos/spatialGradients/` are experimental, not a polished public 3D API.  
- Twin physics steps require **real EBSD-derived** thickness/TVF targets for a faithful pipeline — see the Twinned3D notebooks rather than inventing numbers.  
- Old wiki “Coming soon” items (spatial gradients, multi-variant twins beyond Σ3, EBSD-guided hierarchical refinement) are **not** polished first-class APIs; prefer the four routes documented above.
