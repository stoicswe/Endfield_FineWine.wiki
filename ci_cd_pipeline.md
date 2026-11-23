# Endfield_FineWine — Development Documentation

---

## 1. Project Overview

**Name:** `Endfield_FineWine`  
**Description:**  
Run *Arknights: Endfield* (a Windows game) on **Apple Silicon macOS** using a custom‑patched CrossOver Wine layer. The repository contains two intertwined projects:

| Project | What it is | Needs CrossOver |
|---|---|---|
| **FineWine (standalone)** | Menu‑bar app + its own Wine runtime (no CrossOver, no Rosetta 2). | None |
| **FineWine Patcher** | Patches a copy of your licensed CrossOver so the game’s anti‑cheat (ACE) runs uninterrupted. Your original CrossOver stays untouched. | Yes – CrossOver 26.3 (or ARM preview) |

> ⚠️ Both are provided as‑is. Neither bypasses anti‑cheat: they change the Wine environment so the game’s own anti‑cheat services run uninterrupted. Running them carries your own risk and may violate the game’s Terms of Service.

The project is built on **x86_64 Wine translated by Rosetta 2**, targeting **macOS 15+** (tested on macOS 26.5, 27.0). Apple Silicon only.  

**Links to source pages**

- [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)  
- [GitHub repo](https://github.com/stoicswe/Endfield_FineWine)  
- [Gryphline launcher](https://endfield.gryphline.com)  
- [Game website](https://endfield-finewine.web.app)

---

## 2. Development Environment Setup

### 2.1 Hardware & OS Requirements

| Item | Requirement |
|---|---|
| **CPU** | Apple M‑series (M1/M2/M3/M4) |
| **Memory** | ≥16 GB unified memory (recommended 24 GB) |
| **macOS** | 15 (Sequoia) or newer; tested on **26.5**, **27.0** |
| **Rosetta 2** | Required for x86_64 Wine (under Rosetta 2) |
| **CrossOver** | Licensed CrossOver 26.3 (or Preview 20261111) |
| **Toolchain** | Xcode Command Line Tools (`xcode-select --install`), Homebrew, clang, mingw‑w64, meson, pkg‑config, bison ≥ 3.0, flex |

> **⚠️ Important:** A **MacBook Air is NOT recommended** (no active cooling). Expect ~90 °C; performance is bound by CPU/RAM, not GPU.

### 2.2 Software Tools & Installations

```bash

# Install toolchain

xcode-select --install
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config git make flex

# Optional: Apple’s Game Porting Toolkit 4 (for GPTK4/D3DMetal 4)

# Download from developer.apple.com/games/game-porting-toolkit/

```text

#### Dependencies (none declared in the repo)

```text
[]
```text

### 2.3 Repository Layout

```text
Endfield_FineWine/
├── README.md                # Quick start, high‑level guides
├── docs/                    # Engineering write‑ups (installation, graphics, performance, etc.)
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── finewine-runtime-format.md
│   └── project-information/
├── scripts/                 # Build, deploy, launch, capture logs
│   ├── build-wine.sh        # FineWine build
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   └── ...
└── patches/                 # Wine patch inventory, licensing
    └── README.md
```python

Key sub‑folders:

- `.github/workflows/` – CI/CD pipelines (see §6)
- `finewine-app/` – Standalone FineWine app
- `patcher-app/` – FineWine Patcher GUI (SwiftPM)
- `tests/` – Unit & integration tests (e.g., `test-msync-waitall.py`)
- `docs/project-information/` – Deep engineering reports

---

## 3. Coding Standards & Guidelines

- **Confidence tagging:** Every claim tagged `[confidence: high/medium/low]` inline where it matters.
- **macOS‑specific unknowns:** Marked with `⚠️ macOS unknown`
