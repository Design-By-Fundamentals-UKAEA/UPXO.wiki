# Testing and Coverage

UPXO has a [pytest](https://pytest.org) suite under `tests/` in the repository root, run automatically on every push to `dev` and on pull requests to `main`.

**275 tests, 270 passing, 5 skipped** (Windows; 6 skipped on the Ubuntu CI runner — see [Known Limitations](#known-limitations)) spanning 20 modules across the codebase: core data/grid/grain-ID utilities, the FM Steel 3D grain-structure pipeline (grains → parent-austenite-grain clustering → blocks → orientations → sub-blocks), the twinned FCC 3D pipeline's geometric operations, the Material registry, and the texture/crystallography engine (FCC orientation sampling, symmetry groups, pole figures).

Coverage is deliberately deepest where correctness is hardest to verify by eye: crystallographic symmetry-group orders, geometric invariants (solidity ≤ 1, exact connected-component partitions), reproducibility under a fixed random seed, and round-trip numerical checks against hand-derived reference values.

---

## CI Environment

| Item | Detail |
|---|---|
| Runner | ubuntu-latest (GitHub-hosted) |
| OS | Ubuntu Linux |
| Python | 3.13 |
| Trigger | Push to `dev`; pull requests to `main` |
| Excluded | pyvista / VTK (requires OpenGL — not available on the Ubuntu runner) |
| Test command | `pytest tests/ -v` |

> **OS note:** UPXO is developed and verified locally on **Windows 11**, where pyvista (which bundles VTK) is installed, so all 275 tests execute there. The CI runner is Ubuntu Linux without VTK; the one VTK-dependent test (`_merge_small_grains`, see below) skips cleanly there instead of failing.

Workflow definition: [`.github/workflows/test.yml`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/.github/workflows/test.yml)

---

## What Is Tested

### FM Steel 3D pipeline — the deepest integration coverage in the suite

A session-scoped 20×20×20-voxel Voronoi-like grain structure is built once and chained through the entire hierarchy, so the fixture itself is an end-to-end pipeline exercise, not just isolated unit calls.

| File | Target | Tests | Highlights |
|---|---|---|---|
| `fm_steel_3d/test_backend.py` | `FMSteel3DBase`, `FMSteel3DWithPAGs`, `FMSteel3DWithBlocks`, `FMSteel3DWithOrientations`, `FMSteel3DWithSubBlocks` | 42 | Physical-size scaling exact to `voxel_size³` (`pytest.approx`); **solidity ≤ 1.0 invariant** explicitly guarding against a convex-hull-from-centres-instead-of-corners bug class; parent↔child ID map consistency across every hierarchy level; reproducibility (same seed → same PAG count; 10 different seeds → more than one distinct outcome, guarding against broken/no-op seeding) |
| `fm_steel_3d/test_pag_clustering.py` | `pag_clustering_3d` (greedy MIS, simultaneous clustering, singleton repair) | 19 | Hand-built grid-graph adjacency for exact reasoning; maximal-independent-set correctness; every grain clustered exactly once; cap-on-packets-per-PAG enforced even at distribution extremes; singleton-repair edge cases (two adjacent singletons merge, absorption into a neighbour with spare capacity, truly isolated grains stay singleton); statistical comparison showing lever3's singleton rate beats lever1/lever2 on a real 30³ Voronoi structure |
| `fm_steel_3d/test_pag_technique_selector.py` | `pag_technique_selector_3d.generate_pags` (Technique A/B orchestrator) | 14 | Parametrized across every lever; retained-austenite tagging invariants (retained PAGs never mix with transforming grains); `pag_grain_fraction=1.0` → zero isolated grains; invalid technique/lever both raise `ValueError` |
| `fm_steel_3d/test_gui.py` | `pxtal.fm_steel_3d.gui.app.App` (Tkinter) | 26 | Sweeps and instantiates **every registered page class** reachable from the sidebar across both pipeline modes (≥24 classes) to catch routing regressions; session save/load JSON round-trip; regression guard that a deliberately-removed dead page class (`RunPage`) stays removed. Skips on CI (no display); guarded by `pytest.importorskip("tkinter")` |

### Texture & crystallography — dense numerical-correctness coverage

| File | Target | Tests | Highlights |
|---|---|---|---|
| `test_fcc.py` | `texOps.fcc.FCCTexture`, `fcc_symmetrise_ori`, `rand_uniform_so3` | 12 | **Goss and Cube orientations each generate exactly 24 distinct symmetric variants** — the FCC proper-rotation symmetry group order; sample-symmetry (RD/TD/ND) group closure verified for group sizes 1/2/4/4; crystal×sample combination gives exactly 96 (24×4) unique orientations for a general component, 24 for symmetry-axis-aligned ones; volume-fraction allocation sums exactly to N; orientations validated in canonical Euler ranges, quaternions normalized with `w≥0`, rotation matrices with `det=+1` |
| `test_xphy.py` | `viz.xphy.pole_figure.PoleFigure`, `cubic_symmetry_operators`, `matrix_to_quat` | 9 | Hand-derived 90°-about-Z rotation matrix converts to the exact expected quaternion; pole-family counts after antipodal deduplication verified exactly ({100}→3, {110}→6, {111}→4); stereographic/equal-area projection geometry (pole along Z → origin; lateral pole → exactly unit radius in both projections); generalized crystal symmetries (hexagonal→12 ops, orthorhombic→4, triclinic→1); large-dataset (4500-point) chunked-calculation code path exercised deliberately |

### Twinned FCC 3D pipeline — geometric operations

| File | Target | Tests | Highlights |
|---|---|---|---|
| `pxtalops/test_grain_splitting_3d.py` | `grain_splitting_3d.split_grains_geodesic`, `size_balance_metrics` | 15 | Sub-regions exactly partition each original grain's voxel set; **every sub-region verified to be a single connected component** via `cc3d`; `sub_to_grain` mapping bidirectionally consistent and exhaustive; requesting more sub-regions than available voxels never creates empty regions; exact `min_max_ratio == 1/97` on a deliberately-skewed distribution; scale-invariance of balance metrics |
| `pxtal/test_vortess3d.py` | `pxtal.vortess3d.gtess3d` | 10 | Construction from raw seeds and from `MPoint3d`; full/partial periodic boundary conditions per axis; auto-inferred bounds; negative coordinates; malformed-bounds error path |
| `pxtal/test_gridops.py` | `pxtal.gridops.axis_intercept_grain_size` | 6 | Exact physical-unit scaling (`mean == nx*voxel_size`, `pytest.approx`) on a synthetic slab geometry; background label correctly excluded; invalid-axis error path |
| `pxtalops/test_gssmooth2d.py` | `pxtalops.gssmooth2d._merge_small_grains` | 1 | Guarded by `pytest.importorskip("vtk")` — see [Known Limitations](#known-limitations) |

### Material registry

| File | Target | Tests |
|---|---|---|
| `material/test_registry.py` | `MaterialRegistry`, `Provenance` | 13 — typed-instance ingestion, provenance metadata tracking, rejection of wrong-type/unregistered-category ingestion, soft-validation warnings, category re-registration |
| `material/test_processing.py` | `ProcessingStep`, `ProcessingRoute` | 13 — all known step types; thorough `last_deformation_step` logic across empty/mixed/multi-deformation routes; explicit enumeration of which step types count as deformation |
| `material/test_identity.py` | `MaterialIdentity`, `KNOWN_MATERIALS` | 6 |
| `material/test_texture.py` | `TextureComponentProfile` | 7 |

### Core data / grid / grain-ID utilities

| File | Target | Tests |
|---|---|---|
| `fdbOps/test_fdbops.py` | `fdbOps.add_feature_database_entry` | 9 — scalar/array/tuple/list payloads, overwrite semantics, dict/key-type error paths |
| `gsdataops/test_gid_ops.py` | `find_small_fids`, `find_boundary_fids2d`, `find_O1_neigh_2d` | 5 — includes a neighbour-**symmetry** check (A neighbours B ⟹ B neighbours A) |
| `gsdataops/test_grid_ops.py` | `section_from_3d`, `resample_grid_2d`, `rescale_grid_2d` | 4 — exact array-equality against numpy slicing |
| `propOps/test_morphops.py` | `volumes_with_bincount`, `volume_dict` | 9 |
| `imageOps/test_labelops.py` | `reindex_labels` | 7 |
| `gbops/test_gbpoint_ops.py` | `initialise_gbp`, `local_gbp_for_gid` | 7 |
| `netops/test_neighops.py` | `default_connectivity` | 5 |
| `statops/test_sampling.py` | `in_limits`, `bridson_uniform_density` (Poisson-disk) | 3 |
| `sup/test_data_ops.py` | `distance_between_two_points`, `calculate_angular_distance`, `find_outliers_iqr` | 4 — 3-4-5 triangle exact distance; orthogonal vectors ≈ π/2 |
| `sup/test_datatype_handlers.py` | `are_all_numbers`, `strip_str`, `DEEPCHECK_is_coord2d_list` | 5 |
| `smoke/test_version.py` | Package import + `upxo.__version__` | 1 |

### API-surface / smoke coverage (honest flag)

Three files check that documented functions exist and are callable, with parametrized/inferred signatures, rather than exercising full behavioral correctness — each wraps its checks in a defensive `try/except: pytest.skip` rather than asserting on numeric output:

| File | Target |
|---|---|
| `repgen/test_repgen2dmcgs.py` | `repgen2dmcgs` (2D MC grain-structure + EBSD texture characterization) |
| `viz/test_ebsdviz.py` | `ebsdviz` plotting/statistics helpers |
| `viz/test_vizDistr.py` | `vizDistr` distribution-comparison plots |

This is a deliberate choice, not an oversight — these modules construct real EBSD/plotting objects that are expensive or environment-sensitive to set up fully in CI. It's flagged here so the coverage claims above stay honest: this corner of the suite checks the API contract, not the numbers.

---

## Known Limitations

### VTK-dependent test — skips on CI, passes on Windows

`gssmooth2d` transitively imports VTK through `geometrification → mulsline2d / mulpoint2d → vtk`, which requires OpenGL system libraries not present on the GitHub Actions Ubuntu runner. Guarded with `pytest.importorskip("vtk")` — skips cleanly on CI, passes on Windows (pyvista/VTK installed). This is currently the only CI-vs-local discrepancy in pass count.

### GUI tests require a display

`fm_steel_3d/test_gui.py` needs Tkinter and a real (or virtual) display; guarded with `pytest.importorskip("tkinter")` plus a Linux/no-`DISPLAY` skip, and marked `@pytest.mark.gui` so it can be excluded via `pytest -m "not gui"` in headless environments that lack even a virtual display.

### The original 2D MCGS (Excel-driven) pipeline is only smoke-tested

The classic `mcgs()` → `simulate()` → `detect_grains()` → `char_morph_2d()` workflow requires an Excel dashboard file and significant compute time; `repgen2dmcgs`'s own tests check API surface only (see above), not behavioral output. This remains validated primarily through the demo notebooks (`gschar1.ipynb`, `gschar2.ipynb`) rather than pytest. (The newer FM Steel 3D pipeline, by contrast, now has deep integration coverage — see above.)

### No mesh export / FE-interface tests

`upxo.meshing` and `upxo.interfaces` (Abaqus, DAMASK, MOOSE, Dream.3D, DefDAP) are entirely untested by pytest — these depend on external FE tools and file formats that aren't practical to validate in a standard CI environment.

### Twinned FCC 3D GUI is untested

Unlike FM Steel 3D's GUI (`test_gui.py`, page-routing sweep), the twinned FCC 3D GUI (`pxtal.twinned_simple_3d.gui`) has no pytest coverage yet — it's the newest and fastest-moving part of the codebase.

### Single-OS CI runner

CI runs Ubuntu only; Windows-specific behaviour (e.g. the VTK path above) is verified by developers locally, not automatically.

---

## Roadmap

- **GUI test coverage for the twinned FCC 3D pipeline**, mirroring FM Steel 3D's page-routing sweep pattern
- **Deepen the three API-surface files** (`repgen2dmcgs`, `ebsdviz`, `vizDistr`) into real behavioral tests now that fixtures exist elsewhere in the suite to build on
- **A minimal MCGS integration smoke test** — verify `mcgs()` constructs and `simulate()` runs on a small parameter set without requiring an Excel file
- **Windows CI runner** — add a second CI job targeting `windows-latest` so the VTK-dependent path is verified automatically, not just locally

---

## Contributing Tests

Tests live in `tests/` and mirror the source package structure (`tests/gsdataops/` covers `gsdataops/`, `tests/fm_steel_3d/` covers `pxtal/fm_steel_3d/`, etc.). Shared fixtures are in `tests/conftest.py`. Follow the existing patterns for the area you're extending — exact-value assertions and invariant checks (as in `test_backend.py`, `test_fcc.py`, `test_xphy.py`, `test_grain_splitting_3d.py`) are preferred over existence-only checks wherever the computation is cheap enough to run in CI.
