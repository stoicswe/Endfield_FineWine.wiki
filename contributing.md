# FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Version/Requirement | Installation |
|-----------|---------------------|------------|
| **macOS** | 15 (Sequoia) or newer | Apple Silicon (M-series) required |
| **Xcode** | CLT with `xcode-select --install` | `xcode-select --install` |
| **Homebrew** | Latest stable | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD)"` |
| **Python** | 3.9+ (for scripts) | `brew install python@3.11` |
| **Git** | Latest | `brew install git` |

### 1.2 Development Environment Configuration

```bash

# Install development dependencies

brew install bison flex mingw-w64 pkg-config ccache

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Set up Python path

export PATH="/usr/local/bin:$PATH"

# Verify build environment

which bison    # Must be ≥ 3.0
which mingw-w64
which pkg-config
```bash

### 1.3 CrossOver Build Dependencies

```bash

# Build environment for CrossOver Wine

brew install gcenx/wine/cx-llvm  # or compile bundled clang/LLVM
brew install bison flex mingw-w64 pkg-config
```yaml

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Indentation**: 2 spaces (no tabs)
- **Line length**: Maximum 100 characters
- **File encoding**: UTF-8
- **Trailing whitespace**: Remove before commit
- **EOF newline**: Ensure files end with newline

### 2.2 Python Script Standards

```python

# Example: scripts/build-wine.sh header

# !/usr/bin/env bash

set -euo pipefail

# Required headers for all scripts

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# Logging convention

log_info()  { echo "[INFO]  $*" >&2; }
log_warn()  { echo "[WARN]  $*" >&2; }
log_error() { echo "[ERROR] $*" >&2; exit 1; }

# Error handling

trap 'log_error "Script failed at line $LINENO"' ERR
```python

### 2.3 Shell Script Conventions

- Use `set -euo pipefail` at script start
- Quote all variable expansions
- Use lowercase variable names with underscores
- Document all environment variables
- Provide `--help` flag with usage information

### 2.4 Documentation Style

- Markdown with GFM (GitHub Flavored Markdown)
- Headings hierarchy: `# Title` → `## Section` → `### Subsection`
- Code blocks with syntax highlighting
- Tables for structured information
- Cross-references using relative paths

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows
├── docs/                       # User documentation
├── finewine-app/               # Standalone app source
├── patcher-app/                # FineWine Patcher app
├── patches/                    # Wine patches
├── scripts/                    # Build/deploy/test scripts
├── tests/                      # Test programs and suites
├── project-information/        # Engineering notes
└── README.md                   # Project overview
```text

### 3.2 Key Components

#### 3.2.1 FineWine (Standalone)

- **Menu bar app** with its own Wine runtime
- **Runs Windows programs** without CrossOver or Rosetta 2
- **macOS 26+ required**
- **No CrossOver or Rosetta 2 needed**

#### 3.2.2 FineWine Patcher

- **Patches CrossOver 26.3** for Endfield
- **Supports ACE anti-cheat** and graphics translation
- **Endfield only** (other games use standalone FineWine)

#### 3.2.3 Code Structure (Python)

```python

# Code structure from project info

Code Structure: {'Python': [
    '.github/scripts/post-bluesky-thread.py',
    '.github/scripts/validate-issue-version.py',
    '.github/scripts/update-issue-version-dropdowns.py',
    '.github/scripts/generate-release-notes.py',
    '.github/scripts/generate-wiki.py',
    '.github/scripts/announce-discord-release.py',
    'tests/test-arm64ec-unwind.py',
    'tests/test-arm64ec-thunks.py',
    'tests/test-msync-waitall.py',
    'tests/runtime/make-icons.py'
]}
```text

### 3.4 Architecture Overview

```text
┌─────────────────────────────────────────────────────────────┐
│                    FineWine Ecosystem                        │
├─────────────────────┬───────────────────────────────────┤
│  FineWine (standalone)      │  FineWine Patcher                  │
│  - Menu bar app           │  - CrossOver patcher               │
│  - Own Wine runtime       │  - ACE anti-cheat patches          │
│  - macOS 26+              │  - Endfield only                   │
│  - Many games             │                                    │
└─────────────────────┴───────────────────────────────────┘
```text

## 4. Testing Procedures

### 4.1 Test Suites

| Test Suite | Purpose | Status |
|------------|---------|--------|
| `scripts/test-finewine-runtime.sh` | Runtime validation | ✅ True |
| `scripts/test-arm64ec-unwind.py` | ARM64EC unwind testing | ✅ True |
| `scripts/test-arm64ec-thunks.py` | ARM64EC thunk testing | ✅ True |
| `scripts/test-msync-waitall.py` | MSync wait testing | ✅ True |
| `tests/runtime/` | Game-specific tests | ✅ True |

### 4.2 Running Tests

```bash

# Run full runtime test suite

./scripts/test-finewine-runtime.sh

# Run specific test categories

./scripts/test-finewine-runtime.sh --graphics
./scripts/test-finewine-runtime.sh --performance
./scripts/test-finewine-runtime.sh --anti-cheat

# Run individual test files

python3 tests/test-arm64ec-unwind.py
python3 tests/test-arm64ec-thunks.py
```python

### 4.3 Test Coverage

- **Unit tests**: Individual component validation
- **Integration tests**: End-to-end workflows
- **Performance benchmarks**: FPS, memory, CPU usage
- **Anti-cheat validation**: ACE compatibility checks

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64
      - name: Build
        run: |
          ./scripts/build-wine.sh all
      - name: Archive artifacts
        uses: actions/upload-artifact@v3
        with:
          name: finewine-build
          path: build/
```yaml

```yaml

# .github/workflows/nightly.yml

name: Nightly

on:
  schedule:
    - cron: '0 3 * * *'  # Daily at 3 AM

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Nightly build
        run: |
          ./scripts/build-wine.sh all
          ./scripts/test-finewine-runtime.sh
```yaml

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
      - uses: actions/checkout@v3
      - name: Generate wiki
        run: |
          ./scripts/generate-wiki.py
```python

### 5.2 CI/CD Pipeline Stages

1. **Build**: Compile Wine, apply patches, create runtime
2. **Test**: Execute test suites, validate functionality
3. **Package**: Create release artifacts, sign bundles
4. **Deploy**: Push to releases, update documentation
5. **Monitor**: Track build status, test failures

### 5.3 Release Process

```bash

# Create release

./scripts/build-finewine.sh app

# Sign the app

CODESIGN_ID="Developer ID Application" \
  NOTARIZE=1 NOTARY_PROFILE=finewine-notary \
  scripts/build-finewine.sh app

# Upload to GitHub Releases

gh release create v1.0.0 \
  --title "FineWine v1.0.0" \
  --notes "Initial release" \
  build/FineWine.app.zip \
  build/finewine-runtime.tar.xz
```text

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/short-description`
3. **Make changes** following coding standards
4. **Run tests**: `./scripts/test-finewine-runtime.sh`
5. **Commit**: `git commit -m "feat: short description"`
6. **Push**: `git push origin feature/short-description`
7. **Open PR**: Against `main` branch

### 6.2 Contribution Workflow

```bash

# Typical contribution flow

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
git fetch upstream
git checkout main
git pull upstream main

# Create feature branch

git checkout -b feature/ace-patch-fix

# Make changes, commit

git add patches/x64/stage2-dwproton/ace-core/0001-*.patch
git commit -m "fix: add ACE-CORE export implementation"

# Push and create PR

git push origin feature/ace-patch-fix

# Open PR on GitHub

```text

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project's coding standards
- Respect maintainers' time

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues and Solutions

| Issue | Symptom | Fix |
|-------|---------|-----|
| **ACE "driver error 13"** | Game fails to launch | Apply stage-1 Rosetta fixes + stage-2 dw-proton patches |
| **White screen on launch** | Game shows white/blank screen | Use `-force-d3d11` flag, select DirectX 11 renderer |
| **Launcher crash** | Gryphline launcher dies immediately | Use `wine --cx-app` instead of GUI Start button |
| **Memory pressure freeze** | Game freezes with sound still playing | Quit other apps, lower graphics settings, cap FPS |
| **DLL collision errors** | `d3d11.dll missing entry point` | Apply Wine 11.6 heuristic or use `d3dcompiler_47=native,builtin` override |

### 7.2 Debug Logging

```bash

# Capture full CrossOver log

CX_LOG="$HOME/endfield-cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll,+seh" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1

# Lightweight error capture

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app "$TARGET" \
  > wine.log 2>&1
```bash

### 7.3 Common Debug Commands

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# List bottle contents

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Check graphics backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Verify patched modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

## 8. Build and Release Processes

### 8.1 Build Workflow

```bash

# Full build from scratch

./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh   # Deploy to CrossOver copy
./scripts/create-bottle.sh          # Create game bottle
./scripts/launch-endfield.sh        # Launch the game

# App-specific build

scripts/build-finewine.sh app      # Build FineWine.app
scripts/build-finewine-runtime.sh  # Build runtime only
```text

### 8.3 Release Checklist

- [ ] Build patched Wine with all patches
- [ ] Deploy to CrossOver copy
- [ ] Create bottle and install game
- [ ] Run full test suite
- [ ] Sign app bundle
- [ ] Notarize with Apple
- [ ] Create GitHub Release
- [ ] Update documentation
- [ ] Push wiki updates
- [ ] Announce on Discord/Bluesky

### 8.4 Versioning

- Follow [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH)
- Update `finewine-sources.lock` after each build
- Tag releases: `git tag v1.2.3 && git push origin v1.2.3`
- Update `CHANGELOG.md` with each release

## 9. Code Review Procedures

### 9.1 Pull Request Requirements

- **Title**: Conventional commit format (`feat:`, `fix:`, `docs:`, etc.)
- **Description**: Clear explanation of changes
- **Testing**: Evidence of test suite passing
- **Documentation**: Updated docs for user-visible changes
- **Size**: Small, focused changes preferred

### 9.2 Review Checklist

- [ ] Code follows project style guidelines
- [ ] No regressions introduced
- [ ] Tests cover new functionality
- [ ] Documentation updated if needed
- [ ] No sensitive data exposed (keys, certificates, etc.)
- [ ]
