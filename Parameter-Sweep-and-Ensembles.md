# Parameter Sweep & Ensembles

Ways to generate **many** grain structures — for algorithm/parameter sensitivity, kinetics studies, or machine-learning datasets. These are **research/development** surfaces; day-to-day single RVEs use one dashboard run or a GUI ([Excel Input Dashboard](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Excel-Input-Dashboard), [GUI Applications](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GUI-Applications)).

---

## Overview

| Mechanism | Module | What it produces |
|---|---|---|
| **Parameter sweep** | `upxo.parswep.mcgs2d_parameter_sweeping.parameter_sweep` | Multi-instance MCGS studies with locks and UI blocks |
| **Surrogate / batch LFI export** | `upxo.surrModelOps.SModelJobs.mcgs2d_Surrogate` | Many independent MC runs → label arrays on disk |
| **Voronoi multi-instance** | `gtess2d` / `gtess3d` `n_instances` | Ensemble of tessellations in one construction |
| **FM ensemble seeds** | FM Steel GUI ensemble page | Multi-seed hierarchical RVE campaigns |
| **Repgen ranking** | `repgen2d` / `repgen3d` | Rank *time slices* of MC runs vs a reference (not full factorial sweep) |

---

## MCGS parameter sweep (`parameter_sweep`)

```python
from upxo.parswep.mcgs2d_parameter_sweeping import parameter_sweep

# Research-oriented multi-run container (defaults lock many stages until configured)
ps = parameter_sweep(use_default_values=False, study='gs_analysis')
```

**Intent (from class docs):** algorithm sensitivity, parameter sensitivity, grain-growth evolution, UPXO development.

**Data shape**

- Polycrystals under instance keys  
- Properties as pandas tables  
- UI parameters retained as `self.ui…` style blocks  
- Optional mesh instances keyed by instance and MCS  

**Defaults / locks**

- Default algorithm id: **`'200'`**  
- Stage locks (`__GS_GEN_LOCK__`, characterisation, mesh export, rep-qual, …) start **locked** until validation/configuration opens them  
- `__GENLOCK__` style behaviour: failed validation can block generation  

This is infrastructure, not a one-line “run DOE” CLI. Expect to work from demos/scripts and the class methods in `mcgs2d_parameter_sweeping.py`. Related demos: `src/upxo/demos/algassess/`, `profiling/`.

Also note: `mcgs(study='para_sweep')` exists as a study mode stub path on the main MC class — production single runs use `study='independent'` + dashboard.

---

## Batch LFI export for surrogates (`mcgs2d_Surrogate`)

Produces **training-style datasets** (label fields only). It does **not** fit a surrogate model.

```python
from upxo.surrModelOps.SModelJobs import mcgs2d_Surrogate as smod2d

job = smod2d(input_dashboard=r'C:\path\to\dashboard.xls')
job.set_NumberOfSimulations(20)
job.set_export_parameters(
    basePath=r'C:\out\ensemble',
    baseFilename='run',
    fileType='npy',          # via ArrExp2d extension dispatch
    fileNamePadLength=4,
)
job.makeImages(TemporalOrSimFolders='temporal')  # or 'sim'
```

| Layout | Meaning |
|---|---|
| **`sim`** | Folder per simulation; files = temporal slices |
| **`temporal`** | Folder per time slice; files = realisations |

Each realisation: `mcgs` → `simulate` → `detect_grains` → export `lfi` via `ArrExp2d`. Demo: `src/upxo/demos/surrMod/`.

---

## Voronoi ensembles

```python
from upxo.pxtal.vortess2d import gtess2d

gset = gtess2d.from_seed_points(
    sp_input='gen',
    xbound=[0, 100], ybound=[0, 100],
    n_instances=10,
    nsp_dev_ninstances=10,
    repr_prop={...},
    # char_length, gr_tech, smp_tech, ...
)
```

3D: `gtess3d.from_seed_point_extrusion(..., n_instances=…)` and multi-instance seed constructors. See [2D](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/2D-Grain-Structure-Generation) / [3D Generation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/3D-Grain-Structure-Generation).

---

## GUI / pipeline ensembles

- **FM Steel GUI:** Ensemble seed configuration page for multi-RVE campaigns ([GUI Applications](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/GUI-Applications)).  
- **Twin / OFHC demos:** Multiple MC candidates ranked by repgen before twinning (`repgen3mcgs*`, twin GUI MC temporal ranking pages).

---

## Ranking vs sweeping

| Need | Tool |
|---|---|
| Vary parameters systematically | `parameter_sweep` / scripted loops over dashboards |
| Dump many LFIs for ML | `mcgs2d_Surrogate` |
| Pick best MCS vs EBSD | `repgen` ([Representativeness](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Representativeness-Assessment)) |
| Multiple Voronoi draws | `n_instances` |

---

## Status

- Research-grade: fewer guardrails and less wiki “happy path” coverage than single-run MCGS.  
- No built-in experiment-design GUI for full factorial DOE.  
- Prefer absolute dashboard paths and small domains when scaling up run counts.  
- Surrogate class name is historical — **dataset export only**.
