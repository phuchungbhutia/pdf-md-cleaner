# Troubleshooting — PDF Markdown Cleaner

Every problem hit while building or running PDF Markdown Cleaner, with cause and the fix that shipped. Read this before debugging — most traps are environment-specific and repeat.

## 1. Setup & environment

### 1.1 `requirements.txt` saved as UTF-16LE
- **Problem:** Problem: `requirements.txt` began with a BOM and NUL-interleaved text (`c\x00f\x00f\x00=...`); tooling that expects UTF-8 misreads the pins.
- **Cause:** Cause: the file was produced by a Windows `pip freeze >` redirection, which writes UTF-16LE.
- **Fix:** Fix: rewrote `requirements.txt` as UTF-8 with dependency floors mirroring `pyproject.toml` (`PyMuPDF>=1.24`, `pdfplumber>=0.11`, `Pillow>=10.0`, `pytesseract>=0.3.13`, `opencv-python>=4.10`, `numpy>=1.26`); dev tools stay in the `dev` extra.

### 1.2 PowerShell wrappers passed flags the CLI does not define
- **Problem:** Problem: `scripts/run-cleaner.ps1`/`batch-clean.ps1` invoked `--lang eng --min-confidence 70`, but `cli.py` defines `--language` and has no `--min-confidence` option — argparse rejects unknown flags.
- **Cause:** Cause: wrapper scripts drifted from the CLI parser.
- **Fix:** Fix: aligned wrappers to the real parser (`--language`, dropped `--min-confidence`); the thin lint workflow byte-compiles the package so wrapper/CLI drift is caught against the compiled parser.

### 1.3 CI failed with `No module named pytest` after the requirements rewrite
- **Problem:** `.github/workflows/ci.yml` went red with `/opt/hostedtoolcache/Python/3.12.16/x64/bin/python: No module named pytest` (run 48948534401) on the first push after entry 1.1.
- **Cause:** the old UTF-16 `pip freeze` requirements.txt had silently been supplying pytest and ruff to CI; the slimmed UTF-8 file declares only runtime deps, and CI installed the project without its `dev` extra.
- **Fix:** CI now installs `python -m pip install -e ".[dev]"` so pytest, pytest-cov and ruff come from the declared extra in `pyproject.toml`.

## 2. Dependencies

### 2.1 Committed `src/pdf_md_cleaner.egg-info/` build artefact
- **Problem:** Problem: generated egg-info metadata (PKG-INFO, SOURCES.txt, requires.txt) was tracked in git and went stale on every refactor.
- **Cause:** Cause: `pip install -e .` output was committed once and never ignored.
- **Fix:** Fix: `git rm -r --cached src/pdf_md_cleaner.egg-info` and added `*.egg-info/`, `build/`, `dist/` to `.gitignore`.

## 7. Publishing & repo

### 7.1 Duplicate `READMEX.md` and broken README badges
- **Problem:** Problem: a second, stale README copy (`READMEX.md`) sat next to `README.md`, whose badges pointed at a `phuchung/...` owner that does not exist.
- **Cause:** Cause: README was copied rather than replaced during an earlier edit.
- **Fix:** Fix: deleted `READMEX.md`; rewrote `README.md` in the standard template with badges for this repository's real workflows.

### 7.2 No LICENSE; pyproject lacked license metadata
- **Problem:** Problem: README badges claimed MIT but no LICENSE file existed and `pyproject.toml` declared no license/authors/repository.
- **Cause:** Cause: hygiene gap from the initial import.
- **Fix:** Fix: added the standard MIT LICENSE (Copyright 2026 phuchungbhutia) and `license`/`authors`/`[project.urls]` to `pyproject.toml`.

---
*Last updated 2026-12-12 alongside the githubfixer repair pass. Add an entry whenever a problem costs more than 15 minutes to diagnose.*
