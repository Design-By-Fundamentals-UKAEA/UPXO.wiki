# Version

**Current version: `1.2.1`**

`1.2.1` is released — live on PyPI. This page is a **working snapshot** for tracking further 1.2.x changes as they land; it is not a substitute for the release notes.

| Source of truth | Where |
|---|---|
| Version string | `pyproject.toml` → `project.version`; installed package: `upxo.__version__` |
| Release narrative | [`CHANGELOG.md`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/dev/CHANGELOG.md) · [Changelog & Releases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Changelog-and-Releases) |
| Code line | Git branch **`dev`**, tag **`v1.2.1`** (further 1.2.x commits land on `dev` after the tag) |
| PyPI | https://pypi.org/project/upxo/ |

```python
import upxo
print(upxo.__version__)   # e.g. 1.2.1
```

```bash
pip install upxo==1.2.1
# or, for the current development tree:
pip install -e ".[mesh]"
```

---

## Status of 1.2.1

`1.2.1` is a **patch** release on the `1.2.x` line (not a new minor). Tag `v1.2.1` was released to PyPI on 2026-09-22. Further 1.2.x work may still land on `dev` — treat the lists below as editable checklists, not a frozen product description.

Python requirement remains **≥ 3.13**. Optional extra `[mesh]` includes **`gmsh>=4.13`** (needed for 2D conformal meshing) as well as `pyvoro` and `tetgen`. The `[io]` extra (`rasterio`) is removed — `rasterio` is no longer a UPXO dependency.

---

## Already in 1.2.x

High-level only. Details live in `CHANGELOG.md`.

| Area | What landed |
|---|---|
| **2D geometrification** (1.2.1) | Both techniques (`polygonised_grain_structure`, `GrainManifold2D`) handle island grains correctly; junction-point and boundary-segment topology fixes; Technique A ~15x faster, Technique B ~20-30% faster; `rasterio` retired in favour of `_sup/raster_polygonize.py`. See [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification). |
| **2D conformal meshing** | `confMesh2dGMSH` / `gsmesh2d.mesh_gs` is the supported path. `confMesh2d` (pygmsh) is **deprecated**. Shared GB line tags, island/void interiors, physical-group ELSETs, `from_geometric_pxtal`. Grain-coloured plot (`plot_conformal_2d_by_grain`) and Abaqus INP (`export_confmesh2d_inp`: CPS3/CPS4 or CPE3/CPE4, `GRAIN_*` ELSETs, `NS_*` NSETs). Tests: `tests/meshing/test_confmesh2d_gmsh.py`. Demos: see [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks). |
| **3D GB-conformant (`d3v2p0`)** | `meshing/gbconformant/d3v2p0`: voxel-split tets, interface remesh, C3D4 export. Wiki: [GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D) |
| **3D SurfaceNets** | `meshing/confMesh3d/` remains available (surface nets → Gmsh tets) |
| **Reporting** | `reporting/` session/HTML core; wired into FM steel and twinned pipelines |
| **Twinned FCC** | Self-representativeness, CSL grain-role metrics, subsetting/stride/MC qualification |
| **FM steels** | Packet mean orientation; 2D slice geometric metrics |
| **Visualisation** | Voxel/LFI comparison, IPF key, pole-figure overlays, distribution helpers |

---

## Still expected to change in 1.2.x

Update this table as items land or move to a later version.

| Item | Notes |
|---|---|
| Remaining tracked 2D demo notebooks | **Done** — core set is `confMesh2d_gmsh`, `confMesh2d_export`, `confMesh2d_mcgs`, `confMesh2d_geometrify`, `confMesh2d_technique_b` |
| Further 2D conformal capability notebooks | **Done** — `confMesh2d_tri_vs_quad`, `confMesh2d_islands_voids`, `confMesh2d_voronoi`, `confMesh2d_size_field`, `confMesh2d_quadratic`, `confMesh2d_quality`, `confMesh2d_nsets` |
| 2D mesh fidelity | **Done** — polygon clean/orient, Threshold `dist_min`/`dist_max`, optional Laplace2D, winding unify, `fidelity_report` / `quality_report`; quadratic INP CPS6/CPE6 and CPS8/CPE8 |
| 3D conformal production path | Further LFI → tet → Abaqus work is **later**, not part of the current 2D demo push |
| This wiki page | Keep version number, tables, and “still expected” in sync with `pyproject.toml` and `CHANGELOG.md` |

---

## How to update this page

When 1.2.x gains a user-facing capability (or you bump the version):

1. Set / confirm `version` in `pyproject.toml`.
2. Add an **Added / Changed / Fixed** note in `CHANGELOG.md`.
3. Edit **this page**: version string, “Already in”, “Still expected”.
4. Refresh [Changelog & Releases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Changelog-and-Releases) if the release narrative changed.
5. Push the wiki repo (`UPXO.wiki.git`, branch `master`). See [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing).

If you bump to a new minor or major line, change the heading and add a short “previous: 1.2.x” pointer rather than deleting history — the changelog remains the full record.
