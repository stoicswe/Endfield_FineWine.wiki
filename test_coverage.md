# FineWine Development Documentation

FineWine enables Windows games to run on Apple Silicon (ARM) Macs. This documentation is for developers contributing to the FineWine project, covering environment setup, architecture, coding standards, build processes, testing, CI/CD, and release procedures.

> [!NOTE]
> FineWine consists of two projects sharing the goal of running Windows games on Apple Silicon:
> - **FineWine (standalone)** — a menu bar app with its own Wine runtime (no CrossOver, no Rosetta 2).
> - **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS.

Project repository: [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
Project website: [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Build Processes](#build-processes)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Release Process](#release-process)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools & Links](#development-tools--links)

---

## Development Environment Setup

### Prerequisites

| Requirement | Details | Install Command |
|-------------|---------|-----------------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. | — |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. | — |
| **Rosetta 2** | Required for the patched CrossOver path (x86_64 Wine). | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed). The swapped Wine modules must match its ABI. | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Required for building. | `xcode-select --install` |
| **Homebrew** | Apple Silicon, installed at `/opt/homebrew`. | [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree. ~10 minutes on an M4 with 10 cores; longer on smaller machines. | — |

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### Python Environment

Several repository scripts are Python-based:

- `patcher-app/scripts/verify-app-payload.py`
- `patcher-app/scripts/check-telemetry-privacy.py`
- `tests/test-msync-waitall.py`
- `tests/runtime/make-icons.py`
- `.github/scripts/update-issue-version-dropdowns.py`
- `.github/scripts/validate-issue-version.py`
- `.github/scripts/announce-discord-release.py`

Python shims are provided under `scripts/lib/glib-pyshim/distutils/` for compatibility with older build tooling.

No external Python dependencies are listed (`Dependencies: []`), but ensure you have a working Python 3 installation:

```bash
python3 --version
```python

### Swift / Xcode Setup

The FineWine standalone app and FineWine Patcher app are Swift applications. Open the respective Xcode projects:

- `finewine-app/` — FineWine standalone menu bar app
- `patcher-app/` — FineWine Patcher GUI

Ensure Xcode is installed and command line tools are configured:

```bash
xcode-select --version
```python

### CrossOver Requirements (Patcher Path Only)

If working on the FineWine Patcher path, you need a licensed CrossOver 26.3 installation. The patched modules are built for macOS 15.0 and later and tested on macOS 27.0 and 26.5.

> [!IMPORTANT]
> The repository does **not** contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game. You must supply your own licensed copies.

---

## Project Structure & Architecture

### Top-Level Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI helper scripts (Python)
│   └── workflows/            # GitHub Actions (build, nightly, wiki)
├── finewine-app/             # FineWine standalone menu bar app (Swift)
├── patcher-app/              # FineWine Patcher GUI app (Swift)
├── patches/                  # Wine and runtime patches
├── scripts/                  # Build, deploy, bottle, launch, and test scripts
│   ├── lib/                  # Shared script libraries (Python, shell)
│   └── build-wine.sh         # Main Wine build orchestrator
├── tests/                    # Test programs and runtime tests
│   └── runtime/              # Runtime test programs (C, Swift)
├── docs/                     # User and technical documentation
├── project-information/      # Engineering write-ups (00–59)
├── mod-injection/            # XXMI / EFMI mod injection research
├── research/                 # General research notes
└── README.md                 # Project overview and quick starts
```text

### Two Projects

| Aspect | FineWine (standalone) | FineWine Patcher |
|--------|----------------------|------------------|
| What it is | Menu bar app with its own Wine runtime | Patches a licensed CrossOver 26.3 copy |
| Games | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox) | Arknights: Endfield only |
| Needs CrossOver | No | Yes, 26.3 (licensed) |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes, for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | Established way to play Endfield |

### Architecture Overview

#### FineWine Standalone Runtime

The standalone app bundles a Wine runtime built from this repository:

| Component | Purpose |
|-----------|---------|
| Wine 12 (native ARM64) | Windows layer with FineWine's own patches |
| FEX | Runs x64 and 32-bit Windows code on Apple Silicon (no Rosetta 2) |
| DXMT | Direct3D 10/11 on Metal |
| KosmicKrisp or MoltenVK | Vulkan on Metal (KosmicKrisp default for new prefixes on macOS 26) |
| vkd3d or vkd3d-proton | Direct3D 12 on Vulkan |
| WineD3D, DXVK or mtld3d | Direct3D 9 and older |

#### FineWine Patcher Architecture

The patcher applies a minimal set of patched Wine modules into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub required by ACE-CORE |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window during bottle creation |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE kernel objects |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | Various | Launcher window transparency and Dock icons |

The patch set is applied in this order:
1. `stage2-dwproton/em-backports` (17 patches)
2. `misc` (4 patches)
3. `ace-core` (20 patches)
4. `stage1-macos` (12 patches)

---

## Coding Standards & Guidelines

### General Principles

- **Patches are surgical.** Only swap the modules that change; leave the rest of CrossOver as stock CodeWeavers binaries.
- **No redistribution of proprietary code.** Do not bundle CrossOver, GPTK, or game files. Scripts download or reference user-supplied assets.
- **Code-signing integrity.** Modified bundles must be re-sealed with ad-hoc signatures. Never strip signatures without understanding the Gatekeeper consequences.
- **Documentation-first.** User-facing behavior changes require updates to `docs/` and `project-information/`.

### Language-Specific Standards

#### C (Wine Patches & Runtime)

- Follow Wine coding style where applicable.
- Patches under `patches/x64/` target CrossOver 26.3 / Wine 11.0.
- ARM patches under `patches/ARM/` target CrossOver ARM preview on Wine 11.21.
- Runtime patches under `patches/runtime/` are versioned (format version 2 of `runtime.json`).

#### Swift (Apps)

- FineWine app and Patcher app follow standard Swift / SwiftUI conventions.
- UI strings are localized in `*.lproj/Localizable.strings` (six languages).
- Runtime capabilities are declared in `runtime.json` and consumed by `RuntimeManifest` in `finewine-app/Sources/FineWineCore/Runtime.swift`.

#### Python (CI & Helper Scripts)

- Python 3 compatible.
- No external dependencies beyond the standard library.
- Shims under `scripts/lib/glib-pyshim/` provide `distutils` compatibility.

### Patch Submission Guidelines

1. Name patches sequentially within their category (e.g., `0001-`, `0002-`).
2. Include a descriptive commit message explaining what the patch fixes and why.
3. Test patches with `git apply` against a clean tree before submission.
4. Document new runtime capabilities in `docs/finewine-runtime-format.md`.
5. Update `patches/README.md` with an inventory of what each patch does.

### Commit Conventions

Use clear, descriptive commit messages. Example:

```text
runtime/0098: add shader activity counter block to win32u

Export finewine_shader_activity from win32u.so so graphics layers
can report Metal compile counts to the overlay panel.
```bash

---

## Build Processes

### Building the Patched Wine (Patcher Path)

```bash

# One-shot: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source (~150 MB), verify SHA-256
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # make -j, only swapped modules (FULL=1 builds whole tree)
```bash

Environment overrides: `CX_VER`, `BUILD_DIR`, `JOBS`, `CX_SHA256`.

### Deploying into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

The script copies CrossOver, swaps patched modules, adds the
