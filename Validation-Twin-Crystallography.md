# Validation: Twin Crystallography

Results behind the claims on the [Twin](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Overview) theory pages. Every number here is reproducible: synthetic orientations only, checked against [mtex](https://mtex-toolbox.github.io/) 1.0.0 and against an independent numpy/scipy implementation that shares no code with UPXO. No real EBSD data, file or measured orientation appears anywhere below.

---

## 1. Twin orientation and the Sigma chain

| Sigma | Disorientation (deg) | Axis family | Description |
|---|---|---|---|
| 3 | 60.00 | <111> | Single twin: one Sigma3 relationship |
| 9 | 38.94 | <110> | Two twins of one parent on different {111} planes |
| 27a | 31.59 | <110> | Chain of three Sigma3 relationships |
| 27b | 35.43 | <210> | Chain of three Sigma3 relationships |

Composing two Sigma3 relationships gives only 0.00 or 38.94 degrees over the full reachable set: **Sigma1 or Sigma9, never Sigma3.** Largest difference from a live mtex computation of the Sigma3 and Sigma9 rows: 4.26e-14 degrees.

---

## 2. {111} pole positions, parent and twin

| Orientation | Largest angular gap, UPXO vs mtex (deg) |
|---|---|
| Parent | 0.00e+00 |
| Twin on (111) | 0.00e+00 |
| Twin on (-111) | 0.00e+00 |
| Twin on (1-11) | 0.00e+00 |
| Twin on (11-1) | 0.00e+00 |

Worst case over the parent and its four twins: 0.00e+00 degrees -- within float64 rounding.

---

## 3. Synthetic ground truth: twin and parent identification

A Voronoi grain structure with a Sigma3 lamella carved into chosen host grains (exact area, exact parent id, by construction -- not detected, so the result can be compared to a known answer):

- `segregate_csl_pairs` / `identify_parent_grains` recover every planted twin-parent pair exactly, with no extra pair reported.
- The Sigma3-linked area fraction (parents and twins together) and the twin-only area fraction match the exact pixel counts of the construction, to within floating-point rounding.
- mtex, run independently on the same structure (its own grain detection, its own CSL boundary selection), reports the same twin-parent pairs as UPXO and as the planted ground truth.
- A mutation check (the stored quaternion built in the wrong convention) was run against this same test set: 7 of 13 tests fail, confirming the checks are sensitive to the kind of defect they exist to catch, not simply passing by construction.

---

## 4. Test suite

`tests/validation_mtex/` (committed, public): 235 tests with mtex installed, 213 of which need no mtex and run in every environment. Frozen reference values and their mtex/numpy/Python versions are in `tests/validation_mtex/reference/`. Regenerate with `python validation/generate_reference.py`; regenerate the tables above with `python validation/generate_report.py` (`validation/reports/`).

---

## See also

- [Twin Habit Plane](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Habit-Plane)
- [Twin Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Orientation-Relationship)
- [Twin Boundary Types](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Boundary-Types)
- [Validation: Real EBSD Maps](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-Real-EBSD-Maps) — the same comparison on real, twin-rich copper maps
