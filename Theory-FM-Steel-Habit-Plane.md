# Theory: FM-Steel Habit Plane and Orientation Relationship

## Summary

- The habit plane of a martensite packet is the plane of the interface between the packet and the parent austenite. For lath martensite in low-carbon steels it is close to {111} of the austenite.
- The orientation relationship (OR) states which parent plane and direction are parallel to which martensite plane and direction. Kurdjumov-Sachs (KS) is {111}γ ∥ {110}α with <1-10>γ ∥ <11-1>α. Nishiyama-Wassermann (NW) differs from KS by 5.26°.
- UPXO uses the KS relationship, with {111}γ as the packet plane.

---

## 1. Habit plane

| Quantity | Value |
|---|---|
| Lath martensite, low carbon | $\approx \lbrace 111\rbrace _\gamma$ |
| Higher carbon content | $\lbrace 225\rbrace _\gamma$ and $\lbrace 259\rbrace _\gamma$ are reported |
| Pipeline packet plane | $\lbrace 111\rbrace _\gamma$ (four planes) |

A habit plane is an observed interface plane. It is not fixed by the OR alone: the OR states a lattice relationship, and the habit plane depends additionally on the transformation strain. The packet plane in the pipeline is the {111}γ plane that is parallel to a {110}α plane in the relationship.

![Packets on the four {111} planes](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/FMSteels/06_packets_four_planes.png)

---

## 2. Orientation relationships

| OR | Plane relation | Direction relation |
|---|---|---|
| Kurdjumov-Sachs | $(111)_\gamma \parallel (011)_\alpha$ | $[1\bar10]_\gamma \parallel [\bar1\bar11]_\alpha$ |
| Nishiyama-Wassermann | $(111)_\gamma \parallel (011)_\alpha$ | $[11\bar2]_\gamma \parallel [01\bar1]_\alpha$ |

Both relationships align the close-packed planes. They differ by a rotation of 5.26° about the common plane normal, $[011]_\alpha$. In KS the close-packed directions $[1\bar10]_\gamma$ and $[\bar1\bar11]_\alpha$ are parallel; in NW the directions $[11\bar2]_\gamma$ and $[01\bar1]_\alpha$ are parallel. The angle and axis were computed from the two rotation matrices, with the nearest cubic-equivalent NW matrix.

---

## 3. The KS rotation matrix

Orthonormal frames are built from the plane normal, the parallel direction and their cross product.

Austenite frame (columns):

```math
F = \Big[\ \tfrac{[1,1,1]}{\sqrt3},\ \tfrac{[1,-1,0]}{\sqrt2},\ \text{their cross product}\ \Big]
```

Martensite frame (columns):

```math
B = \Big[\ \tfrac{[0,1,1]}{\sqrt2},\ \tfrac{[-1,-1,1]}{\sqrt3},\ \text{their cross product}\ \Big]
```

The rotation taking austenite crystal coordinates to martensite crystal coordinates for this one variant is

```math
g_{KS} = B\,F^{\mathsf T} \approx \begin{pmatrix} -0.0749 & 0.7416 & -0.6667 \\ -0.1667 & 0.6498 & 0.7416 \\ 0.9832 & 0.1667 & 0.0749 \end{pmatrix}.
```

The full set of 24 variants is generated from this matrix; see [KS Variants](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-KS-Variants).

---

## 4. The packet plane in the sample frame

For a PAG with orientation $R$ (crystal to sample) and austenite plane normal $\mathbf n_k$,

```math
\mathbf n_{s,k} = R\,\mathbf n_k, \qquad \mathbf n_k \in \left\{\tfrac{[1,1,1]}{\sqrt3},\ \tfrac{[-1,1,1]}{\sqrt3},\ \tfrac{[1,-1,1]}{\sqrt3},\ \tfrac{[1,1,-1]}{\sqrt3}\right\}.
```

Block boundaries within packet $k$ are parallel to $\mathbf n_{s,k}$. In a 2D section the block boundaries of one packet are straight and parallel; the traces follow [Plane Traces in 2D Sections](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Plane-Traces-2D). The twin habit plane in FCC metals uses the same four normals; see [Twin Habit Plane](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-Twin-Habit-Plane).

---

## 5. In UPXO

- The pipeline selects the packet planes from the four {111}γ planes of each PAG. Each grain inside a PAG receives one of the four planes, cycling through them so that neighbouring grains tend to have different planes.
- Blocks are slabs cut perpendicular to the sample-frame normal of the packet plane. Thickness is drawn from a user range.
- Block orientations are KS variants of the PAG orientation, drawn from the 6 variants that belong to the packet's plane.

---

## References

- Kurdjumov, G. and Sachs, G. (1930). Über den Mechanismus der Stahlhärtung. *Zeitschrift für Physik* 64, 325-343.
- Nishiyama, Z. (1934). X-ray investigation of the mechanism of the transformation from face-centred cubic lattice to body-centred cubic. *Science Reports of the Tohoku Imperial University* 23 (page range disputed between secondary sources, not reproduced here).
- Wassermann, G. (1935). Über den Mechanismus der α-γ-Umwandlung des Eisens, independently confirming the Kurdjumov-Sachs relationship. *Mitteilungen aus dem Kaiser-Wilhelm-Institut für Eisenforschung* (volume and pages not independently confirmed).
- Morito, S., Tanaka, H., Konishi, R., Furuhara, T. and Maki, T. (2003). The morphology and crystallography of lath martensite in Fe-C alloys. *Acta Materialia* 51(6), 1789-1799.
