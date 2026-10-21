# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 System Requirements

| Component | Requirement |
|-----------|-------------|
| **Hardware** | Apple Silicon Mac (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer recommended; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~10 min on 10-core M4; 1.5–2.5 h on 3-vCPU CI runner |

### 1.2 Required Tools

```bash

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install)"

# Essential build dependencies

brew install bison flex mingw-w64 pkg-config git make

# Additional dependencies (from project)

brew install freetype gnutls molten-vk sdl2
```bash

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify structure

tree -L 3
```html

Expected structure:
```text
Endfield_FineWine/
├── docs/              # Comprehensive documentation
├── patches/           # Wine patches (LGPL-2.1-or-later)
├── scripts/           # Build/deploy/launch scripts
├── patcher-app/       # FineWine Patcher.app (SwiftUI)
├── tests/             # Test suite
├── LICENSE
└── README.md
```bash

### 1.4 Environment Verification

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Rosetta 2

sysctl -n machdep.cpu.brand_string

# Check macOS version

sw_vers -productVersion
```text

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **VERIFIER CAUTION**: Marks where adversarial fact-check downgraded/corrected findings
- **macOS-specific unknowns**: Explicitly called out (primary evidence from Linux/Proton)
- **Numbering**: Docs numbered `00`–`09` (research phase); `10`–`14` (implementation results)

### 2.2 Shell Script Guidelines

```bash

# !/usr/bin/env bash

set -euo pipefail

# Error handling

trap 'echo "Error on line $LINENO"; exit 1' ERR

# Logging

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
}

# Example usage

log "Building Wine from source"
```python

### 2.3 Documentation Conventions

- **Code blocks**: Inline `code` and fenced ``` blocks
- **Mermaid diagrams**: For architecture flows
- **Tables**: For specifications and comparisons
- **Callout boxes**: `> [!IMPORTANT]`, `> [!WARNING]`, `> [!NOTE]`
- **Confidence**: `[confidence: high/medium/low]` inline

### 2.4 Patch Documentation Style

```python

## Patch Name

**Author**: Name  
**Origin**: upstream/dwproton/this-repo  
**Purpose**: What it fixes  
**Arch**: x86_64/portable  
**Status**: applied/pending  
```bash

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect (tpshell)"]
    Armor -->|0F 1F NOP skip| RosettaFix1["Rosetta Fix 1: NOP decoding"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged| RosettaFix2["Rosetta Fix 2: Priv instr delivery"]
    ACE -->|KiUser*Dispatcher spoof| Spoof["kernel32.dll int3 stub"]
    ACE -->|NtDelayExecution QPC| QPC["ntdll.so timing fixes"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11→Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

### 3.2 Core Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |
| `MoltenVK` | `patches/moltenvk` | Vulkan→Metal layer (patched) |
| `D3DMetal` | CrossOver bundled | DirectX→Metal translation |

### 3.3 Patch Set Overview

```text
Applied to CrossOver 26.3's Wine 11.0 (build/wine-src):

1. dlls/ntdll/unix/signal_x86_64.c  - NEW: 0F 1F NOP-skip + privileged instr fix
2. dlls/kernel32/module.c           - dw-proton: int3-stub KiUser*Dispatcher spoof
3. dlls/ntdll/unix/sync.c           - dw-proton: NtDelayExecution via QPC
4. dlls/ntoskrnl.exe/{ntoskrnl.c,.spec} - dw-proton: 17 ntoskrnl em-backports
5. dlls/win32u/vulkan.c             - build fix: SONAME_LIBVULKAN fallback
```text

### 3.4 Module Swap Architecture

Instead of replacing entire CrossOver, we build minimal 64-bit Wine and swap **only three modules**:

| Module | CrossOver Location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 NT kernel emulations |

All other libraries remain stock CodeWeavers binaries.

### 3.5 RPATH Dependency

```bash

# Critical: ntdll.so needs CrossOver's lib64 rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```text

Without this, `cxcompatdb.so` silently fails, falling back to wined3d and producing error `80004005`.

## 4. Testing Procedures

### 4.1 Test Suite

The project has **True** tests - see `tests/` directory:

```bash

# Run tests

cd Endfield_FineWine
make test          # or: ./run-tests.sh
```text

### 4.2 Test Coverage

| Test File | Purpose |
|-----------|---------|
| `tests/test-msync-waitall.py` | MSync waitall behavior validation |
| `tests/` other files | Unit tests for scripts |

### 4.3 Manual Testing Checklist

```bash

# Post-build verification

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Install game via Gryphline launcher

./scripts/launch-endfield.sh

# Expected outcomes:

✅ Game reaches login screen
✅ No ACE driver-error-13
✅ Graphics render via D3DMetal/DXMT
✅ Performance within expected FPS ranges
```bash

### 4.4 Debug Logging

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children -- ~/Downloads/GRYPHLINK_*.exe
```python

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project has CI/CD configured:

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Rosetta 2
        run: softwareupdate --install-rosetta --agree-to-license
      - name: Install dependencies
        run: brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Swap into CrossOver
        run: ./scripts/swap-into-crossover.sh
```yaml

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
      - Build and test latest changes
      - Generate wiki documentation
      - Upload artifacts
```yaml

### 5.2 Wiki Documentation Generation

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - Generate wiki from docs/
      - Commit to gh-pages branch
```text

### 5.3 CI/CD Checklist

- [ ] Build succeeds on `macos-latest`
- [ ] All scripts execute without errors
- [ ] CrossOver app verifies (`codesign --verify --deep --strict`)
- [ ] Bottle creation succeeds
- [ ] Basic launch test (may require hardware)
- [ ] Wiki documentation updates

## 6. Contribution Guidelines

### 6.1 Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Follow coding standards (Section 2)
4. Run existing tests: `make test`
5. Commit with descriptive messages

### 6.2 Pull Request Process

```bash

# 1. Update documentation if needed

# 2. Ensure all tests pass

# 3. Rebase onto main if needed

# 4. Submit PR with clear description

# PR template should include:

# - What problem this solves

# - What changes were made

# - How testing was verified

# - Any relevant screenshots/logs

```text

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project's ethical guidelines (no anti-cheat circumvention, own the game, etc.)

### 6.4 Ethical Guidelines (from README)

- Own the game; this is compatibility work (same category as Valve's Proton)
- No in-game advantage, no modified game logic, no DRM circumvention
- Running in unsupported configuration may violate ToS; risk is user's
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"CrossOver.app is version X, expected 26.3"` | Swap needs matching Wine ABI | Install CrossOver 26.3 |
| `"CrossOver_Endfield_Patch is damaged"` | Broken signature seal | Re-run `swap-into-crossover.sh` which re-seals |
| ACE "driver error 13" | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths, launched patched app |
| Bottle opens stock CrossOver | Launchers baked with stock bundle ID | Delete stock launchers, recreate from patched app |
| ACE "driver error 13" returns | Module swap paths incorrect | Check `scripts/swap-into-crossover.sh` output |
| Game crashes after update | Renderer reset to DX12 | Re-select DirectX 11 in launcher |
| White/blank screen | DX12 under CrossOver | Use `-force-d3d11` or Vulkan path |
| Launcher crashes immediately | QtWebEngine renderer failure | Use direct `wine --cx-app` path instead of GUI Start |

### 7.2 Capture Failure Logs

```bash

# Using the provided script

./scripts/01-capture-failure.sh

# Manual capture

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+loaddll,+seh" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    > "$CX_LOG" 2>&1

# View key sections

grep -E "err:|warn:|fixme:" "$CX_LOG" | head -100
```bash

### 7.3 Performance Diagnostics

```bash

# System swap usage

sysctl vm.swapusage

# Memory pressure

memory_pressure | tail -1

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Sample call stacks

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

## 8. Build and Release Processes

### 8.1 Build Process

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### 8.2 Deployment Process

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (auditable)

# 1. Copy CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/
