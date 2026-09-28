# Endfield_FineWine: Development Documentation

## Development Environment Setup

### Prerequisites

| Requirement | Version/Details |
|-------------|-----------------|
| **OS** | macOS 15 (Sequoia) or newer |
| **Hardware** | Apple Silicon (M-series) - Intel not supported |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed version 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Git** | For cloning and version control |

### Development Environment Configuration

```bash

# Install dependencies

brew install bison gnutls freetype mingw-w64 meson pkg-config \
  sdl2 gphoto2 gst-plugins-base krb5 sane-backends

# Install CX-llvm (if available) or compile bundled clang/LLVM

# Note: gcenx/wine/cx-llvm may be unavailable (issue #51)

# Alternative: compile from CrossOver source tarball

# Set up Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify environment

which bison                    # Must NOT be /usr/bin/bison
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
sw_vers ; uname -m
```bash

### Project Cloning

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

## Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: All claims must be tagged inline as `[confidence: high/medium/low]`
- **VERIFIER CAUTION**: Mark places where adversarial fact-check downgraded or corrected original findings
- **macOS-specific unknowns**: Call out explicitly since nearly all primary evidence is from Linux/Proton
- **Numbering convention**: Docs numbered `00`-`09` were research phase; `10`-`14` track implementation results

### Python Script Standards

```python

# .github/scripts/generate-wiki.py

# generate-release-notes.py

"""
Follow PEP 8 with these project-specific additions:
- Use type hints for all function signatures
- Document all external dependencies in docstrings
- Use f-strings for string formatting
- Include version strings in help messages
- Handle errors gracefully with descriptive messages
"""

def generate_wiki() -> None:
    """Generate wiki documentation from markdown files."""
    pass

def generate_release_notes() -> None:
    """Generate release notes from git tags and changelog."""
    pass
```python

### Documentation Conventions

- **Markdown heading hierarchy**: `# Title` → `## Section` → `### Subsection` → `####`
- **Code blocks**: Use triple backticks with language specification
- **Inline code**: Use single backticks
- **Tables**: Use pipe tables for structured data
- **Links**: Reference internal docs with relative paths, external with full URLs

## Project Structure and Architecture

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/
│   │   ├── build.yml          # CI build pipeline
│   │   ├── nightly.yml        # Nightly build automation
│   │   └── update-wiki.yml    # Wiki documentation update
│   └── scripts/
│       ├── generate-wiki.py   # Wiki generation script
│       └── generate-release-notes.py  # Release notes generation
├── docs/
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
│   ├── 14-performance-on-16gb-macs.md
│   ├── graphics-performance.md
│   ├── installation.md
│   ├── troubleshooting.md
│   └── references.md
├── patches/
│   ├── stage1-macos/          # Rosetta 2 bug fixes
│   └── stage2-dwproton/       # dw-proton anti-cheat patches
├── scripts/
│   ├── build-wine.sh          # Wine build script
│   ├── swap-into-crossover.sh  # Module swap script
│   ├── create-bottle.sh       # Bottle creation script
│   ├── launch-endfield.sh     # Game launch script
│   └── 01-capture-failure.sh  # Failure capture helper
├── patcher-app/
│   └── README.md              # FineWine Patcher.app GUI
└── README.md                  # Project overview
```text

### Core Architecture

The project solves three independent compatibility layers:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`)
  - Two novel Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`
  - `0F 1F` multi-byte NOP decoding and skipping
  - Privileged instruction (`mov cr3`) classification fix

2. **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
  - 17 `ntoskrnl.exe` kernel backports from dw-proton project
  - `KiUser*Dispatcher` int3 spoof for tpshell workaround
  - `NtDelayExecution` QPC reimplementation for timing sensitivity

3. **Graphics Translation Pipeline**
  - DirectX 11 → Apple D3DMetal (primary recommended path)
  - Vulkan via MoltenVK (experimental)
  - Optional GPTK4 upgrade for D3DMetal 4

### Module Swap Architecture

Rather than rebuilding the entire CrossOver application, the project:

1. Builds a minimal 64-bit-only Wine under Rosetta 2
2. Swaps only three core modules into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 kernel em-backports)
3. Maintains stock CodeWeavers binaries for all other components (graphics, audio, window management)

## CI/CD Pipeline

### Workflow Overview

The project has three GitHub Actions workflows:

#### `.github/workflows/build.yml`

- Triggers on push to main branch
- Builds patched Wine from source
- Applies all patches
- Generates deployment artifacts

#### `.github/workflows/nightly.yml`

- Runs nightly on main branch
- Updates documentation wiki
- Checks for build regressions
- Verifies patch applicability

#### `.github/workflows/update-wiki.yml`

- Updates project wiki from markdown docs
- Ensures documentation stays in sync
- Generates cross-references

### CI Configuration Example

```yaml

# .github/workflows/build.yml

name: Build Patched Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Rosetta 2
        run: softwareupdate --install-rosetta --agree-to-license
      
      - name: Install dependencies
        run: |
          brew install bison gnutls freetype mingw-w64 meson pkg-config
      
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
      
      - name: Verify
        run: |
          codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```yaml

### Nightly Workflow

```yaml

# .github/workflows/nightly.yml

name: Nightly Build and Verification

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily
  workflow_dispatch:

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run nightly build
        run: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
      - name: Check for regressions
        run: |

# Verify build artifacts

# Compare against baseline

```text

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap**: Review `[09-implementation-roadmap.md](09-implementation-roadmap.md)` for current milestone status
3. **Check open issues**: Look for tagged issues matching your expertise area
4. **Set up environment**: Follow [Development Environment Setup](#development-environment-setup)

### Development Workflow

```bash

# Create feature branch

git checkout -b feature/your-feature-name

# Make changes following coding standards

# Commit with descriptive messages

git commit -m "feat: add support for X"

# Push and create PR

git push origin feature/your-feature-name
```text

### Branch Naming Conventions

- `feature/` - New features
- `bugfix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code restructuring
- `hotfix/` - Critical production fixes

### Commit Message Format

```html
<type>(<scope>): <description>

[optional body]

[optional footer]
```html

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

## Debugging and Troubleshooting Tips

### Common Failure Patterns

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements` |
| White/blank screen after game update | Renderer reset to Vulkan/DX12 | Force DirectX 11: `-force-d3d11` or launcher dropdown |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths, ensure launched from patched app |
| Black screen after FPS/V-Sync change | MoltenVK swapchain bug | Upgrade to MoltenVK 1.4.2 or use DX11 |
| "missing or corrupt unityplayer.dll" (error 1114) | Overwritten graphics DLLs | Restore stock CrossOver DLLs, launch via launcher |
| Freeze with sound playing | Memory pressure on 16 GB Mac | Quit background apps, lower texture quality |

### Debug Logging

```bash

# Lightweight: only error channels

"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children \
  --cx-app "Endfield.exe" > wine.log 2>&1

# Full log with CrossOver default channels

CX_LOG="$OUTDIR/cxlog.txt" "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+seh,+unwind" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### Capture Failure Script

```bash

# scripts/01-capture-failure.sh

# Usage: CX_LOG=~/endfield-debug/cxlog.txt ./scripts/01-capture-failure.sh

# Sets up CrossOver logging with CX_LOG variable

# Automatically includes +timestamp,+pid,+seh,+unwind,+process,+module,+loaddll

```bash

## Build and Release Processes

### Build Process

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # configure under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### Deployment Process

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for audit/understanding)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Set rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Code-sign

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Release Process

1. **Build patched Wine** using `./scripts/build-wine.sh all`
2. **Deploy to CrossOver** using `./scripts/swap-into-crossover.sh`
3. **Create bottle** using `./scripts/create-bottle.sh`
4. **Install game** via Gryphline launcher
5. **Test thoroughly** on target hardware
6. **Generate release notes** using `.github/scripts/generate-release-notes.py`
7.
