# Endfield_FineWine Development Documentation

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-ci-cd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. Build and Release Processes
9. Code Review Procedures
10. Links to Development Tools

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

- **Mac**: Apple Silicon (M1/M2/M3/M4 series). Intel Macs are **not** supported.
- **macOS**: 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0.
- **Rosetta 2**: Required for the x64 Wine build. Install with:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash

### 1.2 Required Software

- **Xcode Command Line Tools**:
  ```bash
  xcode-select --install
```bash
- **Homebrew**: Install from [brew.sh](https://brew.sh).
- **CrossOver 26.3**: A licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover). The patched Wine modules must match the build's Wine 11.0 ABI.
- **Arknights: Endfield**: Licensed game installed via the Gryphline launcher.

### 1.3 Build Dependencies (Homebrew)

```bash

# Toolchain

brew install bison flex mingw-w64 meson pkg-config git make

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install llvm lld
```bash

### 1.4 Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```python

---

## 2. Coding Standards and Guidelines

### 2.1 Language & Frameworks

- **Shell scripts** (build, deploy, utility scripts): Bash 5+, must use `#!/usr/bin/env bash`.
- **Python 3** (CI scripts, wiki generator): Follow PEP 8.
- **Swift** (FineWine Patcher app): Swift 5, SwiftPM for building.
- **C** (Wine patches, test programs): C99/GNU99, follows Wine coding style.

### 2.2 Licensing

- Wine-derived code: **LGPL-2.1** (see `COPYING.LIB`).
- Original patches and scripts: **MIT** (see individual file headers).
- CrossOver, D3DMetal, GPTK, and game assets are **proprietary** — never bundle or redistribute.

### 2.3 Commit Conventions

- Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`.
- Reference GitHub issues: `(#123)`.

### 2.4 Documentation

- Every new feature or significant change must be documented in `docs/` or the relevant `README.md`.
- Use Markdown with proper heading hierarchy (`#`, `##`, `###`).
- Include code examples in fenced blocks with language tags.

---

## 3. Project Structure and Architecture

### 3.1 High-Level Overview

```text
Endfield_FineWine/
├── finewine-app/          # FineWine standalone menu bar app
├── patcher-app/           # FineWine Patcher (SwiftPM)
├── patches/               # Wine patches (x64, ARM, runtime, etc.)
├── scripts/               # Build, swap, bottle, launch scripts
├── docs/                  # User guides & engineering write-ups
├── mod-injection/         # XXMI/EFMI modding research
├── .github/               # CI workflows & scripts
└── tests/                 # Unit & integration tests
```text

### 3.2 Key Components

#### 3.2.1 FineWine Standalone (`finewine-app/`)

A menu bar app that manages Wine prefixes and runs Windows programs. Its Wine runtime is built from this repository: native ARM64 Wine, FEX for x64, DXMT for D3D11 on Metal, and MoltenVK for Vulkan.

#### 3.2.2 FineWine Patcher (`patcher-app/`)

A Swift app that patches a copy of CrossOver 26.3 so that Arknights: Endfield's ACE anti-cheat runs on macOS. It performs:
- Module swap (ntdll.so, kernel32.dll, ntoskrnl.exe)
- GPTK4 / D3DMetal integration
- Bottle creation and launcher installation

#### 3.2.3 Patches (`patches/`)

Organized by architecture and stage:
- `patches/x64/stage1-macos/` — Rosetta 2 signal fixes (NOP skip, privileged instruction handling)
- `patches/x64/stage2-dwproton/` — dw-proton ACE patches (int3 spoof, ntoskrnl backports)
- `patches/ARM/` — CrossOver ARM patches (ntdll fixes, wine 11.21 port)
- `patches/runtime/` — FineWine runtime patches (MSync, x18, memory, CJK fonts)
- `patches/moltenvk/` — MoltenVK ray tracing & DLSS patches
- `patches/dxmt/` — DXMT MetalFX & backend patches

#### 3.2.4 Scripts (`scripts/`)

- `build-wine.sh` — Build the patched Wine from source
- `swap-into-crossover.sh` — Deploy patched modules into a CrossOver copy
- `create-bottle.sh` — Create the "Arknights Endfield" bottle
- `launch-endfield.sh` — Launch the game (unsupported direct launch)
- `build-finewine-runtime.sh` — Build the FineWine standalone runtime
- `build-fex.sh` — Build FEX for ARM64EC
- `build-dxmt.sh` — Build DXMT for ARM64
- `build-moltenvk.sh` — Build MoltenVK
- `notproton-register.sh` — Register FineWine with NotProton/Steam

#### 3.2.5 Documentation (`docs/`)

- **User guides**: `installation.md`, `troubleshooting.md`, `graphics-performance.md`
- **Engineering**: `project-information/` (00–29, covering ACE analysis, Rosetta bugs, build process, performance, etc.)
- **Reference**: `finewine-runtime-format.md`, `notproton.md`, `research/`

### 3.3 Architecture Diagram

```text
Arknights: Endfield (x64 Windows)
    │
    ▼
CrossOver 26.3 (x86_64 under Rosetta 2)
    │
    ├─ ntdll.so (Rosetta fixes, QPC timing)
    ├─ kernel32.dll (int3 dispatcher spoof)
    └─ ntoskrnl.exe (17 kernel backports)
    │
    ▼
Graphics Backend (DXMT / D3DMetal / DXVK)
    │
    ▼
Apple Silicon GPU (Metal)
```bash

---

## 4. Testing Procedures

### 4.1 Unit Tests

```bash

# FineWine Patcher (Swift)

cd patcher-app
swift test
```bash

### 4.2 Runtime Integration Tests

```bash

# FineWine runtime (requires built runtime)

./scripts/test-finewine-runtime.sh
```bash

### 4.3 MoltenVK Tests

```bash

# Native tests

./scripts/test-moltenvk-raytracing.sh

# Through Wine (ARM64 and x64)

./scripts/test-finewine-runtime.sh
```bash

### 4.4 Known Test Coverage

- `PrefixMoveSnapshotTests` — prefix moving/snapshots with stand-in drives
- `PrefixDriveTests` — external drive prefixes
- `RealDriveCycleTests` — real APFS volume cycles
- `GameModeLaunchTests` — Game Mode for launcher-started games
- `ModChainTests` — EFMI d3dx.ini editing (9 tests)
- `RuntimeIntegrationTests` — prefix creation, settings, Windows command execution
- `NSISScriptTests` — NSIS installer interpreter

### 4.5 Manual Testing Checklist

- [ ] Build patched Wine and swap into CrossOver
- [ ] Create "Arknights Endfield" bottle
- [ ] Install Gryphline launcher
- [ ] Launch game with DirectX 11
- [ ] Verify ACE passes (no driver error 13)
- [ ] Verify rendering via D3DMetal/DXMT
- [ ] Test on multiple Apple Silicon chips (M1, M2, M3, M4)

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

- **`build.yml`** — Builds the patched Wine on every push and PR.
- **`nightly.yml`** — Nightly builds of the FineWine runtime and FEX.
- **`update-wiki.yml`** — Generates and updates the project wiki from `docs/`.

### 5.2 Workflow Details

The build workflow (`build.yml`) typically:
1. Sets up Homebrew and installs dependencies.
2. Runs `scripts/build-wine.sh fetch` to download CrossOver 26.3 source.
3. Applies all patches via `git apply`.
4. Configures and builds the Wine modules.
5. Packages the patched modules.
6. Runs unit tests (`swift test` in `patcher-app/`).

The nightly workflow additionally builds the FineWine runtime, FEX, DXMT, and MoltenVK.

### 5.3 Artifacts

Successful builds produce:
- Patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- FineWine runtime bundle
- FineWine Patcher app (nightly)

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. Fork the repository and create a feature branch.
2. Make your changes following the coding standards.
3. Add or update tests.
4. Ensure all CI checks pass.
5. Open a pull request with a clear description.

### 6.2 Pull Request Requirements

- **Build scripts**: Must work on macOS 15+ with Apple Silicon.
- **Wine patches**: Must apply cleanly to CrossOver 26.3 Wine 11.0 source.
- **Documentation**: Update relevant docs if behavior changes.
- **Licensing**: Do not bundle proprietary CrossOver/D3DMetal/GPTK code.

### 6.3 Reporting Issues

Use the GitHub issue tracker. Include:
- macOS version (`sw_vers`)
- CrossOver version (`defaults read ... CFBundleVersion`)
- Apple Silicon chip model
- Relevant logs (use `scripts/01-capture-failure.sh`)

### 6.4 Code of Conduct

Be respectful and constructive. Harassment or discrimination will not be tolerated.

---

## 7. Debugging and Troubleshooting

### 7.1 Capturing Logs

```bash

# Full CrossOver log (recommended)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." \
  --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

### 7.2 Common Issues & Solutions

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| ACE "driver error 13" | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths; launch the **patched** app |
| White/blank screen | Game reset to DirectX 12 | Launch with **DirectX 11** (launcher dropdown) |
| Black window on direct launch | Unsupported launch method | Use Gryphline launcher |
| `unityplayer.dll` error 1114 | Swapped D3D DLLs | Restore stock `d3d11/d3d12/dxgi.dll` from CrossOver |
| Memory-pressure freeze (16 GB Mac) | Unified memory exhaustion | Quit background apps; lower texture quality; cap FPS at 60 |
| Launcher closes immediately | QtWebEngine renderer crash | Start via `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |

### 7.3 Diagnostic Commands

```bash

# Check patched modules

otool -l "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep -A2 LC_RPATH

# Check bottle backend

grep -E "CX_GRAPHICS_BACKEND|CX_ACTIVE_GRAPHICS_BACKEND" "$BP/cxbottle.conf"

# Check memory pressure

sysctl vm.swapusage
memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### 7.4 Debug Channels

Use `--debugmsg` with Wine channels:
- `+seh` — exception handling
- `+loaddll` — module loading
- `+process` — process creation
- `+ntoskrnl` — kernel driver calls
- `+relay` — API call tracing (heavy)
- `+timestamp,+pid,+tid` — add timestamps and IDs

---

## 8. Build and Release Processes

### 8.1 Building the Patched Wine

```bash

# One-shot: deps → fetch → apply → configure → build (~20-60 min)

./scripts/build-wine.sh all

# Step by step

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### 8.2 Swapping into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual

# 1. Copy CrossOver (must be 26.3)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/
