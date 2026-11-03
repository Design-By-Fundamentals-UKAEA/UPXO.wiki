# Theory: Kurdjumov-Sachs Variants

## Summary

- One KS relationship produces 24 crystallographically equivalent martensite orientations from a single austenite orientation, because the austenite has 24 proper cubic symmetry operations.
- The 24 variants split into 4 packets of 6 (one packet per {111}γ plane) and into 3 Bain groups of 8.
- Variants are numbered V1 to V24 in the convention of Morito et al., which mtex uses. UPXO's own order of the variants differs; comparisons between the two libraries need the mapping between the numberings.

---

## 1. Generation of the 24 variants

Let $g_{KS}$ be the rotation of the single relationship in [Habit Plane and Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Habit-Plane). The austenite lattice is invariant under the 24 proper cubic rotations $S_i$. Relabelling the austenite crystal axes by $S_i$ before applying the relationship gives a different martensite orientation:

```math
g_i = g_{KS}\,S_i, \qquad i = 1,\dots,24 .
```

Right multiplication is the correct side: the operator relabels the parent crystal axes, which sit on the right of the matrix that maps parent coordinates to martensite coordinates. Multiplying on the left relabels the martensite axes, which gives 24 descriptions of one martensite crystal and not 24 variants. The set above agrees with mtex's `variants(p2c)` to $10^{-6}$ degrees.

For a PAG with orientation $g_{\mathrm{PAG}}$ the martensite orientation of variant $i$ in the sample frame is the product of the relationship with the PAG orientation. The side of the product follows the conventions on the Orientation Conventions page.

---

## 2. Packets and Bain groups

For variant $i$ the austenite plane parallel to a martensite {110} plane is $S_i^{\mathsf T}\thinspace [1,1,1]$. Variants that share this plane belong to one packet:

| Grouping | Number of groups | Variants per group | Shared feature |
|---|---|---|---|
| Packet | 4 | 6 | The same {111}γ plane |
| Bain group | 3 | 8 | The same austenite cube axis as the Bain contraction axis |

Both groupings were computed from the 24 matrices produced by the pipeline.

![Variants grouped by packet and Bain group](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/FMSteels/07_variant_groupings.png)

---

## 3. Numbering

mtex numbers the 24 variants V1 to V24 following Morito et al. The numbering is stored in mtex as a fixed permutation of its internal enumeration. UPXO enumerates the variants in the order of the 24 cubic operations it builds. The two lists contain the same 24 orientations in a different order.

A statement such as "V3 and V17 are 60° apart" refers to one numbering. The tables in these pages are in the order of the numbering stated beside each table. The mapping between UPXO's indices and Morito's numbers is a lookup obtained by matching the orientations of the two lists.

---

## 4. Pole figures of the variants

![Pole figures of the 24 variants](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/FMSteels/08_variant_pole_figures.png)

The {100}, {110} and {111} pole figures of the 24 variants of one parent, with one column per packet, show the discrete poles that a single PAG contributes to the pole figure of a transformed microstructure. Grey points are all 24 variants; blue points are the 6 variants of the packet. Variant selection reduces the number of occupied poles; absence of selection fills all 24.

---

## 5. In UPXO

- Block orientations are drawn from the 24 variants, restricted to the 6 of the packet.
- The default draw is random per block, with a rule that avoids equal variants on adjacent blocks inside a packet where possible. A deterministic selection is available.

---

## References

- Morito, S., Tanaka, H., Konishi, R., Furuhara, T. and Maki, T. (2003). The morphology and crystallography of lath martensite in Fe-C alloys. *Acta Materialia* 51, 1789-1799.
