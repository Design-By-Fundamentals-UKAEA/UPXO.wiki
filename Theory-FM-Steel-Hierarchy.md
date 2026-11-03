# Theory: FM-Steel Microstructure Hierarchy

## Summary

- Ferritic-martensitic (FM) steels transform from austenite (FCC) on cooling. The austenite grains that existed before the transformation are the prior austenite grains (PAGs); the product phase is BCC martensite.
- Each PAG breaks into packets, packets into blocks, and blocks into sub-blocks and laths. The crystallography of every level is fixed by the orientation relationship between the austenite and the martensite.
- One PAG has up to 4 packets, one for each {111} plane of the parent. A packet contains 6 of the 24 Kurdjumov-Sachs (KS) variants.

This group of pages: [Habit Plane and Orientation Relationship](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Habit-Plane), [KS Variants](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-KS-Variants), [Variant Disorientations](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Theory-FM-Steel-Variant-Disorientations). [Validation: FM-Steel Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Validation-FM-Steel-Crystallography) has the numbers behind them, checked against mtex.

---

## 1. Levels

```
PAG (austenite, FCC)
 └── packet            one per {111}γ habit plane, up to 4 per PAG
      └── block        contiguous region of one KS variant, 6 variants per packet
           └── sub-block / lath     finer region, small orientation scatter inside a block
```

| Level | Definition used by UPXO | Crystallographic content |
|---|---|---|
| PAG | A grain of the parent austenite | One FCC orientation |
| Packet | The part of a PAG on one {111}γ habit plane | Shares one {111}γ ∥ {110}α plane pair |
| Block | A slab of one KS variant inside a packet | One of the 6 variants of the packet |
| Sub-block | A finer slab inside a block | The block's variant plus a small scatter |
| Retained austenite | A whole PAG that did not transform | The parent FCC orientation |

Definitions of block and sub-block vary between authors. The table states those used by UPXO.

![Hierarchy in a 2D section](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/FMSteels/05_fm_hierarchy_section.png)

---

## 2. Counts

| Quantity | Value | Origin |
|---|---|---|
| Packets per PAG | up to 4 | Four distinct {111}γ planes |
| Variants per packet | 6 | 24 variants divided over 4 packets |
| Variants in total | 24 | 24 proper cubic operations applied to one relationship |
| Bain groups | 3 | Three cube axes of the parent can be the contraction axis |
| Variants per Bain group | 8 | 24 divided by 3 |

The packet and Bain-group counts were confirmed from the 24 variants produced by the pipeline: each of the four {111}γ planes appears for 6 variants, and each of the three Bain axes for 8.

---

## 3. In UPXO

- Packets are formed from the {111}γ planes of the PAG; the number per PAG is limited by `MAX_PACKETS_PER_PAG` (at most 4).
- Block thickness is a user range (`BLOCK_THICKNESS_RANGE`, in voxels). Each block takes one KS variant of its packet, chosen at random with a rule that avoids equal variants on adjacent blocks, or deterministically (`KS_VARIANT_SELECTION`).
- Sub-blocks are finer slabs with an optional small orientation scatter about the block's variant.
- Retained austenite is assigned to whole PAGs and keeps the PAG orientation.

See [FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels) for the pipeline stages and settings.

---

## References

- Morito, S., Tanaka, H., Konishi, R., Furuhara, T. and Maki, T. (2003). The morphology and crystallography of lath martensite in Fe-C alloys. *Acta Materialia* 51, 1789-1799.
