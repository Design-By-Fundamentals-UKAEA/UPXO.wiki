# Use Cases: CuCrZr & OFHC-Cu

CuCrZr (Chromium Zirconium Copper) and OFHC-Cu (Oxygen-Free High Conductivity Copper) are key structural and heat sink materials in nuclear fusion reactors, particularly for plasma-facing components.

---

## Relevance to UPXO

These materials exhibit complex grain morphologies under manufacturing (forging, rolling, extrusion) and in-service irradiation conditions. UPXO can generate representative synthetic microstructures for:

- Baseline (unirradiated) grain structure characterisation
- Post-irradiation microstructure evolution studies
- Annealing-induced recrystallization and grain growth studies
- Twinned microstructure representation (both Sigma-3 annealing twins and deformation twins)
- FE simulation domains for thermal and mechanical analysis

---

## Twinned FCC Microstructure

CuCrZr and OFHC-Cu are FCC materials prone to twinning, especially under deformation and annealing. UPXO supports generation of twinned microstructures via the `pxtal/twinned_simple_3d/` module suite, which implements:

1. **Host Grain Allocation** — spatial-dispersal-aware selection of twin-host grains using Maximal Independent Set (MIS) algorithms to ensure non-adjacent host placement.

2. **Orientation Assignment** — texture-guided crystallographic orientation using EBSD Orientation Density Functions (ODF) or random orientation assignment for baseline studies.

3. **Twin Generation** — Sigma-3 twin-lamella embedding with configurable twin-thickness ranges and twin-density targets. Multiple KS or other variant paths can be explored.

4. **Twin Cleaning** — automated removal of twins below thickness thresholds and artifact elimination.

5. **Export** — direct mesh generation and export to Abaqus and other FE formats.

---

## Typical Grain Structure Parameters

UPXO provides flexible control over microstructure generation parameters for CuCrZr and OFHC-Cu:

**Base Grain Generation:**
- Voronoi tessellation: seed count, random seed, voxel connectivity (6/18/26)
- Monte Carlo Potts grain growth: Q-state count, MC steps, temperature, random seed

**Orientation Assignment:**
- Random orientations (baseline)
- Texture-constrained via EBSD ODF (rolling-texture presets: Copper, Brass, S, Goss)
- Fixed orientation (for reference/round-robin comparisons)

**Twin Generation (if using Twinned FCC pipeline):**
- Host allocation strategy: spatial-dispersal-aware (MIS) or random
- Twin host volume fraction target (0.0–1.0 of total grains)
- Twin lamella thickness range (µm)
- Twin density per host (number of Sigma-3 variants to embed)
- Random seed for reproducibility

**Material-specific calibration:** No pre-calibrated parameter sets for CuCrZr or OFHC-Cu are currently available. Users should derive parameters from literature, microstructural measurement (EBSD), or internal calibration studies.

---

## Workflows

**Workflow 1: Baseline Untwinned Microstructure**
- Generate host grain structure via Voronoi or Monte Carlo
- Assign orientations (random or texture-guided)
- Export to FE format for thermal/mechanical analysis
- Use case: baseline mechanical properties, thermal conductivity simulations

**Workflow 2: Twinned Microstructure (Annealing Twins)**
- Generate host grains with Voronoi/Monte Carlo
- Assign orientations via texture ODF
- Embed Sigma-3 twin lamellae in selected hosts (spatial-dispersal aware)
- Export for FE simulation
- Use case: post-annealing microstructure, Hall-Petch strengthening studies

**Workflow 3: EBSD-Driven Microstructure**
- Import EBSD scan data (CIF, HDF5)
- Assign crystal orientations from experimental map
- Optionally embed synthetic twins in grains with measured twin density
- Export merged structure for simulation
- Use case: validation against real microstructure, localized property studies

---

## GUI Application

A dedicated Tkinter/CustomTkinter wizard interface is available for interactive CuCrZr/OFHC-Cu microstructure generation with twinning support. The GUI covers:

1. **Domain Setup** — physical dimensions and grid resolution.
2. **Base Grain Generation** — Voronoi or Monte Carlo, with configurable parameters.
3. **EBSD Import** (optional) — load real microstructure and assign orientations from experimental data.
4. **Orientation Assignment** — random, texture-guided, or EBSD-measured.
5. **Twin Host Allocation** — select grains for twinning; choose allocation strategy (spatial-dispersal or random).
6. **Twin Generation** — configure twin thickness, density, and Sigma-3 variant paths.
7. **Twin Cleaning** — set minimum thickness thresholds.
8. **Validation & Export** — twin density checks, then export to Abaqus/VTK formats.

**Accessing the GUI:**
- Launch via the Python API: `from upxo.pxtal.twinned_simple_3d.gui_launcher import launch_gui; launch_gui()`
- Or use the standalone launcher: `python -c "from upxo.pxtal.twinned_simple_3d.gui_launcher import launch_gui; launch_gui()"`

**GUI Features:**
- Dual workflow support: untwinned baseline + twinned variant
- EBSD import and texture ODF preview
- Real-time slice visualization of grain and twin distributions
- Automatic validation of twin thickness feasibility
- Spatial-dispersal visualization (host placement preview)
- Direct export to FE solver formats

---

## References

> _To be populated as publications become available._
