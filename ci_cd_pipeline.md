# Endfield_FineWine Development Documentation

## Development Environment Setup

### Prerequisites

```bash

# Apple Silicon Mac (M-series required)

# macOS 15 (Sequoia) or newer recommended

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Dependencies

brew install bison flex mingw-w64 pkg-config git make

# CrossOver 26.3 licensed installation from CodeWeavers

# https://www.codeweavers.com/crossover

# Game: Licensed Arknights: Endfield from Gryphline

```bash

### Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Project structure overview

tree -L 3
```html

### Key Directories

```text
Endfield_FineWine/
├── docs/                    # Documentation (this project)
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/deploy/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftUI)
├── project-information/   # Engineering research documents
├── mod-injection/         # XXMI/EFMI modding research
├── project-information/   # ACE/anti-cheat research
└── README.md              # Quick start guide
```text

## Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **VERIFIER CAUTION**: Marks where adversarial fact-check downgraded/corrected findings
- **macOS-specific unknowns**: Explicitly called out as primary evidence is Linux/Proton
- **Code block formatting**: Use triple backticks with appropriate language specifiers

### Shell Script Guidelines (scripts/)

```bash

# !/usr/bin/env bash

set -euo pipefail

# Always use explicit paths for CrossOver binaries

CX_BIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin"

# Use --wait-children for game processes

"$CX_BIN/wine" --bottle "Arknights Endfield" ...

# Debug logging support

CX_LOG="$OUTDIR/cxlog.txt" "$CX_BIN/wine" --debugmsg "err+all" ...
```python

### Python Script Guidelines (.github/scripts/)

- Follow PEP 8 style guidelines
- Use type hints where beneficial
- Document with docstrings
- Handle errors gracefully with descriptive messages

### Swift Guidelines (patcher-app/)

- Follow Swift API Design Guidelines
- Use `enum` for related constants
- Prefer `struct` for value types
- Document with Javadoc-style comments

## Project Structure and Architecture

### High-Level Architecture

```bash
Arknights: Endfield (Unity IL2CPP, 64-bit)
    │
    ├── VMProtect/TenProtect "tpshell" protector (EndfieldBase.dll)
    │   └─ Fixed by: Rosetta 2 signal handling fixes
    │
    ├── ACE Anti-Cheat Expert
    │   ├── Kernel driver: ACE-BASE.sys
    │   └─ Fixed by: dw-proton patches ported to CrossOver Wine
    │
    └── Graphics pipeline
        ├── DirectX 11 (-force-d3d11)
        ├── DXMT (D3D11 → Metal translation)
        ├── D3DMetal (GPTK/DirectX → Metal)
        └── Vulkan (via MoltenVK, experimental)
```python

### Core Components

1. **Patched Wine** (CrossOver 26.3 base, Wine 11.0)
  - Two Rosetta 2 bug fixes in `signal_x86_64.c`
  - 17 `ntoskrnl.exe` em-backports from dw-proton
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing reimplementation

2. **Module Swap System**
  - Swaps 3 core modules into CrossOver.app
  - Maintains code-signing integrity
  - Injects `@loader_path/../../../lib64` rpath for D3DMetal

3. **Graphics Backends**
  - DXMT (`-force-d3d11`): Recommended, 120 FPS on M4 Pro
  - D3DMetal: Stock CrossOver backend, slower than DXMT
  - DXVK + MoltenVK: Experimental Vulkan path

4. **Bottle Configuration**
  - Windows 11 64-bit bottle named "Arknights Endfield"
  - `CX_GRAPHICS_BACKEND` environment variable
  - `WINEMSYNC` for Mach-semaphore sync

### Key Files and Their Purposes

| File/Directory | Purpose |
|---|---|
| `scripts/build-wine.sh` | Build patched Wine from source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver |
| `scripts/create-bottle.sh` | Create game bottle with graphics settings |
| `scripts/launch-endfield.sh` | Launch Endfield with proper flags |
| `patches/stage1-macos/` | Rosetta 2 signal fixes |
| `patches/stage2-dwproton/` | dw-proton ACE patches |
| `patcher-app/` | FineWine Patcher.app GUI |
| `docs/` | Comprehensive documentation |

## CI/CD Pipeline

### GitHub Actions Workflows

The project includes the following CI/CD workflows (as indicated by the README badges):

```yaml

# .github/workflows/build.yml

# Builds patched Wine and generates artifacts

# .github/workflows/nightly.yml

# Nightly builds and testing

# .github/workflows/update-wiki.yml

# Generates wiki documentation

```python

### CI Pipeline Stages

1. **Build Stage**: Compile patched Wine from source
  - Fetch CrossOver 26.3 source tarball
  - Apply patches (stage1 + stage2 dw-proton)
  - Configure with `arch -x86_64` (Rosetta host)
  - Build with `make -j$(sysctl -n hw.ncpu)`

2. **Test Stage**: Verify build integrity
  - Code-signing verification
  - Module swap functionality
  - Basic launch test

3. **Deploy Stage**: Create patched CrossOver app
  - Copy stock CrossOver.app
  - Swap 3 patched modules
  - Re-sign bundle with ad-hoc signature
  - Remove quarantine attributes

4. **Wiki Generation**: Update documentation site
  - Parse markdown documents
  - Generate HTML wiki pages
  - Publish to GitHub Pages

### Release Process

```bash

# Manual release steps (documented in installation.md)

1. Build patched Wine: ./scripts/build-wine.sh all
2. Deploy to CrossOver: ./scripts/swap-into-crossover.sh
3. Create bottle: ./scripts/create-bottle.sh
4. Launch game: open /Applications/CrossOver_Endfield_Patch.app
5. Install via Gryphline launcher
```text

## Contribution Guidelines

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make changes** following coding standards
4. **Test your changes** (see Testing section)
5. **Commit with descriptive messages**
6. **Push to your fork**
7. **Open a Pull Request**

### Development Workflow

```bash

# Typical contribution cycle

git fetch upstream
git checkout main
git pull upstream main
git checkout -b feature/your-feature

# Make changes, commit

git add .
git commit -m "feat: add amazing feature"

# Push and create PR

git push origin feature/your-feature

# Open PR on GitHub

```text

### Branch Naming Conventions

- `feature/...` for new features
- `bugfix/...` for bug fixes
- `docs/...` for documentation changes
- `hotfix/...` for critical production fixes

### Pull Request Requirements

- [ ] Code follows project style guidelines
- [ ] Documentation updated if needed
- [ ] Tests added/updated (where applicable)
- [ ] CI pipeline passes
- [ ] No breaking changes without discussion
- [ ] Linked issue number in description

## Debugging and Troubleshooting Tips

### Common Issues and Solutions

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

```bash

# Fix: Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

#### ACE "driver error 13"

```bash

# Verify you launched the patched app, not stock CrossOver

# Check module swap paths are correct

# Ensure ntdll.so has proper rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

#### White/blank screen after game update

```bash

# Fix: Force DirectX 11 mode

# Use launcher dropdown: "Launch with DirectX 11"

# Or add -force-d3d11 flag

./scripts/launch-endfield.sh

# Or launch directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Vulkan mode black screen after FPS/V-Sync change

```bash

# Kill wineserver and reinstall newer MoltenVK

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k

# Or delete pipeline cache

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

#### NVIDIA DLSS causes black screen

```bash

# DO NOT enable NVIDIA DLSS in-game settings

# Use TAAU or AMD FSR3 instead

# In CrossOver Advanced Settings: DLSS → MetalFX (DXMT only)

```bash

### Debug Logging

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with debug channels

"$CXR/bin/wine" --debugmsg "err+all" --bottle "Arknights Endfield" ...
```bash

## Build and Release Processes

### Building Patched Wine

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure (64-bit, under arch -x86_64)
./scripts/build-wine.sh build      # make -j (build tree)
```bash

### Manual Build and Installation

```bash

# 1. Clone and build wine

git clone <url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle

./scripts/create-bottle.sh

# 4. Launch game

open /Applications/CrossOver_Endfield_Patch.app
```yaml

### Release Checklist

- [ ] Patched Wine builds successfully
- [ ] Module swap into CrossOver works
- [ ] Code-signing verification passes
- [ ] Bottle configured with correct graphics backend
- [ ] GPTK4 installed (optional, highly recommended)
- [ ] Game launches to login screen
- [ ] Performance benchmarks documented
- [ ] Troubleshooting guide updated

## Code Review Procedures

### Review Checklist

```markdown

## Code Review Checklist for Endfield_FineWine

### Functional Correctness

- [ ] Changes achieve intended purpose
- [ ] No regressions in existing functionality
- [ ] Edge cases handled appropriately

### Code Quality

- [ ] Follows project coding standards
- [ ] Proper error handling
- [ ] Clear, readable code
- [ ] Adequate comments where needed

### Safety and Integrity

- [ ] Code-signing integrity maintained
- [ ] No quarantine/quarantine bypasses
- [ ] No security vulnerabilities introduced
- [ ] Proper resource management

### Documentation

- [ ] Updated if user-facing behavior changes
- [ ] Code comments adequate
- [ ] Documentation reflects changes

### Testing

- [ ] Manual testing performed
- [ ] No new failures introduced
- [ ] Performance impact assessed

### Checklist Items

- [ ] CI pipeline passes
- [ ] Code style linting passes
- [ ] No secret keys or tokens committed
- [ ] Branch up to date with main
```python

### Review Process

1. **Create PR** with descriptive title and description
2. **Assign reviewers** (at least 2 maintainers)
3. **Address feedback** promptly
4. **Incorporate changes** and push commits
5. **Merge** once all checks pass
6. **Tag release** if applicable

### Review Requirements

- All PRs must have **at least 2 approvals** from maintainers
- CI pipeline must **pass completely**
- Documentation updates must accompany user-facing changes
- No sensitive information in commit messages or PR descriptions

## Links to Development Tools

### Essential Tools

| Tool | Purpose | Link |
|---|---|---|
| **Git** | Version control | <https://git-scm.com/> |
| **Homebrew** | Package manager (macOS) | <https://brew.sh> |
| **Xcode** | IDE and CLT | <https://developer.apple.com/xcode/> |
| **CrossOver** | Wine distribution for macOS | <https://www.codeweavers.com/crossover> |
| **VS Code** / **Xcode** | Code editor | <https://code.visualstudio.com/> / <https://developer.apple.com/xcode/> |
| **shasum** | File hash verification | Built into macOS |
| **codesign** | macOS code signing | Built into macOS |
| **xattr** | Extended attributes | Built into macOS |

### Project-Specific Tools

```bash

# Scripts in the repository

./scripts/build-wine.sh     # Build patched Wine
./scripts/swap-into-crossover.sh  # Deploy to CrossOver
./scripts/create-bottle.sh      # Create game bottle
./scripts/launch-endfield.sh    # Launch Endfield
./scripts/01-capture-failure.sh   # Capture failure logs

# Documentation generators

# .github/workflows/update-wiki.yml generates wiki from docs/

```yaml

### External Resources

- **CodeWeavers Support**: <https://support.codeweavers.com/>
- **CrossOver Advanced Settings**: <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26>
- **Gryphline Endfield**: <https://endfield.gryphline.com>
- **Apple Game Porting Toolkit**: <https://developer.apple.com/games/game-porting-toolkit/>
- **MoltenVK**: <https://github.com/KhronosGroup/MoltenVK>
- **DXMT (D3D11→Metal)**: <https://github.com/3Shain/dxmt>
- **dw-proton (Dawn
