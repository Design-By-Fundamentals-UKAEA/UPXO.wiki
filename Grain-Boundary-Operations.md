# Grain Boundary Operations

Grain boundary functionality covers four areas: 2D boundary and junction detection, 3D boundary and connectivity checks, boundary surface geometry extraction, and misorientation/CSL classification. All four are implemented.

---

## 2D: `gbops/mcgb2dops.py`

1,273 lines. Covers boundary detection and junction-point detection.

`detect_cell_boundaries` pads the label image with a sentinel value so the RVE's outer shell counts as boundary, runs `skimage.segmentation.find_boundaries`, then multiplies the result against the padded image so every boundary pixel keeps its original grain ID. `segment_existing_boundaries` walks every boundary pixel and records which two grains it separates. `segment_cell_boundaries` restructures that into per-grain segment coordinates, giving each segment a local sub-ID (a decimal fraction of the parent grain ID) and a global integer ID. `characterise_boundary_segments` counts segments per grain and measures their pixel lengths. `PL_cell_boundaries` calls `detect_cell_boundaries`, `segment_cell_boundaries`, and `characterise_boundary_segments` in sequence. `find_common_interface_boundaries` runs `find_boundaries` in `'subpixel'` mode, returning a mask at twice the input resolution.

Junction detection is a separate set of functions. `detect_junction_points` stacks each grain's segment coordinate arrays and flags positions that appear in more than one segment, with an order value equal to the number of segments sharing that position (order 3 = triple junction, order 4 = quadruple, etc.). `find_basic_JPO_stats` computes per-grain and tessellation-wide min/max/median junction-point order. `sort_junction_points` groups junction points into labelled categories (`'tjp'` for order 3, `'qjp'` for order 4, `'jp1'`...`'jp6'` generally). `PL_cellb_junction_points` calls `detect_junction_points`, `sort_junction_points`, and `find_basic_JPO_stats` in sequence. A second function, `find_gb_junction_point_map`, flags any boundary pixel with three or more distinct grain IDs in its 3×3 neighbourhood directly, without computing segments first.

Other functions in this file: `build_grain_pairs` converts a neighbour dict into unique grain-pair tuples. `identify_grain_boundary_pixels` scans horizontal/vertical adjacency for the pixels between one specific grain pair. `compute_grain_boundary_locs` extracts a single grain's boundary by binary erosion (`mask AND NOT erode(mask)`). `circular_sort` orders a boundary's points clockwise or anti-clockwise, around either its four corners or its centroid.

---

## 3D: `gbops/grainBoundOps3d.py`

Three Numba-accelerated functions, built on 6-connectivity over a labelled voxel array. `compute_gb_boundary_mask_interiorVoxels` flags a voxel as boundary when at least one face-adjacent neighbour carries a different grain ID; it excludes the outer shell of the array. `compute_gb_boundary_mask` extends that to include the shell. `identify_articulation_voxels` flags voxels whose removal would disconnect their local grain neighbourhood — voxels where a grain's connectivity depends on a single voxel. Its output is used by `topOps/topotoolbox3d.py`'s `repair_nonManifold_voxels`, which resolves those connectivity pinches, and by `pxtalops/vox2geom.py`'s voxel-to-geometry conversion, which requires a manifold input.

---

## Boundary surface geometry: `gbops/gbpoint_ops.py`

Extracts boundary geometry as point coordinates rather than adjacency flags. `globalise_gbp` translates each grain's local subpixel boundary points into global coordinates. `build_gbp_stack` stacks and deduplicates those points across the whole structure. `build_gbp_ids` assigns integer point IDs. `create_neighbor_pair_ids` builds a canonical low-to-high ID for every neighbour pair. `grain_boundary_surface_point_ids` intersects two grains' point-ID sets to get the points making up their shared interface.

---

## Boundary zones: `pxtalops/grain_boundary_zones.py`

Defines regions adjacent to a boundary, not the boundary itself. `introduce_boundary_zones` erodes each grain inward by a chosen number of iterations, using one of three strategies: `use_min_core_size` (stop eroding once the grain core would drop below a minimum size), `simple` (erode a fixed number of steps), or `thresholded` (erode until the zone reaches a target thickness). The voxels between the original grain and its eroded core form the boundary zone. `process_grain_boundary_zones` runs this across a grain set and writes the result back into the structure.

---

## Misorientation and CSL boundaries

Boundary misorientation angle and CSL classification (Σ3 twinning, etc.) are computed in `xtalphy/crystal_orientation.py`, not in `gbops/`. `compute_mdf_from_quats` and `gbmd_from_lfi` build the misorientation distribution function from quaternion or Euler data. `detect_mdf_peaks` matches the distribution against reference CSL angles (Σ3, Σ5, Σ7, Σ9, Σ11, Σ13b). `segregate_csl_pairs` and `csl_volume_fractions` classify and quantify which grain-pair boundaries in a structure sit on those CSL relationships. The twinned FCC pipeline uses this to find Σ3 twin candidates. See [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) for more detail.

Grain boundary character distribution in the full five-parameter sense (misorientation plus boundary-plane normal) is not implemented. The MDF functions cover the three misorientation parameters only. Boundary-plane-resolved GBCD would need to be built on top of the surface geometry `gbpoint_ops.py` extracts.
