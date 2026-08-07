# Texture & Crystallography

UPXO treats crystallography as a layer **on top of** geometry (LFI / grain map). Orientation work is split across:

| Area | Package / module |
|---|---|
| Core orientation math, MDF, CSL, twin roles | `upxo.xtalphy.crystal_orientation` |
| Synthetic FCC texture components | `upxo.texOps.fcc.FCCTexture` |
| Pole figures | `upxo.viz.xphy.pole_figure` |
| EBSD maps / IPF / twin plots | `upxo.viz.ebsdviz` + `EBSDReader` |
| FM steel KS hierarchy | `upxo.pxtal.fm_steel_3d` |
| Twinned FCC orientations / Σ3 | `upxo.pxtal.twinned_simple_3d` |

Morphology-first characterisation: [Grain Characterisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Grain-Characterisation). Plots: [Visualisation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Visualisation).

---

## Representations

Common conventions in this codebase:

| Representation | Notes |
|---|---|
| **Bunge Euler** `(φ1, Φ, φ2)` | Degrees or radians depending on API (`degrees=` flags) |
| **Rotation matrix** `(3, 3)` or batch `(N, 3, 3)` | Active crystal↔sample conventions as documented per function |
| **Quaternion** `(w, x, y, z)` | Often `w ≥ 0` (positive hemisphere); per-grain or per-pixel |

Conversion helpers live mainly in `xtalphy/crystal_orientation.py` and partially mirrored in `texOps/fcc.py` / pole-figure utilities (`euler_bunge_to_matrix`, `matrix_to_euler_bunge`, `quat_to_R_batch`, `matrix_to_quat`, …).

---

## Crystal symmetry and misorientation

**Cubic / FCC symmetry**

- `cubic_symmetry_operators()` — 24 proper rotations  
- `fcc_symmetrise_ori(...)` — expand one orientation into the cubic orbit  
- `cubic_misorientation` / batch variants — disorientation under cubic symmetry  

**IPF colouring**

- `ipf_color(euler_deg, sample_direction=(0,0,1))` → RGB triple for a single orientation  

**Misorientation distributions (MDF / GBMD)**

| Function | Role |
|---|---|
| `compute_mdf_from_quats` | MDF from quaternion populations |
| `gbmd_from_lfi` / `grain_boundary_misorientation_distribution` | Boundary-pair MDF from LFI + orientations |
| `detect_mdf_peaks` | Peak picking vs CSL reference angles |
| `segregate_csl_pairs`, `csl_volume_fractions` | CSL pair bookkeeping |

Typical CSL angles used in cubic materials (degrees, as used in viz/MDF tooling): **Σ3 ~60°**, **Σ5 ~36.9°**, **Σ7 ~38.2°**, **Σ9 ~38.9°**, **Σ11 ~50.5°**, **Σ13a/b ~22.6° / 27.8°** (see `vizDistr` / peak tables).

Lightweight MDF plots: `DistrViz.plot_mdf`. Peak-annotated plots: `ebsdviz.plot_mdf`.

---

## Synthetic FCC texture (`FCCTexture`)

```python
from upxo.texOps.fcc import FCCTexture

tex = FCCTexture(
    tc_fractions={'Copper': 0.3, 'Brass': 0.2, 'S': 0.2, 'Goss': 0.1},
    spread=5.0,                 # degrees; or per-component dict
    apply_sample_symmetries=True,
    use_rd=True, use_td=True, use_nd=True,
    # custom_components={'MyComp': (phi1, Phi, phi2)},
)
# Sample orientations / fractions via the class methods used in demos
```

| Input | Meaning |
|---|---|
| `tc_fractions` | Named component → volume fraction; remainder → random background |
| Standard names | Copper, Brass, Goss, Cube, S (plus customs via Euler triples) |
| `spread` | Angular dispersion (°) about each ideal component |
| Sample symmetry | Optional 180° RD/TD/ND rolling symmetries |

Demos: `src/upxo/demos/texOps/fccRollModelTEX.ipynb` (and interactive variant).

---

## Assigning orientations to synthetic grains

Several strategies exist depending on the pipeline:

| Goal | Where |
|---|---|
| Match EBSD MDF statistically | `assign_orientations_mdf_matched` (crystal_orientation) |
| Conflict-free neighbour-aware assignment | `assign_orientations_conflict_free` |
| Twin/parent role classification | `identify_parent_grains`, `classify_grain_roles_extended`, `assign_grain_roles_by_ratio` |
| Twinned FCC host/non-host | `OrientationAssigner3D` in `twinned_simple_3d` |
| FM steel PAG + KS blocks | `assign_pag_orientations`, `assign_orientations` on FM chain |

Twin geometry helpers related to CSL/Σ3 also live in `crystal_orientation` (`introduce_twins_by_csl`, twin thickness stats, scale factors) — the **3D twin RVE** path preferred for production OFHC/CuCrZr work is still `twinned_simple_3d` ([use case](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu)).

---

## Pole figures

```python
from upxo.viz.xphy.pole_figure import PoleFigure, plot_pole_figure_from_3d

pf = PoleFigure(quats, convention='quaternion', symmetry='cubic')
pf.plot_scatter(pole_family='111')
pf.plot_density(pole_family='100')

# From 3D LFI + {gid: quat} mid-slice
plot_pole_figure_from_3d(lgi_3d, quats_dict, axis=2, pole_family='111', plot_type='density')
```

| Feature | Support |
|---|---|
| Families | `{100}`, `{110}`, `{111}`, or explicit `(hkl)` |
| Plot types | Scatter, density (MUD-style) |
| Crystal systems | Cubic, hexagonal, tetragonal, trigonal, orthorhombic, triclinic |
| Extras | `plot_components`, `plot_variants` (texture / variant colouring) |

Demo: `src/upxo/demos/viz/pole_figure_demo.ipynb`.

---

## EBSD crystallography path

1. Import map: `EBSDReader.from_file('scan.ctf')` → `euler_ebsd`, `quat_ebsd`, `lfi_ebsd` ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO))  
2. Visualise: `ebsdviz.plot_euler_maps`, `build_ipf_rgb`, `plot_mdf`, CSL/role maps  
3. Feed targets into the twin API (TVF, thickness, hosting fraction) or texture sampling  

Requires `pip install upxo[ebsd]`. Formats: **`.ctf` / `.crc`**.

---

## Pipeline-specific crystallography

### FM steels (BCC martensite from FCC PAG)

- PAG orientations (random / texture / fixed)  
- Packets on **{111}γ** habit planes  
- **Kurdjumov–Sachs** variants (24 total, 6 per packet) on blocks  
- Optional sub-block scatter about parent KS  
- Stats: within/across-PAG misorientation vs KS peaks; variant balance  

See [FM Steels](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-FM-Steels).

### Twinned FCC (Σ3)

- Host allocation (spatial / non-spatial)  
- Σ3 primary/secondary lamellae constrained by EBSD-derived thickness/TVF  
- Conflict-free / EBSD-sampled orientations  
- Slice MDF / morphological validation  

See [CuCrZr & OFHC-Cu](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Use-Cases-CuCrZr-OFHC-Cu).

---

## Related modules (secondary)

| Path | Role |
|---|---|
| `xtalphy/orientation.py`, `texops.py` | Older/alternate orientation helpers — prefer `crystal_orientation` for new work |
| `xtal/`, `xtalops/` | Additional crystal utilities (check before relying on in new APIs) |
| `material/texture.py` | `TextureComponentProfile` for material-registry style profiles |
| `mechanics/twins_calculations.py` | Twin mechanics calculations |

---

## Tests and demos

| Tests | Focus |
|---|---|
| `tests/test_fcc.py` | `FCCTexture`, symmetry group sizes, volume fractions |
| `tests/test_xphy.py` | `PoleFigure`, projections, symmetry operator counts |

| Demos | Path |
|---|---|
| Rolling texture | `demos/texOps/` |
| Pole figures | `demos/viz/pole_figure_demo.ipynb` |
| EBSD explore | `demos/ebsdOps/` |
| Twin crystallography | `demos/Twinned3D/` |
| FM KS | `demos/FMSteel3D/` |

---

## Mental model

```text
LFI / grain map  +  orientations (Euler / quat / matrix)
        │
        ├─► MDF / CSL / IPF / pole figures
        ├─► texture sampling (FCCTexture)
        ├─► twin roles & Σ3 embedding
        └─► KS hierarchy (FM steel)
```

Geometry without orientations is still a valid UPXO structure; many FE exports attach Bunge angles per grain when orientations exist ([Data I/O](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Data-IO)).
