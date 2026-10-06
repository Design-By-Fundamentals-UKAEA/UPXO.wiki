# Meshing

UPXO generates FE meshes directly from grain structures: grain-boundary-conformant meshes in 2D and 3D, and non-conformant (regular grid) meshes with grain identity carried as element sets.

---

## 2D conformant meshing

**Supported path:** `meshing/gsmesh2d.py`'s `mesh_gs(cells, method='conformal', mesh_size_gb=..., mesh_size_bulk=..., recombine_to_quads=...)` and `meshing/conformal_mesher2d.py`'s **`confMesh2dGMSH`**. Requires the `gmsh` Python package (`pip install upxo[mesh]` or `pip install gmsh`).

`mesh_gs` flattens grain polygons (`{grain_id: Polygon | MultiPolygon}`) and calls `confMesh2dGMSH.femesh_gmsh`. One Gmsh plane surface is built per grain polygon, with island/inclusion grains carved out as holes. Shared grain-boundary curves are tagged once (not duplicated per grain). A distance-based mesh-size field refines element size near grain boundaries. Output is triangles, or quads if `recombine_to_quads=True`. Linear or quadratic elements are both supported. `from_geometric_pxtal(...)` is the drop-in replacement for the old pygmsh constructor.

![Conformal mesh by grain](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/geometrification/06_mesh_by_grain.png)

*`plot_by_grain()` output: one colour per grain ELSET, GB curves overlaid.*

The grain polygons themselves come from a separate geometrification stage (label image → Shapely polygons), not from `meshing/`. Two independent implementations exist: see [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification).

For a real EBSD label image (rather than an MC-simulated one) feeding this same path, including grain-averaged Bunge-Euler material export, see [EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D).

After meshing:

- `form_elsets_gmsh()` — per-grain element sets (Gmsh physical groups)
- `build_boundary_nsets()` / `build_gb_nset()` — face and GB node sets
- `plot_by_grain()` → `viz.meshviz.plot_conformal_2d_by_grain` (grain-coloured fill, optional NSETs)
- `export_abaqus_inp(path, plane='stress'|'strain')` → `writer_ABQ.export_confmesh2d_inp` (compact 1..N nodes; CPS3/CPS4 or CPE3/CPE4; `GRAIN_*` ELSETs; `NS_LEFT`/`RIGHT`/`TOP`/`BOTTOM`/`GB`)

`mesh_gs(method='non_conformal')` raises `NotImplementedError` — the orchestrator only routes to the conformal backend. Non-conformal meshing exists (below) but isn't wired into this unified function yet.

**Deprecated:** `confMesh2d` (pygmsh) still exists in the same file and emits `DeprecationWarning`. New code must use `confMesh2dGMSH` / `mesh_gs`.

Tracked demos (`dev` / `main`): `confMesh2d_gmsh.ipynb` (canonical), `confMesh2d_export.ipynb`, `confMesh2d_mcgs.ipynb`, `confMesh2d_geometrify.ipynb`, `confMesh2d_technique_b.ipynb`, `confMesh2d_compare_techniques.ipynb`, plus capability notebooks `confMesh2d_tri_vs_quad`, `confMesh2d_islands_voids`, `confMesh2d_voronoi`, `confMesh2d_size_field`, `confMesh2d_quadratic`, `confMesh2d_quality`, `confMesh2d_nsets` under [`confMesh/`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/tree/dev/confMesh). See [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks).

`meshing/elemOps.py` provides the shared element-level utilities both mesher classes use: aspect-ratio quality metrics, element connectivity and n-th-order neighbour queries, and distance-to-grain-boundary banding.

---

## Non-conformant meshing

`meshing/nonConformalMesher.py`'s `nonConformalMesher` class builds a regular structured grid (uniform element size in x/y[/z]) and assigns grain identity as element-set membership, read from the label/grain-ID array (`lfi`) at each element's grid location — one `*Elset` per grain, not a per-element scalar field. Classmethod constructors exist for `quad`, `tri`, `hex`, and `tet` elements, and `.mesh(analysis_package='abaqus'|'moose'|'damask')` builds and exports the mesh. Only the quad4/quad8 path is functional end to end; the hex and tet constructors exist but their element-generation internals are not implemented, so calling them will not produce a mesh.

An older, narrower predecessor, `meshing/mesher_2d.py`'s `mesh_mcgs2d` class, does the same thing for quad4 elements only, works only on Monte Carlo simulation output on a square lattice, and writes its own Abaqus `.inp` directly rather than going through a shared exporter. It is not used by `nonConformalMesher.py` and is not shared infrastructure for the conformal path.

---

## 3D GB-conformant tetrahedra: `gbconformant.d3v2p0`

**Current voxel-interface path** on `main` / `dev`. Package: `upxo.meshing.gbconformant.d3v2p0`. Faster versions of the slow stages (Gmsh remeshes, validation, surface angle repair, tet meshing, smoothing, swaps), with the same functions plus `backend` / `n_workers`: `upxo.meshing.gbconformant.d3v2p1`. Demo notebook: [`confMesh/tet_mesh_v2p1_A.ipynb`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/blob/dev/confMesh/tet_mesh_v2p1_A.ipynb) in [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos).

`mesh_voxels(labels, …)` splits each voxel into six tets on a shared diagonal, then Laplacian-smooths (optional quality optimisation). Later modules remesh shared interfaces in Gmsh, close RVE caps, generate conforming grain tets, and write partitioned C3D4 via `abaqus_export.export_tets_abaqus`.

Full map, CLI, and stage table: **[GB-conformant 3D (d3v2p0, d3v2p1)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D)**. Operator manual: `src/upxo/meshing/gbconformant/d3v2p0/README.md`.

This is independent of `confMesh3d` (below). Do not mix the two pipelines in one job.

---

## 3D SurfaceNets tetrahedral meshing: `meshing/confMesh3d/`

Takes a labelled voxel array and produces a conformant tetrahedral mesh, in five stages:

1. **`surface_nets.py`** — `run_surface_nets(lgi, voxel_size, config)` extracts a multi-label boundary surface from the voxel array using VTK's `vtkSurfaceNets3D`. The array is padded with a wall label on all six faces first, so the outer RVE boundary is captured as a surface too; wall-adjacent points are then snapped back onto the exact RVE face planes to undo smoothing overshoot. `apply_volume_correction()` iteratively displaces surface normals to conserve each grain's voxel-count volume.
2. **`complex_builder.py`** — `build_conformal_surface_complex(...)` triangulates the surface output and welds shared vertices into one global vertex table (tolerance-based). Triangles are grouped by which grain pair they separate. The result is a `ConformalSurfaceComplex`: a shared-vertex triangle mesh with per-triangle grain-adjacency metadata, not a full simplicial complex with typed edge/vertex cells.
3. **`validation.py`** — `validate_surface_complex(...)` checks the surface complex before tetrahedralization: zero-area triangles, watertightness (via `trimesh`, with automatic winding repair), RVE-bounds violations, and volume conservation against the voxel count. This runs before meshing, not as a post-mesh element-quality check.
4. **`volume_mesh.py`** — `generate_conformal_tet_mesh(...)` builds a gmsh discrete-entity model directly from the surface complex (vertices and triangles added by hand via `addElementsByType`, not reconstructed from a B-rep), assembles a signed volume per grain, and calls `gmsh.model.mesh.generate(3)`. No tetgen is used anywhere in this pipeline — tetrahedralization goes entirely through gmsh. Output is linear (`C3D4`) or quadratic (`C3D10`) tets, selected via config.
5. **`export.py`** — `export_conformal_mesh(...)` writes a partitioned Abaqus `.inp` file set: nodes, elements, per-grain element sets, twin-role element sets, RVE-face node sets, one material per grain (Bunge-Euler angles from quaternion orientation), and section assignments. Two of the written files, interactions and steps/output definitions, are stubs — `export.py` writes them with an explicit runtime warning that the export is not simulation-ready without manual edits for periodic BCs, tie constraints, contact, and step/BC/output definitions. `ExportConfig.extra_formats` can additionally route through `meshio.write()` for `vtk`/`xdmf`/`vtu`.

Every stage's parameters (mesh-size bounds, weld tolerance, volume tolerance, gmsh algorithm choice, element order, export format) are dataclasses in `config.py`.

---

## Output formats

- **Abaqus `.inp`** — 2D conformal via `confMesh2dGMSH.export_abaqus_inp` / `writer_ABQ.export_confmesh2d_inp` (keyword file with ELSETs/NSETs). Linear CPS3/CPS4 or CPE3/CPE4; quadratic **CPS6/CPE6** (6-node tri) and **CPS8/CPE8** (8-node quad) from connectivity width. Native Gmsh formats remain available through `femesh_gmsh(..., formats=['msh', 'vtk', ...])`. 3D voxel-interface path: `gbconformant.d3v2p0.abaqus_export.export_tets_abaqus`. 3D SurfaceNets path: `confMesh3d/export.py`.
- **Gmsh `.msh`** — functional and documented for the 2D path (`confMesh2dGMSH.femesh_gmsh(..., formats=['msh', ...])`, a direct `gmsh.write()` call). For 3D, `ExportConfig.extra_formats` falls through to `meshio.write()` for an unrecognised extension like `'msh'`, but this is not a dedicated, tested code path the way `vtk`/`xdmf`/`vtu` are.
- **VTK / VTU / XDMF** — via `pyvista`/`meshio`, documented and used for both 2D visualisation output and 3D `extra_formats` export.

For a purpose-built, non-conformal, voxel-per-element Abaqus export tied to the twinned FCC pipeline specifically (rather than the general `meshing/` package), see `AbaqusExporter3D` on the [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) page.

---

## Legacy pieces

`meshing/pxtalmesh_01.py`'s `geo_pxtal_mesh` is the `pygmsh`-based mesher `confMesh2d.femesh_pygmsh()` calls internally — part of the deprecated path, not the current default. `meshing/writer_ABQ.py` now also owns **`export_confmesh2d_inp`** (2D conformal INP) plus `write_elset` / `write_nset`. 3D partitioned INP: `d3v2p0.abaqus_export` (voxel-interface) and `confMesh3d/export.py` (SurfaceNets).

---

## Not implemented

Periodic boundary condition mesh generation does not exist. The only trace of it is the stub warning in `confMesh3d/export.py`'s interactions file — no periodic node-pairing, mesh conformity enforcement across periodic faces, or constraint-equation generation exists anywhere in `meshing/`.

`interfaces/damask/` and `interfaces/moose/` are empty packages (an `__init__.py` each, no code). `interfaces/abaqus/upxo_aba.py` is a standalone Abaqus/CAE script, run inside Abaqus itself against exported Voronoi tessellation coordinate files, using Abaqus's own native face partitioning — it does not import from or consume mesh objects produced by `meshing/`.
