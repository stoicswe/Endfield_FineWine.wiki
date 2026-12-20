# FineWine Development Documentation

## Project Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. The repository contains two main projects:

- **FineWine (standalone)**: A menu bar app with its own Wine runtime that runs many Windows games without needing CrossOver or Rosetta 2
- **FineWine Patcher**: Patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS

### Quick Stats

- **Has Tests**: True
- **Has CI/CD**: True
- **Code Structure**: Python scripts for build/deploy/test operations plus test programs
- **Dependencies**: None listed (runtime dependencies managed separately)

### Supported Games

Tested with: Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, and Roblox

### Key Components

- **FEX**: x64/x86-64 emulation on Apple Silicon (no Rosetta 2 needed for standalone)
- **DXMT**: Direct3D 10/11 on Metal translation layer
- **D3DMetal**: Apple's Game Porting Toolkit D3D→Metal backend
- **KosmicKrisp**: Mesa-based Vulkan driver on Metal
- **vkd3d-proton**: Direct3D 12 on Vulkan backend

---

## Development Environment Setup

### Prerequisites

```bash

# Install Homebrew dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Xcode Command Line Tools

xcode-select --install

# Verify Python environment

python3 --version  # Should be 3.9+
pip install -r requirements.txt  # If applicable
```python

### Project Structure

```python
Endfield_FineWine/
├── .github/                    # CI/CD workflows
├── finewine-app/               # Standalone app source
├── patcher-app/                # CrossOver patcher app
├── scripts/                    # Build/deploy/test scripts
├── patches/                    # Wine patches
├── tests/                      # Test programs and suites
├── docs/                       # Documentation
└── project-information/        # Engineering notes
```python

### Python Scripts (from Code Structure)

Key scripts for development:

```python

# Build scripts

./scripts/build-wine.sh all          # Full Wine build
./scripts/build-wine.sh deps         # Install dependencies
./scripts/build-wine.sh fetch        # Fetch CrossOver source
./scripts/build-wine.sh apply        # Apply patches
./scripts/build-wine.sh configure    # Configure Wine
./scripts/build-wine.sh build        # Build Wine

# Deploy scripts

./scripts/swap-into-crossover.sh   # Deploy patched Wine to CrossOver
./scripts/create-bottle.sh           # Create game bottle
./scripts/launch-endfield.sh         # Launch the game

# Test scripts

./scripts/test-finewine-runtime.sh   # Runtime tests
./scripts/test-arm64ec-unwind.py     # ARM64EC tests
./scripts/test-msync-waitall.py       # MSync tests
```bash

### Environment Variables

```bash

# Common build variables

export CX_VER=26.3.0           # CrossOver version
export BUILD_DIR=./build       # Build directory
export JOBS=$(sysctl -n hw.ncpu)  # Number of CPU cores
export CX_SHA256=...           # Source checksum
```python

---

## Coding Standards and Guidelines

### Python Style

Follow [PEP 8](https://pep8.org/) with these project-specific conventions:

```python

# Variable naming

BOTTLE_NAME = "Arknights Endfield"  # Constants in UPPER_SNAKE_CASE
config_path = "/path/to/config"     # snake_case for variables

# Type hints

def build_wine(version: str, jobs: int) -> bool:
    """Build Wine with given version and job count."""
    ...

# Docstrings

"""Build Wine from CrossOver source."""
```python

### Shell Script Conventions

```bash

# Error handling

set -euo pipefail

# Logging

log() { echo "[FineWine] $*" >&2; }
log "Starting build process"

# Exit codes

exit 0   # Success
exit 1   # Failure
exit 2   # Usage error
```yaml

### Documentation Standards

- Markdown with clear heading hierarchy (H1-H6)
- Code blocks with syntax highlighting
- Tables for configuration options
- Cross-references using relative paths
- Status icons: ✅ Done, 🔄 In progress, ⚠️ Unresolved, 🧪 Experimental, 📜 Historical

### Naming Conventions

- **Patches**: `patches/x64/stage1-macos/0001-descriptive-name.patch`
- **Scripts**: `scripts/build-wine.sh`, `scripts/create-bottle.sh`
- **Runtimes**: `runtime.json` format versioning
- **Capabilities**: `FINEWINE_*` prefix for prefix settings

---

## Project Structure and Architecture

### High-Level Architecture

```mermaid
graph TD
    Game["Windows Game (Endfield.exe)"]
    Game -->|x64 code| FEX["FEX Emulator (ARM64EC)"]
    Game -->|D3D11/D3D12| DXMT["DXMT (D3D→Metal)"]
    Game -->|Vulkan| MoltenVK["MoltenVK (Vulkan→Metal)"]
    Game -->|Vulkan| KosmicKrisp["KosmicKrisp (Mesa Vulkan)"]
    FEX -->|Translated| Wine["Wine (x86_64 under Rosetta/FEX)"]
    DXMT -->|Metal API| Metal["Apple Silicon GPU"]
    MoltenVK -->|Metal API| Metal
    KosmicKrisp -->|Metal API| Metal
    Wine -->|ACE anti-cheat| ACE["ACE (Anti-Cheat Expert)"]
    ACE -->|Kernel driver| Kernel["ACE-BASE.sys / ACE-CORE*.sys"]
```json

### Wine Runtime Architecture

```html
FineWine Runtime (arm64ec mode)
├── bin/
│   ├── wine         # x86_64 wineloader (Rosetta/FEX)
│   ├── wineserver   # Server process
│   └── wineloader   # Entry point
├── lib/wine/
│   ├── x86_64-unix/ # Unix-side DLLs
│   │   ├── ntdll.so   # Core with Rosetta fixes
│   │   ├── kernel32.dll # With int3 spoof
│   │   └── ...        # Other system DLLs
│   └── x86_64-windows/ # Windows-side DLLs
│       ├── d3d11.dll  # DXMT or D3DMetal
│       ├── ntoskrnl.exe # Patched with em-backports
│       └── ...        # Other Windows DLLs
├── lib64/
│   └── apple_gptk/  # GPTK4 D3DMetal (optional)
├── runtime.json     # Runtime manifest
└── finewine.json    # Prefix configuration
```javascript

### Key Patches and Their Functions

| Patch | Location | Purpose |
|-------|----------|---------|
| `0001` | `stage1-macos/` | Rosetta 2 NOP-skip + privileged instruction fix |
| `0002` | `stage2-dwproton/misc/` | int3-stub `KiUser*Dispatcher` spoof |
| `0003` | `stage2-dwproton/misc/` | `NtDelayExecution` QPC timing fix |
| `0004` | `stage2-dwproton/ace-core/` | em-backports for ntoskrnl exports |
| `0005` | `stage2-dwproton/ace-core/` | ACE-CORE driver support |
| `0006` | `runtime/` | MSync default for new prefixes |
| `0007` | `runtime/` | Game Mode support |
| `0008` | `runtime/` | CJK font support |

### Graphics Backend Architecture

```text
DirectX 11 → DXMT → Metal (recommended)
         ↘
          → D3DMetal → Metal (GPTK4)
         ↘
          → DXVK → Vulkan → MoltenVK
         ↘
           → vkd3d-proton → Vulkan → MoltenVK
```bash

---

## Testing Procedures

### Test Suites

```bash

# Full runtime test suite

./scripts/test-finewine-runtime.sh

# Specific test categories

./scripts/test-finewine-runtime.sh x64    # x64 programs only
./scripts/test-finewine-runtime.sh arm64  # ARM64 programs only
./scripts/test-finewine-runtime.sh 32bit   # 32-bit programs

# Individual test programs

tests/runtime/d3d11-clear.c
tests/runtime/d3d12-clear.c
tests/runtime/vulkan-device.c
tests/runtime/wheel.c
tests/runtime/file-dialogs.c
```text

### Test Coverage

| Test Area | Coverage | Status |
|-----------|----------|--------|
| x64 programs under FEX | Full | ✅ |
| ARM64 native programs | Full | ✅ |
| 32-bit programs | Full (with WoW64) | ✅ |
| DXMT rendering | Full | ✅ |
| D3DMetal rendering | Full | ✅ |
| Vulkan through MoltenVK | Full | ✅ |
| KosmicKrisp Vulkan | Full | ✅ |
| MSync functionality | Full | ✅ |
| Game Mode | Partial | 🔄 |
| Shader compilation overlay | Full | ✅ |
| CJK text rendering | Full | ✅ |
| File dialogs | Full | ✅ |
| Hang snapshots | Full | ✅ |

### Running Tests

```bash

# Basic test run

./scripts/test-finewine-runtime.sh

# With verbose output

WINEDEBUG=+all ./scripts/test-finewine-runtime.sh

# Specific test section

./scripts/test-finewine-runtime.sh vulkan

# Skip slow tests

FINEWINE_SKIP_GPU=1 ./scripts/test-finewine-runtime.sh
```text

### Test Program Conventions

```c
// tests/runtime/d3d11-clear.c
// Tests: Create D3D11 device, clear render target, present frame

// tests/runtime/wheel.c
// Tests: Wheel event handling, momentum, precise scrolling

// tests/runtime/file-dialogs.c
// Tests: File open/save panels, folder selection

// tests/runtime/hang-target.c
// Tests: Thread suspension, stack walking, hang detection
```python

---

## CI/CD Pipeline

### GitHub Actions Workflows

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
          pip install -r requirements.txt
      - name: Build FineWine
        run: |
          ./scripts/build-finewine.sh all
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: finewine-build
          path: build/
```yaml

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
      - name: Set up signing
        env:
          MACOS_SIGNING_CERTIFICATE: ${{ secrets.MACOS_SIGNING_CERTIFICATE }}
          NOTARY_KEY: ${{ secrets.NOTARY_KEY }}
        run: |

# Setup signing and notarization

      - name: Build release
        run: |
          CODESIGN_ID="Developer ID Application" \
          NOTARIZE=1 \
          NOTARY_PROFILE=finewine-notary \
          ./scripts/build-finewine.sh app
      - name: Upload release
        uses: softprops/action-gh-release@v1
        with:
          files: FineWine.zip
```text

### CI Checklist

- ✅ Build succeeds on macOS-latest
- ✅ All test suites pass
- ✅ Code signing validates
- ✅ Notarization completes
- ✅ Artifacts uploaded
- ✅ Documentation builds
- ✅ License collection runs

### Failure Handling

```bash

# Common CI failures and fixes

# 1. Build failure

./scripts/build-wine.sh deps  # Reinstall dependencies

# 2. Test failure

./scripts/test-finewine-runtime.sh --verbose  # Check verbose output

# 3. Signing failure

security find-identity -v -p codesigning  # Check certificate

# 4. Notarization failure

notarytool log --type runtime  # Check notarization status
```text

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/short-description`
3. **Run tests**: `./scripts/test-finewine-runtime.sh`
4. **Make changes** following coding standards
5. **Test your changes**: Ensure all relevant tests pass
6. **Commit**: `git commit -m "feat: short description"`
7. **Push**: `git push origin feature/short-description`
8. **Create PR**: Against `main` branch

### Branch Naming Conventions

- `feature/short-description` - New features
- `bug/issue-number` - Bug fixes
- `hotfix/critical` - Critical production fixes
- `docs/update` - Documentation updates
- `refactor/description` - Code refactoring

### Commit Message Format

```html
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Types:
- feat:     A new feature
- fix:      A bug fix
- docs:     Documentation changes
- style:    Formatting, missing semi colons, etc.
- refactor:   Refactoring existing code
- test:     Adding missing tests
- chore:    Updating build scripts, etc.

Examples:
feat(core): add NtDelayExecution QPC timing fix
fix(graphics): resolve D3DMetal 4.0b3 compatibility
docs(readme): update build environment section
```text

### Pull Request Requirements

- ✅ All tests pass
- ✅ Code follows project conventions
- ✅ Documentation updated if needed
- ✅ No breaking changes (or documented)
- ✅ Linked to issue (if applicable)
- ✅ Signed-off-by line (if required)

### Code of Conduct

- Be respectful and inclusive
- Welcome constructive criticism
- Focus on what's best for the project
- Learn from mistakes
- Help others learn

---

## Debugging and Troubleshooting

### Common Issues and Solutions

#### 1. Game won't launch

```bash

# Capture failure log

./scripts/01-capture-failure.sh

# Check common issues

# - Missing ntoskrnl exports

# - ACE int3 detection

# - Rosetta 2 fault handling

# - Graphics backend selection

# Example: Check if ACE loads

WINEDEBUG=+module,+loaddll ./scripts/launch-endfield.sh 2>&1 | grep -i "ACE"
```bash

#### 2. Black screen / White screen

```bash

# Check graphics backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Ar
