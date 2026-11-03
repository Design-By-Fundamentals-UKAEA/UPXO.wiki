# Theory: Twin Orientation Relationship

## Summary

- A Σ3 twin is a rotation of 60° about a <111> axis, reduced by cubic symmetry. Equivalent descriptions are a 180° rotation about the {111} plane normal and a reflection across that plane.
- Σ3 means that one lattice point in three is shared by the two interpenetrating lattices.
- Two twins of one parent on different {111} planes differ by 38.94° (Σ9). Chains of twins reach Σ27a (31.59°) and Σ27b (35.43°).

---

## 1. Rotation, angle and axis

In the crystal frame the twin operation about $\mathbf n=[1,1,1]/\sqrt3$ is the 180° rotation $T$ of the [habit plane page](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Habit-Plane). The cubic lattice also maps onto itself under the 24 proper cubic rotations $S_i$, so $T$ and $T S_i$ describe the same twin orientation. The smallest rotation among them is a rotation of

```math
\theta = 60^\circ \quad\text{about}\quad \langle 111 \rangle ,
```

with unit quaternion $q = (\cos 30^\circ,\ \sin 30^\circ\thinspace [1,1,1]/\sqrt3) = (0.86603,\ 0.28868,\ 0.28868,\ 0.28868)$.

The angle of any rotation matrix $\Delta$ follows from its trace:

```math
\theta(\Delta) = \arccos\!\left(\frac{\mathrm{tr}\Delta - 1}{2}\right).
```

The **disorientation** of two orientations $R_a$ and $R_b$ is the smallest angle over the cubic group,

```math
\theta_{\min} = \min_{S_i,\,S_j}\ \theta\!\left(S_i\,R_a^{\mathsf T}R_b\,S_j\right).
```

The 24 operators act on the crystal side of each orientation. Applying them on the sample side gives wrong angles for large misorientations; see the Orientation Conventions page.

---

## 2. Composition of the twin with a parent

The twin is a fixed relationship in the crystal frame of the parent. It is composed on the same side as a crystal symmetry operator:

```math
R_{\mathrm t} = R_{\mathrm p}\,T .
```

Composing on the other side gives a child that differs from the correct twin by tens of degrees, and the Σ3 relationship is lost. The pipeline uses the form above for the parent and every twin generation.

---

## 3. The Σ value

The coincidence site lattice (CSL) of a rotation is the set of lattice points common to the original lattice and the rotated lattice. $\Sigma$ is the ratio of the CSL unit cell volume to the lattice unit cell volume.

| Σ | Disorientation | Axis | Description |
|---|---|---|---|
| 1 | 0° | any | Same orientation |
| 3 | 60.00° | <111> | First-order twin |
| 9 | 38.94° | <110> | Two twins of one parent on different {111} planes |
| 27a | 31.59° | <110> | Chain of three Σ3 relationships |
| 27b | 35.43° | <210> | Chain of three Σ3 relationships |

The Σ9, Σ27a and Σ27b angles were computed by composing Σ3 operations on the four {111} planes and reducing by the cubic group.

Composing two Σ3 relationships gives Σ1 (the same plane twice) or Σ9 (two different planes); the result is never Σ3. Composing a Σ9 with a further Σ3 gives Σ3, Σ27a or Σ27b. These are the "twin-twin" boundaries seen inside twinned grains. A secondary twin in the pipeline is a twin of a twin.

---

## 4. Other Σ values near Σ3 and Σ9

The pipeline uses the CSL angles below for boundary classification.

| Σ | Angle (deg) |
|---|---|
| 3 | 60.00 |
| 5 | 36.87 |
| 7 | 38.21 |
| 9 | 38.94 |
| 11 | 50.48 |
| 13b | 27.80 |

Σ5 (36.87°), Σ7 (38.21°) and Σ9 (38.94°) are within 2.07° of one another. A tolerance of 2° or larger makes their acceptance windows overlap, and a boundary can be counted under more than one Σ. See [Twin Boundary Types](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Boundary-Types).

---

## 5. Four variants of one parent

![Twin variants of one parent](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/03_twin_variants_pole_figure.png)

The four twin orientations of one parent, on the four {111} planes, are pairwise 38.94° apart. This value holds for any parent orientation; a wrong-side composition would give parent-dependent angles. The result was compared with mtex ($R_{\mathrm p}\thinspace T$ with mtex's orientation product) and agrees to better than $10^{-12}$ degrees.

---

## 6. In UPXO

- Twin orientations are generated from the parent quaternion by the crystal-frame composition above.
- Σ3 primary and secondary twinning use the same operation; the four variants of a parent are selectable.
- Boundary classification by CSL uses the disorientation angle within a tolerance; see the next page.

---

## References

- Randle, V. (1996). *The Role of the Coincidence Site Lattice in Grain Boundary Engineering*. Institute of Materials.
