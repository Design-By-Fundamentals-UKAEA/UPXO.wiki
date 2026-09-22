# 2D Grain Structure Generation

UPXO generates 2D polycrystalline grain structures by two independent routes: **Monte Carlo grain growth (MCGS2D)** and **Voronoi tessellation (VTGS2D)**. MCGS is physics-based and time-evolving; VTGS is geometry-based and instantaneous. Most users start with MCGS2D via `gschar1.ipynb`.

Dimensionality is not a separate class: the same `mcgs` class runs 2D or 3D according to the Excel dashboard (`dim`). This page covers 2D only. For 3D, see [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation).

---

## Monte Carlo Grain Structure (MCGS2D)

### What it does

MCGS2D runs a Q-state Potts model on a 2D lattice. Each lattice site holds a spin (orientation index). Sites flip according to a Boltzmann acceptance criterion that favours fewer unlike-spin neighbour pairs, so grain boundaries shrink and grains coarsen with Monte Carlo time.

One Monte Carlo Step (MCS) is one full sweep over the lattice (order of *N* attempted flips for *N* sites). Saved MCS values are **time slices** (`tslice` / `gsid`). Each saved slice becomes a grain structure after `detect_grains()`.

### Entry point and pipeline

```python
from upxo.ggrowth.mcgs import mcgs

# Load parameters from an Excel dashboard (grid, Q, MCS, algorithm, save intervals, …)
pxt = mcgs(input_dashboard='path/to/input_dashboard.xls')

# Run Potts simulation; spin field is pxt.S; saved slices are indexed by pxt.m
pxt.simulate()

# Connected-component grain detection on every saved time slice
pxt.detect_grains()

# Grain structure at the last saved MCS
tslice = pxt.m[-1]
gs = pxt.gs[tslice]   # mcgs2_grain_structure
print(gs.n)           # number of grains
print(gs.lgi.shape)   # labelled grain image (2D int array)
```

Optional constructor flags on `mcgs` / `grid`:

| Argument | Role |
|---|---|
| `study` | `'independent'` (default dashboard-driven run), `'para_sweep'`, `'restart'` |
| `input_dashboard` | Path to the Excel control file |
| `consider_NLM_b` / `consider_NLM_d` | Non-locality matrix options |
| `AR_factor` / `AR_GrainAxis` | Aspect-ratio growth bias (elongated grains) |
| `display_messages` | Console verbosity |

`simulate()` also accepts `rsfso` (second-order neighbour radius scale), `user_LIWM` / `LIWM` (local interaction weight matrix), and `verbose`.

### Excel dashboard

All primary simulation controls come from the dashboard, loaded by `upxo.interfaces.user_inputs.gather_user_inputs.load_uidata`. Template and example files live under:

`src/upxo/interfaces/user_inputs/`

Useful 2D examples include:

| File | Typical use |
|---|---|
| `input_dashboard.xls` | Default template |
| `gschar1.xls` (with demo notebook) | First-run characterisation pipeline |
| `mcgs2d_100x100_m50_q10_mcalg201.xls` | Explicit 100×100, Q=10, alg 201 |
| `input_dashboard_for_testing_50x50_alg202.xls` | Small test grid, alg 202 |
| `a_01.xls` … `a_09.xls` | Additional study templates |

Dashboard blocks map into attributes on the `mcgs` instance: `uigrid` (domain and spacing), `uisim` (Q, MCS, algorithm, Boltzmann settings), `uigsc` (grain characterisation prefs), `uiint` (save intervals), `uigsprop`, `uigeomrepr`, `uimesh`.

Key simulation knobs (names as used in code / sheets):

- **Grid** — `xmin/xmax/xinc`, `ymin/ymax/yinc`, `dim=2`
- **Q / states** — number of spin values (`uisim.S` / state count in the sheet)
- **MCS** — total Monte Carlo steps and which steps to save
- **Temperature** — Boltzmann factor / kT-related settings in `uisim`
- **Algorithm** — `mcalg` string selecting the 2D kernel (see below)
- **Algorithm hops** — multi-algorithm sequences are parsed into `algo_hops`, but **2D with hops is not implemented** (`start_algo2d_with_hops` raises `NotImplementedError`)

### 2D algorithms (`algorithms/`)

`simulate()` dispatches 2D work in `start_algo2d_without_hops` based on `uisim.mcalg`:

| `mcalg` | Module | Notes |
|---|---|---|
| `200` | `upxo.algorithms.alg200` | Standard Potts-style loop with non-locality matrix (NLM) weighting |
| `201` | `upxo.algorithms.alg201` | Variant with extra second-order neighbour scaling (`rsfso`) |
| `202` | `upxo.algorithms.alg202` | Weighted neighbour energy (`ALG-202`) |

All three use Numba-jitted inner loops over the spin field `S` and write temporal grain-structure objects keyed by MCS. Other algorithm modules in `algorithms/` (e.g. `alg220`–`alg230`, `alg300*`) are for other / 3D paths and are not selected by the 2D dispatcher above.

### After simulation: grain objects

- `pxt.S` — final spin field (before or independent of labelling)
- `pxt.m` — list of saved MCS indices
- `pxt.gs[tslice]` — `upxo.pxtal.mcgs2_temporal_slice.mcgs2_grain_structure`
- `gs.lgi` — labelled grain image (integer grain IDs; 0 is background)
- `gs.n` — grain count
- `gs.char_morph_2d(...)` — morphology (prefer `use_version=2`)
- `gs.find_neigh(...)` — first-order grain neighbours → `gs.neigh_gid`

Minimal characterisation and visualisation:

```python
gs.char_morph_2d(
    use_version=2,
    npixels=True,
    area=True,
    aspect_ratio=True,
    solidity=True,
    make_skim_prop=True,
)

import matplotlib.pyplot as plt
plt.imshow(gs.lgi, cmap='tab20')
plt.title(f'tslice {tslice}, n={gs.n}')
plt.show()
```

See [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) for property flags, neighbour graphs, and EBSD-oriented analysis.

### Demo notebooks (MCGS2D)

| Notebook | Location | Role |
|---|---|---|
| **gschar1.ipynb** | `src/upxo/demos/gschar/` | **Recommended start** — full 2D MC + detect + morphology |
| mcgs2d01.ipynb | `src/upxo/demos/gsgen/` | Compact generation example |
| mcgs2d02 / 07 / 09 | `src/upxo/demos/gschar/` | Further 2D MC workflows |
| gschar1a … gschar8a | `src/upxo/demos/gschar/` | Extended characterisation series |

Pair `gschar1.ipynb` with `gschar1.xls` in the same folder (or point `input_dashboard` at a copy under `interfaces/user_inputs/`).

### Parameter sweeping (MCGS ensembles)

`upxo.parswep.mcgs2d_parameter_sweeping.parameter_sweep` is the class for multi-run 2D studies (algorithm / parameter sensitivity, grain-growth research). It stores each polycrystal under instance keys, keeps UI blocks as `self.ui*`, and can hold mesh instances per MCS. Default algorithm id in that module is `'200'`.

This is research-oriented infrastructure, not the day-one path. Single-structure users should stay on `mcgs` + one dashboard.

### Representativeness of MC time slices

To rank which saved MCS slices best match an EBSD (or other) reference morphology, use `upxo.repgen.repgen2dmcgs.repgen2d` — grain-count filters then Wasserstein / energy-distance ranking. Details: [Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment).

### Surrogate training-data export

`upxo.surrModelOps.SModelJobs.mcgs2d_Surrogate` batch-runs many independent 2D MC simulations and writes labelled grain-ID arrays of every temporal slice to disk. It produces datasets only; it does not train a model.

---

## Voronoi Tessellation (VTGS2D)

### What it does

VTGS2D builds a polycrystal by placing seed points in a rectangular domain and computing the Voronoi partition. Boundaries are straight; there is no growth kinetics. Seed placement can be random, dart-sampled, or Poisson-disk (Bridson), optionally iterated until a **target mean grain area** (and deviation) is met.

### Entry point

```python
from upxo.pxtal.vortess2d import gtess2d

repr_prop = {
    'area': {
        'mean': {'val': 50, 'dev': 7.5},
        'consider_boundary_grains': True,
    }
}

# Poisson-disk seeds, multiple independent instances
gset = gtess2d.from_seed_points(
    sp_input='gen',
    xbound=[0, 100],
    ybound=[0, 100],
    sp_distr='random',
    gr_tech='pds',
    smp_tech='bridson1',
    lean='veryhigh',
    char_length=[4.5],
    ntrials=100,
    n_instances=2,
    repr_prop=repr_prop,
    k_char_length_inc=0.05,
    k_char_length_dec=0.05,
)

gset.plot(instance=1)
```

Dart / random gridding alternative (from the class docstring):

```python
gset = gtess2d.from_seed_points(
    sp_input='gen',
    xbound=[0, 100],
    ybound=[0, 100],
    sp_distr='random',
    gr_tech='random',
    smp_tech='dart',
    lean='veryhigh',
    char_length=[4.5],
    niter=10,
    ntrials=100,
    n_instances=2,
    repr_prop=repr_prop,
)
```

### Constructors

| Constructor | Status | Role |
|---|---|---|
| `gtess2d.from_seed_points(...)` | Implemented | Primary path — generate or load seeds and tessellate |
| `gtess2d.from_geometrified_mcgs2d(polgs)` | Implemented | Wrap already polygonised MCGS2D geometry as a `gtess2d` |
| `gtess2d.from_shapely_mulpolygon(...)` | **NotImplementedError** | Stub |
| `gtess2d.from_geometry_link(...)` | **NotImplementedError** | Stub |

Important `from_seed_points` arguments:

| Argument | Meaning |
|---|---|
| `sp_input` | `'gen'` generate seeds, or `'load'` with `seed_coords` |
| `xbound` / `ybound` | Domain `[min, max]` |
| `nsp` | Nominal seed count when not driven purely by `char_length` |
| `n_instances` | Ensemble size (independent realisations) |
| `nsp_dev_ninstances` | Allowed % deviation in seed count across instances |
| `gr_tech` | `'pds'` (Poisson disk) or `'random'` |
| `smp_tech` | `'bridson1'`, `'dart'`, `'uniform'` |
| `char_length` | Characteristic spacing; larger → fewer seeds → larger grains |
| `ntrials` / `niter` | Representativeness iteration budget |
| `repr_prop` | Target morphology (e.g. mean area ± dev) |
| `k_char_length_inc` / `dec` | Adaptive step for spacing when chasing `repr_prop` |

### High-fidelity tessellation options

`gtess2d.from_seed_points` also accepts a set of kwargs that go beyond basic seeding, implemented in `upxo.pxtal.voronoi_tessellation_2d.engine` (`generate_voronoi_2d`, `coerce_bounds_2d`):

| Argument | Meaning |
|---|---|
| `periodic` | `(periodic_x, periodic_y)` tuple of bool. Enables Periodic Boundary Conditions along either axis for a fully periodic RVE. Default `(False, False)` |
| `weights` | Per-seed array `(N,)` for Laguerre / power-diagram (weighted Voronoi) tessellation. `None` gives a standard unweighted Voronoi. Default `None` |
| `cvt_iterations` | Number of Lloyd relaxation iterations for Centroidal Voronoi Tessellation (CVT), producing more regular, equiaxed seeds/grains. `0` disables CVT and uses the seeds as given. Default `0` |
| `perturb_factor` | Magnitude of non-linear grain-boundary interface perturbation (curvature), applied while preserving manifold triple-junctions. `0` disables perturbation. Default `0.0` |
| `bounds` | `[[xmin, xmax], [ymin, ymax]]` (or any format accepted by `coerce_bounds_2d`). Overrides `xbound`/`ybound` when given |

These combine with direct coordinate input — pass an `(N, 2)` array or an `MPoint2d` instance as `sp_input` (or `seed_coords` with `sp_input='load'`) instead of generating seeds:

```python
import numpy as np
from upxo.pxtal.vortess2d import gtess2d

seeds = np.array([
    [10.0, 10.0], [30.0, 10.0], [50.0, 10.0],
    [20.0, 30.0], [40.0, 30.0],
    [10.0, 50.0], [30.0, 50.0], [50.0, 50.0],
])
bounds = [[0.0, 60.0], [0.0, 60.0]]

# High-fidelity tessellation: periodic RVE, CVT-relaxed seeds, curved boundaries
tess = gtess2d.from_seed_points(
    seeds,
    bounds=bounds,
    periodic=(True, True),     # Periodic Boundary Conditions
    cvt_iterations=5,          # Lloyd relaxation iterations
    perturb_factor=0.03,       # Boundary interface curvature
)

pxtal = tess.pxtals[1]         # Shapely MultiPolygon of grains
print(f"Number of grains: {len(pxtal.geoms)}")
```

`weights` (Laguerre / power-diagram) is passed the same way, as an `(N,)` array matching the seed count, to bias cell size per seed independently of CVT/PBC. See `docs/workflows.rst` (Workflow 1b) in the main repo for the full worked example, including feeding the resulting `pxtal` into `confMesh2dGMSH.from_geometric_pxtal` for conformal FE meshing.

### Geometry and feature ops (high level)

Once built, a `gtess2d` instance exposes multi-instance geometry: `pxtals`, morphological / topological property stores (`mprop`, `tprop`), feature databases, neighbour search (`find_On_neigh`), grain-boundary zone shrinking (`sf_gbz`), plotting (`plot`, `plot_cells`), and hierarchical subdivision hooks (`add_subcells`, `partition_cells`, `voronoi_subdivision` — several marked incomplete in source notes).

Use `instance=` consistently (1-based instance ids) when calling plot / neighbour / geometry-link methods.

### Demo notebooks (VTGS2D)

| Notebook | Location | Role |
|---|---|---|
| vtess2d01.ipynb | `src/upxo/demos/gsgen/` | Representative generation with `repr_prop` + PDS |
| vtess2d06.ipynb | `src/upxo/demos/gsgen/` | Survey of `gtess2d` instantiation options |

---

## Choosing MCGS2D vs VTGS2D

| Criterion | MCGS2D | VTGS2D |
|---|---|---|
| Physics of growth | Yes (Potts coarsening) | No |
| Grain boundary shape | Curved / lattice-staircased | Straight (Voronoi edges) |
| Time history | Multiple `tslice`s | Single snapshot (per instance) |
| Control of mean size | MCS duration + Q + algorithm | Seed spacing / `repr_prop` |
| Ensemble | Multiple runs or parameter sweep | `n_instances` on one call |
| FE mesh readiness | After detect + optional polygonise / mesh modules | Native cell geometry closer to conformal mesh workflows |
| Best first step | `gschar1.ipynb` | `vtess2d01.ipynb` |

---

## Downstream of a 2D structure

Generation is only the first stage. Typical next steps in this codebase:

1. **Characterise** — `gs.char_morph_2d`, `gid_ops`, `netops` ([Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation))
2. **Clean / edit** — small-grain merge (`pxtalops.gssmooth2d`), grid resample (`gsdataops.grid_ops`)
3. **Assess representativeness** — `repqual`, `repgen2d` ([Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment))
4. **Geometrify** (2D conformal meshing only) — label image to Shapely polygons ([2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification))
5. **Mesh** — conformal / non-conformal FE meshes ([Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing))
6. **Export** — Abaqus and other I/O ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO))
7. **Visualise** — matplotlib / Plotly / PyVista ([Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation))

Annotated end-to-end scripts also live in the Sphinx **Workflows** page of the API docs: https://design-by-fundamentals-ukaea.github.io/UPXO/workflows.html

---

## Source map (2D generation)

| Path | Role |
|---|---|
| `src/upxo/ggrowth/mcgs.py` | `grid` / `mcgs` classes, `simulate`, `detect_grains`, 2D/3D dispatch |
| `src/upxo/algorithms/alg200.py` … `alg202.py` | Active 2D Potts kernels |
| `src/upxo/pxtal/mcgs2_temporal_slice.py` | `mcgs2_grain_structure` per time slice |
| `src/upxo/pxtal/vortess2d.py` | `gtess2d` Voronoi polycrystals |
| `src/upxo/interfaces/user_inputs/` | Excel dashboards + `load_uidata` |
| `src/upxo/parswep/mcgs2d_parameter_sweeping.py` | Multi-run MC parameter studies |
| `src/upxo/repgen/repgen2dmcgs.py` | Rank MC slices vs reference |
| `src/upxo/demos/gschar/`, `src/upxo/demos/gsgen/` | Runnable notebooks |

---

## Status notes (verified against current source)

- **2D algorithm hops** (`start_algo2d_with_hops`) — not implemented.
- **`gtess2d.from_shapely_mulpolygon` / `from_geometry_link`** — stubs (`NotImplementedError`).
- **Spatial temperature-gradient demos** under `demos/spatialGradients/` are experimental scripts (largely 3D-oriented), not a polished 2D public API.
- Old wiki “Coming soon” items (parameter sweeping, spatial GS control) partially exist as modules/demos but are not the primary supported path for new users; prefer the MCGS dashboard and `gtess2d.from_seed_points` workflows above.
