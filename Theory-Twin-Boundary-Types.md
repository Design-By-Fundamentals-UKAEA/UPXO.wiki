# Theory: Twin Boundary Types

## Summary

- A boundary with the Σ3 misorientation is not necessarily on a {111} plane. The misorientation fixes the lattice relationship; the boundary plane is a separate quantity.
- A 2D EBSD map gives the misorientation and the boundary trace. It does not give the boundary plane, so coherency is judged from the trace.
- The tolerance that decides whether a boundary is "Σ3" changes the twin counts. Published criteria are narrower than the default flat tolerance used by the pipeline.

---

## 1. Coherent and incoherent boundaries

| Type | Boundary plane | Typical appearance |
|---|---|---|
| Coherent twin boundary (CTB) | $K_1 = \lbrace 111\rbrace$ | Long, straight, parallel to a {111} trace |
| Incoherent twin boundary (ITB) | Not {111} | Short, curved or stepped, at the lamella ends or at junctions |

Both types have the same misorientation (60° <111>). A twin lamella ends where its boundary leaves the {111} plane, often at another grain boundary.

---

## 2. Deciding coherency from a section

A single section gives the boundary trace direction $\mathbf t_b$. The expected trace of a coherent boundary follows from the parent orientation (see [Plane Traces in 2D Sections](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Plane-Traces-2D)):

```math
\mathbf t_k = \mathbf e_z \times \left(R_{\mathrm p}\,\mathbf n_k\right), \qquad k=0,\dots,3 .
```

The boundary is classed as coherent when the angle between $\mathbf t_b$ and one of the four $\mathbf t_k$ is below a chosen limit. The test is necessary but not sufficient: a boundary can lie along the trace of a {111} plane in the section and still be inclined differently below the surface.

---

## 3. Tolerance criteria for Σ

A measured misorientation never equals the exact Σ value. Published criteria give the allowed deviation $\Delta\theta_{\max}$ from the exact angle, and also from the exact axis:

| Criterion | $\Delta\theta_{\max}$ | Σ3 | Σ9 | Σ27 |
|---|---|---|---|---|
| Brandon | $15^\circ\thinspace \Sigma^{-1/2}$ | 8.66° | 5.00° | 2.89° |
| Palumbo-Aust | $15^\circ\thinspace \Sigma^{-5/6}$ | 6.00° | 2.40° | 0.96° |
| Flat tolerance (pipeline default) | $2^\circ$ for all Σ | 2.00° | 2.00° | 2.00° |

The Brandon and Palumbo-Aust criteria also require the rotation axis to lie within $\Delta\theta_{\max}$ of the exact axis. The pipeline's CSL classification tests the angle only (`csl_tol`, default 2°). No axis test and no Σ-dependent tolerance are applied.

Consequences of the flat angle-only test:

- Σ5 (36.87°), Σ7 (38.21°) and Σ9 (38.94°) have overlapping windows at 2°. One boundary can be counted under more than one Σ.
- A boundary near 60° about an axis other than <111> is counted as Σ3.
- Narrowing `csl_tol` reduces the Σ3 count; widening it increases the count and the overlap.

---

## 4. Twin fractions are not one quantity

Several measures are called "twin fraction". They differ numerically for the same map.

| Quantity | Definition |
|---|---|
| Twin boundary length fraction | Length of Σ3 boundary divided by total boundary length |
| Twin boundary number fraction | Number of Σ3 boundary segments divided by all boundary segments |
| Twin-only area fraction (TVF) | Area of grains classed as twins divided by indexed area |
| Σ3-linked area fraction | Area of every grain that has at least one Σ3 boundary, parents and twins together, divided by indexed area |

The pipeline's `csl_volume_fractions` returns the last quantity, which counts parent grains as well as twins. It is larger than the twin-only fraction whenever twins have parents. Reported values must name the quantity.

---

## 5. Parent and twin roles

Within a Σ3 pair, the pipeline labels the grain with the larger area as the parent and the smaller as the twin. A grain can be the parent in one pair and the twin in another (a twin chain A-B-C where B is a twin of A and the parent of C). Grains are classed as:

| Class | Definition |
|---|---|
| Pure parent | Larger grain in every Σ3 pair it belongs to |
| Pure twin | Smaller grain in every Σ3 pair it belongs to |
| Intermediate | Parent in some pairs and twin in others |

The area rule is a heuristic. A twin larger than its parent, which occurs in strongly grown twinned grains, receives the opposite labels.

---

## References

- Brandon, D.G. (1966). The structure of high-angle grain boundaries. *Acta Metallurgica* 14, 1479-1484.
- Palumbo, G. and Aust, K.T. (1990). *Acta Metallurgica et Materialia* 38, 2343 (title and end page not independently confirmed).
- Randle, V. (1996). *The Role of the Coincidence Site Lattice in Grain Boundary Engineering*. Institute of Materials.
