# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### System Requirements

- **Hardware**: Apple Silicon Mac (M-series); Intel not supported
- **macOS**: 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: Version 26.3 specifically (licensed from CodeWeavers)

### Dependencies

```bash

# Homebrew packages

brew install bison          # Must be ≥ 3.0 (system bison is 2.3)
brew install flex
brew install mingw-w64      # For 64-bit Wine build
brew install meson
brew install pkg-config
brew install freetype
brew install gnutls
brew install molten-vk      # MoltenVK support
brew install sdl2

# System tools

xcode-select --install     # Xcode Command Line Tools
```bash

### Clone and Initialize

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify project structure

ls -la

# Expected: scripts/, docs/, patches/, LICENSE, README.md

```bash

### Environment Variables

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # If using cx-llvm
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: All claims tagged inline as `[confidence: high/medium/low]`
- **VERIFIER CAUTION**: Mark places where adversarial fact-checking downgraded/refuted original findings
- **macOS unknown**: Claims where primary evidence is Linux/Proton and macOS behavior is inferred
- **Code blocks**: Use triple backticks with appropriate language specification

### File Naming Conventions

- Scripts: `snake_case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Documentation files: `kebab-case` with `.md` extension
- Patch files: `0XXX-descriptive-name.patch` format
- Config files: `snake_case` or `SCREAMING_SNAKE_CASE` as appropriate

### Commenting Standards

- Complex logic: Block comments explaining *why*, not just *what*
- Rosetta/Anti-cheat fixes: Document the specific bug being fixed and reference
- Code references: Include file paths and line numbers when relevant
- Historical notes: Mark superseded information with `⚠️` and reference replacement

### Documentation Requirements

- All user-facing guides in `docs/` directory
- Technical architecture in `project-information/` subdirectories
- Code changes must update relevant documentation
- Maintain the `references.md` file with consolidated source list

## 3. Project Structure and Architecture

### High-Level Overview

```text
Endfield_FineWine/
├── LICENSE                    # GNU GPL-3.0-or-later (project tooling)
├── README.md                  # Quick start and overview
├── patches/                   # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/          # Rosetta 2 signal fixes
│   └── stage2-dwproton/       # dw-proton anti-cheat patches
├── scripts/                   # Build/deploy/launch scripts
│   ├── build-wine.sh          # Wine compilation
│   ├── swap-into-crossover.sh  # Module deployment
│   ├── create-bottle.sh       # Bottle creation
│   └── launch-endfield.sh     # Game launch
├── docs/                      # User documentation
│   ├── installation.md        # Full build and deploy guide
│   ├── graphics-performance.md # Backend selection
│   ├── troubleshooting.md     # Common failures and fixes
│   └── 14-performance-on-16gb-macs.md # Memory-constrained Macs
├── project-information/       # Engineering write-ups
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
│   └── references.md
├── mod-injection/             # Modding research (optional)
│   └── *.md                   # XXMI/EFMI mod loading docs
├── .github/                   # CI/CD configuration
│   └── workflows/             # GitHub Actions
└── patcher-app/               # FineWine Patcher.app (SwiftUI)
```yaml

### Key Components

#### Wine Patching System

- **Stage 1 (macOS)**: Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`
  - `0F 1F` NOP skip: VMProtect emits multi-byte NOPs that Rosetta erroneously faults on
  - Privileged instruction fix: `mov rbx, cr3` mis-classification under Rosetta
  
- **Stage 2 (dw-proton)**: Anti-cheat port from Linux dw-proton project
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - `NtDelayExecution` QPC timing reimplementation

#### Module Swap Architecture

Instead of rebuilding entire CrossOver, we surgically swap only three modules:
| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### Graphics Translation Pipeline

- **DXMT**: DirectX 11 → Metal (recommended backend)
- **D3DMetal**: DirectX 11/12 → Metal (GPTK-dependent)
- **DXVK**: DirectX 10/11 → Vulkan → MoltenVK (fallback)
- **Vulkan**: Native Vulkan via patched MoltenVK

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

### Test Structure

The project has `Has Tests: True` per project metadata. Tests are categorized as:

#### Unit-Level Tests

- Script exit code validation
- Patch application verification (`git apply --check`)
- Build step success/failure detection

#### Integration Tests

- Full build pipeline (`./scripts/build-wine.sh all`)
- Module swap and re-signing verification
- Bottle creation and game launch validation

#### Manual Test Scenarios

1. **Fresh install**: Patch CrossOver → create bottle → install Gryphline launcher → launch
2. **DX11 launch**: Verify `-force-d3d11` flag passes correctly
3. **GPTK4 upgrade**: Test with/without Game Porting Toolkit 4
4. **Backend switching**: DXMT ↔ D3DMetal ↔ DXVK
5. **Performance profiling**: FPS targets, memory usage, thermal behavior

### Running Tests

```bash

# Build and verify

./scripts/build-wine.sh all

# Run capture script (produces debug logs)

./scripts/01-capture-failure.sh

# Validate patch application

git apply --check patches/stage1-macos/*.patch

# Test bottle creation

UPDATE=1 ./scripts/create-bottle.sh
```text

### Test Metrics

- **Build time**: ~20-60 minutes on 10-core M4
- **FPS targets**: 120 FPS on M4 Pro Max Settings (DXMT + `-force-d3d11` + TAAU)
- **Memory**: 8-12 GB RAM on M4 Pro, ~16 GB on base M4
- **Thermal**: ~90°C sustained on actively cooled machines

### Known Test Limitations

- Direct `Endfield.exe` launch not supported (can stop at black window)
- Gryphline launcher QtWebEngine crash under GUI path (workaround: direct `wine` path)
- Vulkan renderer requires MoltenVK 1.4.2+ (older versions black screen on swapchain change)

## 5. CI/CD Pipeline

### GitHub Actions Workflows

The project has three primary workflows:

#### 1. Build Workflow (`build.yml`)

```yaml
name: Build
on:
  push:
    branches: [ main ]
  pull_request:
jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@master
      - name: Install dependencies
        run: brew install bison flex mingw-w64 pkg-config
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Deploy to CrossOver
        run: ./scripts/swap-into-crossover.sh
```yaml

#### 2. Nightly Workflow (`nightly.yml`)

- Daily build and test on macOS latest
- Generates performance metrics
- Updates wiki documentation

#### 3. Wiki Update Workflow (`update-wiki.yml`)

- Triggers on each release
- Generates documentation from `docs/` directory
- Posts release notes to project website

### CI Pipeline Steps

1. **Lint/Validate**: Check patch formatting, script syntax
2. **Build**: Compile patched Wine from source
3. **Deploy**: Swap modules into CrossOver app bundle
4. **Sign**: Code-sign the patched app (`codesign --force --sign -`)
5. **Test**: Basic validation (build succeeds, app verifies)
6. **Publish**: Update wiki, release notes, website

### Release Process

```bash

# Create release branch

git checkout -b release/v1.2.3

# Update version in relevant files

# - LICENSE (project tooling license)

# - README.md (release notes)

# - docs/installation.md (if applicable)

# Run full pipeline

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# Tag and push

git tag v1.2.3
git push origin release/v1.2.3 --tags

# GitHub Actions triggers automatically

```python

### CI/CD Safeguards

- **No redistribution**: Scripts never bundle CrossOver, Wine, GPTK, or the game
- **Source-only**: All built artifacts reference user-provided licensed components
- **Audit trail**: Full logs written to `build/*.log` for every step
- **Piped output**: `NO_UI=1` environment variable forces plain log output for CI

## 6. Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a feature branch
2. **Implement changes** following coding standards
3. **Add/Update documentation** in `docs/` or `project-information/`
4. **Run the full build pipeline** to verify changes
5. **Submit a Pull Request** with clear description

### Pull Request Process

- **Title format**: `[FEATURE|FIX|DOCS] concise description`
- **Description must include**:
  - What change is being made
  - Why it's needed
  - How it was tested
  - Any relevant issue numbers
- **Link to issue**: Reference
