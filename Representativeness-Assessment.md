# Representativeness Assessment

Representativeness assessment compares a synthetic grain structure against a reference (usually EBSD) and produces either a similarity score or an accept/reject decision. Four separate mechanisms exist in the codebase, at different levels: per-property statistical tests, grain-network topology comparison, temporal-slice candidate ranking, and structure-level accept/reject validation.

---

## Statistical property comparison: `repqual/mcgs2d_representativeness_assesser.py`

Class `mc2repr`. Takes a target (EBSD data, or a UPXO Monte Carlo / Voronoi grain structure) and one or more samples, and runs distribution-similarity tests per morphological property (area, perimeter, aspect ratio, etc.).

`test()` runs whichever tests are listed in `stest['tests']` against each sample/property pair. Four tests are implemented: Pearson correlation, Kolmogorov-Smirnov, Mann-Whitney U, Kruskal-Wallis. Two more are listed as defaults but not implemented: `kldiv` (KL-divergence) prints "not available" and does nothing; `jsdiv` (Jensen-Shannon divergence) has its entire code path commented out. `test()` stores raw statistic/p-value pairs in `self.performance`; there is no aggregate score or verdict, the results have to be read and interpreted directly.

`determine_distr_type()` classifies each distribution (right/left-skewed, lepto/platykurtic, normal or not) via `scipy.stats.skew`, `kurtosis`, and `shapiro`.

`prop_to_excel()` exports the target and sample property tables to an Excel workbook, one sheet each.

---

## Grain-network topology comparison: `repqual/grain_network_repr_assesser.py` (2D), `grain_network_repr_assesser_3D.py` (3D)

Class `KREPR` in both files, around 2,200-2,350 lines each. Builds a `networkx` adjacency graph for the target and for each sample, at one or more neighbour orders, and computes graph-similarity metrics between them: Jaccard similarity, Wasserstein distance, Kolmogorov-Smirnov p-value, energy distance, and NetLSD spectral distance, all computed on node-degree sequences.

Four construction paths, chosen by which inputs are already available: `from_gs` (already-characterized UPXO grain structures), `from_neigh` (precomputed neighbour-order dictionaries), `from_k` (precomputed `networkx` graphs), `from_gsgen` (nothing yet — runs the Monte Carlo simulation and characterization itself from an Excel dashboard).

`estimate_upper_ordern_bycount()` estimates the largest neighbour order worth using: as neighbour order increases, each grain's neighbourhood grows toward the whole population, and beyond a certain order the comparison stops being meaningful. It returns the order at which the mean neighbour-count fraction crosses a threshold (default 0.8 of total grain count).

`calculate_rkf()` is the main driver — loops every configured neighbour order and populates similarity matrices for every metric enabled via `set_rkf()`. There is no verdict method, no accept/reject output, and no aggregate score. `plot_rkf()` renders the resulting matrices as heatmaps; that is the closest thing to a summary output. A `calc_self_repr()` method exists in the 3D file only, and is an explicit `NotImplementedError` stub.

The neighbour-order mechanism (`ordern=[1, 3, 5, ...]`) is a working, multiple-scale comparison — but it is topological hop-radius scale, not physical or RVE-size scale. Nothing in the codebase does representativeness assessment across increasing physical domain size.

---

## Temporal-slice candidate ranking: `repgen/repgen2dmcgs.py`, `repgen/repgen3dmcgs.py`

Classes `repgen2d` and `repgen3d`. This is what ranks and selects which Monte Carlo simulation temporal slices are worth keeping, against an EBSD reference — the mechanism behind the GUI's Synthetic GS Assessment / Candidate Selection pages.

`rank_mcgs_by_n(cntr, P)` filters temporal slices by grain count: a slice is ineligible if its grain count falls more than `P` percent below the de-twinned EBSD reference grain count. `find_repr_mcgs_props(cntr, mc_slices, props)` then scores the surviving slices against the EBSD property distributions using three metrics — ratio, Wasserstein distance, energy distance — and returns them ranked best-match-first. `show_repr_rank_ng()` and `plot_repr_rank()` report and plot the ranking.

This is single target-vs-candidate-slices comparison, not batch ensemble generation.

---

## Structure-level accept/reject validation

Two checks in the twinned FCC 3D pipeline produce a direct accept/reject decision rather than a score to interpret.

`repr_validator_3d.py`'s `RepresentativenessValidator3D` runs in two modes: `validate_morphological` (pre-twin, Wasserstein distance on normalized grain-area distributions per slice) and `validate_crystallographic` (post-twin, Wasserstein distance on misorientation-angle distributions per slice). Slices are tested along X, Y, and Z independently; a slice passes if its Wasserstein distance is below a threshold, and an axis is accepted if at least `p_percentage` percent of its slices pass. The structure is accepted overall if every tested axis is accepted. The misorientation distribution function underneath `validate_crystallographic` is described on the [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) page.

`base_3d.py`'s `assess_hosting_representativeness_2d` checks a 3D twin-hosting decision against a 2D EBSD measurement: it takes 2D cross-sections through the 3D structure along X/Y/Z, re-labels each slice (a single 3D grain can appear as several disconnected pieces in cross-section), and reports count-based and area-based host-fraction ratios per slice against the target fraction.

---

## Training-data export for surrogate modelling: `surrModelOps/SModelJobs.py`

Class `mcgs2d_Surrogate`. Runs a batch of independent Monte Carlo simulations (`Nsim` of them, each a full `simulate()` + `detect_grains()` run) and exports the labelled grain-ID array of every temporal slice to disk, in one of two folder layouts (`saveInSimulationFolders`: grouped by simulation run; `saveInTemporalFolders`: grouped by time slice).

This is dataset generation, not a surrogate model. There is no model fitting, no regression, no training loop, and no persisted trained model anywhere in this module or in what it imports. It produces the kind of dataset a surrogate model would be trained on; the surrogate itself is not implemented.
