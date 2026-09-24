# Endfield_FineWine — Development Guide

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards & Guidelines](#coding-standards--guidelines)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#ci-cd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging & Troubleshooting](#debugging--troubleshooting)
8. [Build & Release Processes](#build--release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## 1. Development Environment Setup

### Prerequisites

| Component | Version | Notes |
|-----------|---------|-------|
| **macOS** | 15 (Sequoia) or 26.5 | Minimum: 15.0; Recommended: 27.0 (Sequoo) |
| **Apple Silicon** | M1/M2/M3 (or later) | Required for x86_64 Wine under Rosetta 2 |
| **CrossOver** | 26.2.0 (or 27 Preview) | Must be the official CodeWeavers build |
| **Homebrew** | Latest stable | `brew install homebrew` |
| **GwenReader** | Latest | For reading Gryphlink logs |
| **Gritter** | Latest | For Gryphlink launcher management |

### Step-by-Step Setup

```bash

# 1. Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/homebrew/install/script.sh)"
brew update

# 2. Install Core Dependencies

brew install \
    bison \
    flex \
    gnu \
    libffi \
    zlib \
    pkg-config \
    cmake \
    meson \
    ninja \
    clang \
    llvm

# 3. Install CrossOver

brew install codeweavers-crossover  # Official package

# 4. Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 5. Install GwenReader (for log analysis)

brew install gwenreader

# 6. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 7. Verify build prerequisites

# CrossOver must be running (wine64, wine32on64, win32on64)

# All Wine packages must be up to date

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine -v
```bash

### Environment Variables

Set these in your shell profile for consistency:

```bash
export CROSOVER_APP=/Applications/CrossOver.app/Contents/SharedSupport/CrossOver
export CROSOVER_BOTTLE_NAME="Endfield_FineWine"
export CROSOVER_BUILD_DIR="$HOME/Endfield_FineWine/build"
export WINE_CONFIG_DIR="$HOME/Endfield_FineWine/scripts/wine_config"
```bash

---

## 2. Coding Standards & Guidelines

### Licensing

| Component | License | Compliance |
|-----------|----------|------------|
| **Patches** | LGPL-2.1 | Must preserve LGPL-2.1 terms; no proprietary extensions |
| **Scripts** | MIT | Standard permissive license |
| **Documentation** | MIT | Same as scripts |
| **Grayway/Gryphlink** | Proprietary | Internal usage only |

### Code Style

- **Language**: C, C++, Python (scripts), Markdown (docs)
- **Formatting**: Google C++ style (for C++) and Google Python style (for scripts)
- **Comments**: Every function must have a docstring explaining purpose, parameters, and return values
- **Type Safety**: All public APIs must be explicit about return types; avoid implicit conversions
- **Error Handling**: Every potential error path must be documented; use `throw`/`return` consistently

### Wine Module Patching Rules

When modifying Wine modules within the `patches/` directory:

1. **Preserve existing functionality** — your patch must not break the original behavior
2. **Keep backward compatibility** — changes should be additive or defensive
3. **Document every change** in `patches/README.md` with:
  - Original function signature
  - Modified behavior
  - Test cases (if any)
  - License compliance statement

### Build Configuration

All builds must use the following configuration:

```yaml

# build_config.yaml (generated from scripts/build-wine.sh)

build_type: "cross-compilation"  # macOS x86_64 → ARM via Rosetta
target_arch: "x86_64"             # Wine runs as x86_64 under Rosetta 2
wine_prefix: "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver"
wine_root: "$CROSOVER_BOOTROOT"
modules_to_modify:
  - "dlls/ntdll/unix/signal_x86_64.c"  # Int3 dispatcher spoof
  - "dlls/ntdll/unix/sync.c"           # NtDelayExecution QPC
  - "dlls/ntoskrnl.exe/ntoskrnl.c"      # Em-backports
  - "dlls/kernel32/module.c"            # KiUser*Dispatcher spoof
```text

---

## 3. Project Structure & Architecture

```yaml
Endfield_FineWine/
├── README.md
├── LICENSE (MIT)
├── CONTRIBUTING.md
├── .github/
│   ├── workflows/
│   │   ├── build-all.yml          # Daily build for all variants
│   │   ├── nightly.yml            # Nightly on macOS + Linux
│   │   └── wiki-generator.yml      # Wiki generation
│   └── actions/
│       ├── build-all.yml
│       ├── nightly.yml
│       └── wiki-generator.yml
├── scripts/
│   ├── build-wine.sh              # Main build orchestration
│   ├── swap-into-crossover.sh      # Wine → CrossOver swap
│   ├── launch-endfield.sh         # Game launch automation
│   ├── capture-failure.sh         # Log capture utility
│   └── create-bottle.sh           # Bottle creation & metadata
├── patches/
│   ├── stage1-macos/              # Mac-specific protections (EndfieldBase.dll)
│   │   ├── misc/                  # Signal handling, KiUser*Dispatcher
│   │   ├── dlls/                  # ntoskrnl em-backports
│   │   └── dlls/                  # Additional kernel fixes
│   ├── stage2-dwproton/           # DW-Proton migration patches
│   │   ├── misc/                  # Em-backports, QPC delays
│   │   ├── ntoskrnl/              # ntoskrnl em-backports
│   │   └── dll/                    # Runtime fixes
│   └── README.md                  # Patch inventory
├── GPTK/                            # Optional graphics backend
│   ├── redist/lib/external/       # D3DMetal, DXMT, MoltenVK
│   └── gptk4/                     # Future D3D4 support
├── Gryphlink/                     # Launcher application
│   ├── Gryphlink.app
│   └── Gryphlink.exe
├── bottles/                        # CrossOver bottle definitions
│   └── Endfield_FineWine/
│       ├── cxbottle.conf
│       ├── CX_PROPAGATE.json
│       └── ...
├── docs/                           # Technical documentation
│   ├── architecture.md
│   ├── api.md
│   └── troubleshooting.md
└── tests/                          # Integration tests (optional)
    └── unit/
```json

### Key Architectural Components

| Component | Responsibility | Location |
|-----------|----------------|----------|
| **CrossOver Wine** | x86_64 Wine under Rosetta 2 | `bin/` |
| **Win32on64 Layer** | 32-bit guest emulation | `lib64/wine/` |
| **Protector Handler** | EndfieldBase.dll exception management | `patches/stage1-macos/` |
| **ACE Integration** | Anti-Cheat Expert communication | `patches/stage2-dwproton/` |
| **Graphics Backend** | D3DMetal/DXMT/DXVK/MoltenVK | `GPTK/` |
| **Bottle Definition** | Package metadata & launch configuration | `bottles/` |

---

## 4. Testing Procedures

### Unit Tests

The project currently lacks formal unit test infrastructure. The following **formal testing** approach is recommended:

```python

# tests/test_endfield_base.py (example)

import pytest
from unittest.mock import Mock, MagicMock

class TestEndfieldBaseProtector:
    def test_protector_initializes(self):
        """Protector must be initialized before any game process."""
        assert EndfieldBaseProtector.instance.is_initialized()
    
    def test_protector_detects_missing_exports(self):
        """Protector should detect missing ntoskrnl exports."""
        protector = EndfieldBaseProtector()

# Simulate missing msimg32.dll.AlphaBlend

        assert protector.has_missing_exports(msimg32_alpha_blend=True)
```text

**Current State**: No formal test suite exists. All testing is achieved through:

1. **Log Capture** — `scripts/capture-failure.sh` captures `wine.log` and `CX_LOG`
2. **Manual Verification** — Visual inspection of `Player.log` and `wine.log`
3. **Regression Checks** — Compare new build outputs against known-good baselines

### Smoke Tests

```bash

# Basic sanity check: Can we launch the game?

./scripts/launch-endfield.sh

# Verify the bottle is properly configured

xcrun -v  # Should show version >= 26.2.0

# Verify code signing (post-build)

codesign --verify --deep --sign - CrossOver_Endfield_Patch.app
```javascript

### Test Matrix

| Test Type | Scope | Frequency |
|-----------|-------|-----------|
| **Smoke** | Launch game, verify login screen | Daily |
| **Functional** | ACE handshake, anti-cheat integration | Weekly |
| **Performance** | Frame rate, memory usage | Bi-weekly |
| **Compatibility** | Different macOS versions (15→27) | Monthly |
| **Regression** | Compare against previous build hash | After each merge |

---

## 5. CI/CD Pipeline

### GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build-all.yml` | Schedule (daily) | Build all Wine variants (x86_64, arm64) |
| `nightly.yml` | Schedule (nightly) | Full CI run on macOS + Linux |
| `wiki-generator.yml` | Schedule (weekly) | Auto-generate documentation from `docs/` |
| `test-endfield.yml` | Schedule (daily) | Run smoke tests on built bottles |

#### Example: `build-all.yml`

```yaml
name: Build All Variants

on:
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight UTC
  push:
    branches: [main]

jobs:
  build-x86_64:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Dependencies
        run: |
          brew install --cask homebrew
          brew install bison flex gnu libffi cmake meson pkg-config clang llvm
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
      - name: Swap into CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
      - name: Code Sign
        run: |
          codesign --force --deep --sign - CrossOver_Endfield_Patch.app
      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: endfield-finewine-x86_64
          path: CrossOver_Endfield_Patch.app
          retention: 30 days
```python

### Pipeline Stages

1. **Dependency Check** — Verify all required packages are installed
2. **Wine Build** — Compile patched Wine from source
3. **Swap & Sign** — Replace CrossOver binaries, apply code signing
4. **Sanity Test** — Launch game briefly, verify login screen appears
5. **Artifact Publication** — Upload built bottle to GitHub Releases

---

## 6. Contribution Guidelines

### Prerequisites for Contributors

- Fork the repository
- Clone locally: `git clone https://github.com/stoicswe/Endfield_FineWine.git`
- Create a dedicated feature branch: `git checkout -b fix/protector-loop`
- Follow the [Contribution Process](CONTRIBUTING.md)

### Pull Request Checklist

- [ ] **Description** — Clear summary of the change and motivation
- [ ] **Related Issue** — Link to the issue being addressed
- [ ] **Code Changes** — Minimal, focused changes only
- [ ] **Tests** — At least one test case demonstrating the fix
- [ ] **Documentation** — Update `README.md` or `docs/` as needed
- [ ] **Code Signing** — Ensure the built bottle is code-signed
- [ ] **Review** — At least one reviewer must approve before merging

### Merge Strategy

- **Main branch** — Production-ready releases only
- **Develop branch** — Feature development
- **Hotfix branch** — Critical security fixes (requires approval from maintainer)

### Branch Naming Convention

```html
feature/<short-description>-<scope>
  example: feature/protector-loop-fix-macos
fix/<critical-issue>-<component>
  example: fix/ntdll-int3-hack-macos
refactor/<refactor-description>
  example: refactor/add-code-signing-to-build-script
```html

---

## 7. Debugging & Troubleshooting

### Common Issues

| Symptom | Likely Cause | Diagnostic Steps |
|---------|--------------|-------------------|
| Game won't launch | Protector loop (0x6CD268) | Run `scripts/capture-failure.sh`; check `Player.log` for `EXCEPTION_ACCESS_VIOLATION` |
| Black screen after launch | ACE force-quit | Check `wine.log` for `unimplemented function` entries; verify `PROTON_ENABLE_INT3_HACK=1` is set |
| Crash on startup | Missing ntoskrnl export | Use `winecfg` to view `Process Configurations`; ensure `PsGetProcessImageFileName` is present |
| Slow performance | Graphics backend misconfiguration | Verify `cxbott
