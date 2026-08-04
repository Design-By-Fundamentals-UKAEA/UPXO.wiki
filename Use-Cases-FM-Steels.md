# Use Cases: Ferritic-Martensitic (FM) Steels

Ferritic-Martensitic steels (e.g. Eurofer97, F82H, T91) are primary structural material candidates for nuclear fusion and fission reactor components due to their excellent radiation resistance and reduced activation characteristics.

---

## Relevance to UPXO

FM steels exhibit hierarchical lath-based microstructures (prior austenite grains → packets → blocks → laths) which require specialised grain structure generation approaches. UPXO supports:

- Prior austenite grain structure generation (MCGS2D/3D, Voronoi)
- Hierarchical lath microstructure generation (`pxtal/fm_steel_3d/` module suite)
- Representative volume element (RVE) construction for FE simulations

---

## Hierarchical Microstructure Generation

UPXO includes dedicated support for FM steel lath microstructures via the `pxtal/fm_steel_3d/` module suite. The pipeline generates a hierarchical structure mirroring real martensitic/bainitic steel microstructures:

1. **Prior Austenite Grains (PAGs)** — the initial "parent" FCC-structure grains, formed either by Monte Carlo Potts grain growth or Voronoi tessellation, then optionally clustered/grouped. PAG orientations are assigned randomly or from texture components (e.g., rolling-texture Copper, Brass, S, Goss, Cube).

2. **Packets** — each PAG is subdivided into up to 4 crystallographic packets, each defined by a distinct `{111}` habit plane from the parent FCC austenite. This grouping is derived directly from the crystallographic transformation, not arbitrary subdivision.

3. **Blocks** — within each packet, individual KS (Kurdjumov–Sachs) orientation variants are assigned to blocks via a slab-slicing algorithm. All 24 possible KS variants are automatically generated from the parent PAG orientation, then grouped into 6 per packet. The variant-selection strategy can be random (with adjacency-awareness to avoid same variants in neighbouring blocks) or deterministic for reproducibility.

4. **Sub-blocks (Laths)** — each block is further subdivided into finer laths via the same slab-slicing algorithm, representing the natural intra-block orientation scatter in real martensite. Sub-block orientations inherit their parent block's KS variant plus a small random perturbation.

**Geometric algorithm** (for both block and sub-block slicing): project all voxels in the parent region onto a slicing-plane normal (the actual `{111}γ` habit plane for blocks, or the inherited parent-block normal for sub-blocks), divide into parallel slabs of random thickness (drawn from a user-specified range), and run connected-components labelling within each slab to create spatially contiguous features. This produces natural thickness variation and physically realistic lath-packet structure.

**Phase modeling**: Martensite regions receive the full packet/block/sub-block hierarchy with KS-derived orientations (phase ID 2, BCC); retained austenite PAGs remain untransformed at whole-PAG granularity (phase ID 1, FCC, parent orientation retained) and skip all hierarchical subdivision.

---

## Typical Grain Structure Parameters

The FM Steel pipeline exposes many user-configurable parameters across generation, clustering, and hierarchical subdivision stages. No material-specific calibrated presets for Eurofer97, F82H, or T91 have yet been published; users must specify these values based on their own calibration studies or literature targets.

**Configurable parameters include:**

- **Domain geometry & resolution**: physical dimensions (Lx, Ly, Lz in µm), grid resolution (NX, NY, NZ voxels).
- **Base grain generation** (Voronoi or Monte Carlo):
  - Voronoi: seed count, random seed, voxel connectivity (6/18/26).
  - Monte Carlo Potts: Q-state count, MC steps, temperature/Boltzmann factor, random seed, move-proposal algorithm choice.
- **PAG clustering technique**: BFS-based clustering with several "lever" variants, or within-grain geodesic splitting; max packets per PAG (constrained to 4 by FCC crystallography).
- **Retained austenite**: target volume fraction (0.0–1.0) of whole PAGs left untransformed.
- **Orientation assignment**: PAG orientations (random, texture-constrained, or fixed); texture components and spreads (for rolling-texture presets); high-angle-grain-boundary (HAGB) misorientation constraints between neighbouring PAGs.
- **Block generation**: thickness range (µm), slab connectivity, KS-variant selection mode (random with adjacency-awareness, or deterministic).
- **Sub-block generation** (if enabled): thickness range, thin-block handling strategy, intra-lath orientation-spread magnitude (°), random seed.

**Advisories & checks** built into the GUI (before commitment to generation) help validate whether requested block/sub-block thickness ranges are physically achievable given the actual grain geometry — a critical practicality check to avoid over-specified structures.

---

## GUI Application

A dedicated Tkinter/CustomTkinter wizard interface is available for interactive FM steel microstructure generation. The GUI walks users through a multi-page workflow:

1. **Domain Setup** — specify physical dimensions and grid resolution.
2. **Base Grain Generation** — select Voronoi or Monte Carlo approach; configure seed count or MC parameters.
3. **PAG Clustering** — choose clustering strategy and configure retained austenite volume fraction.
4. **Orientation Assignment** — assign PAG orientations (random, texture, or fixed); optionally apply HAGB constraints.
5. **Block Generation** — define block thickness range and KS-variant selection mode.
6. **Sub-block Generation** (optional) — configure lath thickness and intra-block orientation scatter.
7. **Validation & Export** — pre-flight checks on thickness feasibility, then commit to 3D voxel generation and mesh export (Abaqus `.inp`, VTK formats).

**Accessing the GUI:**
- Launch via the Python API: `from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui; launch_gui()`
- Or use the standalone launcher: `python -c "from upxo.pxtal.fm_steel_3d.gui_launcher import launch_gui; launch_gui()"`

**GUI Features:**
- Real-time visualization of domain slices and grain distributions
- Automatic feasibility validation before expensive voxel generation
- Material-property role tracking (martensite vs. retained austenite)
- Direct export to FE solver formats for downstream simulation

---

## References

**UPXO Package Cite:**
- Sunil Anandatheertha, Vikram Phalke, Eralp Demir, Chris Hardie, UKAEA Poly-XTAL operations (UPXO V1.0): An open-source Python package for generating, assessment and meshing of poly-crystalline grain structures, *SoftwareX*, Volume 34, 2026, 102736, ISSN 2352-7110, https://doi.org/10.1016/j.softx.2026.102736

**Note:** No FM-Steel-specific publications have yet been released describing validation studies or alloy-specific calibrations for this pipeline. The UPXO package paper above is the current primary reference. EBSD-driven (experimentally-measured real microstructure) input is planned but not yet implemented.
