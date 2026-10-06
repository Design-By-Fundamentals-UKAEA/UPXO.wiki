# Changelog & Releases

Release history for **UPXO** as a Python package. Authoritative file in the code repository:

https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/dev/CHANGELOG.md

Current version and what is in it: **[Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version)** (`1.3.1`).

Also linked from `pyproject.toml` project URLs as **Changelog**.

---

## How to find versions

| Source | What you get |
|---|---|
| **PyPI** | https://pypi.org/project/upxo/ — installable versions |
| **`upxo.__version__`** | Installed package version string |
| **`pyproject.toml`** | Version field in the source tree |
| **CHANGELOG.md** | Human-readable notes per version |
| **GitHub Releases** | Use when the project publishes tagged releases on GitHub (if/when present alongside PyPI) |

Install a specific version:

```bash
pip install upxo==1.3.1
# or whatever version appears on PyPI / in pyproject.toml
```

---

## Summary of published history (from CHANGELOG)

### [1.3.1] — 2026-10-06 *(current)*

Patch release, git tag `v1.3.1`, live on PyPI. Versions before `1.3.1` are not maintained.

Non-exhaustive; see `CHANGELOG.md` for the full list:

- **Imports**: modules that failed to import in `1.3.0` (`FMSteels`, `ImageConfig`, `pdomain_2`, `polyxtal`, `edge2d`, `dataTypeHandlers`, `parswep`, `initialize`, two `ellipsoid_fit` scripts) import from the real package paths. Three demo-style modules no longer run code on import. Functions with no working replacement raise `NotImplementedError` with a message.
- **FM steel 3D**: the transformation steps use the shipped `transform_shared.py`.
- **Default output folder**: pipeline output goes to `<checkout>/data` in a source checkout and to `./data` under the working directory for a pip install, not into the Python environment.
- **Dependencies**: `netlsd` is a core dependency; `setup.py` lists `statsmodels`.
- **Removed**: `meshing/confMesh3d` (SurfaceNets), `meshing/pxtalmesh_01.py` and the `pygmsh` based `confMesh2d` class. No code in the library uses `trimesh`, `pygmsh` or `orix`. 3D conformal meshing is `meshing/gbconformant`.
- **Tests**: an exhaustive import-integrity test and a test of the repaired paths.

### [1.3.0] — 2026-10-06

Minor release, git tag `v1.3.0`, live on PyPI. Several modules fail to import in this release; fixed in `1.3.1`.

Non-exhaustive; see `CHANGELOG.md` for the full list:

- **3D conformal tet meshing: quality controls** (`meshing/gbconformant/d3v2p0`): thin-grain freezing, differential interface smoothing with wedge and corner guards, the no-sharpening rule for facet openings, surface triangle angle repair, tet dihedral smoothing, face/edge swaps and node insertion, dihedral-angle reports, quality histograms and views. See [GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D).
- **3D conformal tet meshing: faster stages** (`meshing/gbconformant/d3v2p1`): the same functions as `d3v2p0` plus `backend` / `n_workers` — worker processes and numba kernels, chosen automatically, with a serial numpy fallback. Demo: `confMesh/tet_mesh_v2p1_A.ipynb` in [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos).
- **Twinned FCC 3D**: pole-figure sample symmetry and EBSD-against-synthetic pole-figure comparison; Abaqus export with the reference UMAT materials, mm units, a load step, step increment and field-output controls, and C3D4 elements.
- **EBSD → smoothed mesh → Abaqus (2D)**: real EBSD `.ctf` map → grain-structure cleanup (`EBSDReader.split_disconnected_grains`, new) → grain-averaged Bunge-Euler orientation (`EBSDReader.grain_average_euler_deg`, new) → Technique A geometrification/smoothing → conformal mesh (`mesh_gs`) → Abaqus `.inp` with one material per grain carrying its measured orientation (`writer_ABQ.export_confmesh2d_inp(material_format='bunge_euler', ...)`, new). New demo `ebsd_to_abaqus_2d.ipynb`; new wiki page [EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D); new synthetic-data tests, no `.ctf` file or DefDAP/Gmsh dependency.
- **Editable 2D grain polygons**: grain structures from Technique A, Technique B, a Voronoi tessellation, or any set of neighbouring Shapely polygons can be converted to grains whose boundaries can be edited (`edit_segment`, `subdivide_segment`) with per-grain scalar values. An edit made through one grain is seen by its neighbour. Technique A can return them directly (`dtype='upxo'`), including grains that enclose island grains; other sources use `polygon_collection_from_shapely`. New demos `poly2d01`–`poly2d06`; see [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification#editable-grain-polygons).
- **Technique B**: `smooth_interfaces` now trims cells to the label-image domain; previously smoothed cells could extend past it.
- **Technique A with island grains**: `self.GB` / `self.GBCoords` now include island grains, and `self.GB_holes` lists the islands each host encloses.
- **Removed**: `pyvoro` from the `[mesh]` extra; `src/upxo/scripts/` and `src/upxo/demos/` from the repository (demos now in [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos)); three unused modules that did not compile.

### [1.2.1] — 2026-09-22

Patch release, git tag `v1.2.1`, live on PyPI.

Non-exhaustive; see `CHANGELOG.md` for the full list:

- **2D grain-structure geometrification** (`pxtal/geometrification.py`): both techniques — `polygonised_grain_structure` (Technique A) and `GrainManifold2D` (Technique B) — now handle island grains (a grain fully enclosed by another) correctly. Several junction-point and boundary-segment topology bugs fixed. Technique A is roughly 15x faster; Technique B roughly 20-30% faster. New wiki page: [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification). New demo: `confMesh2d_compare_techniques.ipynb`.
- **`rasterio` retired** as a dependency. Raster-to-polygon tracing now goes through the new pure NumPy/Shapely `_sup/raster_polygonize.py`. The `[io]` extra is removed.
- **Dependency-resolution fixes:** `statsmodels` declared as a core dependency (was an undeclared, unconditional import); a `netlsd` import in `netops/kcmp.py` that defeated its own optional-import guard is now lazy, matching the guard.
- Several correctness fixes in `repqual/`, `pxtal/`, and `geoEntities/` (grain-network representativeness assessment, twin-overlap handling, ring cloning).

### [1.2.0] — 2026-09-11

Minor release on branch `dev` (git tag `v1.2.0`).

Already recorded in CHANGELOG (non-exhaustive):

- **2D conformal meshing:** `confMesh2dGMSH` / `gsmesh2d.mesh_gs` is the supported path; `confMesh2d` (pygmsh) is deprecated. Grain-coloured plot, Abaqus INP export (`export_confmesh2d_inp`), `from_geometric_pxtal`, island/void interiors, physical ELSETs. Official demos: `confMesh2d_gmsh`, `confMesh2d_export`, `confMesh2d_mcgs`, `confMesh2d_geometrify`, `confMesh2d_technique_b`; capability notebooks `tri_vs_quad`, `islands_voids`, `voronoi`, `size_field`, `quadratic`, `quality`, `nsets`. Optional extra `[mesh]` includes `gmsh>=4.13`.
- **3D GB-conformant:** `upxo.meshing.gbconformant.d3v2p0` (`mesh_voxels`, Gmsh interface remesh, `export_tets_abaqus`). See [GB-conformant 3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D)
- `confMesh3d` SurfaceNets path remains (optional surface remesh / TetGen backend)
- Centralized `reporting/` plus FM-steel / twinned raw export
- Twinned FCC self-representativeness and CSL grain-role metrics
- FM steel packet mean orientation and 2D slice metrics
- Visualisation helpers (voxel/LFI comparison, IPF key, pole-figure overlays)

### [1.1.0] — 2026-08-04

Described in CHANGELOG as the **first official PyPI release**, including:

- `pxtal/fm_steel_3d/` and `pxtal/twinned_simple_3d/` pipelines  
- `meshing/confMesh3d/` conformal tet stages  
- `material/` registry refactor  
- Ops helpers (`gbpoint_ops`, `neighops`, `morphops`, `labelops`, `fdbops`)  
- EBSD integration notes, expanded docs/workflows, large test additions  

Post-releases on 1.1.0 (up to **`1.1.0.post4`**) were published to TestPyPI only; the first PyPI release is `1.2.0`.

### [1.0.0] — development only

CHANGELOG marks **1.0.0** as development-only / never published as the public PyPI “first release” story for 1.1.0.

### Deferred items (called out in CHANGELOG)

Examples listed under “Not Included (Deferred)” in the 1.1.0 section (subject to change): Metropolis-acceptance refinement out of scope; some GB-energy/crystallography coupling deferred; multi-CSL beyond Σ3 paths deferred, etc.

---

## Wiki vs CHANGELOG accuracy

The **wiki** is kept aligned with **current importable APIs** (e.g. `FMSteel3DBase`, EBSD **`.ctf`/`.crc`**, LFI naming, empty DAMASK stubs).  

CHANGELOG text from the 1.1.0 release write-up may still mention older or marketing-style names (e.g. CIF/HDF5 EBSD, `FMSteelGenerator`). Prefer:

| Topic | Prefer |
|---|---|
| How to call code today | Wiki + Sphinx API |
| What shipped in a release narrative | CHANGELOG.md |
| Exact installed version | `upxo.__version__` / PyPI |

---

## Contributing to the changelog

When preparing a release (maintainers):

1. Update `CHANGELOG.md` with Added / Changed / Fixed / Infrastructure.  
2. Bump `version` in `pyproject.toml`.  
3. Publish via the project’s release process (see `.github/workflows/publish.yml` if used).  
4. Optionally refresh wiki pages that describe new user-facing features.

See [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing).

---

## Citation of a specific version

For papers, cite the SoftwareX article ([Citation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Citation)) **and** state the package version (`upxo.__version__`) and, if useful, the git commit.
