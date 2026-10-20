# Endfield_FineWine — Development Documentation

> **Project:** Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine
> **Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
> **Status:** ✅ Working (verified on M4 Pro / macOS 27.0, M3 / macOS 26.5, base M4 16 GB)

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards & Guidelines](#2-coding-standards--guidelines)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging & Trouaging Tips](#7-debugging--troubleshooting-tips)
8. [Build & Release Processes](#8-build--release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Links to Development Tools](#10-links-to-development-tools)

---

## 1. Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not supported**. MacBook Air is **off limits** (no active cooling). |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-roetta --agree-license`) |
| **CrossOver** | **26.3** specifically (the swapped modules must match Wine 11.0 ABI) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk / time** | ~5 GB build tree; ~10 min on a 10-core M4, 1.5–2.5 h cold on CI runner |

### Software Dependencies

```bash

# Core build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# DXVK (v21+): brew install meson glslang

```bash

> ⚠️ **Critical:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3)** on PATH, or configure dies with "Your bison version is too old" — often *after* a multi-hour build.

### Quick Start (Using the Patcher.app)

```bash

# Download the latest release patcher from the releases page

# Releases ship Arknights.Endfield.app.zip — drop it next to the patched app

# Optional: install GPTK4 by mounting the "Evaluation environment for Windows games …" DMG first

# The patcher reads the DMG you supply — never bundled or redistributed

```bash

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # deploy patched modules + re-sign + create launcher

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Manual Build Steps (Step-by-Step)

```bash

# Step 1: Build dependencies

./scripts/build-wine.sh deps

# Step 2: Fetch source

./scripts/build-wine.sh fetch      # downloads CrossOver 26.3 Wine source (~142 MB)

# Step 3: Apply patches

./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)

# Step 4: Configure (64-bit-only, under Rosetta host)

./scripts/build-wine.sh configure  # 64-bit-only, standard toolchain (no win32on64 needed)

# Step 5: Build

./scripts/build-wine.sh build      # make -j
```python

### Rosetta 2 Setup

```bash
softwareupdate --install-rosetta --agree-license
```python

The patched Wine is **x86_64** and runs under Rosetta 2 translation. The dw-proton int3 hack is `#ifdef __x86_64__` — it only compiles into an x86_64 build, so Rosetta 2 is required.

---

## 2. Coding Standards & Guidelines

### Patch Licensing

Patches in `patches/` are modifications to **Wine** (LGPL-2.1-or-later). MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.

| Component | License |
|---|---|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| Built artifacts (e.g., `FineWine Patcher.app`) | Patched Wine modules (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) |

### Documentation Conventions

- **Confidence** is tagged inline as `[confidence: high/medium/low]`
- **⚠️ VERIFIER CAUTION** marks places where adversarial fact-check downgraded/corrected findings
- **macOS-specific unknowns** are called out explicitly (nearly all primary evidence is Linux/Proton)
- Docs numbered `00`–`09` were research-phase; `10`–`14` track implementation results

### Code Style

- Shell scripts use POSIX-compatible syntax
- Swift code follows SwiftPM conventions (`patcher-app/`)
- Markdown documentation uses consistent heading hierarchy
- Code blocks use ```bash, ```ini, ```c, ```swift formatting

### Patch Application Verification

All patches are verified to apply cleanly via `git apply`:

```bash

# Verify all patches apply cleanly

git apply --check patches/*.patch
```bash

### Mod Injection Research Conventions

The mod-injection sub-package uses these conventions:

```yaml
- Confidence tagged inline as [confidence: high/medium/low]
- ⚠️ macOS unknown marks claims where all primary evidence is Linux/Proton
- No source-code changes made or planned yet (research only)
- Experiments are runtime/configuration changes, not source patches
```yaml

---

## 3. Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build pipeline
│   │   ├── nightly.yml         # Nightly builds
│   │   └── update-wiki.yml    # Wiki documentation generator
│   └── scripts/
│       ├── update-issue-version-dropdowns.py
│       ├── generate-wiki.py
│       ├── generate-release-notes.py
│       ├── validate-issue-version.py
│       └── announce-discord-release.py
├── patches/
│   ├── stage1-macos/          # Rosetta 2 NOP skip + privileged instruction fix
│   ├── stage2-dwproton/       # ACE anti-cheat port from dw-proton
│   │   ├── ace-core/          # ACE-CORE regression fixes (0001–0019)
│   │   └── misc/              # Int3 spoof, QPC timing, etc.
│   └── moltenvk/              # Patched MoltenVK for Vulkan renderer
├── scripts/
│   ├── build-wine.sh          # Wine build automation
│   ├── swap-into-crossover.sh # Deploy patched modules into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Direct game launch
│   ├── make-launcher-app.sh   # Create double-clickable launcher alias
│   ├── 01-capture-failure.sh   # Failure log capture
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── docs/
│   ├── technical.md           # Full architectural deep dive
│   ├── performance.md          # Hardware performance breakdown
│   ├── installation.md        # Full installation guide
│   ├── graphics-performance.md # Graphics backends & GPTK4
│   ├── troubleshooting.md       # Common failures & fixes
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-performance-on-16gb-macs.md
│   └── project-information/
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 15-launcher-qtwebengine-crash.md
│       └── references.md
├── mod-injection/              # XXMI Launcher / EFMI research (documentation only)
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   ├── 08-patcher-integration-plan.md
│   └── README.md
├── patcher-app/                # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── ModChain.swift
│   │   │   ├── PatcherEngine.swift
│   │   │   └──ContentView.swift
│   │   └── ...
│   └── Tests/
│       └── FineWinePatcherTests/
│           └── ModChainTests.swift
├── LICENSE                     # MIT (scripts/docs) + LGPL (patches)
└── README.md
```text

### Architecture Overview

The solution combines:

1. **Two novel Rosetta 2 bug fixes** (`signal_x86_64.c`):
  - Skip multi-byte `0F 1F` NOP faults
  - Fix privileged `mov cr3` opcode classification → `EXCEPTION_PRIV_INSTRUCTION`

2. **dw-proton anti-cheat port** (17 `ntoskrnl.exe` backports, int3 dispatcher spoof, QPC timing)

3. **Surgical module swap**: Only 3 modules swapped into CrossOver:
  - `ntdll.so` — Rosetta fixes + QPC timing
  - `kernel32.dll` — int3 spoof
  - `ntoskrnl.exe` — 17 kernel function backports

4. **Graphics translation**: DXMT (`-force-d3d11`) for thin D3D11→Metal path; GPTK4 for Metal 4 upgrade

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11→Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```html

### Key Technical Decisions

- **Minimal Wine build**: 64-bit-only, standard toolchain (no custom Clang needed for Endfield which is 64-bit only)
- **No `cx-llvm`/`win32on64` needed**: Endfield is 64-bit only
- **RPATH injection**: `@loader_path/../../../lib64` baked into `ntdll.so` for D3DMetal initialization
- **GPTK4 optional**: DXMT has its own D3D11→Metal implementation; GPTK4 only upgrades the separate D3DMetal backend

---

## 4. Testing Procedures

### Automated Tests

```bash

# Run the msync waitall test

python tests/test-msync-waitall.py
```python

### CI/CD Workflows

Three GitHub Actions workflows run on every push/PR:

| Workflow | Purpose |
|---|---|
| `build.yml` | CI build pipeline — validates build succeeds |
| `nightly.yml` | Nightly builds for testing |
| `update-wiki.yml` | Auto-generates wiki documentation |

### Manual Testing Checklist

#### Anti-Cheat Verification

- [ ] Game launches past VMProtect protector (`EndfieldBase.dll`)
- [ ] ACE anti-cheat passes — no "driver error 13"
- [ ] ACE-
