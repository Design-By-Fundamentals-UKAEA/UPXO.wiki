# UPXO Wiki

![UPXO logo and banner](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/main/wikidocs/assets/logo/upxo_logo_and_banner.png)

**UPXO (UKAEA Poly-XTAL Operations)** is an open-source Pythonic computational framework for generating, analysing, manipulating, meshing, visualising, and exporting representative polycrystalline grain structures for materials science. Although primarily developed for applications pertaining to multi-scale computational studies of nuclear structural materials, it can also solve a wide range of such problems in the Aerospace and Automobile sectors.

UPXO can enable you to create complex **2D and 3D poly-crystalline grain-structures** suitable for Finite Element (FE) simulations, microstructure characterisation, and data-driven materials research involving such computational domains.

---

> **Versions before `v1.3.0` are not maintained. Use `v1.3.0` or later.**
>
> From `v1.3.0` onward, UPXO does not package any demo files. Demos (notebooks and scripts) are maintained separately at [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos), under the MIT license.

---

## Quick Install

```bash
pip install upxo
```

**Optional extras:**

| Extra | What it adds | Command |
|---|---|---|
| `[viz]` | Interactive plots (Plotly) | `pip install upxo[viz]` |
| `[mesh]` | FE meshing (tetgen, gmsh) | `pip install upxo[mesh]` |
| `[ebsd]` | EBSD data import (DefDAP) | `pip install upxo[ebsd]` |
| `[all]` | Everything above | `pip install upxo[all]` |

---

## Core Capabilities

| Capability | Description |
|---|---|
| **Grain Structure Generation** | Voronoi tessellation and Monte-Carlo simulation (Potts model); hierarchical laths; twinned microstructures |
| **Characterisation & Analysis** | Morphology, texture, and topological analysis |
| **Manipulation Tools** | Feature removal, introduction, modification, and replacement |
| **Representativeness Assessment** | Morphological, textural, and topological assessment |
| **FE Meshing** | Grain boundary geometry conformant and non-conformant meshes |
| **Data Interface** | Import, export, and management of grain structure data; EBSD integration |
| **Visualisation** | 2D and 3D microstructure plotting tools |

---

## Supported Microstructures

- Equiaxed polycrystals generated from tessellation methods
- Elongated and directionally structured grains
- **Hierarchical microstructures:** Lath-based morphologies with packets, blocks, and sub-blocks (Ferritic-Martensitic steels)
- **Twinned microstructures:** Sigma-3 annealing and deformation twins in FCC materials (Cu, CuCrZr, OFHC-Cu)
- Multi-scale grain arrangements
- Texture-guided crystal orientation assignment
- EBSD-derived microstructure input and validation

---

## Navigate the Wiki

| Page | Description |
|---|---|
| [Getting Started](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Getting-started) | Installation, first run, demo notebooks |
| [Key Concepts](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Key-Concepts) | LFI, time slices, `pxt`, MCGS vs VTGS, grain IDs |
| [FAQ & Troubleshooting](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ) | Install, dashboards, EBSD, mesh export issues |
| [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks) | Index of [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos) by topic |
| [2D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) | MCGS2D and Voronoi 2D workflows |
| [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation) | MCGS3D and Voronoi 3D workflows |
| [Excel Input Dashboard](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Excel-Input-Dashboard) | MCGS `.xls` control file keys and templates |
| [Monte Carlo Algorithms](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Monte-Carlo-Algorithms) | Potts kernels (`mcalg` 200–202, 300a/b–302) |
| [Parameter Sweep & Ensembles](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Parameter-Sweep-and-Ensembles) | Multi-run sweeps, surrogate LFI dumps, ensembles |
| [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) | Morphology, topology, grid and ID operations |
| [Grain Boundary Operations](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Boundary-Operations) | GB detection, misorientation, network analysis |
| [Texture & Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Texture-and-Crystallography) | Orientations, MDF/CSL, FCC texture, pole figures, KS/Σ3 |
| [Representativeness Assessment](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment) | Morphological and topological assessment |
| [Material Registry](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Material-Registry) | Typed identity, processing route, texture profiles |
| [2D Grain Structure Geometrification](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Geometrification) | Label image → Shapely polygons: two techniques, island handling, editable grain polygons |
| [Meshing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Meshing) | Conformant and non-conformant FE meshing |
| [GB-conformant 3D (d3v2p0)](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GB-conformant-3D) | Voxel LFI → shared interfaces → tets → C3D4 |
| [Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation) | 2D/3D plotting, pyvista, distributions |
| [Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO) | Import/export: Excel, VTK, raster, EBSD |
| [Use Cases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases) | Material-specific workflows and examples |
| [Testing & Coverage](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Testing) | Test suite scope, CI environment, known limitations |
| [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing) | Branches, CLA, tests, wiki workflow, licensing |
| [Architecture](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Architecture) | Package map and layered design |
| [Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version) | Current version (`1.2.0`) — working snapshot, update as this line evolves |
| [Changelog & Releases](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Changelog-and-Releases) | Version history and PyPI |
| [Dependencies](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Dependencies) | Core and optional dependency list |
| [Citation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Citation) | SoftwareX paper and BibTeX |
| [API Reference](https://design-by-fundamentals-ukaea.github.io/UPXO/) | Full auto-generated API documentation |
| [YouTube Channel](https://www.youtube.com/@UPXODBF) | Video tutorials and walkthroughs |

---

## Funding

This work has been funded by STEP, a major technology and infrastructure programme led by UK Industrial Fusion Solutions Ltd (UKIFS), which aims to deliver the UK's prototype fusion power plant and a path to the commercial viability of fusion.

---

## Citing UPXO

Full citation, BibTeX, and version guidance: **[Citation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Citation)**.

> Sunil Anandatheertha, Vikram Phalke, Eralp Demir, Chris Hardie, UKAEA Poly-XTAL operations (UPXO V1.0): An open-source Python package for generating, assessment and meshing of poly-crystalline grain structures, *SoftwareX*, Volume 34, 2026, 102736, ISSN 2352-7110, https://doi.org/10.1016/j.softx.2026.102736

```bibtex
@article{anandatheertha2026upxo,
  title   = {UKAEA Poly-XTAL operations (UPXO V1.0): An open-source Python package for
             generating, assessment and meshing of poly-crystalline grain structures},
  author  = {Anandatheertha, Sunil and Phalke, Vikram and Demir, Eralp and Hardie, Chris},
  journal = {SoftwareX},
  volume  = {34},
  pages   = {102736},
  year    = {2026},
  issn    = {2352-7110},
  doi     = {10.1016/j.softx.2026.102736}
}
```

---

## Works Citing UPXO

The following publications have used or cited UPXO:

> _This section will be updated as citations accumulate._

---

## Contributors

- **Dr. Sunil Anandatheertha** — UK Atomic Energy Authority (UKAEA), Culham, Oxfordshire, OX14 3DB, UK
- **Dr. Vikram Phalke** — UK Atomic Energy Authority (UKAEA), Culham, Oxfordshire, OX14 3DB, UK
- **Dr. Chris Hardie** — UK Atomic Energy Authority (UKAEA), Culham, Oxfordshire, OX14 3DB, UK
- **Dr. Eralp Demir** — University of Oxford, Parks Road, Oxford, OX1 3PJ, UK

---

## License

UPXO is distributed under the **GNU General Public License v3.0 (GPL-3.0)** for open-source and academic use. For commercial licensing enquiries, please contact vaasu.anandatheertha@ukaea.uk.
