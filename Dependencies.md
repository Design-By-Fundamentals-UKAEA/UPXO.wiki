# Dependencies

## Core Dependencies

These are installed automatically with `pip install upxo`:

| Package | Version | Purpose |
|---|---|---|
| `numpy` | >=2.2.6 | Array operations |
| `scipy` | >=1.16.2 | Scientific computing, interpolation |
| `matplotlib` | >=3.10.6 | 2D plotting |
| `pandas` | >=2.3.3 | Data tables and property management |
| `numba` | >=0.62.1 | JIT acceleration of MC algorithms |
| `networkx` | >=3.5 | Grain network graph operations |
| `pyvista[jupyter]` | >=0.46.3 | 3D visualisation and mesh I/O |
| `scikit-image` | >=0.25.2 | Image processing, connected components |
| `scikit-learn` | >=1.7.2 | PCA, statistical learning |
| `shapely` | >=2.1.1 | 2D geometry operations |
| `tqdm` | >=4.67.1 | Progress bars |
| `seaborn` | >=0.13.2 | Statistical visualisation |
| `colorama` | >=0.4.6 | Coloured terminal output |
| `termcolor` | >=2.4.0 | Coloured terminal messages |
| `connected-components-3d` | >=3.26.1 | Fast 3D connected component labelling |
| `xlrd` | >=2.0.1 | Read `.xls` Excel dashboards |
| `openpyxl` | >=3.1.0 | Read/write `.xlsx` Excel files |
| `ipywidgets` | >=8.0.0 | Interactive Jupyter notebook widgets |
| `Pillow` | >=10.0.0 | Raw pixel-mode image export in `ArrExp2d.save` (`interfaces/io/expop.py`) |
| `statsmodels` | >=0.14.0 | Autocorrelation functions in `statops/stattests.py` |
| `netlsd` | >=1.0.2 | Heat-kernel graph similarity (`nlsd`) in the representativeness assessment |

---

## Optional Extras

Install only what you need:

| Extra | Packages | Install command |
|---|---|---|
| `[viz]` | `plotly>=5.0.0` | `pip install upxo[viz]` |
| `[mesh]` | `tetgen>=0.8.2`, `gmsh>=4.13` | `pip install upxo[mesh]` |
| `[ebsd]` | `defdap==0.93.6` | `pip install upxo[ebsd]` |
| `[all]` | All of the above | `pip install upxo[all]` |

---

## Python Version

UPXO requires **Python >= 3.13**. Python 3.12 and older are refused by pip ("requires a different Python").

---

## Tested environments

Tested with UPXO 1.3.1 on 2026-10-06.

### Python

| Version | Result |
|---|---|
| 3.13 | Supported. Full test suite. |
| 3.14 | `upxo[all]` installs, `pip check` is clean, every module imports and the 3D conformal meshing checks pass. The test suite was not run. |
| 3.12 and older | Not installable. |

### Operating systems

| Platform | Result |
|---|---|
| Windows | Reference platform. Install and full test suite. |
| Linux x86_64 | CI runs `pytest -m "not gui and not slow"` on Ubuntu with Python 3.13. Every dependency has a wheel. |
| Linux aarch64 (ARM) | `gmsh` publishes no wheel for this platform. `upxo[mesh]` and `upxo[all]` cannot be installed. The base install, `upxo[viz]` and `upxo[ebsd]` have wheels for every other dependency. |
| macOS arm64, macOS x86_64 | Every dependency has a wheel. UPXO was not run on macOS. |

Wheel availability was checked with `pip download --only-binary :all:` for CPython 3.13 against the compatible platform tags of each system.

### Dependency versions

Core dependencies installed at the declared minimum, and at the newest release available on 2026-10-06 (Python 3.13). The install, `pip check` and the base checks pass at both ends.

| Package | Declared minimum | Newest tested |
|---|---|---|
| `numpy` | 2.2.6 | 2.5.3 |
| `scipy` | 1.16.2 | 1.18.1 |
| `matplotlib` | 3.10.6 | 3.11.2 |
| `pandas` | 2.3.3 | 3.0.6 |
| `numba` | 0.62.1 | 0.68.0 |
| `networkx` | 3.5 | 3.7 |
| `pyvista` | 0.46.3 | 0.49.0 |
| `scikit-image` | 0.25.2 | 0.26.0 |
| `scikit-learn` | 1.7.2 | 1.9.1 |
| `shapely` | 2.1.1 | 2.1.2 |
| `statsmodels` | 0.14.0 (0.14.3 is the oldest with a Python 3.13 wheel) | 0.15.0 |
| `Pillow` | 10.0.0 (10.4.0 is the oldest with a Python 3.13 wheel) | 12.3.0 |
| `ipywidgets` | 8.0.0 | 8.1.9 |
| `openpyxl` | 3.1.0 | 3.1.5 |
| `xlrd` | 2.0.1 | 2.0.2 |
| `netlsd` | 1.0.2 | 1.0.2 |
| `seaborn` | 0.13.2 | 0.13.2 |

`tqdm`, `colorama`, `termcolor` and `connected-components-3d` were installed at their declared minimum. Extras at the newest release: `plotly` 7.1.0, `gmsh` 4.15.2, `tetgen` 0.8.4, `defdap` 0.93.6 (pinned).

### Install routes

Each route gave a clean `pip check` and passing import and meshing checks: wheel, source distribution, editable install (`pip install -e`), `pip install git+...`, uv, pip 24.0, an upgrade from 1.3.0 in the same environment (no files of the removed modules remain), and an environment in a path with spaces and non-ASCII characters. The repository test suite also passes against the installed package.

### Notes

- On Linux, `gmsh` (extras `[mesh]` and `[all]`) needs system libraries that pip does not install. Without them `import gmsh` fails with `libGLU.so.1: cannot open shared object file`. On Debian or Ubuntu:

  ```bash
  sudo apt-get install -y libglu1-mesa libxcursor1 libxinerama1 libxft2
  ```

  On Fedora or RHEL: `sudo dnf install -y mesa-libGLU libXcursor libXinerama libXft`.
- `netlsd` is published as a source distribution only. pip builds it during the install. With `--no-build-isolation`, `setuptools` must already be present.
- On Windows with long paths disabled, an environment whose `site-packages` path is about 150 characters or more fails to install. A file inside the `jedi` dependency has a long name. Create the environment in a shorter path or enable long paths.
- A pip-installed UPXO writes pipeline output (reports, raw exports, Abaqus files) under `./data` in the working directory. A source checkout writes to `<checkout>/data`. Nothing is written inside the Python environment.
