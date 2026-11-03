# Theory: Twins in FCC Metals

This group of pages defines the crystallography behind the twinned-FCC pipeline: what a twin is, which plane it lies on, how the twin orientation is related to its parent, and how twins appear in a 2D section.

| Page | Content |
|---|---|
| [Twin Habit Plane](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Habit-Plane) | Twin plane, habit plane, the four {111} variants, the plane in the sample frame |
| [Twin Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Orientation-Relationship) | The 60° <111> rotation, Σ3, Σ9 and Σ27 from twin-twin contacts |
| [Twin Boundary Types](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Boundary-Types) | Coherent and incoherent boundaries, tolerance criteria, twin fractions |
| [Plane Traces in 2D Sections](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Plane-Traces-2D) | Trace direction, apparent width, identifying the plane from a trace |
| [Glossary](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Glossary) | Terms and symbols used in the theory pages |
| [Validation: Twin Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-Twin-Crystallography) | The numbers behind these pages, checked against mtex |

The FM-steel counterpart is the [FM-steel hierarchy](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Hierarchy) group.

---

## Definition

A twin is a crystal domain of the same phase as its neighbour whose lattice is related to the neighbour's lattice by a symmetry operation that the lattice itself does not have. For FCC metals the operation is a reflection across a {111} plane, or equivalently a 180° rotation about the normal of that plane. The two domains share that plane.

Two kinds of twin occur in FCC metals:

| Kind | Origin | Typical metals | Covered here |
|---|---|---|---|
| Annealing twin | Growth accident at a migrating boundary during recrystallisation or grain growth | Cu, Ni, austenitic steels, Al alloys of low stacking-fault energy | Yes |
| Deformation twin | Shear on {111}<11-2> during plastic deformation | Low stacking-fault-energy metals at low temperature or high strain rate | Orientation relationship only |

The orientation relationship is the same for both kinds. The pages describe annealing twins, which are the twins the pipeline generates.

---

## Quantities used throughout

| Symbol | Meaning |
|---|---|
| $\mathbf{n}$ | Unit normal of the twin plane |
| $K_1$ | Twin plane (the plane left undistorted by twinning) |
| $\eta_1$ | Twinning shear direction, <11-2> in FCC |
| $R$ | Rotation matrix of a grain, crystal to sample |
| $T$ | Twin operation in the crystal frame |
| $\theta$ | Disorientation angle |
| $\Sigma$ | Reciprocal density of coincidence sites |
| TVF | Twin volume fraction |

Orientation conventions follow the [Orientation Conventions](https://design-by-fundamentals-ukaea.github.io/UPXO/orientation_conventions.html) page of the documentation.

---

## What a UPXO user controls

The twinned-FCC pipeline takes the following inputs related to the theory on these pages (see [CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu)):

- twin volume fraction (`tvf`) and lamella thickness, optionally taken from an EBSD map;
- the hosting fraction: the share of grains that receive a twin (`target_hosting_fraction`);
- the number of lamellae per host (`n_lamellae_per_host`);
- primary and secondary Σ3 lamellae (`introduce_primary_twins`, `introduce_secondary_twins`).

---

## References

- Christian, J.W. and Mahajan, S. (1995). Deformation twinning. *Progress in Materials Science* 39, 1-157.
- Randle, V. (1996). *The Role of the Coincidence Site Lattice in Grain Boundary Engineering*. Institute of Materials.
