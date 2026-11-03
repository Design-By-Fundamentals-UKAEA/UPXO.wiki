# Theory: Twin Habit Plane

## Summary

- The twin plane is the crystal plane across which two domains of one crystal are mirror images of each other.
- In FCC metals the annealing twin plane is {111}. A cubic crystal has four distinct {111} planes, so a twin can form on any of four.
- The habit plane is the plane on which the twin-matrix interface lies. For a coherent twin boundary the habit plane is the twin plane.
- Both domains contain this plane. Its normal has the same crystal coordinates in the parent and in the twin, and the same direction in the sample frame.

---

## 1. Definitions

| Term | Definition |
|---|---|
| Twin plane ($K_1$) | The lattice plane mapped onto itself by the twin operation. {111} in FCC. |
| Composition plane | The plane on which the two domains are joined. |
| Habit plane | The plane of the interface as observed. |
| Coherent twin boundary | A boundary whose composition plane is the twin plane. Habit plane = $K_1$. |
| Incoherent twin boundary | A boundary with the twin misorientation but a composition plane other than $K_1$. Its habit plane is not {111}. |

The three plane names coincide only for a coherent boundary. A twin lamella usually has coherent faces (large, flat) and incoherent ends (short, irregular).

---

## 2. Stacking sequence

FCC crystals are close-packed layers stacked in the sequence A B C A B C along <111>. A twin plane is a layer about which the sequence is mirrored:

```
parent        twin plane          twin
                  |
A B C A B    C    B A C B A        layer sequence along [111]
              ^
        mirror layer (neighbours on both sides are B)
```

Written out: ... A B C A B **C** B A C B A ... The atoms of the mirror layer belong to both domains. The nearest-neighbour coordination is unchanged across the plane; only the second-neighbour arrangement differs. This is why a coherent twin boundary has a low interfacial energy compared with a general high-angle boundary.

![Stacking sequence](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/01_stacking_sequence.png)

---

## 3. The four {111} planes

The family {111} has eight normals, $\pm\langle 111\rangle/\sqrt 3$. Opposite normals describe one plane, which leaves four distinct planes:

| Index | Plane | Unit normal (crystal frame) |
|---|---|---|
| 0 | (111) | $[1,1,1]/\sqrt3$ |
| 1 | (-111) | $[-1,1,1]/\sqrt3$ |
| 2 | (1-11) | $[1,-1,1]/\sqrt3$ |
| 3 | (11-1) | $[1,1,-1]/\sqrt3$ |

These are the faces of the tetrahedron formed by joining four alternate corners of the unit cube. Each plane gives a different twin orientation of the same parent grain.

![Four {111} planes in the cubic cell](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/02_four_111_planes.png)

---

## 4. The twin operation

A reflection across the plane with unit normal $\mathbf n$ is

```math
M = I - 2\,\mathbf n\mathbf n^{\mathsf T}, \qquad \det M = -1 .
```

A 180° rotation about $\mathbf n$ is

```math
T = 2\,\mathbf n\mathbf n^{\mathsf T} - I, \qquad \det T = +1 .
```

Since $M = -T$, they differ by the inversion $-I$. The FCC lattice is centrosymmetric, so inversion maps the lattice onto itself and both operations produce the same twin lattice. The rotation $T$ is used because orientation matrices are proper rotations.

For $\mathbf n = [1,1,1]/\sqrt3$:

```math
T = \frac13\begin{pmatrix} -1 & 2 & 2 \\ 2 & -1 & 2 \\ 2 & 2 & -1 \end{pmatrix}.
```

Disorientation of this rotation, reduced by the 24 cubic symmetry operations, is 60° about <111>. The relationship is described in [Twin Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Orientation-Relationship).

---

## 5. The plane is shared

$T$ maps the twin plane normal onto itself:

```math
T\mathbf n = (2\,\mathbf n\mathbf n^{\mathsf T} - I)\,\mathbf n = 2\mathbf n - \mathbf n = \mathbf n .
```

With $R_{\mathrm{p}}$ the parent orientation (crystal to sample) and $R_{\mathrm{t}} = R_{\mathrm{p}}\thinspace T$ the twin orientation, the plane normal in the sample frame is

```math
\mathbf n_s = R_{\mathrm{t}}\,\mathbf n = R_{\mathrm{p}}\,T\,\mathbf n = R_{\mathrm{p}}\,\mathbf n .
```

Parent and twin therefore give one sample-frame normal for the twin plane. The habit plane of a coherent twin can be computed from the parent orientation alone.

---

## 6. The habit plane in the sample frame

For a parent with orientation matrix $R_{\mathrm p}$ the four candidate habit-plane normals in the sample frame are

```math
\mathbf n_{s,k} = R_{\mathrm p}\,\mathbf n_k, \qquad k = 0,\dots,3 .
```

Two twins of one parent on different planes $k \ne l$ have orientations $R_{\mathrm p}T_k$ and $R_{\mathrm p}T_l$. Their disorientation is 38.94°, a Σ9 relationship, for each of the six pairs. Adjacent lamellae in one host grain on different {111} planes therefore meet at Σ9 boundaries.

---

## 7. In UPXO

- **3D.** One of the four planes is chosen for each lamella, at random or by index. When a host grain carries several lamellae, different planes are assigned to neighbouring lamellae so that the boundaries between them are Σ9.
- **2D.** The plane used is the one whose sample-frame normal has the largest projection onto the section plane (XY). The lamella trace is the line perpendicular to that projection, reported as an angle in [0°, 180°). See [Plane Traces in 2D Sections](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Plane-Traces-2D).
- The parent orientation enters as a quaternion; the matrix used for the normals is the crystal-to-sample rotation described on the Orientation Conventions page.

---

## References

- Christian, J.W. and Mahajan, S. (1995). Deformation twinning. *Progress in Materials Science* 39, 1-157.
