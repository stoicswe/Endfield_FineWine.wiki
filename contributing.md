# Endfield_FineWine — Development Documentation

> **Endfield_FineWine** patches CodeWeavers CrossOver Wine so that **Arknights: Endfield** runs on Apple Silicon macOS. It provides compatibility edits for VMProtect/TenProtect, the ACE anti-cheat, and the D3D11→Metal graphics pipeline. This repository does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — contributors bring their own licensed copies.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools and Links](#10-development-tools-and-links)
11. [Appendix: License, Ethics, and References](#11-appendix-license-ethics-and-references)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | ~10 min on a 10-core M4; 1.5–2.5 h cold on CI's 3-vCPU runner |

### 1.2 Software Dependencies

Install via Homebrew (Apple Silicon, `/opt/homebrew`):

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Verify bison is ≥ 3.0 and ahead of macOS system bison (2.3)

which bison   # must NOT be /usr/bin/bison

# Xcode Command Line Tools

xcode-select --install
```bash

### 1.3 CrossOver Requirements

- **CrossOver 26.3** specifically — licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- The swapped Wine modules must match the installed CrossOver's Wine 11.0 ABI
- Do **not** use CrossOver 27 or Preview unless you have verified ABI compatibility

### 1.4 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 1.5 Verify the Environment

```bash

# Check Rosetta 2

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Verify bundled Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected: Mach-O x86_64 (runs under Rosetta 2)

```python

---

## 2. Coding Standards and Guidelines

### 2.1 Language and Style

- **Primary language:** Python (for patcher, CI, and automation scripts)
- **Shell:** Bash for build/deploy scripts (`scripts/`)
- **Swift:** `patcher-app/` GUI (SwiftPM)
- Follow [PEP 8](https://pep8.org/) for Python where applicable
- Use `shellcheck` for Bash scripts where available

### 2.2 Script Conventions

All repository scripts follow these conventions:

| Convention | Detail |
|------------|--------|
| **Logging** | Full output of every build step is written to `build/<step>.log` |
| **UI mode** | Scripts render a live terminal dashboard (checklist, progress bars, scrolling log tail). Piped output / CI gets plain log. Set `NO_UI=1` to force plain output. |
| **Error handling** | Scripts fail fast on unexpected errors; optional phases are env-gated |
| **Idempotency** | Re-running a step should be a no-op unless inputs changed |

Example build invocation:

```bash
./scripts/build-wine.sh all          # deps → fetch → apply → configure → build
NO_UI=1 ./scripts/build-wine.sh all  # plain log for CI/piped output
```python

### 2.3 Patch Conventions

- Wine patches reside in `patches/` and remain **LGPL-2.1-or-later** (Wine's license)
- `stage1-macos/` patches are project-original (Rosetta 2 signal fixes)
- `stage2-dwproton/` patches originate from the [dw-proton / Dawn Winery](https://dawn.wine/) project
- Do **not** relicense patches; retain upstream authors' rights
- See [`patches/README.md`](patches/README.md) for the patch inventory and licensing

### 2.4 Documentation Standards

- User-facing guides live in `docs/` (or root-level markdown for top-level docs)
- Engineering write-ups live in `project-information/`
- Tag confidence inline: `[confidence: high/medium/low]`
- Mark macOS-specific unknowns explicitly — most primary evidence is from Linux/Proton

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── README.md                          # Quick start and project overview
├── LICENSE                            # GPL-3.0-or-later (tooling, scripts, docs)
├── CONTRIBUTING.md                    # Contribution guidelines
├── patcher-app/                       # FineWine Patcher.app GUI (SwiftPM)
│   ├── README.md
│   ├── Sources/
│   └── Tests/
├── scripts/                           # Build, deploy, bottle, launch, capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── notproton-register.sh
│   └── lib/
│       └── fex-pkg_resources.py
├── tests/                             # Test suite
│   └── test-msync-waitall.py
├── patches/                           # Wine patches (LGPL-2.1-or-later)
│   ├── x64/stage1-macos/              # Project-original Rosetta 2 fixes
│   └── x64/stage2-dwproton/           # dw-proton anti-cheat port
├── docs/                              # User guides (installation, graphics, troubleshooting, performance)
├── project-information/               # Engineering write-ups and research archive
├── .github/
│   ├── scripts/                       # CI helper scripts (issue versioning, release notes, wiki, etc.)
│   └── workflows/                     # GitHub Actions (build.yml, nightly.yml, update-wiki.yml)
└── docs/technical.md                  # Full architectural deep dive
```python

### 3.2 Python Code Structure

| File | Purpose |
|------|---------|
| `patcher-app/scripts/verify-app-payload.py` | Verifies patched app payload integrity |
| `patcher-app/scripts/check-telemetry-privacy.py` | Telemetry/privacy compliance check |
| `tests/test-msync-waitall.py` | MSync wait-all behavior test |
| `scripts/lib/fex-pkg_resources.py` | FEX package resource helpers |
| `.github/scripts/update-issue-version-dropdowns.py` | Updates issue version dropdowns |
| `.github/scripts/validate-issue-version.py` | Validates issue version fields |
| `.github/scripts/post-bluesky-thread.py` | Posts release threads to Bluesky |
| `.github/scripts/announce-discord-release.py` | Announces releases on Discord |
| `.github/scripts/generate-wiki.py` | Generates project wiki documentation |
| `.github/scripts/generate-release-notes.py` | Generates release notes |

### 3.3 Technical Architecture

The project uses a **surgical module swap** architecture. Instead of replacing the entire CrossOver application, a minimal 64-bit-only Wine is built and only three core modules are swapped into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

#### LC_RPATH / cxcompatdb.so Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The build scripts bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

#### Graphics Translation Pipeline

| Backend | Flag | Rendering | Performance | Notes |
|---------|------|-----------|-------------|-------|
| **DXMT** | `-force-d3d11` | Full 3D | ⭐ Best | Recommended; ~8–12 GB RAM |
| **D3DMetal** | `-force-metal` | Full 3D | 🔶 Slower | Works but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | Partial | 🔴 Slow | Heavy shader stutter; EFMI won't load |
| **DirectX 12** | N/A | Broken | N/A | White screen — `Cannot load DXIL conversion library` |

> **Important:** GPTK4 is **not** a DXMT dependency. DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path.

---

## 4. Testing Procedures

### 4.1 Test Suite

The project includes automated tests:

- `tests/test-msync-waitall.py` — MSync wait-all behavior verification

### 4.2 Running Tests

```bash

# Run the Python test suite

python3 tests/test-msync-waitall.py

# Or via pytest if available

pytest tests/
```python

### 4.3 Manual Testing Checklist

Before submitting changes, verify:

1. **Build:** `./scripts/build-wine.sh all` completes without errors
2. **Deploy:** `./scripts/swap-into-crossover.sh` produces a verifiable app bundle
3. **Code signing:** `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` passes
4. **Bottle creation:** `./scripts/create-bottle.sh` creates a Windows 11 64-bit bottle
5. **Launch:** Game starts from the Gryphline launcher with DirectX 11
6. **Anti-cheat:** ACE initializes without "driver error 13"

### 4.4 Failure Capture

For debugging failed builds or game launches, use the failure capture helper:

```bash
./scripts/01-capture-failure.sh
```python

This captures `CX_LOG` output with `--wait-children` and writes to `~/endfield-debug/<timestamp>/`.

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push, PR, schedule | Wine CI builds |
| `nightly.yml` | Schedule | Nightly builds |
| `update-wiki.yml` | Schedule, manual | Generate wiki documentation |

### 5.2 CI Scripts

Located in `.github/scripts/`:

- `update-issue-version-dropdowns.py` — Keeps issue version fields in sync with releases
- `validate-issue-version.py` — Validates that issues have proper version labels
- `post-bluesky-thread.py` — Automated Bluesky announcements for releases
- `announce-discord-release.py` — Discord release notifications
- `generate-wiki.py` — Wiki generation from documentation
- `generate-release-notes.py` — Release notes generation from commit history

### 5.3 Badges

The README displays CI status badges:

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

### 5.4 CI Runner Notes

- Cold builds on the 3-vCPU CI runner take 1.5–2.5 hours
- Build artifacts are not redistributed; users build locally from source

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork** the repository on GitHub
2. **Clone** your fork locally
3. **Create a feature branch** from `main`
4. **Make your changes** following the coding standards
5. **Test** your changes (build, deploy, launch)
6. **Commit** with a descriptive message
7. **Push** to your fork and open a Pull Request

### 6.2 What We Welcome

- Improvements to build/deploy scripts
- Packaging enh
