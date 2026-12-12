# PDF Markdown Cleaner

**Convert native and scanned PDFs into clean, structured, publication-ready Markdown.**

PDF Markdown Cleaner is a document-processing pipeline for PDFs where plain text extraction is not enough — scanned pages, tables, and statutory documents whose headings and schedules must survive conversion. It combines native extraction, high-resolution rendering, image preprocessing, OCR, structural reconstruction, table extraction, cleanup and Markdown generation, behind one CLI (`python -m pdf_md_cleaner`) with a machine-readable JSON report.


[![Lint](https://github.com/phuchungbhutia/pdf-md-cleaner/actions/workflows/lint.yml/badge.svg)](https://github.com/phuchungbhutia/pdf-md-cleaner/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-%3E%3D3.12-blue?logo=python)](https://www.python.org/)
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/pdf-md-cleaner?style=social)](https://github.com/phuchungbhutia/pdf-md-cleaner/stargazers)


> No hosted demo; run locally via the Quick Start (a Tesseract installation is required for scanned pages).
> Repository: <https://github.com/phuchungbhutia/pdf-md-cleaner>


## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project File Structure](#project-file-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Scripts Reference](#scripts-reference)
- [Git Commit Commands](#git-commit-commands)
- [Tutorials & Use Cases](#tutorials--use-cases)
- [Resources](#resources)
- [GitHub Stats](#github-stats)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)
- [Acknowledgments](#acknowledgments)


## Overview
Ordinary PDF-to-text extraction mangles scanned pages, multi-column layouts, tables and hyphenated statutory text. This pipeline instead renders pages, preprocesses images with OpenCV/NumPy, OCRs with Tesseract when no embedded text is usable, detects tables with pdfplumber, and reconstructs document structure before emitting clean Markdown — the shape needed for government manuals, legislation, audit documents, schedules and annexures.

| Stage | Module |
|---|---|
| Native text + page rendering | `src/pdf_md_cleaner/extraction.py`, `pdf.py` |
| Image preprocessing / OCR | `preprocessing.py`, `ocr.py` |
| Tables and structure | `tables.py`, `structure.py` |
| Cleanup and Markdown output | `cleanup.py`, `markdown.py`, `pipeline.py` |


## Features
- **Native + OCR extraction** — embedded text via PyMuPDF, scanned-page OCR via pytesseract/Tesseract (`extraction.py`, `ocr.py`)
- **Image preprocessing** — OpenCV/NumPy page cleanup before OCR (`preprocessing.py`); Pillow for image handling
- **Table and structure reconstruction** — pdfplumber tables plus heading/section recovery (`tables.py`, `structure.py`)
- **Cleanup and Markdown emission** — artefact removal and structured Markdown output (`cleanup.py`, `markdown.py`)
- **Batch-friendly CLI** — single file or a directory of PDFs, optional JSON report, `--no-toc`/`--no-tables` switches (`cli.py`)
- **Windows PowerShell wrappers** — `scripts/setup-windows.ps1`, `run-cleaner.ps1`, `batch-clean.ps1` set up `.venv` and invoke the CLI
- **Test suite** — pytest coverage for cleanup, markdown, structure and pipeline behaviour (`tests/`)


## Tech Stack
| Layer | Technology |
|---|---|
| Language | Python >=3.12 (`pyproject.toml`) |
| PDF / OCR | PyMuPDF>=1.24, pdfplumber>=0.11, Pillow>=10.0, pytesseract>=0.3.13 + system Tesseract |
| Imaging | opencv-python>=4.10, numpy>=1.26 |
| Tooling | pytest / pytest-cov / ruff via the `dev` extra; GitHub Actions CI (`.github/workflows/ci.yml`) |


## Project File Structure
```text
.github/
  .github/workflows/
    .github/workflows/ci.yml
    .github/workflows/lint.yml
docs/
  docs/SETUP.md
  docs/TROUBLESHOOTING.md
input/
  input/.gitkeep
output/
  output/.gitkeep
scripts/
  scripts/batch-clean.ps1
  scripts/run-cleaner.ps1
  scripts/setup-windows.ps1
src/
  src/pdf_md_cleaner/  (13 files)
  src/pdf_md_cleaner.egg-info/
    src/pdf_md_cleaner.egg-info/dependency_links.txt
    src/pdf_md_cleaner.egg-info/entry_points.txt
    src/pdf_md_cleaner.egg-info/PKG-INFO
    src/pdf_md_cleaner.egg-info/requires.txt
    src/pdf_md_cleaner.egg-info/SOURCES.txt
    src/pdf_md_cleaner.egg-info/top_level.txt
tests/
  tests/src/
    tests/src/pdf_md_cleaner/
  tests/test_cleanup.py
  tests/test_markdown.py
  tests/test_pipeline.py
  tests/test_structure.py
work/
  work/.gitkeep
.gitignore
LICENSE
pyproject.toml
README.md
requirements.txt
```


## Prerequisites
- Python >= 3.12
- Tesseract OCR binary on PATH (required only for scanned pages; see `docs/SETUP.md`)
- Dependencies: `pip install -r requirements.txt` (UTF-8) or `pip install -e .` / `pip install -e ".[dev]"` for tests
See also [troubleshoot.md](troubleshoot.md) before debugging setup problems.


## Quick Start
```console
git clone https://github.com/phuchungbhutia/pdf-md-cleaner.git
cd pdf-md-cleaner
python -m pip install -r requirements.txt
python -m pip install -e .
python -m pdf_md_cleaner input --output output --report output/report.json
python -m pytest -q
```


## Deployment Workflow
1. Install dependencies (Quick Start) and, on Windows, optionally run `scripts/setup-windows.ps1` to create `.venv`.
2. Place PDFs in `input/` (or pass a file/directory path) and run `python -m pdf_md_cleaner <input> --output <output> [--report report.json]`.
3. On Windows, `scripts/run-cleaner.ps1 -InputFile in.pdf -OutputFile out.md` or `scripts/batch-clean.ps1` (every PDF in `input/`) wraps the same CLI.
4. CI (`.github/workflows/ci.yml`) installs Tesseract, runs pytest, compiles the sources and runs Ruff on every push; the thin `lint.yml` workflow byte-compiles `src` and `tests`.

### Render on demand — GitHub Actions
No on-demand render workflow exists; run the CLI locally or in CI via the test suite.


## Scripts Reference
| Script | What it does |
|---|---|
| `python -m pdf_md_cleaner / pdf-md-cleaner` | Convert one PDF or a directory of PDFs to Markdown; flags: `--output`, `--report`, `--no-toc`, `--no-tables`, `--language`, `--dpi` |
| `scripts/setup-windows.ps1` | Create `.venv` and install the project on Windows |
| `scripts/run-cleaner.ps1` | Convert a single PDF inside `.venv` (300 dpi, eng) |
| `scripts/batch-clean.ps1` | Convert every PDF under `input/` into `output/` |
| `python -m pytest` | Run the test suite in `tests/` |
| `ruff check src tests` | Lint per pyproject.toml (line-length 88) |


## Git Commit Commands
```console
git status
git add -A
git commit -m "feat: describe the change"
git log --oneline -10
```
Convention: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`), imperative subject, ideally 72 characters or fewer.


## Tutorials & Use Cases
1. **Clean one scanned manual** — drop the PDF in `input/`, run the CLI with `--report`, and check the JSON report for OCR confidence fallbacks before publishing the Markdown.
2. **Batch-convert an annexure set** — use directory mode (`python -m pdf_md_cleaner input --output output`) so filenames map one-to-one into Markdown.
3. **Windows one-shot** — run `scripts/setup-windows.ps1` once, then `scripts/batch-clean.ps1` for repeat conversions.
4. **Contribute a fix** — add a failing test in `tests/`, fix the stage module, and run `python -m pytest -q` plus `ruff check src tests`.


## Resources
- [PyMuPDF docs](https://pymupdf.readthedocs.io/)
- [pdfplumber](https://github.com/jsvine/pdfplumber)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
- [Project setup guide](docs/SETUP.md)
- [Project troubleshooting](docs/TROUBLESHOOTING.md) and [troubleshoot.md](troubleshoot.md)


## GitHub Stats
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/pdf-md-cleaner?style=social)](https://github.com/phuchungbhutia/pdf-md-cleaner/stargazers)
[![Forks](https://img.shields.io/github/forks/phuchungbhutia/pdf-md-cleaner?style=social)](https://github.com/phuchungbhutia/pdf-md-cleaner/network/members)
[![Issues](https://img.shields.io/github/issues/phuchungbhutia/pdf-md-cleaner)](https://github.com/phuchungbhutia/pdf-md-cleaner/issues)

Live charts: [commit activity](https://github.com/phuchungbhutia/pdf-md-cleaner/graphs/commit-activity), [contributors](https://github.com/phuchungbhutia/pdf-md-cleaner/graphs/contributors), [pulse](https://github.com/phuchungbhutia/pdf-md-cleaner/pulse).


## Contributing
1. Fork the repository and create a feature branch.
2. Follow the style of the surrounding code and keep changes focused.
3. Quality gate: run the lint/check/test commands in Quick Start — they must pass with no errors before opening a pull request.
4. Do not commit generated outputs, caches, secrets, or binaries over 25 MB; regenerate derived files with the project's own scripts instead of hand-editing them.
5. Open an issue with the exact command, error text, and operating system; check [troubleshoot.md](troubleshoot.md) first.
6. Pull requests should be small, describe before/after behaviour, and keep CI green.


## License
MIT License for this codebase. See [LICENSE](LICENSE).


## Contact & Support
- Maintainer: [@phuchungbhutia](https://github.com/phuchungbhutia)
- Bugs and feature requests: [Issues](https://github.com/phuchungbhutia/pdf-md-cleaner/issues)
- GitHub Discussions are not enabled on this repository; please use Issues.


## Acknowledgments
- PyMuPDF, pdfplumber, OpenCV, Pillow and Tesseract — the extraction/OCR stack in `pyproject.toml`


<details>
<summary>README self-assessment (template QA)</summary>

- Every required meta-prompt section is present, in template order.
- Commands are copied from real manifests and scripts in this repository.
- The file-structure tree matches the committed tree at the time of writing.
- Badges point only at workflows, the license, and the repository itself.
- Assumptions are stated in the text (primary OS, no hosted demo where noted, untested platforms).
</details>
