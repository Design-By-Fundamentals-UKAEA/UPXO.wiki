# Visualisation

UPXO visualisation is split across **`upxo.viz`** (general grain maps, distributions, EBSD, meshes, pole figures) and **pipeline-specific** helpers inside `fm_steel_3d` and `twinned_simple_3d`. Most day-to-day plots use **matplotlib**; interactive **3D** uses **PyVista** (a core dependency via `pyvista[jupyter]`). Optional **`pip install upxo[viz]`** only adds **Plotly** — it is not required for the paths below.

Import pattern used throughout the codebase:

```python
from upxo.viz import gsviz
import upxo.viz.ebsdviz as ebsdviz
from upxo.viz.vizDistr import DistrViz
from upxo.viz.xphy.pole_figure import PoleFigure, plot_pole_figure_from_3d
```

---

## Quick start

### 2D labelled grain map

After MCGS2D `detect_grains()` (or any 2D LFI/LGI):

```python
from upxo.viz.gsviz import see_map
import matplotlib.pyplot as plt

# gs.lgi from mcgs2_grain_structure, or any 2D int label array
see_map(gs.lgi, cmap='tab20', title=f'n={gs.n}', preset='quick')

# Or plain matplotlib
plt.imshow(gs.lgi, cmap='tab20')
plt.colorbar(label='Grain ID')
plt.show()
```

`see_map` supports style presets: `publication`, `presentation`, `quick`, `minimal` (see `PLOT_PRESETS` in `gsviz.py`). Pass `show=False` to keep customising the returned `Axes`.

### 3D volume (PyVista)

```python
from upxo.viz import gsviz

pvgrid = gsviz.make_pvgrid(lgi_3d, scalar_name='lgi', spacing=(1, 1, 1))
gsviz.plot_pvgrid(
    pvgrid, scalar_name='lgi', show_edges=False,
    cmap='nipy_spectral', title='3D grain structure',
)
pvgrid.save('microstructure.vti')  # ParaView / external tools
```

Related helpers: `make_pvgrid_2d`, `grain_viewer(lfi)` (slider over individual grain IDs), `view_selected_grain_boundary_voxels`, `viz_clip_plane`, `viz_mesh_slice`, `viz_mesh_slice_ortho`, and thin wrappers `view_grains` / `see_clip_plane` / `see_mesh_slice*`. Dispatch by type: `vox2geom_plots(plotType, **kwargs)` with `plotType` 1–5.

---

## Module map (`src/upxo/viz/`)

| Module | Role |
|---|---|
| `gsviz.py` | 2D maps, geometric multipolygons, PyVista grids/viewers, clip/slice |
| `gbviz.py` | Grain-boundary segment images and junction-point overlays |
| `meshviz.py` | 2D FE mesh drawings (nodes, tri/quad, GB lines, bands, quality) |
| `vizDistr.py` | `DistrViz` + multi-group / QQ / representativeness ranking plots |
| `dataviz.py` | `see_distr` multi-property hist/KDE grids (DataFrame or dict) |
| `ebsdviz.py` | EBSD maps, IPF RGB, MDF, CSL, parent/twin role plots |
| `xphy/pole_figure.py` | `PoleFigure`, `plot_pole_figure_from_3d`, texture components/variants |
| `artwork_definitions.py` | Legacy `artwork` class — **marked TO BE DEPRECATED** |
| `plot_artefacts.py` | Low-level helpers (e.g. cuboid geometry for 3D sketches) |
| `helpers.py` | Subplot layout utility (`arrange_subplots`) |

Pipeline packages (not under `viz/` but heavily used for viz):

| Location | Role |
|---|---|
| `pxtal/fm_steel_3d/viz/` | `GrainStructureViz3D`, `OrientationViz3D`, `DataViz3D` |
| `pxtal/twinned_simple_3d/viz_3d.py` | IPF slices, role-coloured 3D views |

---

## 2D grain structure plots (`gsviz`)

| Function | Purpose |
|---|---|
| `see_map(lfi, …)` | Generic 2D label/property map + optional scale bar (`mbar`) |
| `see_bsegs_gid` / `see_bsegs_gid_pix` | Boundary segments for selected grain IDs |
| `plot_multipolygon_geometric` | Shapely multipolygon grain geometries |
| `plot_manifold_geom` | Lists of cell-ID → geometry dicts (MultiPolygon / collections) |
| `see_2dPoints` | Scatter of 2D point sets (seeds, etc.) |

Raw MC spin field (before labelling) is usually plotted with matplotlib on `pxt.S` (see [2D generation workflows](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation)).

---

## 3D grain structure plots (`gsviz` + PyVista)

| Function | Purpose |
|---|---|
| `make_pvgrid` / `make_pvgrid_2d` | `pyvista.ImageData` from label array (correct axis order for PyVista) |
| `plot_pvgrid` | Interactive Plotter + axes |
| `grain_viewer` | Interactive single-grain slider |
| `view_selected_grain_boundary_voxels` | Highlight GB voxels for selected grains |
| `viz_clip_plane` | Interactive clip plane |
| `viz_mesh_slice` / `viz_mesh_slice_ortho` | Mesh slice / orthogonal slices |

MCGS3D objects also expose VTK export (`export_vtk3d` on `mcgs3_grain_structure`) and PyVista grids used in demos such as `gschar2.ipynb` and `demos/viz/mcgs3d03.ipynb`.

---

## Grain boundary visualisation (`gbviz`)

For **segmented GB images** and junction topology (typically after GB characterisation):

```python
import upxo.viz.gbviz as gbViz

gbViz.see_all_gbsegs(gbsegImage)
gbViz.see_gbsegs_fid(gbsegImage, fid=3)
gbViz.see_gbsegs_jp_by_jpo(gbsegs, jps_by_order)  # 2-/3-/4-/5-junction markers
```

For a simple **edge map on a 3D LGI** without `gbviz`, neighbour-difference masks + matplotlib slice overlay are shown in the Sphinx workflows (Workflow 19). Prefer `gbops` / characterisation outputs when you need segment IDs, not just an edge mask. See [Grain Boundary Operations](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Boundary-Operations).

---

## Statistical distributions (`vizDistr`, `dataviz`)

### `DistrViz` (preferred modern API)

```python
from upxo.viz.vizDistr import DistrViz
import matplotlib.pyplot as plt

dv = DistrViz(areas, label='Grain area', units='µm²')
fig, ax = dv.plot_hist(bins=40, show_kde=True)
dv.print_stats()
plt.show()

# Lightweight MDF (no peak dict required)
dv_mdf = DistrViz.from_mdf(mdf)   # mdf from compute_mdf_from_quats-style dict
fig, ax = dv_mdf.plot_mdf(mdf, show_csl=True)
```

Methods: `plot_hist`, `plot_kde`, `plot_hist_kde`, `plot_mdf`, `stats` / `print_stats`.  
Module-level helpers used in representativeness / EBSD pipelines:

| Function | Role |
|---|---|
| `plot_grouped_distributions` | Side-by-side groups (e.g. sample vs target) |
| `plot_normalized_prop_distributions` | Normalised property PDFs |
| `plot_qq_comparison` | QQ plots between distributions |
| `plot_repr_rank` | Ranked MC slice candidates |
| `plot_ebsd_tvf` | Twin volume fraction visuals |

`PROP_UNITS` in `vizDistr` maps common morphological names (`area`, `eq_diameter`, …) to unit strings shared with EBSD/repgen `see_distr` helpers.

### `dataviz.see_distr`

Older multi-subplot hist/KDE grid over a property DataFrame or dict (`vis='hist'|'kde'|'hist_kde'`). Still present for notebook/legacy calls; new code can prefer `DistrViz.multi(...)` where available.

---

## EBSD visualisation (`ebsdviz`)

Requires EBSD stack / reader data (optional extra: `pip install upxo[ebsd]` for DefDAP import). Functions generally take an `EBSDReader` (`upxo.interfaces.defdap.ebsd_reader`) or raw arrays.

```python
import upxo.viz.ebsdviz as ebsdviz

ebsdviz.plot_grain_labels(rdr)
ebsdviz.plot_euler_maps(rdr)
ebsdviz.plot_grain_structure_with_boundaries(rdr)
ebsdviz.plot_grain_size_histogram(rdr)
ebsdviz.plot_mdf(...)                 # annotated MDF + peaks/KDE when peaks available
ebsdviz.plot_csl_grain_map(...)
```

**IPF colouring** for any label field + per-grain quaternions:

```python
rgb = ebsdviz.build_ipf_rgb(lfi_2d, quats_dict, sample_direction=(0, 0, 1))
plt.imshow(rgb)
```

**Twin / parent role analysis** (used heavily by the FCC twin pipeline):

| Function | Role |
|---|---|
| `plot_parent_twin_map` / `plot_combined_parent_twin_map` | Spatial parent/twin roles |
| `plot_grain_role_map` / `plot_twin_introduction_map` | Role maps after host/twin steps |
| `plot_grain_role_property_distributions` / `_stats` | Per-role histograms |
| `plot_twin_thickness_stats` | Twin thickness (Freedman–Diaconis binning helpers) |
| `plot_grain_area_comparison` | Synthetic vs EBSD area distributions |
| `print_parent_grain_summary` / `plot_parent_grain_summary` | Tabular + plot summaries |

Use `ebsdviz.plot_mdf` when you already have a peaks dict; use `DistrViz.plot_mdf` for a lighter plot without peak annotation.

---

## Pole figures and texture (`viz.xphy.pole_figure`)

```python
from upxo.viz.xphy.pole_figure import PoleFigure, plot_pole_figure_from_3d
import matplotlib.pyplot as plt

# From orientation array (quaternions, Euler, or matrices)
pf = PoleFigure(quats, convention='quaternion', symmetry='cubic')
pf.plot_scatter(pole_family='111')
pf.plot_density(pole_family='100')

# From a 3D LGI + {gid: quat} — mid-slice by default
fig, ax = plot_pole_figure_from_3d(
    lgi_3d, quats_dict,
    axis=2,                 # 0=X, 1=Y, 2=Z normal
    pole_family='111',      # or '100', '110', or (h,k,l)
    plot_type='density',    # 'scatter' | 'density'
)
plt.show()
```

Also available: `plot_components(...)` (texture component overlays), `plot_variants(...)` (e.g. KS / twin-variant colouring). Crystal symmetries: cubic, hexagonal, tetragonal, trigonal, orthorhombic, triclinic. Sample symmetry helpers live in the same module.

Demo: `src/upxo/demos/viz/pole_figure_demo.ipynb`. Production use alongside EBSD texture: Twinned3D notebooks under `src/upxo/demos/Twinned3D/`.

---

## FE mesh visualisation (`meshviz`)

2D conformal / non-conformal mesh drawings (matplotlib collections):

| Function | Purpose |
|---|---|
| `see_femesh` | Nodes + lines + triangles + quads, optional quality colouring |
| `plot_elements_by_ids_geomMesh` | Selected element IDs |
| `plot_elements_geometric_grain` / `_grains` | Elements belonging to named grain sets |
| `plot_elements_by_elIDs` | By element ID lists and connectivity |
| `plot_band_elements` | Banded element groups (e.g. GB bands) |
| `see_gbElements_grains` | GB elements per grain |

Used after meshing workflows; see [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing).

---

## Pipeline-specific visualisation

### FM steel 3D

On chain objects such as `FMSteel3DWithOrientations` (wrappers around `fm_steel_3d.viz.*`):

- `plot_gs_pvvox` — full grain structure PyVista voxels  
- `plot_pag_map_pyvista` — PAG cluster map  
- `visualize_block_ipf_map` / `plot_ipf_map_pyvista_v2` — IPF-coloured blocks  
- `visualize_block_morphology` — block morphology  
- `plot_pag_ks_verification_v1` — KS consistency for a PAG  
- `plot_distribution` — simple histogram helper  

`GrainStructureViz3D.lfi_to_polydata` accepts a `jupyter_backend` kwarg (e.g. `'trame'`) to embed an interactive, rotatable PyVista widget directly in a notebook cell instead of opening a blocking native window; `GrainStructureViz3D.build_distinguishable_cmap(n_ids)` builds a shuffled large-N colormap so per-feature ID coloring stays visually distinguishable past `tab20`'s 20-color limit (a fixed small palette otherwise makes hundreds of features — e.g. martensitic blocks — collapse into a handful of indistinguishable colors). Both are exercised by `fm_steel_3d/steps/steps_visualization.py` and the `fm_steel_3d_bas0`/`bas1` demo notebooks.

Worker modules: `GrainStructureViz3D`, `OrientationViz3D`, `DataViz3D` (PAG size, blocks/packet, misorientation distributions, mprop correlations).

### Twinned FCC 3D

`upxo.pxtal.twinned_simple_3d.viz_3d`:

- `plot_ipf_slice(lgi_3d, all_quats, axis=…)` — IPF RGB via `ebsdviz.build_ipf_rgb` on a mid-slice  
- Role colours for non-host / host / primary / secondary twin in 3D viewers (defaults in module)

---

## Dependencies and extras

| Capability | Requirement |
|---|---|
| 2D maps, distributions, most EBSD plots | Core: matplotlib, seaborn, numpy |
| 3D interactive volumes | Core: `pyvista[jupyter]` |
| Pole figures | Core (matplotlib + numpy) |
| DefDAP EBSD **import** | Optional: `pip install upxo[ebsd]` |
| Plotly | Optional: `pip install upxo[viz]` — **not used by the primary `upxo.viz` APIs documented here** |

Details: [Dependencies](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Dependencies).

---

## Demo notebooks

| Notebook | Location | Focus |
|---|---|---|
| viz1.ipynb | `src/upxo/demos/viz/` | General viz entry |
| mcgs3d03.ipynb | `src/upxo/demos/viz/` | 3D MC structure viz |
| pole_figure_demo.ipynb | `src/upxo/demos/viz/` | Pole figures |
| gschar1 / gschar2 | `src/upxo/demos/gschar/` | 2D/3D maps after characterisation |
| FMSteel3D / Twinned3D demos | `src/upxo/demos/` | Hierarchy IPF, twin roles, EBSD comparisons |

Sphinx **Workflows** (Part 5): https://design-by-fundamentals-ukaea.github.io/UPXO/workflows.html

---

## Source map

| Path | Role |
|---|---|
| `src/upxo/viz/gsviz.py` | Maps + PyVista core |
| `src/upxo/viz/gbviz.py` | GB segments / junctions |
| `src/upxo/viz/meshviz.py` | FE mesh drawings |
| `src/upxo/viz/vizDistr.py` | Distributions & ranking plots |
| `src/upxo/viz/dataviz.py` | Multi-property hist/KDE grids |
| `src/upxo/viz/ebsdviz.py` | EBSD / IPF / twin-role plots |
| `src/upxo/viz/xphy/pole_figure.py` | Pole figures & texture |
| `src/upxo/pxtal/fm_steel_3d/viz/` | FM hierarchical viz workers |
| `src/upxo/pxtal/twinned_simple_3d/viz_3d.py` | Twin pipeline viz |
| `tests/viz/` | Smoke tests for ebsdviz / vizDistr |

---

## Status notes (verified against current source)

- **PyVista is core**, not gated on `upxo[viz]`. The `[viz]` extra only installs **Plotly**.  
- There is **no** first-class Plotly animated grain-growth API in `upxo.viz` today; the old “Coming soon” Plotly animation item is not implemented as a public workflow.  
- `artwork_definitions.artwork` is explicitly **to be deprecated** — do not build new code on it.  
- Prefer **`DistrViz`** / **`ebsdviz`** over ad-hoc histograms for publication-style distribution and MDF plots.  
- Prefer **`gsviz.make_pvgrid`** over hand-built PyVista grids so axis ordering matches UPXO LGI layout.  
- `upxo.viz.__init__` is empty — import submodules explicitly (`from upxo.viz import gsviz`, etc.).
