# Getting Started with UPXO

---

## System Requirements

- **Python:** >= 3.13 (3.14 also tested)
- **Operating System:** Windows *(reference platform)*. CI runs the test suite on Linux x86_64. macOS was not run. Linux aarch64 (ARM) cannot install the `[mesh]` and `[all]` extras because `gmsh` has no wheel there. On Linux, `gmsh` also needs system libraries (`libglu1-mesa` and others); see [FAQ](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ).
- **Recommended:** Use a virtual environment (conda, miniforge, or venv)

---

## Installation

### Quick Install (experienced users)

| Method | Command |
|---|---|
| **Recommended** | `pip install upxo` |
| With all optional extras | `pip install upxo[all]` |
| Specific extras | `pip install upxo[viz]`, `pip install upxo[mesh]`, etc. |
| Developer install (editable) | `git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO.git && cd UPXO && pip install -e .` |

See the [Dependencies](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Dependencies) page for a full list of optional extras and what they provide, and the tested Python versions, platforms and dependency versions.

---

### Step-by-Step Environment Setup

Choose your environment manager below. Each section walks you through creating a clean Python 3.13 environment and installing UPXO into it.

---

#### Miniforge / Mamba

> **Status:** Setup guide coming soon.
>
> **Known issues being investigated by the development team:**
> - _To be documented as feedback is received._

---

#### Anaconda / conda

> **Status:** Setup guide coming soon.
>
> **Known issues being investigated by the development team:**
> - _To be documented as feedback is received._

---

#### venv (pure Python)

> **Status:** Setup guide coming soon.
>
> **Known issues being investigated by the development team:**
> - _To be documented as feedback is received._

---

#### pip only (no environment manager)

> **Status:** Setup guide coming soon.
>
> **Known issues being investigated by the development team:**
> - _To be documented as feedback is received._

---

## Verify Installation

Once installed, confirm UPXO is working with:

```python
import upxo
print(upxo.__version__)
```

Current development version is **`1.3.1`**. Details (what is in, what is still changing): [Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version).

For a full end-to-end validation, run [`gsgen/monte_carlo_2d_01.ipynb`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/blob/dev/gsgen/monte_carlo_2d_01.ipynb) (see below).

---

## Getting the Demo Notebooks

Demo notebooks are not shipped with the pip package. They are in the separate [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos) repository:

```bash
git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos.git
```

Notebooks are organised by topic in its top-level folders. Published notebooks are listed on [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks).

---

## Start Here — Demo Notebook

[`gsgen/monte_carlo_2d_01.ipynb`](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos/blob/dev/gsgen/monte_carlo_2d_01.ipynb) runs a 2D Monte Carlo grain growth simulation, detects grains, characterises a temporal slice and plots it. It also checks that the installation works.

---

## Video Tutorials

UPXO has an official YouTube channel with introductory videos and walkthroughs of common workflows:

**[UPXO on YouTube](https://www.youtube.com/@UPXODBF)**

---

## Next Steps

Once you have run `monte_carlo_2d_01.ipynb` successfully, explore:

- [Key Concepts](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Key-Concepts) — LFI, time slices, `pxt`, grain IDs, MCGS vs VTGS
- [FAQ & Troubleshooting](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ) — install, dashboards, EBSD, meshing problems
- [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks) — published [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos) notebooks (2D conformal: start at `confMesh2d_gmsh.ipynb`; 3D conformal: `tet_mesh_v2p1_A.ipynb`)
- [Version](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Version) — current package version and what is still changing in this line
- [Excel Input Dashboard](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Excel-Input-Dashboard) — MCGS Excel control files
- [2D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) — full MCGS2D and Voronoi workflows
- [3D Grain Structure Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation) — full MCGS3D and Voronoi workflows
- [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation) — morphology, topology, and property access
- [Texture & Crystallography](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Texture-and-Crystallography) — orientations, MDF, texture, pole figures
- [Monte Carlo Algorithms](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Monte-Carlo-Algorithms) — which `mcalg` kernels are wired
- [Citation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Citation) — SoftwareX paper and BibTeX
- [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing) — development workflow and CLA
- [Architecture](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Architecture) — package map

---

## Need Help Getting Started?

If you are from an academic institution and feel UPXO could be useful to your project or use case, and need personal help, don't hesitate to contact Dr. Sunil Anandatheertha — I will be happy to help you set up and offer help in using UPXO.

📧 vaasu.anandatheertha@ukaea.uk
