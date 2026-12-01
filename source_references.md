# Source Repository Documentation

This page describes the **source repository** for the **XXMI Launcher / EFMI package** used in the **Endfield: FineWine** project. It covers the repository’s purpose, location, structure, build process, modification workflow, contribution guidelines, licensing, and related resources.

---

## Overview

The **source repository** contains the complete source code for:

- **XXMI Launcher** – a GUI application that manages the XXMI (Extended FineWine Mod Injection) platform.
- **EFMI Package** – the XXMI-specific build of 3DMigoto (the 3DMigoto modding framework) plus its configuration files.
- **3DMigoto injector** (`3dmloader.dll`) and related scripts.
- **Patch set** for CrossOver Wine on Apple Silicon (the `patches/` directory).
- **Build and test scripts** (`scripts/` directory).
- **Documentation** (`docs/` directory) and related resources.

The repository is **hosted on GitHub** under the **SpectrumQT** organization:

```html
https://github.com/SpectrumQT/XXMI-Launcher
https://github.com/SpectrumQT/XXMI-Package
```html

> **Note:** The repository also mirrors the CrossOver Wine patches (`patches/` directory) and the build scripts used to produce the final patched runtime.

---

## Repository Location & Access

| Item | Details |
|------|---------|
| **GitHub organization** | `SpectrumQT` |
| **Repository URLs** | `https://github.com/SpectrumQT/XXMI-Launcher` <br> `https://github.com/SpectrumQT/XXMI-Package` |
| **Clone command** | `git clone https://github.com/SpectrumQT/XXMI-Launcher.git` |
| **Branch** | `main` (development) <br> `release/v26.2` (stable release) |
| **Access** | Public – no authentication required. Use SSH or HTTPS. |
| **Issue tracking** | GitHub Issues (linked from the repository) |
| **Wiki** | GitHub Wiki (contains additional documentation, FAQs, and release notes) |

> **Tip:** If you need to work with the CrossOver Wine patches, clone the `patches/` directory from the same repository or use the `dawn-winery/wine-dwproton` fork.

---

## Repository Structure

Below is the canonical directory layout (as of the latest commit). Paths are relative to the repository root.

```python
XXMI-Launcher/
├── .github/                     # GitHub Actions, issue templates, etc.
├── .github/workflows/            # CI pipelines (build, test, release)
├── .gitignore
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .gitattributes
├── .
