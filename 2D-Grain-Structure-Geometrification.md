# 2D Grain Structure Geometrification

Geometrification converts a labelled 2D grain image (LFI / `lgi`, one integer grain id per pixel) into Shapely polygons a mesher can consume. It sits between grain structure generation and meshing:

```text
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────────────┐
│ Grain structure  │  →  │ Geometrification │  →  │         Meshing          │
│ generation (LFI) │     │   (this page)    │     │ mesh_gs / confMesh2dGMSH │
└──────────────────┘     └──────────────────┘     └──────────────────────────┘
```

![Label image example](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/01_label_image.png)

*A label image (`lgi`) from an MCGS run: one integer grain id per pixel, the input to both techniques below.*

Two independent implementations exist in `src/upxo/pxtal/geometrification.py` (3,107 lines; also holds `GrainManifold3D`, unrelated to the 2D path below). Both take a label image and return `{grain_id: Polygon | MultiPolygon}`, the input `mesh_gs` and `confMesh2dGMSH.from_geometric_pxtal` expect. Neither is deprecated; they differ in geometry construction and in what topology they keep.

| | Technique A | Technique B |
|---|---|---|
| Class | `polygonised_grain_structure` | `GrainManifold2D` |
| Raw geometry | Traced from the label image, pixel-exact | Voronoi cells, unioned by shared label |
| Boundary topology | Explicit: shared segments split at junction points, per-grain `ring2d`/`GB` | Not stored: grains share cell vertices, no segment/junction bookkeeping |
| Smoothing | `smooth_gbsegs` — moving-average per segment, junction points fixed | `smooth_interfaces` — Taubin filter on the shared-vertex graph |
| Islands (a grain fully enclosed by another) | Host gets an interior ring; island geometrified separately and cut out | Host gets an interior ring where the island's Voronoi cell sits |

---

## Technique A: `polygonised_grain_structure`

```text
  label image (lgi)
  │
  ▼
  polygonize()  --  raster_polygonize, no rasterio
  │
  ▼
  find_island_regions()  --  split off island clusters, if any
  │
  ▼
  get_junction_points_from_grain_intersections()
  │
  ▼
  split grain boundary at junction points -> GB segments (ring2d)
  │
  ▼
  smooth_gbsegs()  --  moving-average smoothing per segment
  │
  ▼
  GRAINS / POLYXTAL
```

Entry point: `pix_to_geom(lgi, gids, neigh_gid_pxtal)` then `.pix_to_geom(verbose=False)`. `polygonize()` (`geometrification.py:92`) calls `upxo._sup.raster_polygonize.polygonize_labels` per grain, cropped to that grain's bounding box. `get_junction_points_from_grain_intersections()` (`geometrification.py:1019`) finds candidate grain pairs with a Shapely `STRtree` query, then computes their polygon intersections in one vectorised call; each pair's shared boundary end points are junction points. The boundary is then split into segments at those points, one `ring2d` per grain (`self.GB`), each segment an `MSline2d`.

`smooth_gbsegs(GB, npasses, max_smooth_levels, name)` clones the ring/segment structure (`ring2d.clone` / `MSline2d.clone`, not `deepcopy`), then runs `MSline2d.smooth` on every unique segment: `upxo._sup.data_ops.mean_coordinates` repeated `max_smooth_level` times, holding each segment's two junction-point ends fixed. A segment shared by two grains is smoothed once and the result shared, so the two grains' boundaries stay conformal.

![Technique A raw vs smoothed](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/02_technique_a_raw_vs_smoothed.png)

*Same grain structure before (`polygonize()` output) and after (`smooth_gbsegs`) — the stair-stepped pixel boundary is what smoothing removes.*

### Islands (Technique A)

`upxo._sup.raster_islands.find_island_regions(lgi)` (89 lines) finds every background region a single grain's pixels fully enclose. It returns a filled label image (each host has absorbed its islands, relabelled 1..m) plus one crop per island region. `pix_to_geom` calls this first; if any regions exist, `_pix_to_geom_islands` (`geometrification.py:721`) runs the same pipeline recursively on the filled structure and on each island crop (nesting resolves this way too), then cuts every island polygon out of its host with a Shapely `difference`. `self.GB` / `self.GBCoords` cover host/main grains only, remapped to original grain ids; an island grain has no entry in either (its boundary is a hole in its host, not a same-level ring).

---

## Technique B: `GrainManifold2D`

```text
  label image (lfi)
  │
  ▼
  generate_constrained_hybrid_seeds()  --  boundary + bulk + guard-rail seeds
  │
  ▼
  GrainManifold2D.by_tessellation()  --  scipy Voronoi, cells unioned by label
  │
  ▼
  smooth_interfaces()  --  Taubin filter on the shared-vertex graph
  │
  ▼
  trim_to_rve()
  │
  ▼
  cells  (dict: grain id -> Polygon / MultiPolygon)
```

Seeds: `upxo.gsdataops.grid_ops.generate_constrained_hybrid_seeds` (`grid_ops.py:1588`, 2,668-line file). Boundary pixels (a central-difference gradient, plus a 4-neighbour-difference pass that catches single-pixel and one-pixel-wide grains the gradient alone misses) are subsampled at `target_spacing`; bulk pixels are seeded more sparsely and jittered; guard-rail seeds sit just outside the domain on all four sides so every interior Voronoi cell is bounded. A final pass guarantees every distinct label in `lfi` has at least one seed sampled on one of its own pixels, independent of the subsampling stride.

`GrainManifold2D.by_tessellation(lfi, seeds)` (`geometrification.py:2311`) samples each seed's label with `map_seeds_to_lfi` (nearest-neighbour), builds a padded Voronoi diagram (`_generate_clipped_polygons`, `geometrification.py:2332`) with mirrored and far guard seeds so every cell is finite, clips each cell to the domain only when it crosses the boundary, and unions the cells sharing a label into `self.cells`.

`smooth_interfaces(iterations, lmbda, mu)` (`geometrification.py:2423`) builds one vertex-adjacency graph for every cell polygon, then runs `iterations` Λ/μ Taubin passes over it. A vertex is held fixed if it sits on the RVE boundary, is a junction (more than two neighbours), is an endpoint, has a sharp interior angle (`corner_angle_deg`), or belongs to a grain thinner than `thin_grain_px` (its minimum-rotated-rectangle width) — this last freeze keeps single-pixel and other small grains, including islands, from shrinking to a sliver over repeated passes. `trim_to_rve(bounds)` clips every cell to the exact RVE box.

Grain-boundary segment and junction-point bookkeeping (`nconn`, `GB`, consolidated segments) is Technique A's; Technique B does not build it — grains only share Voronoi cell vertices, read back through `_get_vertex_adjacency`.

![Technique B original vs smoothed manifold](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/03_technique_b_original_vs_smoothed.png)

*Same grain structure's Voronoi manifold before and after `smooth_interfaces`, both trimmed to the RVE.*

### Islands (Technique B)

An island grain's Voronoi cell forms the same way as any other cell: from whichever seeds sample its label. The seed-generation guarantee above (every label gets at least one seed, and the thin-grain freeze in smoothing) is what keeps islands, including single-pixel ones, present and un-collapsed. There is no separate island code path the way `find_island_regions` is for Technique A: a host's interior ring is simply the region no seed of its own label reaches, because the island's seeds claimed it.

---

## Islands: shared representation

Both techniques resolve a fully-enclosed grain the same way in their output geometry, whatever their internal route there:

```text
label image (grain id per pixel)

  1 1 1 1 1 1 1
  1 1 1 1 1 1 1
  1 1 1 1 1 1 1
  1 1 2 2 1 1 1
  1 1 2 2 1 1 1
  1 1 1 1 1 1 1
  1 1 1 1 1 1 1

grain 2 is fully enclosed by grain 1: an island.
```

Both techniques produce, from that label image:

```text
┌───────────────────────────┐
│  grain 1: exterior ring   │
│    + one interior ring    │
│ (the ring bounds grain 2) │
└───────────────────────────┘

┌────────────────────────────┐
│ grain 2: separate polygon, │
│   same footprint as the    │
│    interior ring above     │
└────────────────────────────┘
```

A constructed example, run through the real Technique A pipeline (not hand-drawn — verified with `find_island_regions` to be a true single-host enclosure before rendering; real islands in MCGS output are typically 1-2 pixels, too small to show this clearly):

![Island representation](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/04_island_representation.png)

`mesh_gs` / `confMesh2dGMSH` reads this at the meshing stage from area coverage (`island_cover_frac`, default 0.95), not from any geometrification-level island flag: a smaller polygon whose area lies mostly inside a larger one is carved as a hole and meshed as its own element set. An island gets its own element set (ELSET) and is meshed; an interior hole that is not a grain (a void) is left empty, with no ELSET:

![Island vs void, meshed](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/07_island_vs_void.png)

See [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing) and `confMesh2d_islands_voids.ipynb` (source of the image above).

---

## Raster polygonisation (`raster_polygonize`, `raster_islands`)

`upxo._sup.raster_polygonize` (164 lines) polygonises a boolean or integer-labelled raster with NumPy and Shapely, without `rasterio`. `polygonize_mask(mask)` traces boundary pixel edges, chains them into rings (4-connected; diagonal-only touches stay separate polygons; a ring that self-touches at a pixel corner is split there), and assigns holes to their containing exterior. `polygonize_labels(lgi, labels)` crops each label to its bounding box first, so cost scales with grain size rather than image size; its output has the same `(geometry, value)` structure `rasterio.features.shapes` returned. `rasterio` is not a UPXO dependency; see [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO).

`upxo._sup.raster_islands.find_island_regions(lgi)` detects enclosed regions ahead of polygonisation, described under Technique A above.

---

## Choosing between the techniques

| | Technique A | Technique B |
|---|---|---|
| Grain outline | Follows the label image exactly | Voronoi-derived, independent of pixel staircasing |
| Shared boundary topology (segments, junction points) | Built and exposed (`GB`, `GBCoords`, `nconn`) | Not built |
| Attaching per-segment properties (GB energy, misorientation, …) | Direct: segments are shared objects | Needs extra bookkeeping; not provided |
| Smoothing mechanism | Per-segment moving average, junction points pinned | Global Taubin filter over the shared-vertex graph |
| Relative speed | Depends on the grain structure — see below | |

Both were sped up substantially in the same development pass; which is faster now is not fixed and depends on the grain structure (grain-size uniformity, island/single-pixel-grain density), not only on grain count. `confMesh2d_compare_techniques.ipynb` runs both on the same label image, the same evaluation window and the same mesher, and reports current timing, area fidelity, and mesh quality side by side — read its output for a given case rather than assume one technique is always faster.

![Technique A vs B, same label image](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/05_technique_a_vs_b_side_by_side.png)

*Same label image through both techniques: pixel-traced (A) against Voronoi-derived (B). Both tile the domain; the grain outlines differ.*

Either technique's output meshes the same way — a conformal mesh, coloured by grain, from Technique A's output on the label image above:

![Conformal mesh by grain](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/geometrification/06_mesh_by_grain.png)

---

## Demo notebooks

All under `src/upxo/demos/confMesh/` (`git clone` required; not in the pip wheel). See [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks).

| Notebook | Technique | Role |
|---|---|---|
| `confMesh2d_mcgs.ipynb` | A | MCGS → polygonise → smooth → `confMesh2dGMSH` → plot/export |
| `confMesh2d_geometrify.ipynb` | A | Polygonise + GB smooth, handoff to `mesh_gs` |
| `confMesh2d_technique_b.ipynb` | B | Hybrid seeds → Voronoi manifold → Taubin smooth → `mesh_gs` |
| `confMesh2d_compare_techniques.ipynb` | A and B | Same label image through both; geometry, mesh-quality, and timing tables |
| `confMesh2d_islands_voids.ipynb` | — (mesh layer) | Island ELSET vs interior void, on hand-built polygons |

---

## Source map

| Path | Role |
|---|---|
| `pxtal/geometrification.py` | `polygonised_grain_structure` (Technique A), `VoronoiMasking` / `GrainManifold2D` (Technique B) / `GrainManifold3D` |
| `_sup/raster_polygonize.py` | Pure NumPy/Shapely label-to-polygon tracer |
| `_sup/raster_islands.py` | Enclosed-region detection ahead of Technique A polygonisation |
| `gsdataops/grid_ops.py` | `generate_constrained_hybrid_seeds` (2D), `_3d` variant |
| `geoEntities/mulsline2d.py` | `MSline2d` (segment, smoothing), `ring2d` (per-grain boundary ring) |
| `meshing/gsmesh2d.py`, `meshing/conformal_mesher2d.py` | Consume both techniques' output; see [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing) |

---

## Status notes (verified against current source)

- Neither technique is deprecated; they are alternative geometrification routes, not a canonical-path/legacy pair.
- `generate_constrained_hybrid_seeds_3d` (`grid_ops.py:1741`) exists but is a separate function from the 2D path documented here and is not covered by this page.
- Technique A's `self.GB` / `self.GBCoords` do not include island grains; code reading them by grain id should check membership rather than assume every `gid` in `self.gid` has an entry.
- `mean_coordinates` (Technique A smoothing) and the Taubin Λ/μ filter (Technique B smoothing) are different algorithms with different area-preservation behaviour; neither is a drop-in substitute for the other.
