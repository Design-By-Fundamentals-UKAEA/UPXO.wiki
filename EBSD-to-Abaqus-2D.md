# EBSD to Abaqus (2D)

Pipeline from a real 2D EBSD map to a conformal FE mesh in Abaqus `.inp` format, with one
material per grain carrying that grain's EBSD-measured orientation. All stages use existing,
independently-documented UPXO components; this page documents the additions that connect
them and the failure modes specific to real (as opposed to Monte-Carlo-synthetic) grain
boundaries.

```text
┌───────────┐   ┌────────────┐   ┌───────────────┐   ┌────────────────┐   ┌───────────┐   ┌──────────────┐
│ EBSD .ctf │ → │ EBSDReader │ → │ Label cleanup │ → │ Geometrification │ → │  Meshing  │ → │ Abaqus .inp  │
│ (DefDAP)  │   │ read+detect│   │ (this page)   │   │  Technique A     │   │ mesh_gs   │   │ Bunge-Euler  │
└───────────┘   └────────────┘   └───────────────┘   └────────────────┘   └───────────┘   │ materials    │
                                                                                            └──────────────┘
```

Demo notebook: `src/upxo/demos/ebsdOps/ebsd_to_abaqus_2d.ipynb`. Requires `pip install upxo[ebsd]`
(DefDAP) and `pip install upxo[mesh]` (Gmsh). No `.ctf`/`.crc` file is shipped in the
repository — the notebook points at a local file path and will not run without one.

---

## What this page covers

| Need | How UPXO helps |
|---|---|
| Read a real EBSD grain map with per-pixel measured orientation | `EBSDReader` ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO)) |
| Fix a grain id that ends up spread across disconnected pixel regions | `EBSDReader.split_disconnected_grains` (new) |
| Get one Bunge-Euler orientation per grain from per-pixel data | `EBSDReader.grain_average_euler_deg` (new) |
| Turn the pixel grain map into smooth polygons | Technique A, `polygonised_grain_structure` ([2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification)) |
| Mesh the polygons conformally | `mesh_gs` ([Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing)) |
| Write per-grain Abaqus materials carrying EBSD orientation | `writer_ABQ.export_confmesh2d_inp(material_format='bunge_euler', ...)` (extended) |

This page does not introduce a new geometrification or meshing technique — it documents how
an EBSD map feeds the existing ones, and the specific cleanup steps that real (pixel-noisy,
possibly cropped) EBSD data needs that a Monte-Carlo-generated label image does not.

---

## Pipeline (API)

| Stage | Call | Notes |
|---|---|---|
| Read + detect | `EBSDReader.from_file(path, min_grain_size, misori_tol)` | DefDAP-backed; `.ctf` native, `.crc` via DefDAP |
| Optional crop | `rdr.crop([xstart%, ystart%, xend%, yend%])` | Rectangular window; does not re-run grain detection |
| Characterise | `rdr.characterise(connectivity=4, min_grain_size=0)` | Fills unindexed/boundary pixels, relabels contiguous. See **Status notes** for the `min_grain_size` + `crop()` interaction |
| Split disconnected grains | `rdr.split_disconnected_grains(connectivity=4)` | New. See below |
| Grain-averaged orientation | `rdr.grain_average_euler_deg()` | New. See below |
| Geometrify + smooth | `polygonised_grain_structure(lfi, gids, None)` → `.pix_to_geom()` → `.smooth_gbsegs(...)` | Technique A |
| Mesh | `mesh_gs(cells, mesh_size_gb=..., mesh_size_bulk=..., mesh_algo=6)` | Conformal, triangles or quads |
| Export | `mesher.export_abaqus_inp(path, material_format='bunge_euler', grain_euler_deg=...)` | New `material_format`. See below |

### Minimal shape of a scripted workflow

```python
from upxo.interfaces.defdap.ebsd_reader import EBSDReader
from upxo.pxtal.geometrification import polygonised_grain_structure
from upxo.meshing.gsmesh2d import mesh_gs
import numpy as np

rdr = EBSDReader.from_file('scan.ctf', min_grain_size=10, misori_tol=8)
rdr.characterise(connectivity=4, min_grain_size=0)
rdr.split_disconnected_grains(connectivity=4)
euler_by_gid = rdr.grain_average_euler_deg()

lfi = rdr.lfi_ebsd
geo = polygonised_grain_structure(lfi, np.unique(lfi), None)
geo.pix_to_geom(verbose=False)
geo.smooth_gbsegs(geo.GB, npasses=2, max_smooth_levels=np.repeat(2, 2), plot=False, name='s')
cells = geo.smoothed['s']['GRAINS']

res = mesh_gs(cells, mesh_size_gb=3.0, mesh_size_bulk=6.0, mesh_algo=6,
              recombine_to_quads=False, optimize=True)
m = res['mesher']
m.form_elsets_gmsh()
m.nodes[:, :2] *= rdr.step_size   # pixel-index -> microns

gid_map = res['gid_map']  # {flat_id: original_grain_id} -- a grain can split into >1 flat cell
grain_euler_deg_flat = {fid: euler_by_gid[gid] for fid, gid in gid_map.items() if gid in euler_by_gid}

m.export_abaqus_inp('out.inp', material_format='bunge_euler',
                    grain_euler_deg=grain_euler_deg_flat)
```

---

## New API: `EBSDReader.split_disconnected_grains`

A grain is one spatially connected pixel region by construction. The same grain id spread
across more than one disconnected pixel cluster is a labelling artifact, not a real grain.
The most common cause is `crop()`: a rectangular crop window can slice a single grain's
irregular shape into two or more disconnected pieces that still carry one id.

Left uncorrected, this breaks Technique A's `pix_to_geom` (which assumes one polygon per
grain id) and silently mixes unrelated pixels into one grain-averaged orientation.

```python
split_map = rdr.split_disconnected_grains(connectivity=4)
# split_map: {new_id: original_id} for every id that had to be split
```

For every grain id with more than one connected component (by pixel connectivity 4 or 8),
the largest component keeps the original id; every other component gets a new,
previously-unused id. `euler_ebsd` / `quat_ebsd` are untouched — only `lfi_ebsd` labels
change, since per-pixel orientation is already correct regardless of which id a pixel ends
up under.

---

## New API: `EBSDReader.grain_average_euler_deg`

Returns `{grain_id: (phi1, Phi, phi2)}` in degrees, one Bunge-Euler triple per grain.

Computed as the mean of `quat_ebsd` over each grain's pixels (renormalised, positive-hemisphere
convention — the same approach `rechar_lfi` already used internally to fill unindexed pixels),
then converted to Bunge Euler. This is an **arithmetic quaternion mean, not a symmetry-aware
SO(3) mean**: adequate for the low intra-grain misorientation spread typical of a single EBSD
grain, not for averaging across misorientation-related variants (twins, sub-grains treated as
one grain, etc.).

Raises `ValueError` if `lfi_ebsd` still contains non-positive pixels (unindexed / boundary
remnant / sub-minimum-size) — run `characterise()` or `rechar_lfi()` first.

---

## Extended API: `writer_ABQ.export_confmesh2d_inp(material_format=...)`

Two material-section modes, selected by `material_format` (default unchanged: `'isotropic'`):

| `material_format` | Output per grain elset |
|---|---|
| `'isotropic'` (default) | `*Material` + `*Elastic` with `elastic_constants` (default `(210000., 0.3)`) — unchanged dummy behaviour from before this parameter existed |
| `'bunge_euler'` | `*Material` + a comment giving `phi1`/`Phi`/`phi2` in degrees + `*User Material, constants=3` (the three angles) + `*Depvar` |

`'bunge_euler'` requires `grain_euler_deg: {grain_id: (phi1, Phi, phi2)}`, keyed by the grain
id embedded in each elset name (`grain.<id>` — the part after the last `.`), and raises
`ValueError` if omitted. It mirrors the convention already used by the 3D exporter
(`pxtal.twinned_simple_3d.abaqus_exporter_3d.AbaqusExporter3D`, `material_format='bunge_euler'`)
for consistency between the 2D and 3D Abaqus writers.

The written `*User Material, constants=3` block is **not** a working constitutive model — it
is the orientation input a crystal-plasticity UMAT is expected to consume. Same convention,
same caveat, as the 3D exporter.

---

## Status notes (verified against current source)

- **Full-map conformal meshing of real EBSD data can fail.** A ~1,500-grain real map hit a
  Gmsh `Unable to recover the edge ...` failure during development of this pipeline, on a
  sliver feature in the smoothed boundary. This is a risk specific to real (pixel-noisy,
  non-synthetic) grain boundaries at scale, not a bug tied to one dataset. Meshing a cropped
  sub-region, or accepting the failure and re-cropping around it, are the current mitigations
  — there is no automatic geometry repair for this case yet.
- **`characterise(min_grain_size=N)` after `crop()` can leave stray `0`-labelled pixels.** A
  grain truncated to a sliver by the crop boundary can drop below `min_grain_size` and be
  excluded from the surviving-grain relabel step, but its pixels are not re-filled into a
  neighbour — they are left as `0` (non-indexed) in `lfi_ebsd`. Call `characterise(min_grain_size=0)`
  after `crop()` (grain-size filtering already happened once, at `from_file`/`detect_grains`
  time, on the uncropped map) rather than filtering again post-crop.
- **`split_disconnected_grains` is a real, observed need, not defensive-only code.** On a
  ~1,400-grain real crop, 10 grains had been split into disconnected pieces by the crop
  window; on the near-full map, 1 grain. Both were confirmed (via a `min-distance-to-flagged-element`
  check) to be ordinary two-grain boundary segments or real triple junctions, not artificially
  constructed cases.
- **Technique A's smoothing can leave near-duplicate boundary vertices.** Investigating a
  small fraction (~1.2% aspect ratio > 3, ~0.3% min-angle < 10°) of poorly-shaped mesh
  elements on real EBSD data traced them to `smooth_gbsegs` leaving pairs of boundary vertices
  as little as ~0.25 px (occasionally exactly coincident) apart, forcing Gmsh to build a
  sliver element to honour both as separate constraints. Confirmed geometry-locked, not a
  meshing-parameter issue: `optimize=True` (Gmsh Laplace2D/Relocate2D) and a tighter
  `mesh_size_gb`/`mesh_size_bulk` ratio both measurably improve the *bulk* aspect-ratio /
  min-angle distribution, but leave the worst-case outliers at exactly the same values, since
  Gmsh can only relocate interior nodes, not remove a boundary vertex the input geometry
  supplies. No minimum-edge-length cleanup exists yet in `smooth_gbsegs`'s output; validity
  (zero inverted/degenerate elements, zero grains missing elements, 0.0000% grain-area error
  in the case investigated) is unaffected — this is a shape-quality issue on a small element
  fraction, not a correctness issue.
- **No `.ctf`/`.crc` file ships with the repository.** Tests for `split_disconnected_grains`
  and `grain_average_euler_deg` (`tests/interfaces/defdap/test_ebsd_reader.py`) build synthetic
  `lfi_ebsd`/`quat_ebsd` arrays directly rather than loading a file, and need neither DefDAP
  nor a real dataset. Tests for the `bunge_euler` material format
  (`tests/meshing/test_writer_abq.py`) build a synthetic mesh directly and need neither Gmsh
  nor a real dataset.
- **Interactive mesh-vs-grain-boundary viewing.** The demo notebook's PyVista/`trame` cell
  produces a real interactive widget (pan/zoom/rotate) when run in a live kernel. Its output
  is intentionally left empty when the notebook is saved: a baked widget reference points at
  a `localhost` server from the session that generated it and is dead once that session ends.

---

## Source map

| Path | Role |
|---|---|
| `interfaces/defdap/ebsd_reader.py` | `EBSDReader`, including `split_disconnected_grains`, `grain_average_euler_deg` |
| `pxtal/geometrification.py` | Technique A geometrification (`polygonised_grain_structure`) |
| `meshing/gsmesh2d.py` | `mesh_gs` orchestrator |
| `meshing/conformal_mesher2d.py` | `confMesh2dGMSH`, the mesher class `mesh_gs` builds |
| `meshing/writer_ABQ.py` | `export_confmesh2d_inp`, including `material_format='bunge_euler'` |
| `demos/ebsdOps/ebsd_to_abaqus_2d.ipynb` | End-to-end demo notebook |
| `tests/interfaces/defdap/test_ebsd_reader.py` | Synthetic-data tests for the two new `EBSDReader` methods |
| `tests/meshing/test_writer_abq.py` | Synthetic-data tests for the `bunge_euler` material format |

See also: [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) (EBSD
import, Abaqus export generally), [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification)
(Technique A / B detail), [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing)
(`mesh_gs` detail), [Use Cases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases).
