# Version

**Current version: `1.2.0`**

This page is a **working snapshot** of the version now in development. Edit it as 1.2.0 grows. It is not a substitute for the release notes.

| Source of truth | Where |
|---|---|
| Version string | `pyproject.toml` → `project.version`; installed package: `upxo.__version__` |
| Release narrative | [`CHANGELOG.md`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/dev/CHANGELOG.md) · [Changelog & Releases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Changelog-and-Releases) |
| Code line | Git branch **`dev`**, tag **`v1.2.0`** (further 1.2.0 commits land on `dev` after the tag) |
| PyPI | https://pypi.org/project/upxo/ |

```python
import upxo
print(upxo.__version__)   # e.g. 1.2.0
```

```bash
pip install upxo==1.2.0
# or, for the current development tree:
pip install -e ".[mesh]"
```

---

## Status of 1.2.0

`1.2.0` is a **minor** line (not 2.0.0). The tag `v1.2.0` marks the first 1.2.0 snapshot (2026-09-11). **More work is still intended for this version** — treat the lists below as editable checklists, not a frozen product description.

Python requirement remains **≥ 3.13**. Optional extra `[mesh]` now includes **`gmsh>=4.13`** (needed for 2D conformal meshing) as well as `pyvoro` and `tetgen`.

---

## Already in 1.2.0

High-level only. Details live in `CHANGELOG.md`.

| Area | What landed |
|---|---|
| **2D conformal meshing** | `confMesh2dGMSH` / `gsmesh2d.mesh_gs` is the supported path. `confMesh2d` (pygmsh) is **deprecated**. Shared GB line tags, island/void interiors, physical-group ELSETs, `from_geometric_pxtal`. Grain-coloured plot (`plot_conformal_2d_by_grain`) and Abaqus INP (`export_confmesh2d_inp`: CPS3/CPS4 or CPE3/CPE4, `GRAIN_*` ELSETs, `NS_*` NSETs). Tests: `tests/meshing/test_confmesh2d_gmsh.py`. Demos: see [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks). |
| **3D GB-conformant (`d3v2p0`)** | `meshing/gbconformant/d3v2p0`: voxel-split tets, interface remesh, C3D4 export. Wiki: [GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D) |
| **3D SurfaceNets** | `meshing/confMesh3d/` remains available (surface nets → Gmsh tets) |
| **Reporting** | `reporting/` session/HTML core; wired into FM steel and twinned pipelines |
| **Twinned FCC** | Self-representativeness, CSL grain-role metrics, subsetting/stride/MC qualification |
| **FM steels** | Packet mean orientation; 2D slice geometric metrics |
| **Visualisation** | Voxel/LFI comparison, IPF key, pole-figure overlays, distribution helpers |
| **Packaging** | `upxo.gui` and the other GUI launchers/pages (`pxtal/fm_steel_3d/gui/`, `pxtal/twinned_simple_3d/gui/`) are **not tracked in git at all** — untracked and removed from history, not merely excluded from the wheel; pytest `gui` / `slow` markers remain for when GUI code returns |

---

## Still expected to change in 1.2.0

Update this table as items land or move to a later version.

| Item | Notes |
|---|---|
| Remaining tracked 2D demo notebooks | **Done** — core set is `confMesh2d_gmsh`, `confMesh2d_export`, `confMesh2d_mcgs`, `confMesh2d_geometrify`, `confMesh2d_technique_b` |
| Further 2D conformal capability notebooks | **Done** — `confMesh2d_tri_vs_quad`, `confMesh2d_islands_voids`, `confMesh2d_voronoi`, `confMesh2d_size_field`, `confMesh2d_quadratic`, `confMesh2d_quality`, `confMesh2d_nsets` |
| 2D mesh fidelity | **Done** — polygon clean/orient, Threshold `dist_min`/`dist_max`, optional Laplace2D, winding unify, `fidelity_report` / `quality_report`; quadratic INP CPS6/CPE6 and CPS8/CPE8 |
| 3D conformal production path | Further LFI → tet → Abaqus work is **later**, not part of the current 2D demo push. A GUI front-end (e.g. a Smoothed GS Tet Mesher wizard) is not scheduled work — all GUI code is currently untracked/removed from the repo, not merely "not yet built" |
| This wiki page | Keep version number, tables, and “still expected” in sync with `pyproject.toml` and `CHANGELOG.md` |

---

## How to update this page

When 1.2.0 gains a user-facing capability (or you bump the version):

1. Set / confirm `version` in `pyproject.toml`.
2. Add an **Added / Changed / Fixed** note in `CHANGELOG.md`.
3. Edit **this page**: version string, “Already in”, “Still expected”.
4. Refresh [Changelog & Releases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Changelog-and-Releases) if the release narrative changed.
5. Push the wiki repo (`UPXO.wiki.git`, branch `master`). See [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing).

If you bump beyond 1.2.0, change the heading and add a short “previous: 1.2.0” pointer rather than deleting history — the changelog remains the full record.
