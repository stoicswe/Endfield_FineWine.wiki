# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Minimum Version | Installation |
|-----------|----------------|--------------|
| **macOS** | 15 (Sequoia) or newer | Apple Silicon (M-series) required |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install)"` |
| **Python 3** | 3.9+ | `brew install python@3.11` |
| **Git** | Latest | `brew install git` |

### 1.2 Required Dependencies

```bash

# Core build dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Optional but recommended

brew install cmake ninja
```bash

### 1.3 Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive

# Set up Python environment (for scripts)

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # if applicable
```python

### 1.4 Development Environment Verification

```bash

# Verify all tools are available

which git
which python3
which brew
which codesign
which xcodebuild

# Check Rosetta 2

softwareupdate --list-rosetta --verbose

# Verify Apple Silicon

sysctl -n machdep.cpu.brand_string
```python

## 2. Coding Standards and Guidelines

### 2.1 Python Style Guide

Follow [PEP 8](https://pep8.org/) with these project-specific conventions:

- **Line length**: Maximum 88 characters (Black formatter default)
- **Imports**: Standard library first, then third-party, then local
- **Naming**: `snake_case` for functions/variables, `CamelCase` for classes
- **Docstrings**: Google style format

```python

# Example function following project standards

def build_wine(bottle_name: str, backend: str = "d3dmetal") -> bool:
    """Build and deploy patched Wine for Endfield.
    
    Args:
        bottle_name: Name of the CrossOver bottle
        backend: Graphics backend (d3dmetal, dxmt, dxvk)
    
    Returns:
        True if build succeeded, False otherwise
    """

# Implementation...

```python

### 2.2 Shell Script Guidelines

- Use `#!/usr/bin/env bash` shebang
- Quote all variable expansions
- Exit on error: `set -euo pipefail`
- Provide clear error messages
- Support `--help` flag

```bash

# !/usr/bin/env bash

set -euo pipefail

# Example script structure

usage() {
    echo "Usage: $0 [options]"
    echo ""
    echo "Options:"
    echo "  --bottle NAME    Bottle name (default: Arknights Endfield)"
    echo "  --backend BACKEND  Graphics backend (d3dmetal|dxmt|dxvk)"
    echo "  --help           Show this message"
}

# Parse arguments

while [[ $# -gt 0 ]]; do
    case $1 in
        --bottle) BOTTLE="$2"; shift 2 ;;
        --backend) BACKEND="$2"; shift 2 ;;
        --help) usage; exit 0 ;;
        *) echo "Unknown option: $1"; usage; exit 1 ;;
    esac
done
```javascript

### 2.3 C/C++ Code Standards (for Wine patches)

- Follow [Wine's coding style](https://wiki.winehq.org/Coding_Style)
- Use 4-space indentation
- Maximum line length: 100 characters
- Comment complex logic
- Use `static` for file-local functions
- Error handling: check return values, use `WINE_FATAL` for critical errors

### 2.4 Documentation Standards

- Use Markdown with GFM (GitHub Flavored Markdown)
- Follow the existing documentation structure in `docs/`
- Use consistent heading hierarchy (ATX style `##` for top-level)
- Code blocks with syntax highlighting where appropriate
- Include `[confidence: high/medium/low]` tags on claims

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows
│   ├── workflows/
│   └── scripts/
├── docs/                       # Documentation (user guides, technical docs)
├── patches/                    # Wine patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/
│   │   └── stage2-dwproton/
│   └── README.md
├── patcher-app/              # SwiftUI Patcher application
│   ├── Sources/
│   ├── Resources/
│   └── README.md
├── scripts/                    # Build/deploy/launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── README.md
├── tests/                      # Test scripts and results
│   └── test-msync-waitall.py
├── .github/workflows/          # CI/CD configuration
├── LICENSE                     # Project license (GPL-3.0-or-later)
└── README.md                   # Project overview
```python

### 3.2 Key Components

#### 3.2.1 Build System

- `scripts/build-wine.sh` - Core build script (deps → fetch → patch → configure → build)
- Supports `NO_UI=1` environment variable for CI piping
- Full logs written to `build/<step>.log`
- Step checklist with progress bars in UI mode

#### 3.2.2 Module Swap System

- `scripts/swap-into-crossover.sh` - Deploys patched modules into CrossOver
- Swaps 3 critical modules:
  - `ntdll.so` (Rosetta signal fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (ACE kernel backports)
- Handles code-signing and bundle re-sealing

#### 3.2.3 Patcher Application

- `patcher-app/` - SwiftUI-based GUI application
- `PatcherEngine.swift` - Core patching logic
- `ContentView.swift` - User interface
- Supports automated and manual setup workflows

#### 3.2.4 Scripts Directory

Key scripts and their purposes:

| Script | Purpose |
|--------|---------|
| `build-wine.sh` | Build patched Wine from source |
| `swap-into-crossover.sh` | Deploy patched modules into CrossOver app |
| `create-bottle.sh` | Create game bottle with proper settings |
| `launch-endfield.sh` | Launch the game (supported path) |
| `notproton-register.sh` | Register with NotProton/Steam |
| `01-capture-failure.sh` | Capture failure logs for debugging |

### 3.3 Architecture Overview

```bash
┌─────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine                        │
├───────────────────────┬───────────────────────────────────┤
│  User Interface       │  Command Line Interface           │
│  (Patcher.app)        │  (scripts/)                       │
├───────────────────────┼───────────────────────────────────┤
│  Graphics Backends    │  D3DMetal / DXMT / DXVK           │
│  (configurable per bottle)│                              │
├───────────────────────┼───────────────────────────────────┤
│  Anti-Cheat Patches   │  Rosetta 2 fixes + dw-proton      │
│  (stage1-macos + stage2-dwproton)│                        │
├───────────────────────┼───────────────────────────────────┤
│  Wine Build           │  Custom 64-bit Wine under Rosetta │
│  (minimal, no graphics libs)│                            │
└───────────────────────┴───────────────────────────────────┘
```text

### 3.4 Module Swap Architecture

Instead of replacing the entire CrossOver app, the project builds a minimal 64-bit-only Wine and swaps only three core modules:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### 3.5 Graphics Translation Pipeline

```python
Endfield Engine (DX11, via -force-d3d11)
       │
       ▼
DXMT (D3D11 → Metal translation) or D3DMetal
       │
       ▼
Apple Silicon GPU (Metal 3 / 4)
```text

- **DXMT**: DirectX 11 → Metal; supports DLSS via MetalFX with NGX fix
- **D3DMetal**: Apple's GPTK translator; GPTK4 upgrades D3DMetal 3.0 → 4.0
- **DXVK**: DirectX → Vulkan → MoltenVK (extra hop, no DLSS)

## 4. Testing Procedures

### 4.1 Test Structure

The project has one documented test file:

```bash
tests/test-msync-waitall.py
```bash

This test validates the MSync (Mach semaphore synchronization) behavior.

### 4.2 Running Tests

```bash

# From project root

cd Endfield_FineWine

# Run the MSync test

python3 tests/test-msync-waitall.py

# Or with verbose output

python3 -m pytest tests/ -v
```python

### 4.3 Manual Testing Checklist

After building and deploying:

- [ ] Game launches past VMProtect protector
- [ ] ACE anti-cheat initializes successfully
- [ ] Graphics render correctly (DX11 mode)
- [ ] Game reaches login screen
- [ ] Performance targets met (FPS, memory usage)
- [ ] No crashes during extended play sessions
- [ ] Mod injection works (if testing EFMI)

### 4.4 Automated Testing in CI

CI workflows test:
- Build success/failure
- Module swap integrity
- Code-signing validity
- Basic functionality checks

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

The project has several workflows in `.github/workflows/`:

#### 5.1.1 Build Workflow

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
          brew install bison gnutls mingw-w64
          
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
          
      - name: Create bottle
        run: |
          ./scripts/create-bottle.sh
```yaml

#### 5.1.2 Nightly Workflow

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - ... (similar to build workflow)
      - name: Generate Wiki
        run: |
          ./scripts/generate-wiki.py
```yaml

#### 5.1.3 Update Wiki Workflow

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  update:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run wiki generator
        run: |
          ./scripts/generate-wiki.py
```python

### 5.2 CI Pipeline Stages

1. **Trigger**: Push to main/develop or pull request
2. **Setup**: Checkout code, set up Python/macOS environment
3. **Dependencies**: Install build tools (bison, mingw-w64, etc.)
4. **Build**: Run `./scripts/build-wine.sh all`
5. **Deploy**: Run `./scripts/swap-into-crossover.sh`
6. **Bottle Creation**: Run `./scripts/create-bottle.sh`
7. **Verification**: Run tests, check logs
8. **Artifacts**: Publish build outputs as workflow artifacts

### 5.3 Local CI Simulation

```bash

# Simulate CI pipeline locally

export NO_UI=1  # Force plain log output
./scripts/build-wine.sh all 2>&1 | tee build/build.log

# Check for errors

grep -i "error\|fail\|fail" build/build.log
```html

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a branch** from `main`: `git checkout -b feature/your-feature`
3. **Make your changes**
4. **Test your changes** locally
5. **Commit with clear messages**
6. **Push to your fork**
7. **Submit a Pull Request**

### 6.2 Development Workflow

```bash

# 1. Create feature branch

git checkout -b feature/rosetta-nop-fix

# 2. Make changes (e.g., add 0F 1F NOP skip to signal_x86_64.c)

# 3. Test locally

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# 4. Commit changes

git add dlls/ntdll/unix/signal_x86_64.c
git commit -m "feat: add 0F 1F NOP skip for Rosetta 2 compatibility"

# 5. Push and open PR

git push origin feature/rosetta-nop-fix
```css

### 6.3 Pull Request Requirements

- [ ] Code follows project style guidelines
- [ ] Tests pass (if applicable)
- [ ] Documentation updated (if applicable)
- [ ] No existing issues duplicate the change
- [ ] PR template filled out
- [ ] Linked to issue number (if applicable)

### 6.4 Code of Conduct

- Be respectful and inclusive
- Focus on the project, not personal attacks
- Welcome newcomers and diverse perspectives
- Follow the [Wine project code of conduct](https://www.winehq.org/codeofconduct) as guidance

## 7. Debug
