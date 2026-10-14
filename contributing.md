# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. The project patches Wine to bypass VMProtect/TenProtect protector and ACE anti-cheat, while optimizing graphics translation through D3DMetal/DXMT.

- **Status**: ✅ Working (verified on M4 Pro, M3, and base M4 with 16 GB RAM)
- **Primary Goal**: Bring Arknights: Endfield to near-native macOS gaming experience
- **Key Achievements**: Past VMProtect protector, past ACE anti-cheat, rendering through D3DMetal to login screen
- **License**: Scripts/docs: MIT; Patches: LGPL-2.1-or-later (Wine) + dw-proton origins

> **Important**: This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Users must provide their own licensed copies.

---

## Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|------------|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed version 26.3 from CodeWeavers |
| **Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree; build takes ~10-60 min |
| **Git** | For cloning the repository |

### Installation Steps

```bash

# 1. Install Homebrew dependencies

brew install bison gnutls mingw-w64 meson pkg-config flex
brew install freetype gst-plugins-sdl2

# 2. Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license

# 3. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 4. Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Environment Variables

```bash

# Required for building under Rosetta 2

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# Build configuration

export CC="$(brew --prefix cx-llvm)/bin/clang"  # or system clang for 64-bit-only build
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14

# Build directories

export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### Verifying the Build Environment

```bash

# Check architecture (should be x86_64 under Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Confirm CrossOver version matches build target

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Check macOS version

sw_vers; uname -m; sysctl -n machdep.cpu.brand_string
```text

---

## Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: Inline as `[confidence: high/medium/low]` on claims where relevant
- **VERIFIER CAUTION**: Marks adversarial fact-check downgrades/corrections/refutations
- **macOS-specific unknowns**: Explicitly called out since primary evidence is Linux/Proton
- **Documentation numbering**: `00`–`09` were research phase; `10`–`14` track implementation results

### Python Script Style

```python

# Follow PEP 8 with these project-specific additions:

# - Use f-strings for string formatting

# - Type hint function signatures where practical

# - Docstrings for all public functions (Google style)

# - Error handling with specific exception types

def build_wine(all: bool = False) -> None:
    """Build patched Wine from source.
    
    Args:
        all: If True, run deps -> fetch -> patch -> configure -> build in one command.
             If False, run steps individually.
    """
    if all:

# Single-command build

        run_deps()
        run_fetch()
        run_apply()
        run_configure()
        run_build()
    else:

# Step-by-step build (useful for debugging)

        ...
```bash

### Shell Script Style

```bash

# Use lowercase variable names for script internals

# Quote all variable expansions to prevent word splitting

# Use `set -euo pipefail` for safety in critical paths

# Document optional flags with clear defaults

# Example from swap-into-crossover.sh

MOD_CHAIN=1                      # opt-in flag
MOD_BOTTLE="Arknights Endfield"  # default bottle name
MOD_APP="$DEST_APP"              # patched app path
```python

### Markdown Documentation Style

- **Headings**: `# Title` → `## Section` → `### Subsection` → `#### Sub-subsection`
- **Confidence inline**: `[confidence: high]` on claims
- **VERIFIER CAUTION**: `⚠️ VERIFIER CAUTION ...`
- **Code blocks**: Fenced with appropriate language tag
- **Tables**: For specs, configs, performance data
- **Callout boxes**: `> [!IMPORTANT]`, `> [!WARNING]`, `> [!NOTE]`

### Naming Conventions

- **Scripts**: `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`
- **Patches**: `stage1-macos/`, `stage2-dwproton/`
- **Documentation**: `docs/`, `project-information/`, `mod-injection/`
- **Config files**: `cxbottle.conf`, `user.reg`

---

## Project Structure and Architecture

### Top-Level Directory Layout

```yaml
Endfield_FineWine/
├── .github/                    # CI/CD workflows
│   └── workflows/              # build.yml, nightly.yml, update-wiki.yml
├── docs/                       # User guides and engineering docs
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── 14-performance-on-16gb-macs.md
│   └── ... (numbered 01-14)
├── patches/                    # Wine patches (LGPL + dw-proton origins)
│   ├── stage1-macos/           # Rosetta 2 bug fixes
│   └── stage2-dwproton/        # ACE anti-cheat patches
├── project-information/        # Research-phase docs (00-14)
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   └── references.md
├── scripts/                    # Build/swap/bottle/launch/capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (README.md)
├── patcher-app/                # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   └── Tests/
│   └── ContentView.swift
├── mod-injection/              # Modding research sub-package
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── README.md
├── .github/                    # GitHub Actions workflows
└── README.md                   # Quick start and overview
```text

### Key Components

#### 1. **Wine Patches** (`patches/`)

- **stage1-macos**: Two Rosetta 2 bug fixes
  - `0F 1F` multi-byte NOP skip in `signal_x86_64.c`
  - Privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` classification
- **stage2-dwproton**: ACE anti-cheat port from dw-proton project
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing reimplementation

#### 2. **Build System** (`scripts/`)

- `build-wine.sh`: Orchestrates deps → fetch → patch → configure → build
- `swap-into-crossover.sh`: Deploys patched Wine into CrossOver.app copy
- `create-bottle.sh`: Creates Arknights Endfield bottle with D3DMetal/DXMT
- `launch-endfield.sh`: Launches game with proper graphics args

#### 3. **Patcher App** (`patcher-app/`)

- SwiftUI-based GUI for building and deploying
- `PatcherEngine.swift`: Core engine handling patch phases
- `FineWinePatcherTests/`: 9 tests for mod-chain integration
- `ContentView.swift`: Main UI with mod-chain state display

#### 4. **Graphics Backends** (`project-information/06-graphics-and-gptk.md`)

- **DXMT**: Recommended for DirectX 11 (`-force-d3d11`)
- **D3DMetal**: Apple's GPTK translator (DX11/12 → Metal)
- **DXVK**: DirectX → Vulkan → MoltenVK (experimental)
- **GPTK4**: Optional upgrade for D3DMetal 4 / Metal 4

#### 5. **CI/CD Pipeline** (`.github/workflows/`)

- `build.yml`: Automated Wine builds
- `nightly.yml`: Nightly builds and testing
- `update-wiki.yml`: Wiki documentation generation

### Architecture Diagram (Summary)

```yaml
Game (Endfield.exe)
    │
    ├──→ VMProtect/TenProtect protector (EndfieldBase.dll) ←→ Rosetta 2 fixes
    │
    ├──→ ACE Anti-Cheat (ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys)
    │        └→ dw-proton patches (ntoskrnl backports, int3 spoof, QPC)
    │
    └──→ Unity IL2CPP Renderer
           │
           ├──→ DirectX 11 (-force-d3d11) ←→ DXMT (D3D11→Metal) ←→ Metal GPU
           │           └→ GPTK4/D3DMetal (optional upgrade)
           │
           ├──→ DirectX 12 ←→ vkd3d (broken under CrossOver)
           │
           └──→ Vulkan ←→ MoltenVK (experimental; needs 1.4.2+)
```html

---

## Testing Procedures

> **Note**: `Has Tests: False` — this project does not include automated test suites. Testing is performed manually through the build/deploy/launch cycle and documented experiment runs.

### Manual Testing Workflow

1. **Build Validation** (Milestone 4)
  - Build unmodified Wine, swap into CrossOver, re-sign
  - Launch a trivial app (winecfg, notepad) from patched bundle
  - Verify: app launches without crashes, signatures verify

2. **Endfield Integration Testing**
  - Full build → swap → re-sign → retest Endfield
  - Checkpoints:
    - Game reaches login screen ✅
    - ACE anti-cheat passes (no driver-error-13) ✅
    - Graphics render correctly (DX11 mode) ✅
    - FPS targets met (varies by chip) ✅

3. **Experiment-Driven Testing**
  - Refer to `[06-experiment-plan.md](06-experiment-plan.md)` for ordered experiments
  - Each experiment changes one dial at a time:
    - Game renderer (DX11 vs Vulkan/DX12)
    - Bottle graphics backend (`CX_GRAPHICS_BACKEND`: d3dmetal/dxmt/dxvk)
    - DLL overrides (`d3d11`, `dxgi`, `d3dcompiler_47`)
  - Capture logs: `DEBUG=1 scripts/launch-endfield.sh` writes `~/endfield-debug/<ts>/cxlog.txt`

4. **Regression Testing**
  - After any change (patch, config, backend switch), confirm unmodded game still reaches login screen
  - Watch for white/blank screens from renderer changes
  - Game updates may reset renderer — re-select DirectX 11

### Testing Artifacts

- `~/endfield-debug/<timestamp>/cxlog.txt`
