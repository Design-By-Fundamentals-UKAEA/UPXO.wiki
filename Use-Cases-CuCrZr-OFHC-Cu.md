# Use Cases: CuCrZr & OFHC-Cu

**CuCrZr** (chromium–zirconium copper) and **OFHC-Cu** (oxygen-free high-conductivity copper) are FCC heat-sink and structural materials used in fusion-relevant components (e.g. plasma-facing / cooling structures). They develop **annealing and deformation twins** (especially Σ3) that affect thermal and mechanical response.

UPXO’s dedicated path for these materials is the **twinned simple 3D** package — not a separate “CuCrZr library”, but a full pipeline aimed at representative **host + twin** RVEs for FE and representativeness studies against EBSD.

---

## What this use case is for

| Need | How UPXO helps |
|---|---|
| Baseline untwinned copper RVE | MC or Voronoi base LGI + orientations |
| Σ3 twin lamellae at controlled hosting fraction / thickness | Host allocation + `TwinGenerator3D` |
| Match EBSD morphology / twin volume fraction / MDF | EBSD import + `RepresentativenessValidator3D` + repgen notebooks |
| CPFEM / continuum FE domain | Voxel Abaqus export (`AbaqusExporter3D`) or conformal tet path |

Package docstring target materials: **OFHC copper, Cu–Cr–Zr** (`upxo.pxtal.twinned_simple_3d`).

---

## Pipeline (API)

Hierarchy: **host grain → primary twin → secondary twin** (2–3 morphological levels).

| Stage | Class | Role |
|---|---|---|
| Base structure | `TwinnedSimple3DBase` | Wrap 3D LGI; morphology; host lists |
| Host allocation | same | `allocate_twin_hosts` or **`allocate_twin_hosts_spatial`** (preferred, non-adjacent / MIS-style) |
| Orientations | `OrientationAssigner3D` | Host / non-host orientation assignment (EBSD-sampled or conflict-aware paths) |
| Twins | `TwinGenerator3D` | `introduce_primary_twins`, `introduce_secondary_twins` |
| Cleaning | `StructureCleaner3D` | Spike removal, lobe splitting (`clean`) |
| Validation | `RepresentativenessValidator3D` | Morphological / crystallographic checks on multi-axis 2D slices |
| Export | `AbaqusExporter3D` | Partitioned Abaqus `.inp` (role/family ELSETs, materials, BC nsets) |

### Minimal shape of a scripted workflow

```python
from upxo.pxtal.twinned_simple_3d import (
    TwinnedSimple3DBase, TwinGenerator3D,
)

# lgi_3d: from MCGS3D (after detect/char) or voxelised Voronoi, etc.
twin_base = TwinnedSimple3DBase(lgi=lgi_3d, voxel_size=1.0, rng_seed=42)
# Or: TwinnedSimple3DBase.from_mcgs(pxt, tslice_key=pxt.m[-1], ...)

twin_base.allocate_twin_hosts_spatial(target_hosting_fraction=0.3, seed=42)

twin_gen = TwinGenerator3D(
    base=twin_base,
    n_lamellae_per_host=2,
    twin_nucleation_site='random_gb',
    meshing_route='conformal',
    rng_seed=42,
)
# introduce_primary_twins(...) needs EBSD-derived twin_thickness and tvf targets
# — see demos; do not invent placeholder physics for production studies.
```

After twins: run `StructureCleaner3D.clean(...)`, optional `RepresentativenessValidator3D`, then:

```python
from upxo.pxtal.twinned_simple_3d.abaqus_exporter_3d import AbaqusExporter3D

exporter = AbaqusExporter3D(
    lgi=lgi_with_twins,
    twin_role=twin_role,
    twin_parent_of=twin_parent_of,
    all_quats=all_quats,
    twinmake=twin_gen,
    voxel_size_um=1.0,
)
exporter.write(out_dir='twinned_fcc_export')
```

Details and file layout: [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO). Generation context: [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation).

---

## Base grain generation (before twins)

| Method | Module / entry | Notes |
|---|---|---|
| Monte Carlo 3D | `mcgs` + `dim=3` dashboard | Physics-based coarsening; pick `tslice` |
| Voronoi 3D | `gtess3d.from_seed_points` / extrusion | Instant convex grains |
| From MC object | `TwinnedSimple3DBase.from_mcgs(pxt, tslice_key, …)` | Ensures morphology / `lgi` ready |

2D MC/Voronoi remain available for slice-level studies; the **twinned_simple_3d** pipeline is **3D**.

---

## EBSD role (important corrections)

- Supported import: **Oxford `.ctf` and `.crc`** via `EBSDReader` (`pip install upxo[ebsd]`).  
- **Not** a first-class path: generic “CIF / HDF5 EBSD” as stated in older wiki text.  
- EBSD is used for: grain maps, orientations / ODF-style sampling, **twin volume fraction** and **thickness** targets, and representativeness (MDF, area distributions).  
- Plotting: `upxo.viz.ebsdviz` and twin `viz_3d.plot_ipf_slice`.

See [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) and [Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation).

---

## Parameters users typically set

There are **no published alloy-calibrated default packs** for CuCrZr vs OFHC-Cu in the repo. Values should come from your EBSD, literature, or lab calibration.

**Base GS**

- Domain size, voxel size, seed / MC parameters (Q, MCS, algorithm, save intervals)

**Hosts**

- `target_hosting_fraction`  
- Spatial vs non-spatial allocation  
- Ranking weights (volume vs neighbourhood — see `TwinnedSimple3DBase`)

**Twins**

- Lamellae per host, nucleation site mode  
- **EBSD-derived** thickness distribution and twin volume fraction (`tvf`) for `introduce_primary_twins`  
- Secondary twin options where used  

**Validation / export**

- Wasserstein / slice pass rates (`RepresentativenessValidator3D`)  
- Voxel size for Abaqus; ELSET / role options (`AbaqusExporter3D`)  
- Interaction/step INP includes remain **stubs** — edit before submitting FE jobs  

---

## Typical workflows

**1 — Untwinned baseline RVE**  
Generate base LGI (MC/Voronoi) → assign orientations → export (VTK/Abaqus) without twin introduction. Use for baseline conductivity / mechanical studies.

**2 — Annealing-twin RVE (synthetic)**  
Base LGI → spatial host allocation → primary (and optional secondary) Σ3 lamellae → clean → export. Use when EBSD twin statistics are available as targets.

**3 — EBSD-guided twin RVE**  
Import EBSD (`.ctf`/`.crc`) → measure hosting fraction / TVF / thickness → generate or select synthetic base → twin pipeline with those targets → validate slices vs EBSD → export.  
Reference notebooks:

| Notebook | Location |
|---|---|
| `twinned_fcc_bas0.ipynb` / `twinned_fcc_bas1.ipynb` | `src/upxo/demos/Twinned3D/` — minimal EBSD-to-Abaqus-export walkthrough (bas1 annotated, `QUICK_DEMO` toggle) |
| `twinned_fcc_int0.ipynb` / `twinned_fcc_int1.ipynb` | `src/upxo/demos/Twinned3D/` — full pipeline with validation diagnostics and named tuning parameters (int1 adds grain-role comparison + scorecard) |
| `twinned_fcc_adv0.ipynb` / `twinned_fcc_adv1.ipynb` | `src/upxo/demos/Twinned3D/` — adv0 exposes further tuning parameters; adv1 adds orientation-mapping optimization and a temporal-slice sweep |
| `repOFHCCu3d_ebsdVf.1.0.ipynb` | `src/upxo/demos/Twinned3D/` — older, non-modular reference — EBSD-measured TVF |
| `repOFHCCu3d_probVf.1.0.ipynb` | `src/upxo/demos/Twinned3D/` — older, non-modular reference — probability-weighted TVF |
| `repgen3mcgs1.ipynb` / `repgen3mcgs2.ipynb` | MC host + repgen |
| `mcgs3d02.ipynb` | `src/upxo/demos/twins/` — MC host + twins |
| Conformal mesh tests | `src/upxo/demos/Twinned3D/confMesh3d_*.ipynb` |

The `twinned_fcc_*` notebooks are built from the `twinned_simple_3d/steps/` automation package (see Source map below) rather than calling the pipeline classes directly; all six use Monte Carlo as the base-structure method (Voronoi / image-import base structures are not covered by them).

Dashboard companion example: `src/upxo/demos/Twinned3D/twinned3d-1.xls`.

---

## Source map

| Path | Role |
|---|---|
| `src/upxo/pxtal/twinned_simple_3d/` | Pipeline API + Abaqus exporter + viz |
| `src/upxo/pxtal/twinned_simple_3d/steps/` | Thin per-stage wrapper functions for scripting/automating the pipeline outside a notebook (14 modules, one per lettered walkthrough "Part": `steps_start`, `steps_ebsd_analysis_1`, `steps_self_repr_1`, `steps_ebsd_analysis_2`, `steps_base_grain_structure_mc`, `steps_repr_assessment_qualification`, `steps_transformations`, `steps_host_allocation`, `steps_pre_twin_validation`, `steps_orientation_assignment`, `steps_twin_generation`, `steps_post_twin_validation`, `steps_distribution_viewer`, `steps_subsetting`, `steps_visualization_export`; plus `steps_temporal_slice_sweep`, an advanced-tier extension run at the end); backs all six `twinned_fcc_*` notebooks and is importable directly (`from upxo.pxtal.twinned_simple_3d.steps import steps_start`) |
| `src/upxo/demos/Twinned3D/` | OFHC-focused end-to-end notebooks |
| `src/upxo/demos/twins/` | Additional twin demos |
| `src/upxo/ggrowth/mcgs.py` | MC base structures |
| `src/upxo/pxtal/vortess3d.py` | Voronoi base structures |
| `src/upxo/interfaces/defdap/ebsd_reader.py` | EBSD import |
| `data/ABQInputFiles/ofhcCu/` | Example Abaqus output root used by exporter defaults |

---

## Status notes

- Twin insertion is constrained by **measured** twin thickness / TVF in the full demos — placeholder numbers are not a substitute for EBSD calibration.  
- Variant ELSETs in Abaqus export may still use **placeholder grouping** for some variant IDs (see exporter docs / workflow notes); do not treat them as fully physics-true Σ3 {111} indices without checking.  
- No separate material-card database for CuCrZr vs OFHC inside UPXO — only microstructure geometry/orientation export.  
- Package paper citation: SoftwareX 34 (2026) 102736 (see [Use Cases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases) overview).
