# GB-conformant 3D (`d3v2p0`, `d3v2p1`)

Voxel labelled-feature image (LFI) → shared grain-boundary surfaces → optional Gmsh remesh and tetrahedra → partitioned Abaqus C3D4.

**Packages:** `upxo.meshing.gbconformant.d3v2p0` (all stages), `upxo.meshing.gbconformant.d3v2p1` (faster versions of the slow stages)  
**On `main` / `dev` from** `2fea4a9`.  
**Operator manual:** [`src/upxo/meshing/gbconformant/d3v2p0/README.md`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/src/upxo/meshing/gbconformant/d3v2p0/README.md)

This is **not** the SurfaceNets pipeline in [`meshing/confMesh3d`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing). `d3v2p0` starts from a consistent voxel-to-tet split and then remeshes interfaces. `confMesh3d` extracts a SurfaceNets complex and tets that.

Parent namespace: `upxo.meshing.gbconformant` (import a **child** package; the parent loads no Gmsh/plot backends).

---

## Demo notebook

[`confMesh/tet_mesh_v2p1_A.ipynb`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/blob/dev/confMesh/tet_mesh_v2p1_A.ipynb) in [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos) runs 3D conformal tet meshing end to end with the `d3v2p1` stages: voxel cleanup, smoothed grain-boundary surfaces, a closed and validated surface complex, one tet mesh per grain, quality improvement and an Abaqus export, followed by element quality histograms and a clipped tet view.

- Input: a 3D `.npy` array of integer grain IDs. Bundled sample: `confMesh/tetmesh3d_data/25x25x25/voronoi_50grains.npy` (25 × 25 × 25 voxels, 50-grain Voronoi).
- Set `SAMPLE` (input file) and `RUN_DIR` (results folder) in the first code cell, then run the cells in order in a fresh kernel.

---

## Minimal usage

```python
import numpy as np
from upxo.meshing.gbconformant.d3v2p0 import mesh_voxels

labels = np.load("data/conformalMeshing3DData/samples/blk_lgi.npy")
mesh = mesh_voxels(labels, spacing=1.0, iterations=20, min_quality=0.5,
                   quality_iterations=60, quality_displacement=0.35)
report = mesh.save("data/conformalMeshing3DData/runs/legacy/blk_mesh")
```

CLI (from a checkout with `PYTHONPATH=src`):

```bash
python -m upxo.meshing.gbconformant.d3v2p0
```

Options include `--output`, `--iterations`, `--spacing`, `--min-quality`, `--quality-iterations`. Samples/runs resolve via `UPXO_CONFORMAL_DATA` or `paths.py` (not inside the installed wheel).

Baseline voxel tets need **NumPy only**. Gmsh stages need the `gmsh` Python package (`pip install upxo[mesh]`).

---

## What the baseline mesh is

`mesh_voxels` splits each voxel into six tetrahedra on a consistent global diagonal. Shared nodes and faces are kept across grains, including disconnected components of the same label. Every integer label is meshed, including zero.

Then:

- Laplacian smoothing (surface / junction / volume nodes; RVE-face coordinates stay on the planes)
- Optional constrained gradient optimisation (`quality_iterations`; default quality floor `min_quality=0.50`)

This is a **quality-constrained structured baseline**, not an adaptive remesher. Voxel diagonal bias remains. See the README for node kinds, quality meaning, and what validation does and does not claim.

Outputs from `mesh.save`: NPZ (connectivity, boundary triangles, constraints), VTU (ParaView/PyVista), JSON (stats).

---

## Later stages (same package)

| Module | Role |
|---|---|
| `interfaces` | Extract shared voxel triangles; Laplacian surface/junction smoothing; label upscale; freeze grains |
| `voxel_topology` | Cubical link defects; targeted voxel edits |
| `small_grains` / `pinch_cleaning` / `thin_freeze` | Pre-upscale cleaning and freeze of thin survivors |
| `geometry_guard` / `surface_intersections` / `facet_angles` / `surface_quality` | Intersection, wedge, and sliver guards |
| `unpinch` / `intersection_repair` / `tet_repair` | Local contact and crossing repair |
| `gmsh_interfaces` | Remesh internal interfaces (disk charts, shared curves) |
| `rve_caps` | Close six RVE faces with grain-labelled patches |
| `gmsh_closed` | Joint remesh of interfaces + caps |
| `tet_validation` | Closed-shell checks before volume meshing |
| `surface_angles` / `surface_metrics` | Raise the smallest surface-triangle angles; report the voxel-like share of grain-boundary area |
| `gmsh_tets` | Conforming grain tetrahedra in one Gmsh model; optional Netgen on every grain; dihedral-angle report |
| `tet_angles` | Dihedral angles and their summary |
| `tet_smoothing` | Move interior and grain-surface nodes to raise the smallest dihedral angle |
| `tet_swaps` | Face/edge swaps and node insertion inside grains |
| `quality_plots` / `grain_subset_view` / `tet_quality_view` | Quality histograms, grain-boundary surface view, grain subsets, clipped tet view |
| `abaqus_export.export_tets_abaqus` | Partitioned C3D4 deck, per-grain ELSETs (`grn_<id>`), no materials/loads/steps |
| `views` / `quality_view` / `defect_view` / … | Inspection plots |

The README’s CM02/CM03 notes are the development-notebook names for the remesh and safeguard layers. They are **not** separate Python packages.

---

## Element-quality controls

Each limit is an argument of the stage that uses it.

| Control | Stage | Effect |
|---|---|---|
| Thickness cap, `minimum_wedge_angle`, `minimum_corner_angle`, per-pair iterations | `interfaces.smooth_interfaces` | Smoothing stops before thin grains, wedges and corners close |
| `minimum_remesh_opening` | `gmsh_interfaces`, `gmsh_closed` | A remesh may not create a facet opening sharper than this |
| `minimum_angle`, `wedge_limit` | `surface_angles.improve_surface_angles` | Smallest surface-triangle angle to aim for; openings below `wedge_limit` may not get sharper |
| `minimum_dihedral` | `gmsh_tets.mesh_repaired_rve_gmsh` | Smallest tet dihedral angle, reported (the mesh is not refused) |
| `target`, `max_angle`, `neighbour_floor` | `tet_smoothing`, `tet_swaps` | Aimed-for smallest and largest dihedral angles; how far an acceptable neighbour may drop |

Tet limits are reported in `report['dihedral_angles']`; `report['ready']` is the export gate.

---

## Faster stages (`d3v2p1`)

`upxo.meshing.gbconformant.d3v2p1` holds faster versions of the slow stages with the same function names and arguments:

`gmsh_interfaces`, `gmsh_closed`, `tet_validation`, `surface_intersections`, `surface_angles`, `gmsh_tets`, `tet_smoothing`, `tet_swaps`.

Import those from `d3v2p1` and every other stage from `d3v2p0`:

```python
from upxo.meshing.gbconformant.d3v2p1.surface_angles import improve_surface_angles
from upxo.meshing.gbconformant.d3v2p1.tet_smoothing import smooth_grain_tetrahedra

surface = improve_surface_angles(surface, minimum_angle=30., wedge_limit=30.)
tets = smooth_grain_tetrahedra(tets, len(surface.points), surface=surface, target=30.)
```

Each function adds two arguments:

| Argument | Values | Default |
|---|---|---|
| `backend` | `'auto'`, `'numpy'` (serial), `'parallel'` (worker processes), `'numba'` (compiled kernels) | `'auto'`: numba where the stage has kernels and numba is installed, else worker processes, else serial |
| `n_workers` | `None` or a positive integer | `None`: the number of physical cores |

Environment variables set the same choices without code changes: `UPXO_BACKEND` and `UPXO_N_WORKERS`. Without numba or worker processes every stage runs serially in numpy. Each stage report records the backend and worker count used (`report[...]['backend']`).

Results:

- Gmsh remeshes, surface validation, intersection search and tet swaps give the same output as `d3v2p0`.
- Surface angle repair and tet smoothing apply the same rules in a different order. The meshes are equivalent, not identical.
- Run time: see the measured example below.

Measured example (notebook `CM04_dev`, all stages, default settings):

| Quantity | `d3v2p0` | `d3v2p1` |
|---|---|---|
| Domain | 51 × 51 × 51 voxels (132,651), unit spacing | same |
| Grains in the input / after small-grain removal | 752 / 631 | same |
| Surface segments (grain-boundary patches + RVE-face patches) | 4,020 (3,596 + 454) | same |
| Surface triangles after the joint Gmsh remesh | 375,076 | 375,076 |
| Surface triangles after angle repair | 357,474 | 357,293 |
| Tetrahedra / nodes | 1,719,138 / 314,489 | 1,726,830 / 315,943 |
| Run time, whole notebook | 80.3 min | 23.3 min |
| Run time without view cells | 75.3 min | 23.1 min |

Machine: Intel Core Ultra 7 155H (16 cores, 22 threads), Windows 11, Python 3.13, numba 0.62. Run times depend on the machine and the input.

Sources: run notebooks `CM04_dev_d3v2p0_timing` (unchanged `CM04_dev`) and `CM04_dev_d3v2p1` (same cells, stages imported from `d3v2p1`), executed separately (2026-10-05 23:30 and 2026-10-06 04:33); times from the notebooks' per-cell execution records; mesh figures from the run reports `CM04_dev_closed_RVE_remeshed.json`, `CM04_dev_repaired_RVE.json` and `CM04_dev_verified_tets.json`. View cells (`SHOW_*`) open interactive windows; their time depends on how long a window stays open. Final mesh quality, `d3v2p0` / `d3v2p1`: minimum minSICN 0.2025 / 0.2207, smallest dihedral 9.23° / 11.35°, tets below 15° 4 / 3, above 150° 6 / 6.

On Windows, scripts that use `d3v2p1` with worker processes need an `if __name__ == '__main__':` guard. Notebooks do not.

---

## Abaqus export

`export_tets_abaqus` writes a **master deck plus includes**: nodes, tet connectivity, grain sets. Array indices become 1-based. Default set names `grn_<grain_id>`. It checks connectivity, positive volumes, quality arrays, and grain coverage. **No** `*Material`, loads, or steps — replace before a real job.

SurfaceNets / twin / FM exporters are separate: [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO).

---

## Tests

```bash
python -m pytest tests/meshing/gbconformant/d3v2p0 tests/meshing/gbconformant/d3v2p1
```

Both test trees are on `dev` and are included from v1.3.0.

---

## Related

- Hub: [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing)
- 2D conformal (polygons → Gmsh): still `confMesh2dGMSH` / `mesh_gs` on the Meshing page (not yet a `gbconformant.mesh2d*` package)
- [Architecture](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Architecture) · [Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version)
