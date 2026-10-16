# Endfield_FineWine — Development Documentation

## 1. Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|--------------|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Dependencies** | `bison` (≥3.0, must be first on PATH), `mingw-w64`, `meson`, `pkg-config`, `flex`, `git`, `make`, `pkg-config` |

### Build Environment

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Set up PATH for x86_64 build under Rosetta

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Repository Structure

```text
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/deploy/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftUI)
├── .github/               # CI/CD workflows
├── LICENSE                # MIT for scripts/docs, LGPL for patches
└── README.md              # Quick-start overview
```text

## 2. Coding Standards and Guidelines

### Patch Format

All Wine patches follow the standard `git diff` format and must:

1. Apply cleanly against CrossOver 26.3 Wine 11.0 source
2. Include proper commit messages following the format:
```javascript
   <type>: <short description>
   
   <optional body>
   
   <footer(s) for issues, etc.>
```javascript
3. Use one of these types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
4. Must not break existing functionality

### Shell Script Guidelines

- Scripts in `scripts/` must be executable (`chmod +x`)
- Use `#!/usr/bin/env bash` shebang
- Follow shellcheck best practices
- All environment variables must have defaults documented
- Error handling: exit on failure with meaningful messages

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example: build-wine.sh deps

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
```python

### Documentation Conventions

- All claims tagged inline as `[confidence: high/medium/low]`
- `⚠️ VERIFIER CAUTION` marks adversarial fact-check corrections
- `macOS-specific unknowns` explicitly called out
- Code blocks use language-specific syntax highlighting
- Mermaid diagrams for architecture visualization

## 3. Project Structure and Architecture

### High-Level Architecture

```bash
Arknights: Endfield (Unity IL2CPP, 64-bit)
    │
    ├── VMProtect/TenProtect "tpshell" protector (EndfieldBase.dll)
    │   └─ Fixed by: Rosetta 2 signal handling fixes
    │
    ├── ACE Anti-Cheat Expert
    │   ├── User-mode: ACE-Base64.dll, ACE-Service64.exe
    │   └─ Kernel driver: ACE-BASE.sys → ACE-CORE*.sys
    │   └─ Fixed by: dw-proton patches (ntoskrnl backports, int3 spoof)
    │
    └── Graphics pipeline
        ├── DXMT (D3D11 → Metal) — recommended
        ├── D3DMetal (GPTK) — optional upgrade
        └── DXVK + MoltenVK — experimental
```python

### Key Technical Components

| Component | Purpose | Location |
|-----------|---------|----------|
| `ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing | `patches/stage1-macos/` |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof | `patches/stage2-dwproton/` |
| `ntoskrnl.exe` | 17 kernel backports for ACE | `patches/stage2-dwproton/` |
| `signal_x86_64.c` | Two Rosetta bug fixes | `dlls/ntdll/unix/signal_x86_64.c` |
| `cxbottle.conf` | Bottle configuration (backend, DLSS, MSync) | Bottle config file |
| `d3dx.ini` | EFMI mod configuration | EFMI folder |

### Patch Set Overview

**Stage 1 — Protector Fix** (8 files, ~394 lines):
- `dlls/ntdll/unix/signal_x86_64.c` — Two Rosetta 2 bug fixes
  1. `0F 1F` NOP decode and skip
  2. `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` delivery

**Stage 2 — ACE Fix** (dw-proton patches):
- 17 `ntoskrnl.exe` kernel backports
- `KiUser*Dispatcher` int3 spoof
- `NtDelayExecution` QPC timing reimplementation

### Architecture Diagrams

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

## 4. Testing Procedures

### Test Coverage

The project has `Has Tests: True` with the following test structure:

```text
tests/
├── test-msync-waitall.py    # MSync waitall test
└── .github/scripts/         # Script-based tests
```text

### Test Scripts

| Script | Purpose |
|--------|---------|
| `scripts/01-capture-failure.sh` | Capture failure logs with debug channels |
| `scripts/launch-endfield.sh` | Launch Endfield with proper graphics args |
| `scripts/build-wine.sh` | Build patched Wine from source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver |
| `scripts/create-bottle.sh` | Create game bottle with settings |

### Running Tests

```bash

# Capture failure log for debugging

./scripts/01-capture-failure.sh

# Launch Endfield with debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Build Wine from source

./scripts/build-wine.sh all
```bash

### Test Commands

```bash

# Verify build

./scripts/build-wine.sh deps        # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine under Rosetta
./scripts/build-wine.sh build      # make -j (build Wine)
```python

## 5. CI/CD Pipeline

### Workflows

The project has three GitHub Actions workflows:

1. **build.yml** — Build patched Wine from source
2. **nightly.yml** — Nightly builds and testing
3. **update-wiki.yml** — Generate wiki documentation

### CI Configuration

```yaml

# .github/workflows/build.yml (excerpt)

name: Build Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          ./scripts/swap-into-crossover.sh
```text

### Nightly Builds

Nightly workflows automatically:
- Build the latest patched Wine
- Deploy to CrossOver copy
- Run basic launch tests
- Generate updated wiki documentation

### Release Process

1. Tag release in repository
2. CI triggers build and test suite
3. Artifacts uploaded:
  - Patched Wine build
  - Deployed CrossOver app
  - Documentation site
4. Release notes generated from changelog

## 6. Contribution Guidelines

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Make changes** following coding standards
4. **Run tests** to ensure nothing breaks
5. **Commit with clear messages**
6. **Push to your fork**
7. **Open a Pull Request**

### Development Workflow

```bash

# 1. Set up fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Create feature branch

git checkout -b feature/some-improvement

# 3. Make changes (patches, scripts, docs)

# Follow conventions in existing code

# 4. Test changes

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# 5. Commit and push

git commit -m "feat: some improvement"
git push origin feature/some-improvement

# 6. Open PR

# Follow PR template in .github/

```text

### PR Requirements

- All new patches must have test coverage
- Documentation updates for user-visible changes
- No breaking changes without migration guide
- Squash commits before merge
- Address all review comments

### Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project's ethical guidelines (no anti-cheat circumvention, no DRM bypass)

## 7. Debugging and Troubleshooting Tips

### Common Failures and Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` |
| **"ACE "driver error 13""** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths, launch patched app |
| **Launcher crashes immediately** | Chromium/QtWebEngine renderer issue | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **White/blank screen after update** | Renderer reset to Vulkan/DX12 | Set to DirectX 11 via `-force-d3d11` |
| **Black screen on later launches** | Registry data corruption | Delete `HKCU\\Software\\Gryphline\\Endfield` via regedit |
| **Game runs but ACE reports STOPPED** | ACE-CORE watchdog timeout | Harmless for gameplay; user-mode ACE stays connected |

### Debug Logging

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Capturing Failure Logs

```bash

# Using the capture script

./scripts/01-capture-failure.sh

# Manual capture with CX_LOG

CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+loaddll,+seh" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    > ~/endfield-debug/$(date +%s)/output.log 2>&1
```bash

### Performance Monitoring

```bash

# Check swap usage

sysctl vm.swapusage

# Monitor memory pressure

memory_pressure | tail -1

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## 8. Build and Release Processes

### Build Process

```bash

# Full build from scratch

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Step 1: Install dependencies

./scripts/build-wine.sh deps

# Step 2: Fetch CrossOver source

./scripts/build-wine.sh fetch

# Step 3: Apply patches

./scripts/build-wine.sh apply

# Step 4: Configure build

./scripts/build-wine.sh configure  # under `arch -x86_64`

# Step 5: Build Wine

./scripts/build-wine.sh build      # make -j (10+ min on M4)

# Step 6: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 7: Create bottle

./scripts/create-bottle.sh

# Step 8: Launch game

open /Applications/CrossOver_Endfield_Patch.app
```text

### Release Checklist

- [ ] All patches apply cleanly
- [ ] Build completes successfully
-
