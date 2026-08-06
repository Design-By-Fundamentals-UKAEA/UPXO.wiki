# Changelog & Releases

Release history for **UPXO** as a Python package. Authoritative file in the code repository:

https://github.com/Design-By-Fundamentals-UKAEA/UPXO/blob/main/CHANGELOG.md

Also linked from `pyproject.toml` project URLs as **Changelog**.

---

## How to find versions

| Source | What you get |
|---|---|
| **PyPI** | https://pypi.org/project/upxo/ — installable versions |
| **`upxo.__version__`** | Installed package version string |
| **`pyproject.toml`** | Version field in the source tree |
| **CHANGELOG.md** | Human-readable notes per version |
| **GitHub Releases** | Use when the project publishes tagged releases on GitHub (if/when present alongside PyPI) |

Install a specific version:

```bash
pip install upxo==1.1.0.post5
# or whatever version appears on PyPI / in pyproject.toml
```

---

## Summary of published history (from CHANGELOG)

### [1.1.0] — 2026-08-04

Described in CHANGELOG as the **first official PyPI release**, including:

- FM Steel and Twinned FCC **GUI** wizards  
- `pxtal/fm_steel_3d/` and `pxtal/twinned_simple_3d/` pipelines  
- `meshing/confMesh3d/` conformal tet stages  
- `material/` registry refactor  
- Ops helpers (`gbpoint_ops`, `neighops`, `morphops`, `labelops`, `fdbops`)  
- EBSD integration notes, expanded docs/workflows, large test additions  

Post-releases (e.g. **`1.1.0.post5`** as in current `pyproject.toml`) may follow without a full CHANGELOG section — check PyPI and git tags for the exact build you install.

### [1.0.0] — development only

CHANGELOG marks **1.0.0** as development-only / never published as the public PyPI “first release” story for 1.1.0.

### Deferred items (called out in CHANGELOG)

Examples listed under “Not Included (Deferred)” in the 1.1.0 section (subject to change): Metropolis-acceptance refinement out of scope; some GB-energy/crystallography coupling deferred; multi-CSL beyond Σ3 paths deferred, etc.

---

## Wiki vs CHANGELOG accuracy

The **wiki** is kept aligned with **current importable APIs** (e.g. `FMSteel3DBase`, EBSD **`.ctf`/`.crc`**, LFI naming, empty DAMASK stubs).  

CHANGELOG text from the 1.1.0 release write-up may still mention older or marketing-style names (e.g. CIF/HDF5 EBSD, `FMSteelGenerator`). Prefer:

| Topic | Prefer |
|---|---|
| How to call code today | Wiki + Sphinx API |
| What shipped in a release narrative | CHANGELOG.md |
| Exact installed version | `upxo.__version__` / PyPI |

---

## Contributing to the changelog

When preparing a release (maintainers):

1. Update `CHANGELOG.md` with Added / Changed / Fixed / Infrastructure.  
2. Bump `version` in `pyproject.toml`.  
3. Publish via the project’s release process (see `.github/workflows/publish.yml` if used).  
4. Optionally refresh wiki pages that describe new user-facing features.

See [Contributing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Contributing).

---

## Citation of a specific version

For papers, cite the SoftwareX article ([Citation](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Citation)) **and** state the package version (`upxo.__version__`) and, if useful, the git commit.
