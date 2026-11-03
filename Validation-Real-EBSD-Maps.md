# Validation: Real EBSD Maps

UPXO and [mtex](https://mtex-toolbox.github.io/) run on the same four real EBSD maps, each restricted to its one cubic matrix phase. Both columns of every comparison run UPXO's own code (`grain_avg_quats`, `compute_mdf_from_quats`, `csl_volume_fractions`, `PoleFigure`): DefDAP supplies only the file reading and the "UPXO" column's grain boundaries, mtex supplies the "mtex" column's grain boundaries, nothing else differs between the columns. See [Validation: Twin Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-Twin-Crystallography) and [Validation: FM-Steel Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-FM-Steel-Crystallography) for the underlying maths.

**What is shown:** a {111} pole figure density, a grain-boundary disorientation distribution, and a low-resolution grain map, for each material. All three are aggregate or smoothed forms: the pole figure is a continuous density surface (no scatter of individual orientations), the distribution is a histogram, and the grain map uses a random colour per grain with no orientation information. Images are low resolution compared to the dataset. No raw orientation, Euler angle or per-grain table appears anywhere on this page.

**Settings:** grain-boundary threshold 10°, minimum grain size 10 px, CSL tolerance 2° (one fixed setting used throughout, not tuned per file).

---

## cu003 (Cu, FCC)

Twin-rich copper.

![cu003 pole figure](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cu003_pole_figure.png)

{111} pole-figure density of the grain means, weighted by grain area. UPXO and mtex agree closely; the difference panel stays within about ±0.07 MUD.

![cu003 disorientation distribution](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cu003_disorientation.png)

Grain-boundary disorientation distribution. The peak at 60° is the Σ3 twin population; the smaller peak near 39° is Σ9.

![cu003 grain map](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cu003_grain_map.png)

Grain maps, coloured at random (not by orientation), from the two detectors.

| | UPXO | mtex |
|---|---|---|
| Grains | 2034 | 1925 |
| Σ3 boundary pairs | 1312 | 1224 |
| Σ3-linked area fraction | 0.863 | 0.867 |
| Twin-only area fraction | 0.158 | 0.161 |

---

## ofhc_cu (Cu, FCC)

A second, independent copper map.

![ofhc_cu pole figure](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/ofhc_cu_pole_figure.png)

{111} pole-figure density. Agreement is at least as close as the cu003 map.

![ofhc_cu disorientation distribution](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/ofhc_cu_disorientation.png)

Grain-boundary disorientation distribution, with the same Σ3 and Σ9 peaks as cu003.

![ofhc_cu grain map](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/ofhc_cu_grain_map.png)

Grain maps from the two detectors.

| | UPXO | mtex |
|---|---|---|
| Grains | 967 | 944 |
| Σ3 boundary pairs | 759 | 721 |
| Σ3-linked area fraction | 0.933 | 0.934 |
| Twin-only area fraction | 0.145 | 0.155 |

---

## cucrzr (Cu matrix, FCC)

The copper matrix phase of a CuCrZr alloy; the chromium precipitate phase is excluded. This map's step size (19.4 µm) is 12-19 times coarser than the other three maps (1.0-1.6 µm), so the fixed 10-pixel minimum grain size corresponds to a much larger physical area here.

![cucrzr pole figure](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cucrzr_pole_figure.png)

{111} pole-figure density. The difference panel is wider than the other three maps (about ±0.6 MUD against about ±0.07), from fewer, coarser grains.

![cucrzr disorientation distribution](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cucrzr_disorientation.png)

Grain-boundary disorientation distribution. The 60° peak is taller for UPXO than for mtex (see the note below).

![cucrzr grain map](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/cucrzr_grain_map.png)

Grain maps from the two detectors; many small grains at this step size.

| | UPXO | mtex |
|---|---|---|
| Grains | 5692 | 5263 |
| Σ3 boundary pairs | 2165 | 1022 |
| Σ3-linked area fraction | 0.645 | 0.370 |
| Twin-only area fraction | 0.113 | 0.105 |

**Why this one differs more than the others.** About 40% of this map's Cu-phase pixels land in grains below the 10-pixel minimum at this step size. UPXO's own fill (`upxo_fill`, used on the UPXO column) merges them into the largest neighbouring grain; mtex's native behaviour, run here without that fill, drops them as not indexed instead, losing about 20% of the Cu-phase pixels that the UPXO column keeps. That fill-policy difference exists on every map; it is amplified here by the coarse step size. A step-size-adjusted minimum grain size, or a policy-matched run, would be expected to narrow this gap; neither has been tried.

---

## grade91 (BCC ferrite/martensite)

A ferritic-martensitic steel, not an FCC twin-forming material; the carbide phase is excluded. Σ3 (60° about ⟨111⟩) is a valid coincidence-site relationship for a BCC lattice as much as for FCC, so the same pipeline runs, but what it finds here is not an annealing twin: 60° is one of the ten Kurdjumov-Sachs variant disorientation angles (see [KS Variant Disorientations](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Variant-Disorientations)), so a boundary at this angle is read as a lath or block boundary between two KS variants of one parent, not as a twin.

![grade91 pole figure](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/grade91_pole_figure.png)

{111} pole-figure density. Agreement is close, similar to the two copper maps.

![grade91 disorientation distribution](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/grade91_disorientation.png)

Grain-boundary disorientation distribution. The shape differs from the three copper maps: it rises gradually from about 45° with a shoulder near 52-57° before the 60° peak, instead of one isolated peak near 39° and a sharp spike at 60°. This spread across the KS angles, rather than a concentration at Σ3 and Σ9, is expected for a transformed martensite structure.

![grade91 grain map](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/validation/real_data/grade91_grain_map.png)

Grain maps from the two detectors.

| | UPXO | mtex |
|---|---|---|
| Grains | 2839 | 2569 |
| 60°-angle boundary pairs | 1314 | 1181 |
| 60°-linked area fraction | 0.808 | 0.804 |
| Area in 60°-only grains | 0.107 | 0.106 |
