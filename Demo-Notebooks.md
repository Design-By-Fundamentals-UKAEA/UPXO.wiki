# Demo Notebooks Index

Demo notebooks and scripts live under **`src/upxo/demos/`** in the **git repository**. They are **not** shipped inside the `pip install upxo` wheel — clone the repo to use them.

```bash
git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO.git --depth=1
cd UPXO
# notebooks: src/upxo/demos/<topic>/
```

Recommended first runs are also listed on [Getting Started](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Getting-started). Concepts: [Key Concepts](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Key-Concepts). Problems: [FAQ](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ).

**GitHub browse root:**  
https://github.com/Design-By-Fundamentals-UKAEA/UPXO/tree/main/src/upxo/demos

---

## Start here (priority order)

| Order | Notebook | Path | What you learn |
|---|---|---|---|
| 1 | **gschar1.ipynb** | `gschar/` | MCGS2D end-to-end: dashboard → simulate → detect → morphology → plot |
| 2 | **gschar2.ipynb** | `gschar/` | MCGS3D generation + characterisation (+ 3D viz patterns) |
| 3 | **vtess2d01.ipynb** | `gsgen/` | 2D Voronoi / representative generation |
| 4 | **vtess3d01.ipynb** | `gsgen/` | 3D Voronoi |
| 5 | **fm_steel_3d_bas0.ipynb** | `FMSteel3D/` | FM steel hierarchy end-to-end: MC base GS → PAG clustering → blocks → KS orientations → viz → raw export → Abaqus mesh export |
| 6 | **twinned_fcc_bas0.ipynb** | `Twinned3D/` | Twinned FCC pipeline end-to-end: EBSD analysis → MC base GS → host allocation → twin generation → validation → Abaqus mesh export |
| 7 | **confMesh3d1.ipynb** | `confMesh/` | 3D conformal tet mesh pipeline entry |
| 8 | **viz1.ipynb** / **pole_figure_demo.ipynb** | `viz/` | Maps and pole figures |

Pair many notebooks with a local **`.xls`** in the same folder (e.g. `gschar1.xls`). Use absolute paths if the notebook working directory is not that folder ([FAQ](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ)).

---

## Catalogue by topic

Counts are approximate (`.ipynb` + `.py` under each folder). Prefer notebooks marked as primary references over `untitled*` / `Copy` / backup files.

### Generation and characterisation

| Folder | Focus | Notable entries |
|---|---|---|
| **gschar/** | MC GS + characterisation (primary teaching path) | `gschar1`…`gschar8a`, `gschar3d-*`, `mcgs2d0*`, `mcgs3d0*` |
| **gsgen/** | Generation compact demos | `mcgs2d01`, `mcgs3d01`, `vtess2d01`, `vtess2d06`, `vtess3d01`, `vtess3d02`, `voro3d_01.py` |
| **customGSGen/** | Custom / welded-style GS generation | `custGSGen1`…`5`, `custGSGenWelded*` |
| **gsmodGeneral/** | General GS modification | `mcgs2d05`, `mcgs2d06`, `voids2d1` |
| **make3d/** | 2D stack → 3D helpers | `mk3d-1`, `mk3d-2` |
| **changing_resolution/** / **resMod/** | Resolution change | `chres1` |
| **subGrains/** / **superCells/** | Sub-/super-cell geometry | `vtess2d02`, `vtess2d05`, recursive scripts |

### Representativeness and repgen

| Folder | Focus | Notable entries |
|---|---|---|
| **repassess/** | Representativeness assessment | `repa*`, `repr2d*`, `mcgs_6`, `rep_dev*.py` |
| **repGen/** | Temporal-slice ranking / repgen2d | `repgen2mcgs1`…`6`, `tgs2d.xls` |
| **surrMod/** | Surrogate / batch LFI export demos | `SurrMc2D1` |

### Twins and FM steels

| Folder | Focus | Notable entries |
|---|---|---|
| **Twinned3D/** | OFHC / twin pipeline + conf mesh tests | `twinned_fcc_bas0`/`bas1` (minimal walkthrough), `twinned_fcc_int0`/`int1` (full pipeline with validation/diagnostics), `twinned_fcc_adv0`/`adv1` (extended tuning + mapping optimization/temporal-slice sweep), `repOFHCCu3d_ebsdVf.1.0`, `repOFHCCu3d_probVf.1.0`, `repgen3mcgs*`, `confMesh3d_*`, `twinned3d-1.xls` |
| **twins/** | Twin geometry / MC host demos | `mcgs3d02`, `twin_blocks_0*` |
| **FMSteel3D/** | Hierarchical FM steel | `fm_steel_3d_bas0.ipynb` (concise walkthrough), `fm_steel_3d_bas1.ipynb` (annotated, + Quick-Demo Mode), `block_level_01.ipynb` (older, block-level only) |

Use-case context: [CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu), [FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels).

### Meshing

| Folder | Focus | Notable entries |
|---|---|---|
| **confMesh/** | 2D/3D conformal meshing | **2D (tracked):** `confMesh2d_gmsh`, `confMesh2d_export`, `confMesh2d_mcgs`, `confMesh2d_geometrify`, `confMesh2d_technique_b`, `confMesh2d_compare_techniques`, plus capability notebooks (`tri_vs_quad`, `islands_voids`, `voronoi`, `size_field`, `quadratic`, `quality`, `nsets`). **3D:** `confMesh3d1`…`12`, `cf3ddevB*` |
| **nonConfMesh/** | Non-conformal mesh | `mesh2d02` |

See [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing).

#### 2D conformal (start here)

The supported 2D path is **`confMesh2dGMSH`** / **`gsmesh2d.mesh_gs`** (raw Gmsh). The pygmsh class `confMesh2d` is **deprecated**. Requires `gmsh` (`pip install upxo[mesh]` or `pip install gmsh`).

These notebooks are tracked on branch **`dev`** (they appear on `main` after merge):

| Notebook | Path | What you learn |
|---|---|---|
| **confMesh2d_gmsh.ipynb** | `confMesh/` | Canonical demo: mesh grain polygons, grain-coloured plot, ELSETs/NSETs, Abaqus `.inp`, `from_geometric_pxtal` |
| **confMesh2d_export.ipynb** | `confMesh/` | Visualisation + Abaqus export (`CPS3`/`CPE3`, grain ELSETs, face NSETs) |
| **confMesh2d_mcgs.ipynb** | `confMesh/` | Teaching path: MCGS → polygonise → smooth → `confMesh2dGMSH` → plot/export |
| **confMesh2d_geometrify.ipynb** | `confMesh/` | Geometrification (polygonise + GB smooth) then handoff to `mesh_gs` |
| **confMesh2d_technique_b.ipynb** | `confMesh/` | Technique B (`GrainManifold2D` Voronoi-from-LFI) then `mesh_gs` + plot/export |
| **confMesh2d_compare_techniques.ipynb** | `confMesh/` | Technique A vs Technique B on the same label image: geometry, mesh-quality, timing |

Geometrification concepts (both techniques, island handling): [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification).

#### Editable grain polygons (`geom/`)

| Notebook | What you learn |
|---|---|
| **poly2d01.ipynb** | `Polygon2d` and `NestedPolygon2d`: build, Shapely round trip, edit a shared boundary, holes, Technique A output including an island grain, per-grain scalars |
| **poly2d02.ipynb** | `polygon_collection_from_shapely`: two squares, a triple point, holes and `MultiPolygon` cells, a `GrainManifold2D` structure, editing a shared boundary |
| **poly2d03.ipynb** | `subdivide_segment` and a hand-written boundary-roughening preview |
| **poly2d04.ipynb** | Voronoi tessellation converted to editable grains |
| **poly2d05.ipynb** | Monte Carlo grain structure, Technique B smoothing, conversion, roughening one boundary, cropping to a sub-window |
| **poly2d06.ipynb** | The same Monte Carlo label image through Technique A and Technique B, both as editable grains; a grain with an island and the island it encloses |

Do **not** start at `confMesh2d1.ipynb` — it is local/gitignored scratch and is not in a clean clone. `confMesh2d9.ipynb` and `mesh2d01.ipynb` were removed as redundant.

#### 2D conformal (capabilities)

Thin library-API notebooks. Each plots the mesh and writes an Abaqus `.inp`.

| Notebook | What you learn |
|---|---|
| **confMesh2d_tri_vs_quad.ipynb** | Same polygons: linear triangles vs recombined quads; CPS3 vs CPS4 |
| **confMesh2d_islands_voids.ipynb** | Island grain (inclusion ELSET) vs interior void (hole, no ELSET) |
| **confMesh2d_voronoi.ipynb** | `vtpolyxtal2d` seeds → `from_geometric_pxtal` → mesh (not Technique B) |
| **confMesh2d_size_field.ipynb** | GB vs bulk Threshold field (`mesh_size_gb` / `mesh_size_bulk`) |
| **confMesh2d_quadratic.ipynb** | `mesh_order=2` (6-node tris); native `.msh`/`.vtk`; INP still linear corners |
| **confMesh2d_quality.ipynb** | `validation_report` (counts, missing grains, degenerate, clockwise) |
| **confMesh2d_nsets.ipynb** | Face, GB, and per-grain NSETs; INP writes `NS_LEFT`…`NS_GB` |

GitHub (dev):  
https://github.com/Design-By-Fundamentals-UKAEA/UPXO/tree/dev/src/upxo/demos/confMesh

### Morphology, neighbours, GB, texture

| Folder | Focus | Notable entries |
|---|---|---|
| **gbChar/** / **gbMod/** | GB characterisation / modification | `mcgs_7`, `mcgs2d08`, `gbz1`, `vtess2d04` |
| **neighOps/** / **neigh_analysis/** | Neighbourhood | `neighOps-1`, `using_gsan_1` |
| **mpropCorrAnalysis/** / **mprop_correlation_analysis/** | Morph property correlations | `mprop_corr_*` |
| **texOps/** | FCC rolling texture models | `fccRollModelTEX*` |
| **xphy/** | Orientation / scatter scripts | `xtaloriscatter_*`, `orivis_*` |
| **geom/** | Low-level geo entity demos; editable grain polygons | `pnt*`, `mulpnt*`, `sl2d01`, `poly2d01`…`poly2d06` (see [Editable grain polygons](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification#editable-grain-polygons)) |
| **KAnalysis/** | Network / K analysis | `kgan_*` |

### EBSD, visualisation, other

| Folder | Focus | Notable entries |
|---|---|---|
| **ebsdOps/** | EBSD load/explore; EBSD → smoothed mesh → Abaqus | `ebsd_load_and_explore`, `ebsd_to_abaqus_2d` (Technique A geometrification, grain-averaged Bunge-Euler materials — see [EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D)) |
| **viz/** | Visualisation | `viz1`, `mcgs3d03`, `pole_figure_demo` |
| **export/** | Export experiments | scripts |
| **featTracking/** | Feature tracking | `ftrack1` |
| **algassess/** | Algorithm assessment | `mc2d1`, sheets/plots |
| **mcsim/** | Low-level Potts experiments | `potts0*` |
| **profiling/** | Performance | `profiling-00*` |
| **spatialGradients/** | Experimental spatial T gradients | scripts (not polished public API) |
| **dataStructures/** | Data structure notes | `grain_2d_1` |
| **numpy_tutorials/** | Numpy helpers | `np1` |
| **shapePacking/** | Ellipse packing | `ellipse_packiing.py` |
| **gscont/** | GS containers | `mcgs2dcont1` |
| **sfMapping/** | State/field mapping | `mcgs2d03` |
| **gmod/** | Slicers / modifiers | `slicer_0*` |

Empty or thin folders (`cleaning/`, `gsops/`) may be placeholders — ignore unless you have a local reason to dig in.

---

## How this maps to wiki capability pages

| Wiki page | Demo folders to open first |
|---|---|
| [2D Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) | `gschar/`, `gsgen/` |
| [3D Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation) | `gschar/`, `gsgen/`, `Twinned3D/`, `FMSteel3D/` |
| [Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) | `gschar/`, `mpropCorrAnalysis/`, `neighOps/` |
| [GB Operations](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Boundary-Operations) | `gbChar/`, `gbMod/` |
| [Representativeness](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment) | `repassess/`, `repGen/`, `Twinned3D/` |
| [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing) | `confMesh/`, `nonConfMesh/` |
| [Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation) | `viz/`, `texOps/` |
| [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) | `ebsdOps/`, `export/`, CTF export snippets in confMesh demos |

---

## Scripts outside `demos/`

Additional runnable examples may exist under `src/upxo/scripts/` and `src/upxo/tutorials/` in a full clone (some trees are development-oriented or gitignored in packaging). Prefer **`demos/`** for teaching paths.

---

## Tips

1. Install UPXO into the **same** kernel as the notebook (`pip install upxo` or `pip install -e .`).  
2. Use **Python ≥ 3.13**.  
3. Copy dashboards from `src/upxo/interfaces/user_inputs/` or the notebook folder; avoid broken relative paths.  
4. Skip files named `*Copy*`, `*BU*`, `untitled*` unless you are archaeology-debugging.  
5. Large `confMesh/` and `cf3ddevB*` sets are iterative development notebooks. For **2D conformal** start at **`confMesh2d_gmsh.ipynb`** (MCGS teaching: `confMesh2d_mcgs.ipynb`); for **3D** start at **`confMesh3d1.ipynb`**. Do not use `confMesh2d1.ipynb` (gitignored local scratch).
