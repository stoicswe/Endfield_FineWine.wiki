# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** | M1/M2/M3/M4 chips |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 | |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` | The patched Wine is x86_64 |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) | Wine ABI must match |
| **Xcode CLT** | `xcode-select --install` | Command Line Tools |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | `brew.sh` |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 | |

### Cloning and Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install Homebrew dependencies

brew install bison gnutls mingw-w64 pkg-config flex

# Install additional build tools

brew install make git

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license
```bash

### Build Dependencies Verification

```bash

# Check bison version (must be ≥ 3.0)

which bison
bison --version

# Verify mingw-w64

which x86_64-w64-mingw32-gcc

# Check meson

which meson
meson --version
```text

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags** are inline as `[confidence: high/medium/low]` on claims where they matter
- **macOS-specific unknowns** are called out explicitly with `⚠️ VERIFIER CAUTION` markers
- All primary evidence is from **Linux/Proton**; Linux→macOS portability is the central risk
- Numbered docs `00`–`09` were written during research; `10`–`14` track implementation results

### Python Script Conventions

```python

# Scripts follow these conventions:

# - Use descriptive function names

# - Include docstrings for all public functions

# - Handle errors gracefully with clear messages

# - Support --help flags where applicable

def build_wine():
    """Build the patched Wine from source.
    
    Steps:
    1. Install dependencies
    2. Fetch CrossOver 26.3 Wine source
    3. Apply all 24 patches
    4. Configure 64-bit-only build under arch -x86_64
    5. Compile with make -j
    """
    pass
```python

### Shell Script Conventions

```bash

# Scripts use these patterns:

# - Error handling with set -euo pipefail

# - Logging with descriptive messages

# - Backup before modifying files

# - Verification steps after changes

# !/usr/bin/env bash

set -euo pipefail

# Example: Swap modules into CrossOver

swap_modules() {
    local crossover_app="/Applications/CrossOver.app"
    local build_dir="$PWD/build/wine-build64"
    
# Create patched copy

    cp -a "$crossover_app" "$DEST_APP"
    
# Swap the 3 patched modules

    for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
        mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
        cp "$B/dlls/$f" "$CXR/lib/wine/$f"
    done
    
# Add rpath for cxcompatdb.so

    install_name_tool -add_rpath "@loader_path/../../../lib64" \
        "$CXR/lib/wine/x86_64-unix/ntdll.so"
    
# Re-sign the bundle

    codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
    codesign --force --sign - --preserve-metadata=entitlements "$DEST_APP"
}
```bash

### Documentation Conventions

- **`[confidence: high/medium/low]`** tagged inline on claims
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections
- **macOS-specific unknowns** called out explicitly
- Docs numbered `00`–`09` = research phase; `10`–`14` = implementation results
- Unnumbered pages (`installation.md`, `graphics-performance.md`, `troubleshooting.md`) = user guides

## 3. Project Structure and Architecture

### Top-Level Directory Layout

```sql
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
│   ├── installation.md      # Build, deploy, run instructions
│   ├── graphics-performance.md  # Backend selection, GPTK4
│   ├── troubleshooting.md   # Common failures and fixes
│   ├── 13-working-solution.md  # ✅ Start here - solution summary
│   ├── 14-ace-core-regression.md  # ACE-CORE fix (Oct 2026)
│   └── ... (other engineering docs)
├── patches/               # Wine patch inventory
│   ├── x64/stage1-macos/      # Rosetta 2 NOP-skip + privileged instr fixes
│   ├── x64/stage2-dwproton/   # dw-proton ACE patches
│   └── README.md              # Licensing info
├── scripts/               # Build/swap/bottle/launch/capture scripts
│   ├── build-wine.sh        # Full Wine build
│   ├── swap-into-crossover.sh  # Deploy patched Wine
│   ├── create-bottle.sh     # Bottle creation
│   ├── launch-endfield.sh   # Game launch
│   └── README.md            # Script reference
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── .github/               # CI/CD workflows
│   └── workflows/
├── mod-injection/         # Mod injection research (2026-09-20)
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── README.md
├── project-information/   # Engineering write-ups
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── 15-launcher-qtwebengine-crash.md
│   ├── 16-launcher-black-margin.md
│   ├── 17-arm-logo-freeze.md
│   ├── 18-d3dmetal-glue-mismatch.md
│   ├── 19-arm-wine-11.21.md
│   └── references.md
├── README.md              # Quick start + project overview
└── LICENSE              # GNU GPL-3.0-or-later
```text

### Key Architecture Components

```text
┌─────────────────────────────────────────────────────────────┐
│                    ENDFIELD_FINEWINE                        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Patched     │  │ CrossOver   │  │ Game (Endfield)│        │
│  │ Wine (64-bit)│ │ app (26.3) │ │ exe         │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │
│         │                   │                   │             │
│  ntdll.so │ kernel32.dll │ ntoskrnl.exe      │ ACE init    │
│  │        │ (int3 hack) │ (17 backports)   │           │
│  └─────────────────────────────────────────────────────┘
│
│  Graphics Backends:
│  • DXMT (D3D11→Metal) — recommended, full native impl
│  • D3DMetal (GPTK) — optional, shim forwarder
│  • DXVK + MoltenVK — Vulkan path
│  └─────────────────────────────────────────────────────┘
│
│  Anti-Cheat (ACE) Resolution:
│  • Rosetta 2 signal fixes (2 bugs in signal_x86_64.c)
│  • int3-stub KiUser*Dispatcher spoof (kernel32.module.c)
│  • ntoskrnl.exe em-backports (17 kernel functions)
│  • NtDelayExecution QPC reimplementation (sync.c)
│  └─────────────────────────────────────────────────────┘
└─────────────────────────────────────────────────────────────┘
```javascript

### Module Swap Architecture

Instead of replacing the entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap only **three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### LC_RPATH / cxcompatdb.so Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

## 4. Testing Procedures

### Test Coverage

The project includes comprehensive testing across multiple dimensions:

1. **Build verification** - `./scripts/build-wine.sh all` produces valid binaries
2. **Module swap verification** - `./scripts/swap-into-crossover.sh` deploys correctly
3. **Bottle creation** - `./scripts/create-bottle.sh` sets up bottle with correct settings
4. **Game launch** - Verified on M4 Pro (120 FPS), M3 (45-60 FPS), M4 16GB (playable)
5. **ACE anti-cheat** - Verified passes stage 1 (protector) and stage 2 (driver init)
6. **Graphics backend** - DXMT + `-force-d3d11` tested across chip tiers

### Running Tests

```bash

# Full build and test pipeline

./scripts/build-wine.sh all          # Build patched Wine

# Verify swap

./scripts/swap-into-crossover.sh   # Deploy into CrossOver copy

# Create bottle and install game

./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle

# Launch and verify

open /Applications/CrossOver_Endfield_Patch.app  # Launch game

# Debug logging

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+seh,+unwind" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Test Infrastructure

- **`scripts/01-capture-failure.sh`** - Captures failure logs with `CX_LOG` + `--wait-children`
- **Debug channels** - `+loaddll,+module,+ntoskrnl,+seh,+relay` for detailed tracing
- **Performance metrics** - FPS targets per chip tier documented in `performance.md`
- **Memory pressure testing** - `14-performance-on-16gb-macs.md` documents 16 GB behavior

### Test Results Snapshot

| Metric | M4 Pro (24 GB) | M3 (8-core, 24 GB) | M4 (16 GB) |
|--------|----------------|-------------------|------------|
| Max FPS (DXMT + `-force-d3d11`) | **~120 FPS** | ~45–60 FPS (capped) | ~45–60 FPS |
| RAM Usage | 8–12 GB | ~11.8 GB | ~7.7–11 GB |
| GPU Utilization | 67–99% | 67–99% | 54–66% |
| Thermal | ~90°C (normal) | ~90°C (normal) | varies |

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project has three CI workflows defined in `.github/workflows/`:

1. **`build.yml`** - Wine build pipeline
   ```yaml

# Triggers on pushes to main

   on:
     push:
       branches: [main]
   
# Jobs:

# - build-wine: Build patched Wine from source

# - test-bottle: Verify bottle creation

# - sign-app: Code-sign patched CrossOver

```yaml

2. **`nightly.yml`** - Nightly builds and updates
   ```yaml
