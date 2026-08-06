# Getting Started with UPXO

---

## System Requirements

- **Python:** >= 3.13
- **Operating System:** Windows *(tested by the development team)*. Linux and macOS are untested — community feedback welcome.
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

See the [Dependencies](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Dependencies) page for a full list of optional extras and what they provide.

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

For a full end-to-end validation, run `gschar1.ipynb` (see below).

---

## Getting the Demo Notebooks

Demo notebooks are not shipped with the pip package. To get them, clone the repository:

```bash
git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO.git --depth=1
```

Then navigate to `src/upxo/demos/` to find all notebooks organised by topic.

> **Note:** A dedicated demo-only repository will be available soon for easier access without cloning the full codebase.

---

## Start Here — Demo Notebooks

### 1. `gschar1.ipynb` — MCGS2D *(Start here)*

**Location:** `src/upxo/demos/gschar/gschar1.ipynb` | [View on GitHub](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/src/upxo/demos/gschar/gschar1.ipynb)

This notebook is the recommended starting point. It covers the complete 2D Monte Carlo Grain Structure (MCGS2D) workflow and also validates your UPXO installation.

You will learn to:
- Initiate and run a 2D MCGS simulation from the dashboard
- Understand time slices (`gsid`/`tslice`) and grain structure evolution
- Detect grains and understand state/grain division principles
- Calculate primary shape metrics: area, aspect ratio, solidity, axis lengths
- Access grain metadata and property tables (`pxt`, `pxt.gs[gsid]`, `lgi`, `prop`)
- Visualise grain maps with labels

---

### 2. `gschar2.ipynb` — MCGS3D

**Location:** `src/upxo/demos/gschar/gschar2.ipynb` | [View on GitHub](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/src/upxo/demos/gschar/gschar2.ipynb)

Introduces 3D Monte Carlo Grain Structure generation and characterisation.

You will learn to:
- Generate 3D grain structures and access the data structure
- Calculate intercept grain size and morphological properties (voxel count, aspect ratio, solidity)
- Study surface-to-subsurface morphological property relationships
- Characterise a 2D slice of a 3D grain structure
- Extract subsets and clean grain structures using erosion
- Visualise 3D microstructures with pyvista

---

## Interactive GUI Applications

For users who prefer interactive workflows over notebooks, UPXO includes dedicated GUI applications for specialized microstructures. Full detail: [GUI Applications](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GUI-Applications).

### Windows — double-click (easiest)

Clone the repository, then open **`guiLaunchers/`** at the repo root and double-click:

| File | Application |
|---|---|
| `Launch_FM_Steel_GUI.bat` | FM steel hierarchical microstructure wizard |
| `Launch_Twinned_FCC_GUI.bat` | Twinned FCC (Cu / CuCrZr / OFHC-Cu) wizard |

The scripts find a Python that has `upxo` installed and start the matching GUI. Install UPXO in your environment first (`pip install upxo` or `pip install -e .` from the clone).

### Python API

```python
# Ferritic–Martensitic steels
from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui
launch_gui()

# Twinned FCC
from upxo.pxtal.twinned_simple_3d.gui_launcher import launch_gui
launch_gui()
```

- FM: hierarchical lath generation, PAG clustering, blocks/sub-blocks, texture — [Use Cases: FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels#gui-application)  
- Twin: EBSD import, host allocation, Σ3 twins — [Use Cases: CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu#gui-application)

---

## Python Script Demonstrations

For applications that are difficult to explain step-by-step, UPXO includes Python script demonstrations. These are found under `src/upxo/scripts/` and are useful as testing grounds or templates for building your own UPXO workflows.

---

## Video Tutorials

UPXO has an official YouTube channel with introductory videos and walkthroughs of common workflows:

**[UPXO on YouTube](https://www.youtube.com/@UPXODBF)**

---

## Next Steps

Once you have run `gschar1.ipynb` successfully, explore:

- [Key Concepts](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Key-Concepts) — LFI, time slices, `pxt`, grain IDs, MCGS vs VTGS
- [FAQ & Troubleshooting](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ) — install, dashboards, EBSD, GUI, meshing problems
- [Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks) — full `demos/` catalogue by topic
- [GUI Applications](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GUI-Applications) — FM steel and twinned FCC wizards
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
