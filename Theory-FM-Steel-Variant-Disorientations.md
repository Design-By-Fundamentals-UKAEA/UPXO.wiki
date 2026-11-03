# Theory: Disorientations Between KS Variants

## Summary

- The 24 variants of one austenite orientation form 276 pairs. Their cubic disorientations take 10 distinct values between 10.53° and 60.00°.
- The 10 values do not depend on the parent orientation.
- Pairs inside one packet give 10.53°, 49.47° and 60.00°. The other 7 values occur only between packets.

---

## 1. The set of distinct angles

Cubic disorientation of every pair of the 24 variants, grouped by value and ordered from the largest.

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

The totals follow from the counts: 4 packets × 15 pairs = 60 pairs inside packets; 276 − 60 = 216 pairs between packets.

![Variant disorientation matrix](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/FMSteels/09_variant_disorientation_matrix.png)

---

## 2. Calculation

For variants $i$ and $j$ with orientation matrices $g_i$ and $g_j$ the crystal-frame relative rotation is $g_i\thinspace g_j^{\mathsf T}$. The disorientation is

```math
\theta_{ij} = \min_{S_a,\,S_b}\ \arccos\!\left(\frac{\mathrm{tr}\!\left(S_a\,g_i\,g_j^{\mathsf T}\,S_b\right) - 1}{2}\right),
```

taken over the 24 cubic operators on each side. The result is the same for every parent orientation because the parent rotates both variants by the same operation, which the disorientation removes.

A listing of the pairs, by value from the largest, with the mtex cross-check, is on [Validation: FM-Steel Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-FM-Steel-Crystallography).

---

## 3. Where the angles matter

- The disorientation of two blocks of one PAG is 0° or one of the 10 values.
- Inside one packet the values are 10.53°, 49.47° and 60.00°. Between packets all 10 values occur.
- A histogram of boundary disorientations from an FM-steel EBSD map has peaks at these values where the boundaries are between variants of a single parent.

---

## References

- Morito, S., Tanaka, H., Konishi, R., Furuhara, T. and Maki, T. (2003). The morphology and crystallography of lath martensite in Fe-C alloys. *Acta Materialia* 51, 1789-1799.
