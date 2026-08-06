# Grain Characterisation

Characterisation covers four areas: per-grain morphology (area, volume, shape), grain-to-grain topology (adjacency, coordination number), crystallographic orientation and texture, and structure-level checks that compare a synthetic structure against an EBSD reference. All four are implemented and used by the GUIs.

---

## Per-grain morphology

`charops/mchar.py` is the main entry point. For a 2D label field, `characterise_features_in_image_2d` (or the faster single-pass `characterise_features_in_image_v2`) runs `skimage.measure.regionprops` per grain and passes the result to `build_grain_props`, which extracts a requested subset of: area, equivalent diameter, perimeter (standard and Crofton), compactness, aspect ratio, solidity, major/minor axis length, orientation, Feret diameter, Euler number, eccentricity, pixel count, grain-boundary pixel count. Each property also has its own standalone `extract_prop_*` function.

3D morphology is computed by `TwinnedSimple3DBase.char_morphology()` in `pxtal/twinned_simple_3d/base_3d.py`: voxel-count volume, equivalent spherical diameter (`(6/π · voxels · voxel_size³)^(1/3)`), and, as an opt-in (computationally expensive) property, exposed surface area from a face-counting convolution kernel. This output is used by twin-host selection: `allocate_twin_hosts`/`allocate_twin_hosts_spatial` rank grains by volume and face-adjacency to select twin hosts, with a maximal-independent-set-based spatial variant that spaces hosts apart to avoid skewing the Σ3 misorientation peak.

`propOps/morphops.py` provides bulk property bookkeeping: `volumes_with_bincount`, `volume_dict`, and threshold filters (`gids_with_min/max`, `gids_le/ge`, `gids_in_range`) for selecting grains from a property dict. `propOps/mpropOps.py` provides ellipsoid fitting: `analyze_grain_shapes` erodes each grain to get its voxel surface, fits an ellipsoid to the surface points by least squares (Jekel's SVD method), and stores volume, aspect ratio (max/min ellipsoid radius), rotation, and centroid per grain. `get_neighborhood_signature` aggregates these per-grain values across a grain's n-th-order neighbourhood.

`pxtalops/Characterizer.py` covers 2D MC-state characterisation: `mcgs_mchar_2d.find_grains` labels each MC state's connected components separately and accumulates them into one label image. `characterize_all_subsets`/`characterize_subsets` repeat that over sliding-window sub-tessellations of the domain, for representative-volume-element checks.

---

## Feature ID operations

`gsdataops/gid_ops.py` provides grain-ID-array manipulation: merging (`merge_label_into`), relabelling (`shuffleLFIIDs`), and position classification (`find_boundary_fids2d/3d`, `find_internal_fids2d/3d`, `find_corner_fids2d/3d`, `find_edge_fids2d/3d`). `find_small_fids` (small-grain filtering) is used by the cleanup pass after Monte Carlo simulation and after twin introduction.

Neighbour finding has two implementations. `find_O1_neigh_2d/3d` are Numba-JIT Moore-neighbourhood scans, with optional probabilistic thinning (`select_neighs_with_probability`) to produce a sparser neighbour graph than every touching voxel. `find_neighs2d/3d` compute the same thing through `cc3d.region_graph`, without JIT warm-up cost. `get_nth_order_neighbors` extends either result to an arbitrary BFS radius. `detect_islands` flags grains with no neighbours.

`gsdataops/grid_ops.py` contains resampling and rescaling (`resample_grid_2d`, `rescale_grid_2d`, `rescale_grid_3d`, `stretch_grid_2d` for anisotropic physical stretching), five grain-detection routines for different input types (`detect_grains_cc3d`, `detect_grains_3d`, `detect_grains_using_s`, `detect_grains_greedy_3d`, and others), voxel-morphology smoothing (`smooth_voxMorph_1pass/npass`, majority filtering), and two intercept-length measurements used for twin thickness: `compute_grain_intercept_lengths` (perpendicular to each grain's own major axis) and `compute_linear_intercepts_2d` (fixed lab-frame test lines along X/Y/Z, the classical linear-intercept method).

---

## Topology

`netops/kmake.py`'s `make_gid_net_from_neighlist` converts a `{gid: [neighbours]}` dict into a `networkx.Graph`. `netops/kchar.py` computes coordination number from that graph: `calculate_kdegrees` returns the degree of every node, `calculate_kdegrees_equalbinning` re-bins several networks' degree distributions onto a shared histogram for comparison.

`netops/kcmp.py` compares two networks — for example a synthetic structure's grain graph against an EBSD one: Jaccard similarity of node sets, a Wasserstein-distance-based similarity on degree distributions, a Kolmogorov–Smirnov p-value, energy distance, and a NetLSD spectral distance. These are referenced elsewhere as "R-field" representativeness checks.

`netops/neighops.py` provides the underlying adjacency computation used by both: `adjacency_from_labels` builds first-order adjacency from a label image (`cc3d.contacts` in 3D, a pure-numpy shift-based fallback otherwise), and `nth_order_neighbors`/`upto_nth_order_neighbors` do BFS at or up to a given order.

`gbops/gbpoint_ops.py` extracts grain-boundary geometry as an explicit point set rather than an adjacency flag: boundary points are found per grain, translated into global coordinates, deduplicated, and assigned IDs. `grain_boundary_surface_point_ids` intersects two grains' point-ID sets to get their shared interface.

---

## Texture and crystallographic orientation

`texOps/fcc.py`'s `FCCTexture` class generates synthetic FCC texture. Inputs: target volume fractions per component (standard components — Copper, Brass, Goss, Cube, S — or custom Bunge-Euler triples), an angular spread per component, and optional sample-symmetry axes (RD/TD/ND). Output: a dispersed orientation population, with the remaining fraction filled by random background texture.

`xtalphy/crystal_orientation.py` is the underlying engine: Euler/matrix/quaternion conversion, the 24-operator cubic symmetry group and disorientation calculation (`cubic_misorientation`), IPF colouring, and grain-boundary misorientation distribution functions (`compute_mdf_from_quats`, `gbmd_from_lfi`) with CSL peak detection (`detect_mdf_peaks`) against reference Σ3/Σ5/Σ7/Σ9/Σ11/Σ13b angles. Parent/twin grain-role classification (`identify_parent_grains`, `classify_grain_roles_extended`, `assign_grain_roles_by_ratio`) and orientation-assignment functions that place crystallographic orientation on a synthetic structure to match an EBSD-measured MDF (`assign_orientations_mdf_matched`, `assign_orientations_conflict_free`) are also in this module.

Pole figures are generated by `viz/xphy/pole_figure.py`'s `PoleFigure` class: scatter and density (multiples-of-uniform-density) plots, colour-by hemisphere/role/size/IPF, built-in {100}/{110}/{111} FCC pole families, and support for hexagonal, tetragonal, trigonal, orthorhombic, and triclinic symmetry in addition to cubic.

---

## EBSD-driven analysis

`viz/ebsdviz.py` computes plots and statistics from loaded, grain-detected EBSD data: Euler maps, IPF colouring, grain-size histograms, MDF plots with CSL peaks marked. For the twinned FCC workflow specifically: parent/twin role maps, per-role property distributions (area, aspect ratio, perimeter, solidity, neighbour count, split by pure-parent/pure-twin/intermediate/non-role grain), and twin-thickness histograms with optional KDE overlay and IQR markers, with bin width set automatically by the Freedman–Diaconis rule.

---

## Structure-level characterisation

Two pipelines characterise a whole structure rather than individual grains.

FM Steel 3D builds a grain → prior-austenite-grain (PAG) cluster → packet/block → sub-block hierarchy, and each level reports statistics. `FMSteel3DWithPAGs.get_pag_statistics` returns PAG count, grain-count histogram per PAG, PAG size in voxels and physical volume, PAG and packet coordination-number stats, retained-austenite volume fraction against target, and packet-size balance within each multi-packet PAG as coefficient of variation, min/max ratio, and Gini coefficient. `compute_morphology`, if enabled, adds per-PAG aspect ratio (from a PCA of voxel coordinates) and solidity (voxel volume over convex-hull volume, computed from voxel corners so the value cannot exceed 1). `FMSteel3DWithOrientations.compute_misorientation_distribution` samples within-PAG and across-PAG block-pair disorientation angles and compares them to the Kurdjumov–Sachs-predicted peaks (~10.5°, 14.9°, 20.6°, 47.1°, 60°). `get_ks_variant_statistics` reports how evenly the six KS variants are used within each packet, by CV/min-max-ratio/Gini.

The twinned FCC 3D pipeline checks a structure's representativeness against an EBSD reference. `assess_hosting_representativeness_2d` takes 2D cross-sections through the 3D structure along X, Y, and Z, re-labels each slice (a single 3D grain can appear as several disconnected pieces in cross-section), and reports count-based and area-based host-fraction ratios per slice against the target — a check of a 3D twin-hosting decision against a 2D EBSD measurement. `repr_validator_3d.py`'s `RepresentativenessValidator3D` extends this: `validate_morphological` compares a structure's per-slice grain-area distribution to the EBSD reference by Wasserstein distance, and `validate_crystallographic` does the same for the misorientation distribution. Each slice is scored pass/fail against a distance threshold, and each axis is scored pass/fail against a percentage-of-slices-passing threshold, independently for X, Y, and Z. See [Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment) for the other representativeness mechanisms in the codebase.
