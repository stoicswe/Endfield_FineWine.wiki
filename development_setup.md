# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. This repository enables Arknights: Endfield to run on Apple Silicon Macs through a custom-patched CrossOver Wine build.

---

## 1. Project Overview

### Purpose

Endfield_FineWine provides compatibility patches and deployment tooling to run **Arknights: Endfield** on Apple Silicon macOS through CrossOver Wine. The project addresses three independent blocking layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### Scope & Ethics

- **What this is:** Patches to CrossOver's Wine, plus scripts and documentation to build and deploy them.
- **What this is NOT:** Does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Users bring their own licensed copies.
- **Anti-cheat stance:** This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted — compatibility work in the same category as Valve's Proton on Linux.
- **Risk:** Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE).
- **Affiliation:** Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### Licensing

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from the [dw-proton (Dawn Winery)](https://dawn.wine/) project |
| Built artifacts (e.g. `FineWine Patcher.app`) | LGPL-2.1-or-later + Apache-2.0 | Bundles patched Wine modules and MoltenVK |

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Specification | Notes |
|-------------|---------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Install Build Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Verify bison version (must be ≥ 3.0 and ahead of system bison 2.3)

which bison   # must NOT be /usr/bin/bison
bison --version
```bash

### Initial Build

```bash

# One-shot build: deps → fetch → apply patches → configure → build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps      # Install Homebrew dependencies
./scripts/build-wine.sh fetch     # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply     # Git apply all patches
./scripts/build-wine.sh configure # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build     # make -j
```yaml

> **Note:** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — no `cx-llvm` / `win32on64` required.

---

## 3. Project Structure & Architecture

### Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build workflow
│       ├── nightly.yml               # Nightly build workflow
│       └── update-wiki.yml           # Wiki auto-update workflow
├── patches/
│   ├── README.md                     # Patch inventory + licensing
│   ├── stage1-macos/                 # Novel Rosetta 2 signal fixes
│   ├── stage2-dwproton/              # dw-proton ACE patches port
│   │   └── ace-core/                 # ACE-CORE regression fixes
│   └── moltenvk/                     # Patched MoltenVK
├── scripts/
│   ├── build-wine.sh                 # Wine build orchestrator
│   ├── swap-into-crossover.sh        # Module swap + code-signing deploy
│   ├── create-bottle.sh              # Bottle creation (Win11 64-bit, D3DMetal/DXMT)
│   ├── launch-endfield.sh            # Game launch script with debug logging
│   ├── make-launcher-app.sh          # Double-clickable .app launcher generator
│   ├── 01-capture-failure.sh         # Failure log capture helper
│   └── README.md                     # Script inventory
├── tests/
│   └── test-msync-waitall.py         # MSync wait-all test
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/                             # Engineering write-ups & user guides
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   └── graphics-performance.md
├── mod-injection/                    # XXMI/EFMI modding research
├── project-information/              # Research-phase archive
├── LICENSE
├── README.md                         # Quick start
└── CONTRIBUTING.md                   # Contribution guidelines
```python

### Code Structure

The repository contains three primary language ecosystems:

| Language | Files | Purpose |
|----------|-------|---------|
| **Python** | `.github/scripts/generate-wiki.py`, `.github/scripts/generate-release-notes.py`, `tests/test-msync-waitall.py` | CI automation, wiki generation, release notes, testing |
| **Shell** | `scripts/*.sh` | Build, deploy, bottle, launch, capture |
| **Swift** | `patcher-app/Sources/` | FineWine Patcher.app GUI |

### Technical Architecture (Summary)

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

#### Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### LC_RPATH Dependency

CrossOver's `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The build scripts inject `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool` so D3DMetal initializes correctly.

---

## 4. Coding Standards & Guidelines

### General Principles

- **Minimal changes:** Prefer surgical, auditable patches over monolithic replacements.
- **No redistribution:** Never bundle CrossOver, Wine, GPTK, or game files in the repository or release artifacts.
- **License separation:** Keep MIT-licensed scripts/docs separate from LGPL-licensed Wine patches.
- **Idempotency:** Scripts should be safe to re-run (e.g., backup-before-edit, marker-based state tracking).

### Shell Script Standards (`scripts/`)

- Use `#!/usr/bin/env bash` with `set -euo pipefail` where appropriate.
- Validate inputs and fail cleanly with actionable error messages.
- Back up files before modifying (e.g., `d3dx.ini.cxorig`, `.cxorig` module backups).
- Verify after modification (codesign verification, hash checks).
- Document environment variable overrides at the top of each script.

### Python Standards (`.github/scripts/`, `tests/`)

- Follow [PEP 8](https://pep8.org/) formatting.
- Use type hints where practical.
- Include docstrings for all public functions.
- Tests must be runnable with standard `pytest` or `unittest`.

### Swift Standards (`patcher-app/`)

- Follow Swift API Design Guidelines.
- Use Swift Package Manager (SwiftPM) structure.
- Mirror shell script steps in the app (`PatcherEngine.swift` ↔ `swap-into-crossover.sh`).
- Never bundle CrossOver DLLs in `Resources/payload/`.

### Documentation Standards

- Use [confidence: high/medium/low] tags on claims where evidence varies.
- Mark macOS-specific unknowns explicitly (most primary evidence is Linux/Proton).
- Use `⚠️ VERIFIER CAUTION` for corrected or refuted findings.
- Maintain proper heading hierarchy (H1 → H2 → H3 →
