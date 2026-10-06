# Contributing & Development

How to work on UPXO as a contributor or internal developer: repo layout of branches, tests, docs, and licensing. For user install, see [Getting Started](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Getting-started). For package map, see [Architecture](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Architecture).

---

## Repository and branches

| Item | Detail |
|---|---|
| Code | https://github.com/Design-By-Fundamentals-UKAEA/UPXO |
| Default branch | **`main`** (releases / stable line) |
| Integration branch | **`dev`** — CI runs on push to `dev`; PRs target **`main`** |
| Issues | https://github.com/Design-By-Fundamentals-UKAEA/UPXO/issues |
| Wiki git | Separate repo: `https://github.com/Design-By-Fundamentals-UKAEA/UPXO.wiki.git` (branch `master` only) |

Typical flow:

```text
feature branch  →  PR into main  (and/or merge via dev, depending on team practice)
CI: pytest on Ubuntu 3.13 (push to dev; PR to main)
```

Confirm with maintainers if your team prefers `dev` as the daily integration branch before `main`.

---

## Development install

```bash
git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO.git
cd UPXO
python -m venv .venv   # Python >= 3.13
# activate venv
pip install -U pip
pip install -e ".[all]"   # or pip install -e . plus selected extras
pip install pytest
```

- Package root is **`src/upxo/`** (`package-dir = {"" = "src"}` in `pyproject.toml`).  
- Demos are in the separate [UPXO-demos](https://github.com/Design-By-Fundamentals-UKAEA/UPXO-demos) repository; Excel templates live in the clone under `src/upxo/interfaces/user_inputs/`.  
- Reference OS for interactive work: **Windows**; CI is **Ubuntu** without full VTK/display support.

---

## Tests

```bash
pytest tests/ -v
pytest tests/ -v -m "not gui"    # headless
```

- Suite location: repo-root **`tests/`**  
- Markers: e.g. `@pytest.mark.gui`, `@pytest.mark.slow` — see `markers` in `pyproject.toml`  
- CI workflow: `.github/workflows/test.yml`  
- Details and known skips: [Testing](https://github.com/Design-By-Fundamentals-UKAEA/UPXO/wiki/Testing)

Other workflows (repo): `deploy_docs.yml` (Sphinx), `publish.yml` (release packaging).

---

## Documentation surfaces

| Surface | What it is | How to update |
|---|---|---|
| **This wiki** | User-facing guides | Clone `UPXO.wiki.git`, edit `.md`, push `master` |
| **Sphinx API** | Module reference | `docs/` + GitHub Pages (`deploy_docs.yml`) — https://design-by-fundamentals-ukaea.github.io/UPXO/ |
| **README / pyproject** | Install blurb, version, URLs | Code repo |
| **CHANGELOG.md** | Release notes | Code repo |

Wiki style used on recent pages: ground claims in **current import paths**, mark stubs honestly, prefer **LFI** over deprecated **`lgi`** naming in new text.

---

## Coding expectations (practical)

There is no separate long style guide in-repo; follow existing patterns:

- Prefer real, importable APIs over invented class names.  
- Keep optional heavy deps lazy where the package already does (e.g. DefDAP).  
- Do not present empty packages (`interfaces/damask`, `moose`, `dream3d`, …) as working I/O.  
- Public docs: **LFI** is the canonical label-field name; `lgi` is deprecated legacy attribute naming.

---

## Contributor License Agreement (CLA)

Contributions (code, docs, materials) are covered by **`CLA.md`** in the repository root.

Before a PR is accepted, contributors should include in the PR description:

> I agree to the UPXO Contributor License Agreement.

Summary of intent (see `CLA.md` for full text):

- You may submit original work (or work you have rights to submit).  
- You grant **UKAEA** a perpetual, worldwide, non-exclusive licence to use and relicense the contribution as part of UPXO.  
- UPXO is GPL-3.0 for open use; UKAEA may also offer commercial licensing.

---

## Licensing for users vs commercial use

| Path | Terms |
|---|---|
| Open source / academic | **GPL-3.0** (`LICENSE`) |
| Commercial / proprietary / closed redistribution | Requires UKAEA approval — see **`COMMERCIAL.md`** |

Technical stewardship contacts listed in `COMMERCIAL.md` include Dr. Sunil Anandatheertha and Dr. Chris Hardie. Cite the SoftwareX paper when publishing results (see Home / README).

---

## Reporting bugs

Open a GitHub issue with:

1. OS and Python version  
2. `upxo.__version__` and install method (`pip` / editable)  
3. Minimal reproduce snippet  
4. Full traceback  

Security / private IP matters: contact maintainers directly rather than filing a public issue with sensitive data.

---

## Wiki maintenance (contributors editing docs)

```bash
git clone https://github.com/Design-By-Fundamentals-UKAEA/UPXO.wiki.git
cd UPXO.wiki
# edit *.md, update _Sidebar.md and Home.md if adding pages
git add -A
git commit -m "Describe the wiki change"
git push origin master
```

Keep sidebar sections consistent with Home’s navigation table.

---

## Source map for this page

| File | Role |
|---|---|
| `CLA.md` | Contributor agreement |
| `COMMERCIAL.md` | Commercial licensing notice |
| `LICENSE` | GPL-3.0 |
| `pyproject.toml` | Version, deps, extras, URLs |
| `.github/workflows/test.yml` | CI tests |
| `tests/` | Pytest suite |
| `docs/` | Sphinx |
