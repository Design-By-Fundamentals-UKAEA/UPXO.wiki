# Grain Boundary Operations

Boundary work in UPXO splits across four places: pixel-level boundary and junction detection in 2D, voxel-level boundary and connectivity checks in 3D, explicit boundary-surface geometry for meshing, and the misorientation/CSL side that decides what a boundary actually *is* crystallographically. All four are implemented.

---

## 2D: `gbops/mcgb2dops.py`

This is the biggest file in the area (1,273 lines) and it does two related but separate jobs: finding boundaries, and finding junctions.

Boundary detection starts from `detect_cell_boundaries`, which pads the label image with a sentinel value so the RVE's outer shell counts as boundary too, then runs `skimage.segmentation.find_boundaries` and multiplies the result back against the padded image so every boundary pixel keeps its original grain ID. `segment_existing_boundaries` then walks every boundary pixel and records which two grains it separates, and `segment_cell_boundaries` restructures that into per-grain segment coordinates, giving each segment both a local sub-ID (a decimal fraction of the parent grain ID) and a global integer ID. `characterise_boundary_segments` counts segments per grain and measures their pixel lengths. `PL_cell_boundaries` chains all three (detect → segment → characterise) into one call if you don't need the intermediate results. For sub-pixel work, `find_common_interface_boundaries` runs `find_boundaries` in its `'subpixel'` mode, which returns a mask at twice the input resolution.

Junction detection is a separate pipeline. A junction point is where a segment's boundary pixels overlap with another segment's — `detect_junction_points` stacks each grain's segment coordinate arrays and flags positions that appear in more than one, and orders them by how many segments they're shared between (order 3 = triple junction, order 4 = quadruple, and so on). `find_basic_JPO_stats` then computes per-grain and tessellation-wide min/max/median junction-point order, and `sort_junction_points` buckets everything into labelled groups (`'tjp'` for triples, `'qjp'` for quadruples, `'jp1'`...`'jp6'` generally). `PL_cellb_junction_points` chains detect → sort → stats the same way the boundary pipeline does. There's a second, independent route to junctions too — `find_gb_junction_point_map` flags any boundary pixel with three or more distinct grain IDs in its 3×3 neighbourhood directly, without going through segments first, which is cheaper if all you want is a junction mask.

A few more standalone pieces: `build_grain_pairs` turns a neighbour dict into unique grain-pair tuples, `identify_grain_boundary_pixels` scans horizontal/vertical adjacency for the pixels sitting between one specific pair, `compute_grain_boundary_locs` gets a single grain's boundary via binary erosion (`mask AND NOT erode(mask)`), and `circular_sort` orders a boundary's points clockwise or anti-clockwise around either its four corners or its centroid, for when boundary coordinates need to come out in a walkable order rather than an unordered set.

---

## 3D: `gbops/grainBoundOps3d.py`

Three Numba-accelerated functions, all built around 6-connectivity on a labelled voxel array. `compute_gb_boundary_mask_interiorVoxels` flags a voxel as boundary when at least one face-adjacent neighbour carries a different grain ID, excluding the outer shell of the array; `compute_gb_boundary_mask` extends that to include the shell as boundary too. `identify_articulation_voxels` is the more specific one — it flags voxels whose removal would disconnect their local grain neighbourhood, i.e. topological weak points where a grain is only staying connected through a single-voxel bridge. Its output feeds `topOps/topotoolbox3d.py`'s `repair_nonManifold_voxels`, which uses the articulation mask to actually resolve those pinches, and `pxtalops/vox2geom.py`'s voxel-to-geometry conversion, which needs a manifold structure to convert cleanly in the first place.

---

## Boundary surface geometry: `gbops/gbpoint_ops.py`

This is where a boundary stops being "these two grains are adjacent" and becomes an actual shared surface with coordinates. Each grain's local subpixel boundary points get translated into global coordinates (`globalise_gbp`), stacked and deduplicated across the whole structure (`build_gbp_stack`), and assigned integer point IDs (`build_gbp_ids`). From there, `create_neighbor_pair_ids` builds a canonical low-to-high ID for every neighbour pair, and `grain_boundary_surface_point_ids` intersects two grains' point-ID sets to get exactly the points that make up their shared interface. The result is real interface geometry per grain pair — the input a mesher needs, not just an adjacency flag.

---

## Boundary zones: `pxtalops/grain_boundary_zones.py`

For studying what happens near a boundary rather than on it. `introduce_boundary_zones` erodes each grain inward by a chosen number of iterations and dispatches to one of three strategies: `use_min_core_size` (stop eroding once the grain core would drop below a minimum size), `simple` (erode a fixed number of steps regardless), or `thresholded` (erode until the zone reaches a target thickness). Whatever's left between the original grain and its eroded core becomes the boundary zone. `process_grain_boundary_zones` runs this across a whole grain set and folds the result back into the structure.

---

## Misorientation and CSL boundaries

Boundary character — what angle two grains are misoriented by, and whether that angle lands on a coincidence-site-lattice relationship like Σ3 twinning — lives in `xtalphy/crystal_orientation.py`, not in `gbops/`. `compute_mdf_from_quats` and `gbmd_from_lfi` build the full misorientation distribution function from quaternion or Euler data, `detect_mdf_peaks` matches the resulting distribution against reference CSL angles (Σ3, Σ5, Σ7, Σ9, Σ11, Σ13b), and `segregate_csl_pairs`/`csl_volume_fractions` classify and quantify which grain-pair boundaries in a structure actually sit on those CSL relationships. This is the twinned FCC pipeline's whole basis for finding Σ3 twin candidates, and it's covered in more depth on the [[Grain Characterisation]] page.

One thing genuinely isn't here: grain boundary character distribution in the full five-parameter sense (misorientation plus boundary-plane normal). The MDF machinery above covers the three misorientation parameters; boundary-plane-resolved GBCD would be a separate addition on top of the surface geometry `gbpoint_ops.py` already extracts.
