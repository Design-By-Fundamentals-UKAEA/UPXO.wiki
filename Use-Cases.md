# Use Cases

UPXO is built primarily for **multi-scale computational studies of nuclear structural materials** (STEP / UKIFS funding), but the same generators and FE export paths apply to aerospace and automotive microstructure modelling. This section points to **material-specific** workflows that are actually implemented in the repository today.

For generic generation, characterisation, meshing, and I/O (independent of alloy), use the capability pages in the sidebar ([2D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) / [3D generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation), [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing), [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO), etc.).

---

## Material-focused use cases (implemented)

| Material family | What UPXO provides | Wiki page |
|---|---|---|
| **CuCrZr & OFHC-Cu** (FCC, heat-sink / PFC-relevant copper) | Base GS (MC / Voronoi) → twin-host allocation → Σ3 twin lamellae → clean → representativeness vs EBSD → Abaqus export | [CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu) |
| **Ferritic–Martensitic steels** (e.g. Eurofer97, F82H, T91 class) | Base GS → PAG clustering → packets/blocks/sub-blocks (KS) → retained austenite → viz / Abaqus export | [FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels) |

Both material paths share the same **base microstructure** engines:

- Monte Carlo Potts: `upxo.ggrowth.mcgs` (2D/3D via Excel dashboard `dim`)
- Voronoi: `gtess2d` / `gtess3d`
- EBSD import for targets and texture: `EBSDReader` (`.ctf` / `.crc`)

---

## Cross-cutting application modes

These are **not** separate alloy packages; they are how you typically use the tools above.

| Application mode | Typical path in UPXO |
|---|---|
| **Nuclear materials RVE / CPFEM domains** | Generate LGI → characterise / assess representativeness → mesh (voxel or conformal) → Abaqus `.inp` |
| **Twinned copper for thermal / mechanical FE** | [CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu) via the `twinned_simple_3d` API |
| **Hierarchical martensite for structural FE** | [FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels) via the `fm_steel_3d` API |
| **Grain-growth kinetics research** | MCGS2D/3D + time-slice property curves ([2D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) / [3D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation) generation) |
| **EBSD-matched synthetic ensembles** | Import EBSD → rank MC slices (`repgen`) / twin or FM validation → export ([Representativeness](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment)) |
| **Real EBSD grain map straight to CPFEM (2D)** | Import EBSD → clean/smooth grain boundaries → conformal mesh → Abaqus with per-grain EBSD-measured orientation, no synthetic generation step ([EBSD to Abaqus (2D)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/EBSD-to-Abaqus-2D)) |
| **Surrogate / ML training data** | Batch MC LFI dumps via `surrModelOps` ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO)) |
| **Aerospace / automotive morphologies** | Same MC/Voronoi tools with elongated or multi-instance seeds |

---

## How to choose a starting point

| Goal | Start here |
|---|---|
| First install / MCGS smoke test | [Getting Started](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Getting-started) → `gschar1.ipynb` / `gschar2.ipynb` |
| Interactive copper + twins | `twinned_simple_3d` API or `src/upxo/demos/Twinned3D/twinned_fcc_bas0.ipynb` |
| Interactive FM hierarchy | `fm_steel_3d` API or `src/upxo/demos/FMSteel3D/fm_steel_3d_bas0.ipynb` |
| Scripted 3D base only | [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation) |
| Mesh + Abaqus without alloy hierarchy | [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing) + [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) |

---

## Funding and citation

Work has been funded by **STEP** (UK Industrial Fusion Solutions Ltd / UKIFS). Package citation (SoftwareX):

> Sunil Anandatheertha, Vikram Phalke, Eralp Demir, Chris Hardie, UKAEA Poly-XTAL operations (UPXO V1.0): An open-source Python package for generating, assessment and meshing of poly-crystalline grain structures, *SoftwareX*, Volume 34, 2026, 102736. https://doi.org/10.1016/j.softx.2026.102736

---

## Not implemented as dedicated use-case packages

The following are **research interests or future materials**, not separate UPXO modules or calibrated presets in the current tree:

- Tungsten and W-alloys  
- ODS steels  
- Ni-based superalloys  
- Dedicated additive-manufacturing microstructure templates  

You can still build **generic** equiaxed / elongated polycrystals for those alloys with MCGS or Voronoi, then mesh and export, but there is no alloy-specific pipeline comparable to FM steel or twinned FCC.
