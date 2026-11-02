# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patched Wine modules, build scripts, and documentation to overcome anti-cheat (ACE) and graphics translation barriers.

> ⚠️ **Important:** Own the game; this is compatibility work (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention. Running in unsupported configurations may violate Terms of Service.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 1. Development Environment Setup

### 1.1 Hardware Requirements

- **Mac:** Apple Silicon (M-series); Intel not supported
- **macOS:** 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)

### 1.2 Software Dependencies

| Component | Version/Notes |
|---|---|
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Build tools** | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config` |
| **Disk space** | ~5 GB for build tree |

### 1.3 Initial Setup

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver 26.3 is installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 1.4 Repository Cloning

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

---

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags:** Inline as `[confidence: high/medium/low]` on claims where they matter
- **VERIFIER CAUTION:** Marks where adversarial fact-checking downgraded/corrected/refuted original findings
- **macOS unknown:** Claims where primary evidence is Linux/Proton and macOS behavior is inferred

### 2.2 Code Style

- Use 2-space indentation (no tabs)
- Maximum line length: 100 characters
- K&R brace style for C/C++
- Doxygen-style comments for documented functions
- Consistent naming: `snake_case` for functions/variables, `SCREAMING_SNAKE_CASE` for constants

### 2.3 Commit Message Format

```javascript
<type>(<scope>): <subject>

<body>

<footer>
```html

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Example:**
```html
feat(swap-into-crossover): add mod-chain support

- Implement [System] proxy_d3d11 editing in d3dx.ini
- Add marker line for FineWine chain tracking
- Verify idempotency on re-run

Co-authored-by: Your Name <you@example.com>
```html

### 2.4 Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `bug/<issue-number>-<description>`
- Documentation: `docs/<section-name>`
- Release branches: `release/<version>`

### 2.5 Documentation Standards

- All user-facing configuration options documented
- Code examples included and tested
- Cross-references between related documents
- Version headers on all documents (`<!-- version: 1.0.0 -->`)

---

## 3. Project Structure and Architecture

### 3.1 Top-Level Directory Layout

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows
├── docs/                       # Documentation (user guides, engineering write-ups)
├── patches/                    # Wine patches (LGPL-2.1-or-later)
├── scripts/                    # Build/deploy/launch scripts
├── patcher-app/              # FineWine Patcher.app (SwiftPM GUI)
├── LICENSE                     # GNU GPL-3.0-or-later (project tooling)
├── CONTRIBUTING.md           # Contribution guidelines
├── README.md                   # Quick start / overview
└── project-information/      # Engineering documentation
```text

### 3.2 Scripts Directory Structure

```text
scripts/
├── build-wine.sh              # Build patched Wine from source
├── swap-into-crossover.sh     # Deploy patched modules into CrossOver
├── create-bottle.sh           # Create game bottle
├── launch-endfield.sh         # Launch game (unsupported direct path)
├── 01-capture-failure.sh      # Capture failure logs
├── notproton-register.sh      # Register with NotProton/Steam
├── fetch-wine-patches.sh      # Fetch dwproton patches
├── package.sh                 # Package build artifacts
├── apply-modules.sh           # Apply patched modules
└── README.md                  # Script reference
```text

### 3.3 Key Architecture Components

#### 3.3.1 Rosetta 2 Signal Fixes (Critical)

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:
1. **NOP skip:** Decode `0F 1F` multi-byte NOPs and advance `RIP` past them
2. **Privileged instruction fix:** Detect `mov rbx, cr3` and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

#### 3.3.2 Anti-Cheat Port (dw-proton)

17 `ntoskrnl.exe` kernel backports for ACE initialization
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- `NtDelayExecution` QPC timing reimplementation

#### 3.3.3 Graphics Translation Pipeline

- **DXMT:** D3D11 → Metal (recommended backend)
- **D3DMetal:** DirectX → Metal (GPTK-dependent)
- **DXVK:** D3D11 → Vulkan → MoltenVK (fallback)
- **MoltenVK:** Vulkan → Metal layer (patched in repo)

#### 3.3.4 Module Swap Architecture

Only **three core modules** swapped into CrossOver:
| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### 3.4 Bundle Layout (Post-Swap)

```text
/Applications/CrossOver_Endfield_Patch.app/
├── Contents/
│   ├── Info.plist          # CFBundleIdentifier → com.codeweavers.CrossOvEF
│   ├── SharedSupport/
│   │   └── CrossOver/
│   │       ├── bin/        # wine, wineserver binaries
│   │       ├── lib/wine/   # Patched modules (ntdll, kernel32, ntoskrnl)
│   │       ├── lib64/wine/ # D3DMetal/DXMT implementations
│   │       └── apple_gpt/  # GPTK/D3DMetal payload
│   └── Resources/
│       ├── Menu Helper.cpbz2  # Patched launcher template
│       └── Bottle Helper.cpbz2  # Patched bottle template
```text

---

## 4. Testing Procedures

### 4.1 Test Suite Overview

- **Has Tests:** True
- Tests cover build verification, module swapping, and launch validation

### 4.2 Build Verification Tests

```bash

# Verify patched Wine builds successfully

./scripts/build-wine.sh all

# Check build output

ls build/wine-build64/dlls/ntoskrnl.exe/ntoskrnl.exe
ls build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls build/wine-build64/dlls/ntdll/ntdll.so
```bash

### 4.3 Module Swap Validation

```bash

# Verify patched modules deployed correctly

./scripts/swap-into-crossover.sh

# Check module presence

codesign --force --sign - /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "Signature verifies"
```bash

### 4.4 Launch Tests

**Supported launch (via Gryphline launcher):**
```bash

# From patched CrossOver bottle

open /Applications/CrossOver_Endfield_Patch.app

# Then: Launch with DirectX 11 from dropdown next to Start

```bash

**Unsupported direct launch (for debugging):**
```bash
./scripts/launch-endfield.sh

# Or invoke wine directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 4.5 Debug Logging

```bash

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# With debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "Target.exe"
```bash

### 4.6 Failure Capture

```bash

# Capture full failure log

./scripts/01-capture-failure.sh

# Output locations

~/endfield-debug/<timestamp>/cxlog.txt
~/endfield-debug/<timestamp>/wine.log
```python

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

Three primary workflows defined in `.github/workflows/`:

#### 5.1.1 Build Workflow (`build.yml`)

- Triggers on push to main branch
- Builds patched Wine from source
- Deploys to CrossOver app
- Runs test suite

```yaml
name: Build

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      - name: Deploy and test
        run: |
          ./scripts/swap-into-crossover.sh
          ./scripts/create-bottle.sh
```yaml

#### 5.1.2 Nightly Workflow (`nightly.yml`)

- Triggers daily at 02:00 UTC
- Updates wiki documentation
- Checks for new releases
- Runs stability tests

```yaml
name: Nightly

on:
  schedule:
    - cron: '0 2 * * *'

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - name: Update wiki
        run: |
          ./scripts/generate-wiki.py
      - name: Check releases
        run: |
          ./scripts/check-for-releases.sh
```yaml

#### 5.1.3 Wiki Update Workflow (`update-wiki.yml`)

- Triggers on documentation changes
- Regenerates wiki from markdown
- Validates link integrity

```yaml
name: Update Wiki

on:
  push:
    paths:
      - docs/**/*
      - scripts/**/*.sh

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - name: Generate wiki
        run: |
          python3 .github/scripts/generate-wiki.py
```python

### 5.2 CI/CD Pipeline Stages

1. **Fetch:** Download CrossOver 26.3 Wine source
2. **Patch:** Apply all 24 verified patches
3. **Configure:** `./configure --enable-win64` under `arch -x86_64`
4. **Build:** `make -j$(sysctl -n hw.ncpu)`
5. **Deploy:** Swap modules into CrossOver copy
6. **Sign:** Ad-hoc code-sign bundle
7. **Test:** Validate launch and capture logs

### 5.3 Local CI Simulation

```bash

# Simulate CI build locally

export NO_UI=1  # Force plain log output
./scripts/build-wine.sh all 2>&1 | tee build.log

# Verify no UI artifacts in CI output

grep -i "progress\|checklist" build.log && echo "UI mode detected"
```html

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository** and create a feature branch
2. **Run the full test suite** to ensure no regressions
3. **Implement changes** following coding standards
4. **Add or update documentation** as needed
5. **Submit a Pull Request** following the review process

### 6.2 Pull Request Process

- **Title format:** `<type>: <description>` (conventional commits)
- **Description must include:**
  - Problem statement
  - Solution overview
  - Testing performed
  - Any known limitations
- **Link to issue:** Reference related issue number
- **Checklist before merging:**
  - [ ] All tests pass
  - [ ] Documentation updated
  - [ ] Code follows style guidelines
  - [ ] No `VERIFIER CAUTION` tags without resolution
  - [ ] Confidence tags accurate

### 6.3 Upstreaming Fixes

- **Rosetta fixes:** Worth reporting to CodeWeavers (reference Bug 45083)
- **Anti-cheat patches:** Keep in `patches/`; do not upstream to dw-proton (their `AGENTS.md` explicitly states anti-cheat research belongs to that project)
- **Graphics improvements:** May be upstreamable depending on scope

### 6.4 Code of Conduct

- Be respectful and inclusive
-
