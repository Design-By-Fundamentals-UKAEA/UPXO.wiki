# Grain Characterisation

Characterisation in UPXO splits into a few layers: per-grain morphology (area, volume, shape), grain-to-grain topology (who neighbours whom, coordination number), crystallographic orientation and texture, and structure-level checks that compare a synthetic structure against an EBSD reference. All four are implemented and used by the GUIs, not placeholders.

---

## Per-grain morphology

The main entry point is `charops/mchar.py`. For a 2D label field, `characterise_features_in_image_2d` (or the faster single-pass `characterise_features_in_image_v2`) runs `skimage.measure.regionprops` per grain and hands the result to `build_grain_props`, which pulls out whichever of these you ask for: area, equivalent diameter, perimeter (standard and Crofton), compactness, aspect ratio, solidity, major/minor axis length, orientation, Feret diameter, Euler number, eccentricity, pixel count, grain-boundary pixel count. Each has its own `extract_prop_*` function if you want it standalone.

3D goes through `TwinnedSimple3DBase.char_morphology()` in `pxtal/twinned_simple_3d/base_3d.py`: voxel-count volume, equivalent spherical diameter (`(6/π · voxels · voxel_size³)^(1/3)`), and — opt-in, since it's expensive — exposed surface area from a face-counting convolution kernel. This feeds directly into twin-host selection: `allocate_twin_hosts`/`allocate_twin_hosts_spatial` rank grains by volume and face-adjacency to pick which ones host a twin, with a maximal-independent-set-based spatial variant so hosts don't cluster and skew the Σ3 misorientation peak.

`propOps/morphops.py` handles the bulk bookkeeping side — `volumes_with_bincount`, `volume_dict`, and a family of `gids_with_min/max`, `gids_le/ge`, `gids_in_range` filters for picking grains out of a property dict by threshold. `propOps/mpropOps.py` is a different thing: ellipsoid fitting. `analyze_grain_shapes` erodes each grain to get its voxel "skin", fits an ellipsoid to the skin points by least squares (Jekel's SVD method), and stores volume, aspect ratio (max/min ellipsoid radius), rotation, and centroid per grain — the shape signature that `get_neighborhood_signature` then aggregates across a grain's n-th-order neighbourhood.

`pxtalops/Characterizer.py` covers the older 2D MC-state route: `mcgs_mchar_2d.find_grains` labels each MC state's connected components separately and accumulates them into one label image, and `characterize_all_subsets`/`characterize_subsets` repeat that over sliding-window sub-tessellations of the domain — useful for representative-volume-element style checks.

---

## Feature ID operations

`gsdataops/gid_ops.py` is where grain-ID-array manipulation lives: merging (`merge_label_into`), relabelling (`shuffleLFIIDs`), and classification by position — `find_boundary_fids2d/3d`, `find_internal_fids2d/3d`, `find_corner_fids2d/3d`, `find_edge_fids2d/3d`. Small-grain filtering (`find_small_fids`) is what feeds the cleanup pass after Monte Carlo simulation or twin introduction.

Neighbour finding has two implementations. `find_O1_neigh_2d/3d` are Numba-JIT Moore-neighbourhood scans with optional probabilistic thinning (`select_neighs_with_probability`) for when you want a sparser, more EBSD-realistic neighbour graph rather than every touching voxel counted. `find_neighs2d/3d` do the same thing through `cc3d.region_graph` instead — no JIT warm-up cost, useful for a one-off call. `get_nth_order_neighbors` walks either result out to an arbitrary BFS radius, and `detect_islands` flags grains with no neighbours at all.

`gsdataops/grid_ops.py` is the largest file in this area — resampling and rescaling (`resample_grid_2d`, `rescale_grid_2d`, `rescale_grid_3d`, `stretch_grid_2d` for anisotropic physical stretching), five different grain-detection routines depending on what you're labelling (`detect_grains_cc3d`, `detect_grains_3d`, `detect_grains_using_s`, `detect_grains_greedy_3d`, among others), voxel-morphology smoothing (`smooth_voxMorph_1pass/npass`, majority filtering), and the two intercept-length measurements used for twin thickness: `compute_grain_intercept_lengths` (perpendicular to each grain's own major axis) and `compute_linear_intercepts_2d` (fixed lab-frame test lines along X/Y/Z, the classical linear-intercept method).

---

## Topology

Grain adjacency becomes a proper graph through `netops/kmake.py`'s `make_gid_net_from_neighlist`, which turns a `{gid: [neighbours]}` dict into a `networkx.Graph`. From there, `netops/kchar.py` gives you coordination number directly — `calculate_kdegrees` returns the degree of every node, `calculate_kdegrees_equalbinning` re-bins several networks' degree distributions onto a shared histogram so they're comparable side by side.

`netops/kcmp.py` is for comparing two networks (a synthetic structure's grain graph against an EBSD one, say): Jaccard similarity of node sets, a Wasserstein-distance-based similarity on degree distributions, a Kolmogorov–Smirnov p-value, energy distance, and a NetLSD spectral distance for a more global structural comparison. These are the representativeness metrics referenced elsewhere as "R-field" checks.

`netops/neighops.py` sits underneath both — `adjacency_from_labels` builds first-order adjacency straight from a label image (via `cc3d.contacts` in 3D, a pure-numpy shift-based fallback otherwise), and `nth_order_neighbors`/`upto_nth_order_neighbors` do BFS at or up to a given order.

For actual grain-boundary geometry rather than just adjacency, `gbops/gbpoint_ops.py` extracts the shared interface between neighbouring grains as an explicit point set: boundary points are found per grain, globalised into one coordinate stack, deduplicated and ID-assigned, and `grain_boundary_surface_point_ids` intersects two grains' point-ID sets to get the actual shared surface — the geometry a downstream mesher would need, not just the fact that two grains touch.

---

## Texture and crystallographic orientation

`texOps/fcc.py`'s `FCCTexture` class generates synthetic FCC texture: give it target volume fractions per component (standard ones like Copper, Brass, Goss, Cube, S, or your own Bunge-Euler triples), an angular spread per component, and optionally which sample-symmetry axes (RD/TD/ND) to apply, and it returns a dispersed orientation population with the leftover fraction filled by random background texture.

`xtalphy/crystal_orientation.py` is the larger engine underneath — Euler/matrix/quaternion conversion, the full 24-operator cubic symmetry group and disorientation calculation (`cubic_misorientation`), IPF colouring, and grain-boundary misorientation distribution functions (`compute_mdf_from_quats`, `gbmd_from_lfi`) with CSL peak detection (`detect_mdf_peaks`) against the standard Σ3/Σ5/Σ7/Σ9/Σ11/Σ13b reference angles. Parent/twin grain-role classification (`identify_parent_grains`, `classify_grain_roles_extended`, `assign_grain_roles_by_ratio`) and the orientation-assignment engines that place crystallographic orientation on a synthetic structure to match an EBSD-measured MDF (`assign_orientations_mdf_matched`, `assign_orientations_conflict_free`) both live here too.

Pole figures come from `viz/xphy/pole_figure.py`'s `PoleFigure` class — scatter and density (multiples-of-uniform-density) plots, colour-by hemisphere/role/size/IPF, {100}/{110}/{111} FCC pole families built in, and support for hexagonal, tetragonal, trigonal, orthorhombic, and triclinic symmetry beyond the default cubic.

---

## EBSD-driven analysis

`viz/ebsdviz.py` is where EBSD data becomes plots and statistics once it's loaded and grain-detected: Euler maps, IPF colouring, grain-size histograms, MDF plots with CSL peaks marked, and — specific to the twinned FCC workflow — parent/twin role maps, per-role property distributions (area, aspect ratio, perimeter, solidity, neighbour count, split out by pure-parent/pure-twin/intermediate/non-role grain), and twin-thickness histograms with an optional KDE overlay and IQR markers, bin width chosen automatically by the Freedman–Diaconis rule.

---

## Structure-level characterisation

Two pipelines go further than per-grain properties and characterise the whole hierarchy or check it against a reference.

FM Steel 3D builds a real martensite hierarchy — grain → prior-austenite-grain (PAG) cluster → packet/block → sub-block — and each level reports its own statistics. `FMSteel3DWithPAGs.get_pag_statistics` gives PAG count, grain-count histogram per PAG, PAG size in voxels and physical volume, PAG and packet coordination-number stats, retained-austenite volume fraction against target, and packet-size balance within each multi-packet PAG as coefficient of variation, min/max ratio, and Gini coefficient. Turning on `compute_morphology` adds per-PAG aspect ratio (from a PCA of voxel coordinates) and solidity (voxel volume over convex-hull volume, computed from actual voxel corners so it can't exceed 1). `FMSteel3DWithOrientations.compute_misorientation_distribution` samples within-PAG and across-PAG block-pair disorientation angles and checks them against the Kurdjumov–Sachs-predicted peaks (~10.5°, 14.9°, 20.6°, 47.1°, 60°), and `get_ks_variant_statistics` reports how evenly the six KS variants get used within each packet, again by CV/min-max-ratio/Gini.

The twinned FCC 3D pipeline checks representativeness rather than building a hierarchy. `assess_hosting_representativeness_2d` takes 2D cross-sections through the 3D structure along X, Y, and Z, re-labels each slice (a single 3D grain can split into several disconnected pieces in cross-section), and reports count-based and area-based host-fraction ratios per slice against the target — this is how a 3D twin-hosting decision gets checked against a 2D EBSD measurement. `repr_validator_3d.py`'s `RepresentativenessValidator3D` goes further: `validate_morphological` compares a structure's per-slice grain-area distribution to the EBSD reference by Wasserstein distance, and `validate_crystallographic` does the same for the misorientation distribution, each slice scored pass/fail against a distance threshold and each axis scored pass/fail against a percentage-of-slices-passing threshold — independently for X, Y, and Z.
