# Validation: FM-Steel Crystallography

Results behind the claims on the [FM-Steel](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Hierarchy) theory pages. Every number here is reproducible: synthetic orientations only, checked against [mtex](https://mtex-toolbox.github.io/) 1.0.0 and against an independent numpy/scipy implementation that shares no code with UPXO. No real EBSD data, file or measured orientation appears anywhere below.

---

## 1. The 24 Kurdjumov-Sachs variants: pair disorientations

Sorted by value, from the largest. 276 pairs of the 24 variants of one parent.

| Angle (deg) | Pairs | Inside a packet | Between packets |
|---|---|---|---|
| 60.00 | 36 | 36 | 0 |
| 57.21 | 48 | 0 | 48 |
| 51.73 | 12 | 0 | 12 |
| 50.51 | 48 | 0 | 48 |
| 49.47 | 24 | 12 | 12 |
| 47.11 | 24 | 0 | 24 |
| 21.06 | 12 | 0 | 12 |
| 20.61 | 24 | 0 | 24 |
| 14.88 | 24 | 0 | 24 |
| 10.53 | 24 | 12 | 12 |
| **Total** | **276** | **60** | **216** |

The 10 distinct values match mtex's own 276-pair computation of the same relationship exactly (same set of values). Largest per-pair difference between the sorted 276 angles: 1.07e-13 degrees. Each of the 24 variants matches exactly one of mtex's own 24, independently of this table.

---

## 2. Pole positions of the 24 variants

| Family | Largest angular gap, UPXO vs mtex (deg) |
|---|---|
| {100} | 2.70e-06 |
| {110} | 0.00e+00 |
| {111} | 0.00e+00 |

Worst case over the three families and the 24 variants: 2.70e-06 degrees.

---

## 3. Independence from the parent orientation

The table in section 1 was checked to hold for 25 random parent orientations, not only the one shown: the same 10 angles, the same counts, every time. The packet grouping (4 groups of 6) and the Bain grouping (3 groups of 8) were confirmed from the 24 variants directly, not assumed.

---

## 4. Test suite

`tests/validation_mtex/test_ks_variant_set.py` (committed, public): 23 tests, needing no mtex to run (the frozen reference was produced once with mtex and is checked into `reference/ks_mtex.json` with its mtex, numpy and Python versions). `test_mtex_live.py` adds a live comparison, skipped automatically when mtex is not installed. A mutation check (the KS operators applied on the wrong side) was run against this test set and failed it, confirming the checks are sensitive to the kind of defect they exist to catch.

Regenerate the frozen values with `python validation/generate_reference.py`; regenerate the tables above with `python validation/generate_report.py` (`validation/reports/`).

---

## See also

- [Habit Plane and Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Habit-Plane)
- [Kurdjumov-Sachs Variants](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-KS-Variants)
- [Disorientations Between KS Variants](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Variant-Disorientations)
- [Validation: Real EBSD Maps](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-Real-EBSD-Maps) — the same comparison on a real martensitic steel map
