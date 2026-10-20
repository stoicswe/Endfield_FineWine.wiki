# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics translation optimizations.

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards & Guidelines](#coding-standards--guidelines)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging & Troubleshooting](#debugging--troubleshooting)
8. [Build & Release Processes](#build--release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools & Resources](#development-tools--resources)

---

## Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS (Apple Silicon)

- macOS 15 (Sequoia) or newer (tested on 27.0, 26.5)
- Rosetta 2 installed: softwareupdate --install-rosetta --agree-to-license
- Apple Silicon (M-series) - Intel not supported

# Development Tools

- Xcode Command Line Tools: xcode-select --install
- Homebrew: https://brew.sh
- Git: git --version
- Python 3.8+: python3 --version
```python

#### Required Homebrew Packages

```bash

# Core build dependencies

brew install bison git make pkg-config

# CrossOver Wine build dependencies

brew install mingw-w64 meson

# Optional: For specific debugging

brew install lldb python3
```python

#### CrossOver Installation

```bash

# Licensed CrossOver from CodeWeavers

# Download from: https://www.codeweavers.com/crossover

# Must be version 26.3 (matching Wine 11.0 ABI)

# Verify installation

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Development Environment Setup Script

Create a setup script in your project directory:

```bash

# !/bin/bash

# setup_dev_env.sh - Setup development environment for Endfield_FineWine

set -e

echo "🔧 Setting up Endfield_FineWine development environment..."

# Check macOS version

if [[ $(sw_vers -productVersion) < "15" ]]; then
    echo "❌ macOS 15+ required. Current version: $(sw_vers -productVersion)"
    exit 1
fi

# Check Rosetta

if ! command -v arch &> /dev/null; then
    echo "❌ Rosetta 2 not installed. Run: softwareupdate --install-rosetta --agree-to-license"
    exit 1
fi

# Check Homebrew

if ! command -v brew &> /dev/null; then
    echo "❌ Homebrew not installed. Visit: https://brew.sh"
    exit 1
fi

# Install dependencies

echo "📦 Installing dependencies..."
brew install bison git make pkg-config mingw-w64 meson

# Verify Python

if [[ $(python3 --version) < "3.8" ]]; then
    echo "❌ Python 3.8+ required. Current version: $(python3 --version)"
    exit 1
fi

# Clone project if not exists

if [[ ! -d "Endfield_FineWine" ]]; then
    echo "📥 Cloning Endfield_FineWine..."
    git clone <your-repo-url> Endfield_FineWine
    cd Endfield_FineWine
else
    cd Endfield_FineWine
    echo "✅ Project already exists, updating..."
    git pull
fi

echo "✅ Development environment setup complete!"
echo "🚀 Ready to build: ./scripts/build-wine.sh all"
```python

---

## Coding Standards & Guidelines

### Python Code Standards

#### File Structure

```python

# scripts/

# ├── build-wine.sh          # Wine build scripts

# ├── swap-into-crossover.sh # Module deployment

# ├── create-bottle.sh       # Bottle creation

# ├── launch-endfield.sh     # Game launch

# ├── tests/                 # Test suite

# │   ├── test-msync-waitall.py

# │   └── ...

# └── README.md              # Script documentation

```python

#### Python Style Guide

```python

# scripts/test_example.py

"""
Example test file following project standards.
"""

import unittest
from pathlib import Path

class TestExample(unittest.TestCase):
    """Example test class with proper documentation."""
    
    def setUp(self):
        """Set up test fixtures before each test method."""
        self.test_file = Path("test_file.txt")
        self.test_file.write_text("test content")
    
    def tearDown(self):
        """Clean up after each test method."""
        if self.test_file.exists():
            self.test_file.unlink()
    
    def test_file_creation(self):
        """Test file creation functionality."""
        self.assertTrue(self.test_file.exists())
        self.assertEqual(self.test_file.read_text(), "test content")
    
    def test_file_deletion(self):
        """Test file deletion functionality."""
        self.test_file.unlink()
        self.assertFalse(self.test_file.exists())
```python

#### Code Documentation Standards

```python
"""
Module docstring: Brief description of module purpose.

Key points:
- Start with a one-line summary
- Explain what the module does
- List any dependencies
- Note any important implementation details
"""

import os
from typing import Optional, List

class ExampleClass:
    """Example class with proper documentation.
    
    This class demonstrates the project's coding standards for:
    - Comprehensive docstrings
    - Type hints
    - Error handling
    - Method organization
    
    Attributes:
        attribute_name (type): Description of the attribute
        another_attr (Optional[str]): Optional attribute with type hint
    """
    
    def __init__(self, required_param: str, optional_param: Optional[int] = None):
        """Initialize the ExampleClass.
        
        Args:
            required_param (str): A required parameter description
            optional_param (Optional[int], optional): An optional parameter.
                Defaults to None.
        
        Raises:
            ValueError: If required_param is empty
        """
        if not required_param:
            raise ValueError("required_param cannot be empty")
        
        self.attribute_name = required_param
        self.another_attr = optional_param
    
    def example_method(self, input_data: List[str]) -> dict:
        """Process input data and return results.
        
        This method demonstrates proper error handling and return types.
        
        Args:
            input_data (List[str]): List of input strings to process
            
        Returns:
            dict: Processed results with counts and statistics
            
        Raises:
            TypeError: If input_data is not a list
            ValueError: If input_data contains invalid entries
        """
        if not isinstance(input_data, list):
            raise TypeError("input_data must be a list")
        
        result = {
            "count": len(input_data),
            "uppercase": [item.upper() for item in input_data],
            "valid_items": [item for item in input_data if item.strip()]
        }
        
        return result
```bash

### Shell Script Standards

#### Script Header

```bash

# !/bin/bash

# =============================================================================

# Script: script_name.sh

# Description: Brief description of script purpose

# Author: Your Name

# Date: YYYY-MM-DD

# Version: 1.0

# Usage: ./script_name.sh [options]

# =============================================================================

set -euo pipefail  # Strict error handling

# Configuration

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# Logging function

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

error() {
    log "ERROR: $*" >&2
}

warn() {
    log "WARN: $*" >&2
}
```bash

#### Example Script Structure

```bash

# !/bin/bash

# =============================================================================

# Script: scripts/build-wine.sh

# Description: Build patched Wine for Endfield compatibility

# Author: stoicswe

# Date: 2026-09-23

# =============================================================================

set -euo pipefail

# Configuration

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

# Functions

build_deps() {
    log "Building dependencies..."

# Implementation

}

build_wine() {
    log "Building Wine..."

# Implementation

}

# Main execution

main() {
    case "${1:-all}" in
        "deps")
            build_deps
            ;;
        "fetch")
            build_fetch
            ;;
        "apply")
            build_apply
            ;;
        "configure")
            build_configure
            ;;
        "build")
            build_build
            ;;
        "all")
            build_deps
            build_fetch
            build_apply
            build_configure
            build_build
            ;;
        *)
            error "Unknown build target: $1"
            echo "Usage: $0 {deps|fetch|apply|configure|build|all}"
            exit 1
            ;;
    esac
}

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```bash

---

## Project Structure & Architecture

### Directory Structure

```text
Endfield_FineWine/
├── docs/                    # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── ... (20+ documentation files)
│
├── scripts/                 # Development scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── tests/
│   │   └── test-msync-waitall.py
│   └── README.md
│
├── patches/                 # Wine patches (LGPL)
│   ├── stage1-macos/        # Rosetta fixes
│   ├── stage2-dwproton/     # ACE anti-cheat patches
│   └── README.md
│
├── patcher-app/             # GUI patcher (MIT)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       └── ContentView.swift
│   └── README.md
│
├── mod-injection/           # Modding research (MIT)
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   └── ... (10+ research files)
│
├── .github/                 # GitHub workflows
│   ├── workflows/
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/
│       ├── generate-wiki.py
│       └── generate-release-notes.py
│
├── LICENSE
├── README.md
└── ... (other project files)
```javascript

### Architecture Overview

#### Core Components

1. **Patched Wine Modules**
  - `ntdll.so`: Rosetta signal handling fixes + QPC timing
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe`: 17 NT kernel function backports

2. **Graphics Translation Pipeline**
  - DXMT (D3D11 → Metal)
  - D3DMetal (DirectX → Metal)
  - DXVK (DirectX → Vulkan → MoltenVK)

3. **Anti-Cheat System**
  - VMProtect/TenProtect compatibility
  - ACE kernel driver integration
  - Timing and synchronization fixes

#### Key Technologies

```mermaid
graph TB
    A[Endfield.exe] --> B[Unity Engine]
    B --> C{Renderer Choice}
    C -->|DX11| D[DXMT/D3DMetal]
    C -->|Vulkan| E[DXVK + MoltenVK]
    C -->|DX12| F[vkd3d + MoltenVK]
    
    D --> G[Apple Silicon GPU]
    E --> G
    F --> G
    
    A --> H[ACE Anti-Cheat]
    H --> I[Kernel Backports]
    H --> J[Timing Fixes]
    H --> K[Rosetta Fixes]
```html

---

## Testing Procedures

### Test Suite Structure

#### Unit Tests

```python

# tests/test_msync_waitall.py

"""
Test MSync waitall functionality.
"""

import unittest
import time
from unittest.mock import patch, MagicMock

class TestMSyncWaitall(unittest.TestCase):
    """Test MSync waitall implementation."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.mock_msync = MagicMock()
        self.patcher = patch('module.msync', self.mock_msync)
        self.mock_msync_instance = self.patcher.start()
    
    def tearDown(self):
        """Clean up test fixtures."""
        self.patcher.stop()
    
    def test_waitall_with_timeout(self):
        """Test waitall with timeout."""
        self.mock_msync_instance.waitall.return_value = True
        
        from module import waitall_function
        result = waitall_function(timeout=5.0)
        
        self.mock_msync_instance.waitall.assert_called_once_with(timeout=5.0)
        self.assertTrue(result)
    
    def test_waitall_without_timeout(self):
        """Test waitall without timeout."""
        self.mock_msync_instance.waitall.return_value = False
        
        from module import waitall_function
        result = waitall_function()
        
        self.mock_msync_instance.waitall.assert_called_once_with()
        self.assertFalse(result)
    
    def test_waitall_exception_handling(self):
        """Test waitall exception handling."""
        self.mock_msync_instance.waitall.side_effect = RuntimeError("Test error")
        
        from module import waitall_function
        with self.assertRaises(RuntimeError):
            waitall_function(timeout=1.0)
```python

#### Integration Tests

```bash

# !/bin/bash

# scripts/run_tests.sh

# Run comprehensive test suite for Endfield_FineWine

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

echo "🧪 Running Endfield_FineWine test suite..."

# Python tests

if command -v python3 &> /dev/null; then
    echo "🐍 Running Python tests..."
    cd "$PROJECT_ROOT"
    python3 -m pytest scripts/tests/ -v
else
    echo "⚠️  Python3 not found, skipping Python tests"
fi

# Shell script linting

echo "🔍 Checking shell script syntax..."
for script in "$PROJECT_ROOT/scripts"/*.sh; do
    if [[ -f "$script" ]]; then
        bash -n "$script" || {
            echo "❌ Syntax error in $script"
            exit 1
        }
    fi
done

echo "✅ All tests passed!"
```python

### Test Coverage

```python

# scripts/tests/__init__.py

"""
Test coverage configuration for Endfield_FineWine.
"""

import coverage
import pytest

def run_tests_with_coverage():
    """Run tests with coverage reporting."""
    cov = coverage.Coverage(
        source=['scripts'],
        omit=[
            'scripts/tests/*',
            'scripts/*/__pycache__/*',
            'scripts/*/*.pyc'
        ]
    )
    
    cov.start()
    
# Run tests

    exit_code = pytest.main([
        'scripts/tests/',
        '-v',
        '--tb=short'
    ])
    
    cov.stop()
    cov.save()
    
# Generate reports

    cov.report()
    cov.xml_report(outfile='coverage.xml')
    cov.html_report(directory='htmlcov')
    
    return exit_code

if __name__ == '__main__':
    exit(run_tests_with_coverage())
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml

# .github/workflows/build.yml

name: Build and Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  test:
    runs-on: macos-latest
    strategy:
      matrix:
        python-version: [3.8, 3.9, "3.10", "3.11"]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements-dev.txt
    
    - name: Run Python tests
      run: |
        python -m pytest scripts/tests/ -v --cov=scripts --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
        flags: unittests
        name: codecov-umbrella
    
    - name: Check shell script syntax
      run: |
        for script in scripts/*.sh; do
          if [[ -f "$script" ]]; then
            bash -n "$script" || exit 1
          fi
        done
    
    - name: Run integration tests
      run: |
        ./scripts/run_tests.sh

  build-wine:
    runs-on: macos-latest
    needs: test
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Set up environment
