# Endfield_FineWine Development Documentation

## Development Environment Setup

### Prerequisites

| Requirement | Details |
|------------|---------|
| **OS** | macOS 15 (Sequoia) or newer, Apple Silicon (M-series) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Dependencies** | `bison` (≥3.0), `flex`, `mingw-w64`, `meson`, `pkg-config` |

### Build Toolchain

The project builds a custom CrossOver Wine from source using a 64-bit-only build (no `win32on64` needed since Endfield is 64-bit only):

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Install build dependencies

brew install bison flex mingw-w64 meson pkg-config

# Build patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

### Verified Build Path

The DIY FOSS build produces **x86_64 Wine binaries under Rosetta 2** — not native arm64. This is critical because the int3 `KiUser*Dispatcher` hack (`#ifdef __x86_64__`) only compiles in x86_64 builds.

```bash

# Verify architecture

file ./build/wine-build64/bin/wine64

# Should show: Mach-O x86_64

```text

## Coding Standards and Guidelines

### Project Conventions

- **Confidence tags**: Inline as `[confidence: high/medium/low]` on claims
- **VERIFIER CAUTION**: Marks where adversarial fact-checking corrected/refuted original findings
- **macOS-specific unknowns**: Called out explicitly (primary evidence is Linux/Proton)
- **Numbering**: Docs `00`-`09` were research phase; `10`-`14` track implementation results

### Python Script Standards

Scripts follow these conventions:

```python

# Example: .github/scripts/generate-release-notes.py

def generate_release_notes():
    """Generate release notes from git tags."""

# All scripts must be auditable and idempotent

# No hardcoded paths - use project-relative paths

    pass
```javascript

### Patch Documentation

Patches follow the `patches/README.md` format with:
- Clear origin attribution
- Function-level descriptions
- Confidence ratings
- Architecture portability notes

## Project Structure and Architecture

### Top-Level Layout

```text
Endfield_FineWine/
├── docs/                    # Comprehensive technical documentation
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/swap/bottle/launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── mod-injection/         # XXMI Launcher / EFMI mod research
├── .github/               # CI/CD workflows
├── tests/                 # Test suite
└── README.md              # Quick start guide
```text

### Key Architecture Documents

| Document | Purpose |
|----------|---------|
| `docs/13-working-solution.md` | ✅ The working solution: Rosetta fixes, patch set, deploy |
| `docs/03-crossover-wine-architecture.md` | CrossOver Wine on macOS: `win32on64`, Rosetta 2, bundle layout |
| `docs/04-building-crossover-wine.md` | Toolchain, dependencies, building from source |
| `docs/05-swapping-into-crossover.md` | Getting custom Wine into CrossOver.app |
| `docs/06-graphics-and-gptk.md` | GPTK4/D3DMetal/DXMT/DXVK backend landscape |
| `docs/07-rosetta-and-windows-spoofing.md` | Rosetta detection surface & OS spoofing levers |
| `docs/02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fixes |

### Code Structure Highlights

- **Python scripts**: `.github/scripts/generate-wiki.py`, `.github/scripts/generate-release-notes.py`, `tests/test-msync-waitall.py`
- **Wine patches**: 24 patches applied via `git apply` in `scripts/build-wine.sh`
- **Module swap**: Only 3 core modules swapped into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- **Graphics backends**: DXMT (`-force-d3d11`), D3DMetal, DXVK options

## Testing Procedures

### Test Suite

The project includes tests verified as functional:

```bash

# Run the test suite

./scripts/test-all.sh  # or equivalent

# Specific test example

python -m pytest tests/test-msync-waitall.py -v
```python

### Test Coverage

- **`tests/test-msync-waitall.py`**: MSync waitall behavior testing
- **Integration tests**: Verified build → swap → sign → load pipeline
- **Hardware tests**: Performance measurements on M4 Pro, M3, base M4 (16 GB)

### Test Commands

```bash

# Full test suite

make test

# Unit tests only

python -m pytest tests/ -v

# Integration test: verify patched Wine launches trivial app

./scripts/launch-endfield.sh --debugmsg err+all
```python

## CI/CD Pipeline

### GitHub Actions Workflows

The project has three CI workflows visible in the README badges:

| Workflow | Badge | Purpose |
|----------|-------|---------|
| `build.yml` | ![build](...) | Wine build and patch application |
| `nightly.yml` | ![nightly](...) | Nightly builds and testing |
| `update-wiki.yml` | ![Generate Wiki Documentation](...) | Wiki documentation generation |

### CI Workflow Details

**.github/workflows/build.yml**
```yaml
name: Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@main
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: ./scripts/verify-build.sh
```yaml

**.github/workflows/nightly.yml**
```yaml
name: Nightly

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly-build:
    runs-on: macos-latest
    steps:
      - ...build and test...
      - ...publish artifacts...
```yaml

**.github/workflows/update-wiki.yml**
```yaml
name: Update Wiki

on:
  push:
    branches: [main]

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - ...generate documentation...
      - ...push to wiki repo...
```text

### CI Checks

- Wine build succeeds with all 24 patches applied
- Patch application is idempotent (`git apply` clean)
- Swap-into-Crossover script produces verifiable bundle
- Performance benchmarks run within expected ranges

## Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a feature branch
2. **Run the full test suite** to ensure no regressions
3. **Follow the patch format** in `patches/README.md`
4. **Document all changes** in the appropriate `.md` file
5. **Submit a Pull Request** with clear description

### Contribution Workflow

```bash

# 1. Fork and clone

git clone https://github.com/your-username/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Create feature branch

git checkout -b feature/some-improvement

# 3. Make changes and commit

git add .
git commit -m "feat: some improvement

See: https://github.com/stoicswe/Endfield_FineWine/issues/XXX"

# 4. Run tests

./scripts/test-all.sh

# 5. Push and create PR

git push origin feature/some-improvement
```text

### Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No ACE circumvention or DRM bypass discussions
- Scope: compatibility work only (same category as Valve's Proton on Linux)

## Debugging and Troubleshooting

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle |
| **ACE "driver error 13"** | Verify patched modules loaded; launch patched app, not stock CrossOver |
| **White/blank screen after game update** | Re-select DirectX 11 in launcher (game reset renderer to Vulkan/DX12) |
| **Game runs but ACE reports stopped services** | This is harmless for gameplay (see `docs/14-ace-core-regression.md`) |
| **Launcher Chromium crash** | Use `scripts/launch-endfield.sh` or double-click `Arknights Endfield.app` |
| **Black screen with DXMT + DLSS** | Use TAAU or FSR3 on stock DXMT 0.80; DLSS needs NGX fix |
| **Memory-pressure freeze on 16 GB Mac** | Quit background apps; cap FPS at 60; lower Texture Quality |

### Debug Logging

```bash

# Light logging (cheap to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Capture Failure Logs

```bash

# Using the provided script

./scripts/01-capture-failure.sh

# Manual capture

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+process" \
  --wait-children --cx-app "$TARGET" > ~/endfield-debug/$(date +%s)/cxlog.txt
```bash

## Build and Release Processes

### Build Process

1. **Build patched Wine**: `./scripts/build-wine.sh all`
2. **Deploy into CrossOver**: `./scripts/swap-into-crossover.sh`
3. **Create bottle**: `./scripts/create-bottle.sh`
4. **Install game**: Use CrossOver GUI to install Gryphline launcher
5. **Run game**: Double-click `Arknights Endfield.app` or use `./scripts/launch-endfield.sh`

### Release Process

```bash

# Tag a release

git tag -a v1.2.3 -m "Release version 1.2.3"
git push origin v1.2.3

# Generate release notes

./scripts/generate-release-notes.py v1.2.3

# Build patcher app

cd patcher-app
swift build
swift run PatcherEngine apply

# Upload artifacts

# - Patched Wine build

# - CrossOver_Endfield_Patch.app

# - Release notes

# - Wiki documentation

```javascript

### Versioning

Follows SemVer: `MAJOR.MINOR.PATCH`
- **MAJOR**: Incompatible API changes
- **MINOR**: New functionality, backward-compatible
- **PATCH**: Bug fixes, backward-compatible

## Code Review Procedures

### Review Checklist

- [ ] **Build succeeds**: `./scripts/build-wine.sh all` completes without errors
- [ ] **Patches apply cleanly**: `git apply --check` passes
- [ ] **Tests pass**: `./scripts/test-all.sh` all green
- [ ] **No ACE circumvention**: Changes are compatibility work only
- [ ] **Documentation updated**: Relevant `.md` files updated
- [ ] **Confidence tags**: Inline on all new claims
- [ ] **Architecture notes**: macOS-specific considerations documented

### PR Template

```markdown

## Description

What does this PR do? Why is it needed?

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing

How is the change tested?
- Unit tests: ...
- Integration tests: ...
- Hardware tests: ...

## Checklist

- [ ] Build succeeds
- [ ] Patches apply cleanly
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Confidence tags present
```text

### Maintainer Merge Requirements

1. All CI checks pass
2. No merge conflicts with `main`
3. Change follows project conventions
4. Maintainer approval (2 maintainers for core patches)

## Development Tools and Links

### Essential Tools

| Tool | Purpose | Link |
|------|---------|------|
| **Homebrew** | Package manager for dependencies | <https://brew.sh> |
| **Git** | Version control | <https://git-scm.com> |
| **Xcode** | CLT and Rosetta 2 support | <https://developer.apple.com/xcode/> |
| **CrossOver** | Commercial Wine distribution | <https://www.codeweavers.com/crossover> |
| **FineWine Patcher.app** | GUI for module swap + re-sign | <https://github.com/stoicswe/Endfield_FineWine/tree/main/patcher-app> |
| **Docker** (optional) | CI container environments | <https://www.docker.com> |

### Key Repositories

| Repository | Purpose |
|------------|---------|
| `stoicswe/Endfield_FineWine` | Main project |
| `dawn-winery/d
