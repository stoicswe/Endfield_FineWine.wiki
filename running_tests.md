# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **OS** | macOS 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Hardware** | Apple Silicon (M-series) | M1/M2/M3/M4, 16 GB+ recommended |
| **Xcode** | CLT installed (`xcode-select --install`) | Required for build tools |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | `brew.sh` |
| **Rosetta 2** | Installed & active | `softwareupdate --install-rosetta --agree-to-license` |
| **Git** | Installed | For cloning repository |

### 1.2 Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Install Homebrew dependencies

brew install bison mingw-w64 pkg-config flex
brew install freetype gnutls molten-vk sdl2

# Verify environment

which bison        # Must be ≥ 3.0 (not /usr/bin/bison)
which clang        # Apple/clang or Homebrew clang
which meson
```bash

### 1.3 Build Environment Configuration

```bash

# Set up PATH for build tools

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"

# Configure compiler for 64-bit Wine build

export CC="$(brew --prefix cx-llvm)/bin/clang"  # or system clang
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"

# Deployment target

export MACOSX_DEPLOYMENT_TARGET=10.14  # Avoids linker errors
```bash

## 2. Coding Standards and Guidelines

### 2.1 General Principles

- **Confidence tags**: All inline claims tagged as `[confidence: high/medium/low]`
- **VERIFIER CAUTION**: Mark places where adversarial fact-checking corrected original findings
- **macOS unknown**: Claims where primary evidence is Linux/Proton and macOS behavior is inferred
- **Code must compile**: All patches must `git apply` cleanly and compile with `make`

### 2.2 File Naming Conventions

```text
patches/
  x64/
    stage1-macos/      # Rosetta 2 fixes
    stage2-dwproton/   # dw-proton patches
    ARM/               # ARM64 patches
  runtime/             # Runtime patches
  dxmt/                # DXMT patches
  moltenvk/            # MoltenVK patches
  kosmickrisp/         # KosmicKrisp patches

scripts/
  build-wine.sh        # Wine build script
  swap-into-crossover.sh  # Module swap script
  create-bottle.sh     # Bottle creation script
```javascript

### 2.3 Code Style

- **Indentation**: 2 spaces (no tabs)
- **Line length**: Maximum 100 characters
- **Comments**: Explain "why" not "what"
- **Function length**: Keep under 50 lines when possible
- **Naming**: `snake_case` for functions/variables, `PascalCase` for types/constants

### 2.4 Documentation Standards

- All documentation in markdown format
- Code blocks fenced with triple backticks
- Tables for structured information
- Cross-references using markdown links
- Confidence indicators inline with claims

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Engineering documentation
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
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-ace-core-regression.md
│   ├── 14-performance-on-16gb-macs.md
│   ├── 15-launcher-qtwebengine-crash.md
│   ├── 16-launcher-black-margin.md
│   ├── 17-arm-logo-freeze.md
│   ├── 18-d3dmetal-glue-mismatch.md
│   ├── 19-arm-wine-11.21.md
│   ├── 20-finewine-runtime-spike.md
│   ├── 21-metal4-and-ray-tracing.md
│   ├── 22-performance.md
│   ├── 23-behaving-like-a-mac-game.md
│   ├── 24-steam-stand-in-for-hoyoverse.md
│   ├── 25-32-bit-programs-and-installers.md
│   ├── 26-chinese-japanese-and-korean-text.md
│   ├── 27-prefixes-on-external-drives.md
│   ├── 28-moving-prefixes-and-snapshots.md
│   ├── 29-performance-analysis.md
│   ├── 30-emulator-memory-on-macos.md
│   ├── 31-direct3d-9-on-vulkan.md
│   ├── 32-mac-file-panels.md
│   ├── 33-rewritten-code-and-16k-pages.md
│   ├── 34-proton-features.md
│   ├── 35-keys-with-a-chinese-input-method.md
│   ├── 36-fixes-from-siliconium-and-macgamefix.md
│   ├── 37-kosmickrisp-and-vkd3d-proton.md
│   ├── 38-shader-compilation-overlay.md
│   ├── 39-steam-game-settings-exploration.md
│   ├── 40-sidebar-groups-and-tags.md
│   ├── 41-mac-look-for-wine-windows.md
│   ├── 42-mac-menus.md
│   ├── 43-dock-notifications-and-mac-dialogs.md
│   ├── 44-live-mac-controls.md
│   ├── 45-scrolling.md
│   ├── 46-hdr.md
│   ├── 47-mac-folder-privacy.md
│   └── references.md
├── patches/               # Wine patch inventory
│   ├── x64/
│   ├── runtime/
│   ├── dxmt/
│   ├── moltenvk/
│   └── kosmickrisp/
├── scripts/               # Build/deploy/capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── test-finewine-runtime.sh
├── finewine-app/          # FineWine standalone app source
│   ├── Sources/
│   ├── Tests/
│   └── build/
├── patcher-app/           # FineWine Patcher GUI
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── .github/               # CI/CD workflows
│   └── workflows/
├── CONTRIBUTING.md        # Contribution guidelines
└── README.md              # Project overview
```text

### 3.2 Core Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    FineWine Standalone                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────┐ │
│  │ Menu Bar App    │  │ Wine Prefixes │  │ Runtime    │ │
│  └─────────────────┘  └─────────────────┘  └────────────┘ │
│           │                    │                    │        │
│           ▼                    ▼                    ▼        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────┐ │
│  │ FineWine Patcher│  │ CrossOver Patch │  │ Graphics   │ │
│  └─────────────────┘  └─────────────────┘  └────────────┘ │
└─────────────────────────────────────────────────────────────┘

FineWine Runtime Components:
- FEX (x64 emulator under Rosetta 2)
- DXMT (D3D11→Metal translation)
- MoltenVK (Vulkan→Metal)
- KosmicKrisp (Mesa-based Vulkan driver)
- D3DMetal (Apple's GPTK backend)
```text

### 3.3 Key Dependencies

| Component | Purpose | Location |
|-----------|---------|----------|
| **Wine 11.0** | Base Wine build | `build/wine-src` |
| **FEX** | x64 emulation | `libwow64fex.dll` / `xtajit.dll` |
| **DXMT** | D3D11→Metal | `lib/dxmt/` |
| **MoltenVK** | Vulkan→Metal | `libMoltenVK.dylib` |
| **KosmicKrisp** | Vulkan driver (macOS 26+) | `lib/kosmickrisp/` |
| **D3DMetal** | GPTK backend | `lib64/apple_gptk/` |

## 4. Testing Procedures

### 4.1 Test Suite Structure

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Individual test sections

# Section 6a: CJK text tests

# Section 6b: Shader overlay tests

# Section 6c: File dialog tests

# Section 6d: Wheel event tests

# Section 6e: Metal HUD tests

# Section 6f: Native menus tests

# Section 6g: Live controls tests

```javascript

### 4.2 Test Coverage

| Test Area | Coverage | Status |
|-----------|----------|--------|
| **Shader Activity** | Metal compile counters, overlay panel | ✅ Built |
| **File Dialogs** | Mac open/save panels, ANSI functions | ✅ Built |
| **Wheel Events** | Windows-sized steps, no momentum | ✅ Built |
| **Native Menus** | Mac menus, pop-ups, menu bars | ✅ Built |
| **Live Controls** | AppKit controls over Win32 | ✅ Built (experimental) |
| **CJK Text** | Chinese/Japanese/Korean rendering | ✅ Built |
| **Media Playback** | WMV, VP9, Ogg through GStreamer | ✅ Built |

### 4.3 Test Execution Examples

```bash

# Run specific test section

FINEWINE_TEST_SECTION=6a scripts/test-finewine-runtime.sh

# Run with verbose output

DEBUG=1 ./scripts/test-finewine-runtime.sh

# Run individual test program

./tests/runtime/shader-activity-protocol.c
```html

### 4.4 Test Program Template

```c
// tests/runtime/example-test.c

# include <wine/wine.h>

# include <stdio.h>

int main(int argc, char *argv[]) {
    // Test implementation
    printf("Test running\n");
    return 0;
}
```python

## 5. CI/CD Pipeline

### 5.1 GitHub Workflows

```yaml

# .github/workflows/build-finewine-full.yml

name: Build FineWine Full

on:
  push:
    branches: [main, release]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@master
      
      - name: Install dependencies
        run: |
          brew install bison mingw-w64 pkg-config flex
          brew install freetype gnutls molten-vk sdl2
      
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Build Runtime
        run: |
          ./scripts/build-finewine-runtime.sh package
          
      - name: Verify Build
        run: |
          ./scripts/test-finewine-runtime.sh
```text

### 5.2 CI Workflow Steps

1. **Dependency Installation**: Install build tools via Homebrew
2. **Wine Build**: Compile patched Wine from source
3. **Runtime Build**: Package runtime with all components
4. **Test Suite**: Execute `test-finewine-runtime.sh`
5. **Artifact Publishing**: Upload build outputs as workflow artifacts

### 5.3 Nightly Builds

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - ...same as build workflow...
      - name: Nightly Release
        if: success()
        run: |

# Tag and publish nightly build

          git tag -a "nightly-$(date +%Y%m%d)" -m "Nightly build"
          git push origin "nightly-$(date +%Y%m%d)"
```bash

### 5.4 Release Process

```yaml

# .github/workflows/release.yml

name: Release

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Build Release
        run: |
          ./scripts/build-finewine-runtime.sh package

# Create release assets

          ./scripts/create-release.sh
      
      - name: Upload Release
        uses: actions/upload-release-asset@v1
        with:
          upload_url: ${{ github.server_url }}/repos/stoicswe/Endfield_FineWine/releases/${{ github.event.release.tag_id }}
          file_path: build/finewine-runtime/FineWine.app
```bash

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-finewine-runtime.sh`
5. **Commit changes**: `git commit -m 'Add amazing feature'`
6. **Push to branch**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### 6.2 Contribution Workflow

```bash

# 1. Sync with upstream

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
git fetch upstream

# 2. Create feature branch

git checkout -b feature/fix-ace-crash upstream/main

# 3. Make changes and test

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts
