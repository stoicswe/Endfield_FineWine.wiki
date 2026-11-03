# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Hardware Requirements

- **Apple Silicon Mac** (M1/M2/M3/M4 series) - Intel not supported
- **macOS 15 (Sequoia) or newer** - tested on macOS 27.0 / 26.5
- **24 GB RAM recommended** - 16 GB machines playable with memory constraints
- **Active cooling required** - MacBook Air not supported (thermal throttling)

### 1.2 Software Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core build dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Additional dependencies (verify versions)

# bison ≥ 3.0 (system bison is 2.3, must be upgraded)

```bash

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Key directories

├── docs/                    # Documentation (this file)
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/swap/bottle/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
└── build/                 # Build artifacts
```text

### 1.4 Initial Setup Checklist

- [ ] Install Rosetta 2
- [ ] Install Xcode CLT
- [ ] Install Homebrew dependencies
- [ ] Clone repository and fork
- [ ] Verify CrossOver 26.3 installed (licensed from CodeWeavers)
- [ ] Download Apple GPTK4 if desired (optional, for D3DMetal 4 upgrade)

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims
- **VERIFIER CAUTION** markers for adversarial fact-check corrections
- **macOS-specific unknowns** called out explicitly
- All primary evidence from Linux/Proton; macOS behavior inferred

### 2.2 Documentation Style

- **Numbered docs** `00`–`09` written during research phase
- **Implementation docs** `10`–`14` track results
- **User guides** (`installation.md`, `graphics-performance.md`, etc.)
- **Reference** docs (`references.md`, `project-information/README.md`)

### 2.3 Code Documentation Standards

```markdown

## Confidence Levels

- `[confidence: high]` - Verified against primary sources
- `[confidence: medium]` - Plausible but not fully verified
- `[confidence: low]` - Inference or unverified claim

## VERIFIER CAUTION

Marks places where adversarial fact-check downgraded/corrected/refuted original findings.
Do not skip these — several are load-bearing.
```yaml

### 2.4 Naming Conventions

- Scripts: `snake_case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Documentation: `kebab-case` filenames, `SCREAMING_SNAKE_CASE` for major sections
- Patches: `0001-description.patch` format with sequential numbering
- Config variables: `UPPER_SNAKE_CASE` (e.g., `CX_GRAPHICS_BACKEND`)

### 2.5 Commenting Standards

- All non-obvious code decisions documented
- Cross-references to related docs using `§` references (e.g., `[02 §1](02-dwproton-ace-patches.md)`)
- Historical notes marked as `[historical]` when superseded
- Risk assessments tagged with `[risk: #N]` format

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```bash
Arknights: Endfield (Unity IL2CPP, 64-bit Windows binary)
      │
      ▼
EndfieldBase.dll (VMProtect/TenProtect "tpshell" protector)
      │
      ▼
ACE Anti-Cheat (ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys driver)
      │
      ▼
Graphics Pipeline (DX11 → D3DMetal/DXMT → Metal)
      │
      ▼
Apple Silicon GPU (Metal 3/4)
```python

### 3.2 Core Components

#### 3.2.1 Rosetta 2 Signal Fixes (Stage 1)

- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Purpose**: Fix two Rosetta 2 bugs:
  1. Multi-byte `0F 1F` NOP exception loops (VMProtect)
  2. Privileged `mov cr3` opcode classification
- **Impact**: Enables VMProtect protector to run, ACE to load

#### 3.2.2 dw-proton Anti-Cheat Port (Stage 2)

- **Files**: `dlls/ntoskrnl.exe/`, `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c`
- **Purpose**: Port Linux ACE patches to CrossOver Wine:
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof
  - `NtDelayExecution` QPC timing reimplementation
- **Status**: Required after Stage 1 clears

#### 3.2.3 Surgical Module Swap

- **3 modules swapped into CrossOver**:
  1. `ntdll.so` - Rosetta fixes + QPC timing
  2. `kernel32.dll` - int3 dispatcher spoof
  3. `ntoskrnl.exe` - 17 em-backports
- **RPATH**: `@loader_path/../../../lib64` baked into `ntdll.so` for cxcompatdb

#### 3.2.4 Graphics Backends

| Backend | Flag | Notes |
|---------|------|-------|
| **DXMT** | `-force-d3d11` | Recommended. Thinner translation layer |
| **D3DMetal** | `-force-metal` | Works but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | Heavy shader compilation stutter |
| **Vulkan** | `GFXARGS=-force-vulkan` | Through patched MoltenVK |

### 3.3 Dependency Graph

```python
M0 inventory → M1 real failure ⭐ → M2 free spoofs → M3 linux bisect
      │                                   │
      └────── M4 pipeline proof ──────────┘
                │
                └──── M6 port patches ⭐ → M7 graphics/timing
```python

## 4. Testing Procedures

### 4.1 Test Coverage

- **Has Tests**: True
- **Test Types**:
  - Unit tests for build scripts
  - Integration tests for module swapping
  - End-to-end launch verification
  - Performance benchmarking
  - Anti-cheat initialization validation

### 4.2 Test Scripts

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Launch Endfield (unsupported direct path)

./scripts/launch-endfield.sh

# Debug logging with channels

DEBUG=1 ./scripts/launch-endfield.sh

# MSync toggle test

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Metal HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```text

### 4.3 Test Environments

| Environment | Purpose |
|-------------|---------|
| **Reference Mac (M4 Pro, 24 GB)** | Full performance validation |
| **M3 / macOS 26.5** | Compatibility verification |
| **Base M4 with 16 GB** | Memory-constrained testing |
| **CI runners (3-vCPU)** | Automated build testing |

### 4.4 Failure Capture

```bash

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"

# Lightweight error capture

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```python

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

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
      - uses: actions/checkout@v3
      - name: Setup dependencies
        run: ./scripts/setup-deps.sh
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
      - name: Deploy to CrossOver
        run: ./scripts/swap-into-crossover.sh
      - name: Verify bundle
        run: codesign --verify --deep --strict CrossOver_Endfield_Patch.app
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
      - Build latest release
      - Generate wiki documentation
      - Announce Discord release
      - Post to Bluesky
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
      - Run generate-wiki.py script
      - Publish to GitHub Pages
      - Verify links and formatting
```html

### 5.4 CI Artifacts

- `build/*.log` - Full logs for each build step
- `build/wine-build64/` - Compiled Wine binaries
- `CrossOver_Endfield_Patch.app` - Deployed patched app
- `endfield-debug/<ts>/` - Debug capture directories

### 5.5 Local CI Equivalent

```bash

# Run full build pipeline locally

./scripts/build-wine.sh all                    # Build Wine
./scripts/swap-into-crossover.sh             # Deploy to CX
./scripts/create-bottle.sh                   # Create bottle
./scripts/launch-endfield.sh                 # Test launch
```text

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository** and create a feature branch
2. **Run the full test suite** to ensure baseline passes
3. **Implement changes** following coding standards
4. **Add or update documentation** as needed
5. **Submit a Pull Request** with clear description

### 6.2 Pull Request Requirements

- [ ] All new/modified scripts tested
- [ ] Documentation updated to reflect changes
- [ ] No regression in existing functionality
- [ ] Commit messages follow conventional format
- [ ] Linked to relevant issue(s)
- [ ] Base CrossOver 26.3 verified working

### 6.3 Branch Naming Conventions

```python
feature/rosetta-nop-skip          # Stage 1 fix
fix/ace-core-0x65636157         # Stage 2 fix
docs/update-performance-metrics   # Documentation only
refactor/swap-pipeline            # Pipeline improvements
```python

### 6.4 Commit Message Format

```python
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Types: feat, fix, docs, style, refactor, test, chore
Scope: wine, patches, scripts, docs, build
```css

### 6.5 Code of Conduct

- Be respectful and inclusive
- Assume good faith
- Focus on technical discussion
- No harassment or discrimination
- Follow repository's ethical guidelines (no DRM circumvention, no in-game advantage)

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues and Solutions

#### 7.1.1 "CrossOver_Endfield_Patch is damaged"

```bash

# Fix: Re-seal the bundle

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```bash

#### 7.1.2 White/Blank Screen After Game Update

```bash

# Fix: Force DirectX 11

# Use launcher's "Launch with DirectX 11" dropdown

# Or launch with -force-d3d11 flag

# Do NOT overwrite D3D DLLs with apple_gptk copies (error 1114)

```bash

#### 7.1.3 Black Window on Direct Launch

```bash

# Fix: Use Gryphline launcher instead of direct Endfield.exe

# Direct launch not supported on recent builds

# Or use: scripts/launch-endfield.sh (handles wineserver cleanup)

```bash

#### 7.1.4 ACE "driver error 13"

```bash

# Fix: Verify patched modules loaded

# Check all 3 modules: ntdll.so, kernel32.dll, ntoskrnl.exe

# Ensure launched from patched CrossOver app, not stock

```bash

#### 7.1.5 Launcher QtWebEngine Crash

```bash

# Workaround: Use direct wine path, not GUI Start button

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or: scripts/launch-endfield.sh (handles cleanup)

```bash

### 7.2 Diagnostic Commands

```bash

# System information

sysctl vm.swapusage                           # Swap usage
memory_pressure | tail -1                     # Free memory %
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'  # GPU stats
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"  # Per-thread CPU

# Wine debugging

CX_DEBUGMSG="+process,+module,+loaddll,+seh" ./scripts/launch-endfield.sh
WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh

# Performance monitoring

top -l 1 -o mem -n 10 -stats command,mem
iostat -xz 1 5
```bash

### 7.3 Log Analysis

- **CX_LOG** replaces `W
