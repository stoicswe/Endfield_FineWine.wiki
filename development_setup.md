# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves three major compatibility layers: VMProtect/TenProtect protector armor, ACE anti-cheat, and graphics translation pipeline.

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### System Requirements

#### Minimum Hardware

- Apple Silicon Mac (M-series)
- 16 GB RAM (24 GB+ recommended for optimal performance)
- macOS 15 (Sequoia) or newer

#### Required Software

```bash

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# CrossOver (licensed)

# Download from https://www.codeweavers.com/crossover

```bash

### Development Dependencies

#### Core Dependencies

```bash

# Build toolchain

brew install bison mingw-w64 meson pkg-config

# For Wine compilation

brew install freetype gnutls molten-vk sdl2

# For development tools

brew install git make cmake
```text

#### CrossOver-Specific

- **CrossOver 26.3** (licensed, from CodeWeavers)
- **Rosetta 2** (required for x86_64 Wine)
- **Apple Silicon** (M-series, Intel not supported)

### Development Setup Script

Create a setup script to automate environment preparation:

```bash

# !/bin/bash

# setup-dev.sh - Development environment setup

set -e

echo "🔧 Setting up Endfield_FineWine development environment..."

# Check macOS version

if [[ $(sw_vers -productVersion) < "15" ]]; then
    echo "❌ macOS 15+ required"
    exit 1
fi

# Check for Rosetta

if ! arch -x86_64 true 2>/dev/null; then
    echo "❌ Rosetta 2 required"
    exit 1
fi

# Install Homebrew if not present

if ! command -v brew &> /dev/null; then
    echo "📦 Installing Homebrew..."
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi

# Install dependencies

echo "📦 Installing dependencies..."
brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2 git make cmake

echo "✅ Development environment ready!"
echo "📝 Next steps:"
echo "1. Clone the repository: git clone <repo-url> Endfield_FineWine"
echo "2. cd Endfield_FineWine"
echo "3. Run ./scripts/build-wine.sh all"
```python

---

## Coding Standards and Guidelines

### Code Style

#### Python Scripts

- **Indentation**: 4 spaces (PEP 8)
- **Line length**: Maximum 100 characters
- **Docstrings**: Google style with examples
- **Naming**: snake_case for functions/variables, CamelCase for classes

```python
def build_wine():
    """Build the patched Wine from source.
    
    This function orchestrates the entire build process:
    1. Installs dependencies
    2. Fetches source code
    3. Applies patches
    4. Configures build
    5. Compiles Wine
    
    Returns:
        bool: True if build succeeds, False otherwise
    """
    try:

# Implementation

        pass
    except Exception as e:
        log_error(f"Build failed: {e}")
        return False
```python

#### Shell Scripts

- **Shebang**: `#!/bin/bash`
- **Error handling**: `set -euo pipefail`
- **Comments**: Use `#` for inline comments, `#` for section headers
- **Variable naming**: snake_case

```bash

# !/bin/bash

set -euo pipefail

# Build the patched Wine

build_wine() {
    local build_dir="$1"
    local source_dir="$2"
    
    echo "🔧 Building Wine in $build_dir..."
    
# Create build directory

    mkdir -p "$build_dir"
    cd "$build_dir"
    
# Configure with minimal options

    "$source_dir/configure" \
        --enable-win64 \
        --with-vulkan \
        --disable-tests \
        --without-alsa \
        --without-capi \
        --without-dbus \
        --without-inotify \
        --without-oss \
        --without-pulse \
        --without-udev \
        --without-usb \
        --without-v4l2 \
        --without-gsm \
        --without-quicktime \
        --without-x
    
# Build with all CPU cores

    make -j$(sysctl -n hw.ncpu)
    
    echo "✅ Wine build complete"
}
```bash

### Documentation Standards

#### Markdown Documentation

- **Heading hierarchy**: H1 → H6 (proper nesting)
- **Code blocks**: Use backticks for inline code, triple backticks for blocks
- **Lists**: Use proper markdown syntax
- **Tables**: Use markdown table syntax
- **Diagrams**: Use mermaid syntax for flowcharts

#### Inline Documentation

```python
class EndfieldPatcher:
    """Main patcher class for Endfield compatibility.
    
    This class handles the entire patching process:
    - Building custom Wine
    - Swapping modules into CrossOver
    - Creating bottles
    - Installing the game
    
    Attributes:
        app_path (str): Path to CrossOver application
        bottle_name (str): Name of the Endfield bottle
        wine_build_dir (str): Directory containing built Wine modules
        
    Raises:
        FileNotFoundError: If required files are missing
        RuntimeError: If patching fails
    """
    
    def __init__(self, app_path: str, bottle_name: str = "Arknights Endfield"):
        """Initialize the patcher.
        
        Args:
            app_path: Path to CrossOver application
            bottle_name: Name of the bottle to create
        """
        self.app_path = app_path
        self.bottle_name = bottle_name
        self.wine_build_dir = "./build/wine-build64"
        
        self._validate_setup()
    
    def _validate_setup(self):
        """Validate that all required components are present."""
        if not os.path.exists(self.app_path):
            raise FileNotFoundError(f"CrossOver not found at {self.app_path}")
        
        if not os.path.exists(self.wine_build_dir):
            raise RuntimeError(f"Wine build not found at {self.wine_build_dir}")
```text

---

## Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── scripts/                    # Development and deployment scripts
│   ├── build-wine.sh          # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy into CrossOver
│   ├── create-bottle.sh       # Create game bottle
│   ├── launch-endfield.sh     # Launch the game
│   └── README.md              # Scripts documentation
│
├── patches/                    # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/           # Rosetta 2 fixes
│   │   └── signal_x86_64.c
│   └── stage2-dwproton/        # dw-proton ACE patches
│       ├── kernel32/
│       ├── ntdll/
│       └── ntoskrnl/
│
├── docs/                       # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
│
├── patcher-app/                # GUI patcher (MIT)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   └── README.md
│
├── mod-injection/              # Mod loading research (MIT)
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   └── ... (other research docs)
│
└── LICENSE                     # Project license
```text

### Architecture Overview

#### Core Components

1. **Patched Wine Build**
  - Minimal 64-bit-only Wine
  - Custom patches for Rosetta 2, ACE anti-cheat
  - Surgical module replacement (3 core modules)

2. **CrossOver Integration**
  - Module swapping into existing CrossOver
  - Code signing and verification
  - Bottle creation and configuration

3. **Anti-Cheat System**
  - VMProtect/TenProtect protector armor
  - ACE kernel driver emulation
  - Timing and synchronization fixes

4. **Graphics Pipeline**
  - D3DMetal/GPTK4 integration
  - DXMT backend support
  - Vulkan/MoltenVK compatibility

#### Key Technologies

```mermaid
graph LR
    A[Game (Endfield.exe)] --> B(Protector Armor)
    B --> C[Rosetta 2 Fixes]
    C --> D[ACE Anti-Cheat]
    D --> E[Kernel Backports]
    D --> F[Timing Fixes]
    A --> G[Graphics Backend]
    G --> H[D3DMetal/GPTK4]
    G --> I[DXMT]
    G --> J[DXVK+MoltenVK]
    E --> K[Wine Modules]
    F --> K
    C --> K
```html

### Module Architecture

#### Core Wine Modules Swapped

1. **ntdll.so** (`x86_64-unix/ntdll.so`)
  - Rosetta 2 signal handling fixes
  - NOP exception handling
  - QPC timing for ACE

2. **kernel32.dll** (`x86_64-windows/kernel32.dll`)
  - KiUser*Dispatcher int3 spoof
  - ACE dispatcher probe defeat

3. **ntoskrnl.exe** (`x86_64-windows/ntoskrnl.exe`)
  - 17 kernel function backports
  - ACE driver compatibility

#### Graphics Backend Selection

```bash

# Backend selection in bottle configuration

CX_GRAPHICS_BACKEND=d3dmetal  # DirectX → Metal
CX_GRAPHICS_BACKEND=dxmt      # DirectX → Metal (DXMT)
CX_GRAPHICS_BACKEND=dxvk      # DirectX → Vulkan → MoltenVK
```yaml

---

## Testing Procedures

### Test Overview

Endfield_FineWine has comprehensive testing covering:
- Build verification
- Module swapping
- Anti-cheat functionality
- Graphics rendering
- Game launch and playability

### Test Scripts

#### Build Testing

```bash

# Test Wine build

./scripts/build-wine.sh deps      # Test dependencies
./scripts/build-wine.sh fetch     # Test source fetch
./scripts/build-wine.sh apply     # Test patch application
./scripts/build-wine.sh configure # Test configuration
./scripts/build-wine.sh build     # Test compilation
```bash

#### Module Swapping Tests

```bash

# Test module swapping

./scripts/swap-into-crossover.sh --test

# Verify swapped modules

./scripts/verify-modules.sh
```bash

#### Bottle Creation Tests

```bash

# Test bottle creation

./scripts/create-bottle.sh --test

# Verify bottle settings

./scripts/verify-bottle.sh
```python

### Test Framework

#### Unit Tests (Python)

```python
import unittest
from unittest.mock import patch, MagicMock

class TestEndfieldPatcher(unittest.TestCase):
    """Test cases for EndfieldPatcher class."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.patcher = EndfieldPatcher("/Applications/CrossOver.app")
    
    def test_initialization(self):
        """Test patcher initialization."""
        self.assertEqual(self.patcher.bottle_name, "Arknights Endfield")
        self.assertTrue(os.path.exists(self.patcher.app_path))
    
    @patch('os.path.exists')
    def test_validation_failure(self, mock_exists):
        """Test validation failure handling."""
        mock_exists.return_value = False
        
        with self.assertRaises(FileNotRequiredError):
            patcher = EndfieldPatcher("/invalid/path")
    
    def test_module_swap(self):
        """Test module swapping functionality."""
        with patch('subprocess.run') as mock_run:
            mock_run.return_value.returncode = 0
            result = self.patcher.swap_modules()
            self.assertTrue(result)
```javascript

#### Integration Tests

```bash

# !/bin/bash

# run-integration-tests.sh

set -euo pipefail

echo "🧪 Running integration tests..."

# Test 1: Build verification

echo "📋 Test 1: Building Wine..."
if ./scripts/build-wine.sh all; then
    echo "✅ Build test passed"
else
    echo "❌ Build test failed"
    exit 1
fi

# Test 2: Module swapping

echo "📋 Test 2: Swapping modules..."
if ./scripts/swap-into-crossover.sh; then
    echo "✅ Module swap test passed"
else
    echo "❌ Module swap test failed"
    exit 1
fi

# Test 3: Bottle creation

echo "📋 Test 3: Creating bottle..."
if ./scripts/create-bottle.sh; then
    echo "✅ Bottle creation test passed"
else
    echo "❌ Bottle creation test failed"
    exit 1
fi

# Test 4: Game launch verification

echo "📋 Test 4: Verifying game launch..."
if ./scripts/launch-endfield.sh --test; then
    echo "✅ Game launch test passed"
else
    echo "❌ Game launch test failed"
    exit 1
fi

echo "🎉 All integration tests passed!"
```bash

### Test Coverage

#### Coverage Metrics

```bash

# Generate coverage report

./scripts/generate-coverage.sh

# Upload to codecov (if configured)

codecov --file coverage.xml --flags integration
```python

#### Test Reporting

```python

# test_reporter.py

import json
from datetime import datetime

class TestReporter:
    """Generate test reports and summaries."""
    
    def __init__(self, test_results: dict):
        self.results = test_results
        self.timestamp = datetime.now().isoformat()
    
    def generate_report(self) -> dict:
        """Generate comprehensive test report."""
        return {
            "timestamp": self.timestamp,
            "summary": self._generate_summary(),
            "details": self._generate_details(),
            "artifacts": self._generate_artifacts(),
            "recommendations": self._generate_recommendations()
        }
    
    def _generate_summary(self) -> dict:
        """Generate test execution summary."""
        total_tests = len(self.results.get("tests", []))
        passed_tests = sum(1 for t in self.results.get("tests", [])
                         if t.get("status") == "passed")
        failed_tests = total_tests - passed_tests
        
        return {
            "total_tests": total_tests,
            "passed_tests": passed_tests,
            "failed_tests": failed_tests,
            "success_rate": (passed_tests / total_tests * 100) if total_tests > 0 else 0,
            "execution_time": self.results.get("execution_time", 0)
        }
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

#### Main Workflow (`.github/workflows/build.yml`)

```yaml
name: Endfield_FineWine Build and Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

env:
  PYTHON_VERSION: '3.11'
  NODE_VERSION: '18'

jobs:

# Build job

  build:
    runs-on: macos-14 # macOS Sonoma (Apple Silicon)
    strategy:
      matrix:
        arch: [x86_64]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
    
      - name: Set up Python ${{ env.PYTHON_VERSION }}
        uses: actions/setup-python@v4
        with:
          python-version: ${{ env.PYTHON_VERSION }}
    
      - name: Set up Node.js ${{ env.NODE_VERSION }}
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
    
      - name: Install system dependencies
        run: |

# Install Homebrew if not present

          if ! command -v brew &> /dev/null; then
            /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
          fi
          
# Install development dependencies

          brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2 git make cmake
    
      - name: Cache Homebrew packages
        uses: actions/cache@v3
        with:
          path: |
            /opt/homebrew/Cellar
            /opt/homebrew/bin
            /opt/homebrew/share
          key: ${{ runner.os }}-homebrew-${{ hashFiles('**/Brewfile') }}
          restore-keys: |
            ${{ runner.os }}-homebrew-
    
      - name: Cache Wine build
        uses: actions/cache@v3
        with:
          path: |
            build/
            install/
          key: ${{ runner.os }}-wine-${{ hashFiles('scripts/build-wine.sh') }}
          restore-keys: |
            ${{ runner.os }}-wine-
    
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
        timeout-minutes: 120
    
      - name: Test module swapping
        run: |
          ./scripts/swap-into-crossover.sh
        timeout-minutes: 30
