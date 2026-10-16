# Endfield_FineWine — Development Documentation

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for build tree |
| **Time** | Build ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### 1.2 Dependencies

```bash

# Homebrew dependencies

brew install bison flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

### 1.3 Rosetta 2 Setup

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 1.4 CrossOver Installation

- Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover)
- Licensed copy required

### 1.5 Xcode Command Line Tools

```bash
xcode-select --install
```bash

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections/refutations
- **macOS-specific unknowns** called out explicitly (primary evidence from Linux/Proton)
- Numbered docs `00`–`09` were research/planning phase; `10`–`14` track implementation results

### 2.2 Shell Script Conventions

```bash

# Error handling

set -euo pipefail

# Path handling

BUILD_DIR="$PWD/build"
INSTALL_DIR="$PWD/install"

# Logging

log() { echo "[ENDFIELD_FINEWINE] $*" >&2; }
```python

### 2.3 Python Script Conventions

```python

# Type hints where possible

def build_wine(backend: str) -> None:
    """Build patched Wine for specified backend."""
    ...

# Docstrings for public functions

"""Build the patched Wine from source."""
```javascript

### 2.4 Documentation Conventions

- All claims tagged with `[confidence: high/medium/low]`
- `⚠️ macOS unknown` marks where behavior is inferred from Linux/Proton
- Primary sources consolidated in `references.md`
- Sites behind Anubis wall marked ⚠️

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Documentation (this file)
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
├── LICENSE                # MIT for scripts/docs; LGPL for patches
└── README.md              # Quick start overview
```text

### 3.2 Key Documentation Files

| File | Purpose |
|------|---------|
| `13-working-solution.md` | ✅ Start here: two Rosetta fixes, full patch set, deploy lessons |
| `14-ace-core-regression.md` | ACE-CORE regression analysis (Oct 2026) |
| `10-milestone-1-results.md` | Real failure signature captured on stock CrossOver |
| `09-implementation-roadmap.md` | Ordered de-risking milestone plan |
| `08-risks-unknowns-open-questions.md` | Risk register and contradictions |
| `02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fixes |
| `04-building-crossover-wine.md` | Toolchain, dependencies, configure flags |
| `05-swapping-into-crossover.md` | Getting custom Wine into CrossOver.app |
| `06-graphics-and-gptk.md` | GPTK4/D3DMetal/DXMT/DXVK backend selection |
| `07-rosetta-and-windows-spoofing.md` | Rosetta 2 detection surface and spoofing levers |

### 3.3 Architecture Overview

```bash
┌─────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine                        │
├─────────────────────────────────────────────────────────────┤
│  Game (Endfield.exe)                                         │
│  │                                                          │
│  ├─→ VMProtect/TenProtect protector (tpshell)               │
│  │  Fixed by: Rosetta 2 NOP-skip + privileged instr fix    │
│  ├─→ ACE Anti-Cheat (user-mode + kernel driver ACE-BASE.sys)│
│  │  Fixed by: dw-proton patches (int3 spoof, ntoskrnl emulation)│
│  ├─→ Graphics (DX11 → D3DMetal/DXMT/DXVK → Metal)          │
│  │  Backends: D3DMetal, DXMT, DXVK (see graphics-performance.md)│
│  └─→ Login screen + gameplay ✅                             │
├─────────────────────────────────────────────────────────────┤
│  CrossOver Wine (x86_64 under Rosetta 2)                    │
│  │  Patched modules: ntdll.so, kernel32.dll, ntoskrnl.exe   │
│  │  + 3 Rosetta 2 bug fixes + dw-proton anti-cheat patches  │
│  └─→ Apple Silicon GPU via Metal (D3DMetal/DXMT/DXVK+MoltenVK)│
└─────────────────────────────────────────────────────────────┘
```javascript

### 3.4 Patched Wine Modules

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### 3.5 Graphics Backend Architecture

```python
┌─────────────────────────────────────────────────────────────┐
│              Graphics Translation Pipeline                   │
├─────────────────────────────────────────────────────────────┤
│  Endfield Engine (Unity IL2CPP)                            │
│  │                                                          │
│  ├─→ DirectX 11 (-force-d3d11)                              │
│  │  │                                                       │
│  │  ├─→ DXMT (D3D11→Metal) — recommended                   │
│  │  │  └─→ TAAU/FSR3 upscaling; DLSS with NGX fix            │
│  │  │                                                       │
│  │  └─→ D3DMetal (GPTK) — optional upgrade                │
│  │       └─→ Metal 4, Frame generation, HDR                │
│  │                                                       │
│  ├─→ DirectX 12 (→ vkd3d → white screen)                   │
│  │  │                                                       │
│  └─→ Vulkan (→ MoltenVK) — experimental                   │
│       │                                                     │
│       └─→ CrossOver 26.2 bundled MVK 1.2.10 (black screen │
│            after swapchain recreation)                      │
│            MVK 1.4.2 fixes this                           │
│            Patched MVK targets remaining issues             │
└─────────────────────────────────────────────────────────────┘
```text

## 4. Testing Procedures

### 4.1 Test Coverage

- **Has Tests: True** — project includes test scripts
- **Test scripts located in:** `tests/test-msync-waitall.py`

### 4.2 Key Test Scripts

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Launch with debug logging

./scripts/launch-endfield.sh

# Build and deploy

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

### 4.3 Test Scenarios

| Scenario | Command |
|----------|---------|
| Full build and deploy | `./scripts/build-wine.sh all && ./scripts/swap-into-crossover.sh` |
| Create bottle only | `./scripts/create-bottle.sh` |
| Launch game directly | `./scripts/launch-endfield.sh` |
| Debug logging (light) | `DEBUG=light ./scripts/launch-endfield.sh` |
| Debug logging (full) | `DEBUG=1 ./scripts/launch-endfield.sh` |

### 4.4 Test Environment Verification

```bash

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Wine arch

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Verify macOS version

sw_vers ; uname -m
```python

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project uses GitHub Actions for continuous integration:

```yaml

# .github/workflows/build.yml

name: Build
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run build scripts
        run: |
          ./scripts/build-wine.sh deps
          ./scripts/build-wine.sh fetch
          ./scripts/build-wine.sh apply
          ./scripts/build-wine.sh configure
          ./scripts/build-wine.sh build
```yaml

### 5.2 Nightly Workflow

```yaml

# .github/workflows/nightly.yml

name: Nightly
on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Nightly build
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
```yaml

### 5.3 Wiki Update Workflow

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki
on:
  push:
    branches: [main]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: |
          ./scripts/generate-wiki.py
          ./scripts/generate-release-notes.py
```text

### 5.4 CI/CD Checklist

- [ ] Build succeeds on `macos-latest
