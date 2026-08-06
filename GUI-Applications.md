# GUI Applications

UPXO ships two **Tkinter** (optional **CustomTkinter**) multi-page wizards for the material pipelines that are hard to drive as a single script: **Ferritic–Martensitic steel** hierarchy and **twinned FCC** (Cu / CuCrZr / OFHC-Cu style) microstructures.

There is no single “UPXO main GUI” for generic 2D MCGS — use notebooks ([Demo Notebooks](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Demo-Notebooks)) or the Python API for that.

---

## Requirements

| Need | Detail |
|---|---|
| Display | Real GUI session (local desktop). Headless SSH/CI without a display will not show windows. |
| Python | ≥ 3.13, UPXO installed (prefer full clone + `pip install -e .` so assets resolve) |
| Pillow | Core dependency — used by welcome/assets |
| Optional | `customtkinter` if installed; launchers fall back to plain Tk |
| PyVista/VTK | 3D preview pages may open VTK windows; shutdown may call `os._exit` to avoid hung processes |

Troubleshooting: [FAQ](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/FAQ).

---

## Launch

### Ferritic–Martensitic steel 3D

```python
from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui
launch_gui()
```

Equivalent: `from upxo.pxtal.fm_steel_3d.gui import launch_gui`.

Standalone:

```bash
python -c "from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui; launch_gui()"
```

Package path: `src/upxo/pxtal/fm_steel_3d/gui/` (+ `gui_launcher.py`).

Material context: [Use Cases: FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels).

### Twinned FCC 3D (Cu / OFHC-Cu / CuCrZr workflows)

```python
from upxo.pxtal.twinned_simple_3d.gui_launcher import launch_gui
launch_gui()
```

Equivalent: `from upxo.pxtal.twinned_simple_3d.gui import launch_gui`.

Package path: `src/upxo/pxtal/twinned_simple_3d/gui/` (+ `gui_launcher.py`).

Material context: [Use Cases: CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu).

---

## FM Steel GUI — page map

Conceptual sections (sidebar-driven; exact labels may match the app’s section titles):

| Section | Pages (role) |
|---|---|
| **Start** | Welcome; Global config (output folders, session paths) |
| **Reference** | Reference data config; optional statistical variables |
| **Base grain structure** | Method selection; Voronoi / MC paths; grid; generate; **clean** |
| **PAG clustering** | Technique advisor; technique & levers; PAG settings (retained austenite, etc.) |
| **Block generation** | Block thickness / KS-related settings |
| **Sub-block** (if mode = subblock) | Lath / sub-block generation |
| **Visualisation** | Viz settings; pole figures (per hierarchy level) |
| **Mesh** | Mesh generation; element sets |
| **Ensemble** | Multi-instance seed configuration |
| **Completion** | Finish / close |

Pipeline modes include **block** vs **subblock** depth. Base generation can be Voronoi or Monte Carlo (GUI pages implement both). Output is typically under a user-chosen project folder with sessions/exports consistent with Global Config.

API equivalent chain: `FMSteel3DBase` → WithPAGs → Blocks → Orientations → optional SubBlocks → `MeshExporter3D` ([3D Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation)).

---

## Twinned FCC GUI — page map

Typical forward flow (branches depend on base-grain method):

| Stage | Pages (role) |
|---|---|
| **Start** | Welcome; Global config |
| **EBSD reference** | EBSD input; MDF peak selection; CSL / parent TVF; grain-role properties; VF partition; twin thickness stats |
| **Base grains** | Method selection → **MC** (config, summary, simulate, temporal ranking, candidates, qualification) **or** **Voronoi** (config, run select, realisations) **or** stubs (CA / Hanuman) **or** image import |
| **Hosts** | Host allocation; optional host-sweep stub |
| **Validation (pre-twin)** | Pre-twin representativeness |
| **Orientations** | Orientation assignment |
| **Twins** | Twin generation; structure cleaning |
| **Validation (post-twin)** | Crystallographic validation; MDF slices / thickness |
| **Export / QC** | Visualisation; multi-step export; distribution viewer; summary report |

Sessions are saved as the user advances (`save_session` on next). Completing the summary report marks the pipeline as finished once.

API equivalent: `TwinnedSimple3DBase` → host allocation → `TwinGenerator3D` / orientations / cleaner / validator → `AbaqusExporter3D`.

---

## What the GUIs are (and are not)

| They are | They are not |
|---|---|
| Guided wizards for **FM hierarchy** and **twin FCC** RVEs | A replacement for Excel dashboards on generic 2D MCGS teaching demos |
| Good for parameter exploration, EBSD-driven twin targets, mesh export options | Fully headless batch engines (use API/scripts for HPC) |
| Backed by the same Python packages as the API | Separate binary products |

For generic MCGS2D/3D without hierarchy/twins, use **`gschar1` / `gschar2`** notebooks and [Excel Input Dashboard](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Excel-Input-Dashboard).

---

## Sessions, outputs, and data folders

- GUIs write **session JSON** and exports under paths set in **Global Config** (and repo defaults such as `data/sessions/`, `data/ABQInputFiles/` for examples).  
- Example Abaqus trees and FM/twin session samples may exist under `data/` in a full clone.  
- Export INP interaction/step files may still be **stubs** — edit before submitting FE jobs ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO)).

---

## Testing note

`tests/fm_steel_3d/test_gui.py` exercises page registration and session round-trip on machines with Tkinter/display; it is skipped in headless CI. Mark: `@pytest.mark.gui` / `pytest -m "not gui"`. See [Testing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Testing).

---

## Source map

| Path | Role |
|---|---|
| `pxtal/fm_steel_3d/gui_launcher.py` | FM process entry |
| `pxtal/fm_steel_3d/gui/` | FM pages, app, runner, ensemble seed config |
| `pxtal/twinned_simple_3d/gui_launcher.py` | Twin process entry |
| `pxtal/twinned_simple_3d/gui/` | Twin pages, app, sidebar, console helpers |

Root launchers in the repo (if present): `upxo_gui_launcher.py` and similar may wrap specific tools — prefer the `launch_gui` imports above as the stable API.
