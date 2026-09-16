# GB-conformant 3D (`d3v2p0`)

Voxel labelled-feature image (LFI) → shared grain-boundary surfaces → optional Gmsh remesh and tetrahedra → partitioned Abaqus C3D4.

**Package:** `upxo.meshing.gbconformant.d3v2p0`  
**On `main` / `dev` from** `2fea4a9`.  
**Operator manual:** [`src/upxo/meshing/gbconformant/d3v2p0/README.md`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/src/upxo/meshing/gbconformant/d3v2p0/README.md)

This is **not** the SurfaceNets pipeline in [`meshing/confMesh3d`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing). `d3v2p0` starts from a consistent voxel-to-tet split and then remeshes interfaces. `confMesh3d` extracts a SurfaceNets complex and tets that.

Parent namespace: `upxo.meshing.gbconformant` (import a **child** package; the parent loads no Gmsh/plot backends).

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
| `gmsh_tets` | Conforming grain tetrahedra in one Gmsh model |
| `abaqus_export.export_tets_abaqus` | Partitioned C3D4 deck, per-grain ELSETs (`grn_<id>`), no materials/loads/steps |
| `views` / `quality_view` / `defect_view` / … | Inspection plots |

The README’s CM02/CM03 notes are the development-notebook names for the remesh and safeguard layers. They are **not** separate Python packages.

---

## Abaqus export

`export_tets_abaqus` writes a **master deck plus includes**: nodes, tet connectivity, grain sets. Array indices become 1-based. Default set names `grn_<grain_id>`. It checks connectivity, positive volumes, quality arrays, and grain coverage. **No** `*Material`, loads, or steps — replace before a real job.

SurfaceNets / twin / FM exporters are separate: [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO).

---

## Tests

The package README points at:

```bash
python -m unittest discover -s tests/meshing/gbconformant/d3v2p0
```

That test tree is **not on the published `main` branch yet**. Do not treat the command as CI until those files are committed.

---

## Related

- Hub: [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing)
- 2D conformal (polygons → Gmsh): still `confMesh2dGMSH` / `mesh_gs` on the Meshing page (not yet a `gbconformant.mesh2d*` package)
- [Architecture](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Architecture) · [Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version)
