# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Prerequisites

| Component | Requirements |
|-----------|------------|
| **OS** | macOS 15 (Sequoia) or newer, Apple Silicon (M-series) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Version 26.3 specifically (licensed from CodeWeavers) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` for Apple Silicon packages |
| **Disk space** | ~5 GB for build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5–2.5 h on CI runner |

### Required Tools Installation

```bash

# Install Homebrew dependencies

brew install bison flex mingw-w64 pkg-config git make
brew install freetype gnutls molten-vk sdl2

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify architecture

file /usr/bin/wine  # Should show x86_64 under Rosetta
```bash

### Clone and Initial Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Make scripts executable

chmod +x scripts/*.sh

# Verify build environment

./scripts/environment-check.sh  # If available, or manually verify:

# - bison ≥ 3.0 (system bison is 2.3, need brew install bison)

# - mingw-w64 present

# - meson present

```text

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **VERIFIER CAUTION**: Marks where adversarial fact-checking corrected/refuted original findings
- **macOS-specific unknowns**: Explicitly called out since primary evidence is Linux/Proton
- **Numbering**: Docs numbered `00`–`09` were research phase; `10`–`14` track implementation results

### Shell Script Guidelines

```bash

# !/usr/bin/env bash

set -euo pipefail

# Error handling

trap 'error_handler "$LINENO" "$BASH_COMMAND"' ERR

error_handler() {
    echo "ERROR at line $1: $2" >&2
    exit 1
}

# Logging

log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $*" >> build.log
}

# Usage of environment variables

if [ -z "${CROSSOVER_VERSION:-}" ]; then
    log "WARN" "CROSSOVER_VERSION not set, using default 26.3"
    CROSSOVER_VERSION="26.3"
fi
```bash

### Patch File Conventions

- Follow [patches/README.md](patches/README.md) format
- Each patch has clear purpose, origin, and status
- Use git-friendly format with proper headers
- Document conflicts and rebase situations

### Swift (Patcher App) Guidelines

- Follow [patcher-app/README.md](patcher-app/README.md) conventions
- `PatchError` for clean failures with actionable messages
- Reuse existing verification patterns
- `CryptoKit.SHA256` for real hashes rather than size alone
- Never bundle CrossOver DLLs in `Resources/payload/` (licensing guardrail)

## 3. Project Structure and Architecture

### Top-Level Directory Layout

```text
Endfield_FineWine/
├── docs/                    # User guides and engineering docs
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM)
├── mod-injection/         # Modding research sub-package
├── .github/               # CI/CD workflows
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```yaml

### Key Documentation Files

| Path | Purpose |
|------|---------|
| `docs/13-working-solution.md` | ✅ Start here: two Rosetta fixes, full patch set, deploy lessons |
| `docs/04-building-crossover-wine.md` | Toolchain, dependencies, configure flags, building Wine from source |
| `docs/05-swapping-into-crossover.md` | Getting custom Wine into CrossOver.app: signing, SIP, quarantine |
| `docs/06-graphics-and-gptk.md` | GPTK4/D3DMetal/DXMT/DXVK, backend selection |
| `docs/10-milestone-1-results.md` | Real failure signature captured on stock CrossOver |
| `docs/14-ace-core-regression.md` | ACE-CORE regression analysis (Oct 2026) |
| `project-information/00-EXECUTIVE-SUMMARY.md` | Pre-work summary (superseded but historical) |
| `project-information/08-risks-unknowns-open-questions.md` | Risk register and contradictions |

### Code Structure Highlights

- **Python scripts**: `.github/scripts/generate-wiki.py`, `.github/scripts/generate-release-notes.py`, `tests/test-msync-waitall.py`
- **Wine patches**: 24 patches applied to CrossOver 26.3 Wine 11.0
- **Two-stage patch sets**:
  - `patches/stage1-macos/` - Rosetta signal fixes (NOP skip + privileged instr)
  - `patches/stage2-dwproton/` - dw-proton ACE backports (17 ntoskrnl functions)
- **Minimal Wine build**: Only 3 modules swapped (ntdll.so, kernel32.dll, ntoskrnl.exe)
- **Graphics backends**: D3DMetal, DXMT, DXVK, Vulkan (MoltenVK)

### Architecture Diagram (Summary)

```text
Endfield.exe (Unity IL2CPP, 64-bit)
    ├── VMProtect/TenProtect protector (EndfieldBase.dll) ← Stage 1 fix
    ├── ACE Anti-Cheat (ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys) ← Stage 2 fix
    └── Graphics via D3DMetal/DXMT/DXVK → Metal → Apple Silicon GPU
```bash

## 4. Testing Procedures

### Test Coverage: True (as specified)

#### Unit Tests

```bash

# Run Swift tests for Patcher app

cd patcher-app
swift test

# Example test output

# test performance: 0.001s

# Test Case '...' passed (0.001s)

```bash

#### Integration Tests

```bash

# Full end-to-end test sequence

./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh   # Deploy into CrossOver copy
./scripts/create-bottle.sh          # Create game bottle
./scripts/launch-endfield.sh        # Launch and verify

# Verify game reaches login screen

# Check: "Graphics via Apple D3DMetal" in logs

# Check: ACE anti-cheat passes (no driver-error-13)

```text

#### Performance Tests

- Reference machine: Apple M4 Pro (12-core, 24 GB), macOS 27.0
- Expected FPS: ~120 FPS on Max settings with DXMT + `-force-d3d11` + TAAU
- Thermal behavior: ~90°C under sustained play (normal for Apple Silicon)
- Memory: 8–12 GB RAM usage (DXMT path), ~16 GB (D3DMetal path)

#### Test Scripts

| Script | Purpose |
|--------|---------|
| `scripts/01-capture-failure.sh` | Capture failure logs with `WINEDEBUG` channels |
| `scripts/launch-endfield.sh` | Launch game with debug logging |
| `scripts/build-wine.sh` | Build patched Wine from source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver |
| `scripts/create-bottle.sh` | Create game bottle with settings |

### Test Channels

```bash

# Lightweight: only error channels

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With specific channels

WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh
```python

## 5. CI/CD Pipeline

### GitHub Actions Workflows

#### Build Workflow (`.github/workflows/build.yml`)

```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Rosetta 2
        run: softwareupdate --install-rosetta --agree-to-license
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config git make
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
```yaml

#### Nightly Workflow (`.github/workflows/nightly.yml`)

```yaml
name: Nightly

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - runs: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh

# Generate release notes

          ./scripts/generate-release-notes.py
```yaml

#### Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

```yaml
name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - run: |
          ./scripts/generate-wiki.py

# Commit generated wiki pages

```python

### CI/CD Best Practices

1. **Never commit built artifacts** - scripts generate on CI
2. **Test on both macOS 26.5 and 27.0** - different macOS versions may behave differently
3. **Verify code-signing** after every swap operation
4. **Capture logs** on every failure for issue reports
5. **Maintain x86_64 under Rosetta 2** - the int3 hack `#ifdef __x86_64__` requires this

### Release Process

1. Build patched Wine with `./scripts/build-wine.sh all`
2. Deploy with `./scripts/swap-into-crossover.sh`
3. Create bottle with `./scripts/create-bottle.sh`
4. Launch and verify game reaches login screen
5. Generate release notes with `./scripts/generate-release-notes.py`
6. Update wiki with `./scripts/generate-wiki.py`
7. Tag release: `git tag v1.2.3 && git push origin v1.2.3`

## 6. Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a branch from `main`
2. **Read the risk register** in `project-information/08-risks-unknowns-open-questions.md`
3. **Check existing issues** before starting new work
4. **Follow the contribution roadmap** - milestones are gates

### Development Workflow

```bash

# 1. Create feature branch

git checkout -b feature/xxx

# 2. Make changes following coding standards

# 3. Run tests

./scripts/test-changes.sh  # If available, or manual verification

# 4. Commit with descriptive message

git commit -m "feat: add support for XXX

See: #123"

# 5. Push and create Pull Request

git push origin feature/xxx

# Open PR against main branch

```text

### PR Requirements

- [ ] Code follows project coding standards
- [ ] Tests pass (unit + integration)
- [ ] Documentation updated if needed
- [ ] No existing issue duplicates the work
- [ ] Risk register reviewed
- [ ] Code-review comments addressed

### Code of Conduct

- Be respectful and constructive
- Assume good faith in discussions
- Focus on the technical problem, not personal attacks
- Reference relevant documentation and issues

## 7. Debugging and Troubleshooting

### Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Run `./scripts/swap-into-crossover.sh` which re-seals the bundle |
| **"White/blank screen after game update"** | Renderer reset to Vulkan/DX12 | Re-select DirectX 11 in launcher or use `-force-d3d11` |
| **ACE "driver error 13"** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths and launch patched app, not stock CrossOver |
| **Launcher crashes immediately** | QtWebEngine renderer failure | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **Game runs but ACE reports STOPPED** | ACE-CORE watchdog timeout | See `docs/14-ace-core-regression.md` §13.9 - harmless for gameplay |
| **Black screen on later launches** | Registry data corruption | Delete `HKCU\\Software\\Gryphline\\Endfield` via CrossOver → Run Command → regedit |
| **High Resolution Mode white screen** | Quadruples pixel count | Leave High Resolution Mode off (known issue #2) |

### Debug Logging

```bash

# Full CrossOver log (heavy, captures everything)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight: only errors

DEBUG=light ./scripts/launch-endfield.sh

# Specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh

# With CX_LOG for CrossOver's internal logging

CX_LOG="$HOME/endfield-debug/cxlog.txt" ./scripts/launch-endfield.sh
```bash

### Log Analysis

Key log patterns to watch:

```text
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0  # ACE-CORE bug check
err:winediag:wined3d_adapter_create          # DX11 device creation failure
warn:module:start_main_thread error loading cxcompatdb.so  # rpath issue
set_graphics_backend using d3dmetal as the graphics backend  # backend active
Proxy loading active, Forcing load_library_redirect=0  # mod chain active
```bash

### Capture Failure Script

```bash
./scripts/01-capture-failure.sh

# Produces output in ~/endfield-debug/<timestamp>/

# Includes: cxlog.txt, inventory.txt, macos-log.txt

```bash

## 8. Build and Release Processes

### Build Process

```bash

# Step 1: Build dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...

# Step 2: Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch      # Download ~142 MB source, git-init it

# Step 3: Apply
