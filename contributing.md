# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" status reported by CodeWeavers by implementing anti-cheat compatibility fixes, graphics translation optimizations, and novel Rosetta 2 bug fixes.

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
10. [Development Tools and Resources](#development-tools-and-resources)

---

## Development Environment Setup

### System Requirements

#### Minimum Specifications

```bash

# macOS

macOS 15 (Sequoia) or newer recommended
macOS 27.0 tested

# Hardware

Apple Silicon (M-series) - Intel not supported
- M4 Pro with 24 GB Unified Memory (tested)
- Actively cooled Mac required (MacBook Air off-limits)

# Software

- CrossOver 26.3 (licensed)
- Rosetta 2 (required for x86_64 Wine)
- Xcode Command Line Tools
- Homebrew (Apple Silicon, `/opt/homebrew`)
```bash

#### Development Environment Setup Script

```bash

# !/bin/bash

# scripts/setup-dev-env.sh

# Install system dependencies

if [[ $(uname -m) == "arm64" ]]; then
    echo "Setting up Apple Silicon development environment..."
    
# Install Homebrew if not present

    if ! command -v brew &> /dev/null; then
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
n    fi
    
# Install required packages

    brew install git cmake make pkg-config mingw-w64 bison
    
# Verify Rosetta 2

    if ! sysctl -n sysctl.proc_translated | grep -q "1"; then
        echo "ERROR: Rosetta 2 not installed. Please run: softwareupdate --install-rosetta --agree-to-license"
        exit 1
    fi
    
    echo "✅ Development environment ready"
else
    echo "ERROR: This project only supports Apple Silicon Macs"
    exit 1
fi
```bash

### Development Workflow

#### Branch Strategy

```bash

# Feature branches

git checkout -b feature/your-feature

# Hotfix branches (for urgent fixes)

git checkout -b hotfix/critical-bug

# Release branches

git checkout -b release/v1.2.3

# Main development branch

git checkout main
```bash

#### Local Development Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git Endfield_FineWine
cd Endfield_FineWine

# Setup development bottle for testing

./scripts/create-dev-bottle.sh

# Build the patched Wine

./scripts/build-wine.sh all

# Test the build

./scripts/test-dev-build.sh
```python

---

## Coding Standards and Guidelines

### Code Style

#### Python Scripts

```python

# !/usr/bin/env python3

"""
Endfield_FineWine Python utilities
Copyright (c) 2026 The Endfield_FineWine Authors
License: MIT
"""

import argparse
import subprocess
import sys
from pathlib import Path

def main():
    parser = argparse.ArgumentParser(description='Endfield_FineWine development utilities')
    parser.add_argument('--verbose', '-v', action='store_true',
                      help='Enable verbose output')
    parser.add_argument('--dry-run', action='store_true',
                     help='Show what would be done without executing')
    
    args = parser.parse_args()
    
    if args.verbose:
        print("Verbose mode enabled")
    
# Implementation here

    return 0

if __name__ == '__main__':
    sys.exit(main())
```bash

#### Shell Scripts

```bash

# !/bin/bash

# scripts/example.sh

set -euo pipefail

# Configuration

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

# Logging function

log() {
    local level="$1"
    shift
    local message="$*"
    
    case "$level" in
        "ERROR") echo "❌ $message" >&2 ;;
        "WARN") echo "⚠️ $message" >&2 ;;
        "INFO") echo "ℹ️ $message" ;;
        "SUCCESS") echo "✅ $message" ;;
        *) echo "📝 $message" ;;
    esac
}

# Main script logic

main() {
    log "INFO" "Starting script execution"
    
# Script implementation here

    log "SUCCESS" "Script completed successfully"
}

# Execute main function

main "$@"
```javascript

### Documentation Standards

#### Markdown Documentation Structure

```markdown

# Document Title

## Overview

Brief description of the document's purpose and scope.

## Requirements

List of prerequisites or dependencies.

## Setup

Step-by-step instructions for setup.

## Usage

Detailed instructions for using the feature/component.

## Configuration

Configuration options and examples.

## Troubleshooting

Common issues and solutions.

## See Also

Related documents and references.
```bash

### Commit Message Guidelines

```bash

# Conventional Commits format

<type>[optional scope]: <description>

[optional body]

[optional footer]

# Examples

feat: add user authentication
fix: resolve memory leak in parser
docs: update API documentation
chore: update dependencies
refactor: improve code organization
test: add integration tests for database
```json

---

## Project Structure and Architecture

### Repository Layout

```yaml
Endfield_FineWine/
├── .github/                    # GitHub workflows and actions
│   ├── workflows/
│   │   ├── build.yml
│   │   ├── nightly.yml
│   │   └── update-wiki.yml
│   └── scripts/
│       ├── generate-wiki.py
│       └── generate-release-notes.py
├── scripts/                   # Development and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── test-dev-build.sh
│   └── ... (20+ scripts)
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/          # Rosetta 2 fixes
│   │   └── signal_x86_64.c.patch
│   └── stage2-dwproton/       # dw-proton ACE patches
│       └── ... (24 patches)
├── docs/                     # Documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   └── ... (15+ docs)
├── .github/                 # GitHub workflows
│   └── workflows/           # CI/CD pipelines
├── LICENSE
├── CONTRIBUTING.md
├── patches/README.md
└── ... (other project files)
```python

### Key Components

#### 1. Patched Wine Build

```python

# build-wine.sh - Core build script

def build_patched_wine():
    """Build the minimal 64-bit-only Wine with patches"""
    
# Step 1: Dependencies

    install_dependencies()
    
# Step 2: Fetch CrossOver Wine source

    fetch_wine_source()
    
# Step 3: Apply patches

    apply_patches()
    
# Step 4: Configure build

    configure_wine_build()
    
# Step 5: Compile

    compile_wine()
    
# Step 6: Verify build

    verify_build()
```python

#### 2. Module Swap System

```python

# swap-into-crossover.sh - Deploy patches into CrossOver

def swap_modules_into_crossover():
    """Swap the 3 core modules into CrossOver"""
    
# Backup original modules

    backup_original_modules()
    
# Copy patched modules

    copy_patched_modules()
    
# Apply rpath fixes

    apply_rpath_fixes()
    
# Re-sign and verify

    re_sign_and_verify()
```python

#### 3. Bottle Management

```python

# create-bottle.sh - Create game bottle

def create_game_bottle():
    """Create the Arknights Endfield bottle"""
    
# Configure bottle settings

    configure_bottle_settings()
    
# Install Gryphline launcher

    install_launcher()
    
# Set graphics backend

    set_graphics_backend()
```python

#### 4. Anti-Cheat Architecture

```python

# ace-core/ - ACE-CORE driver patches

class ACECorePatches:
    """Patches for ACE-CORE*.sys driver compatibility"""
    
    def __init__(self):
        self.patches = [
            "0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch",
            "0002-...-driver-init-fix.patch",
            "0003-...-lsass-stub.patch",

# ... more patches

        ]
    
    def apply_patches(self):
        """Apply all ACE-CORE patches"""
        for patch in self.patches:
            apply_patch(patch)
```python

### Technical Architecture

#### Graphics Pipeline

```python

# Graphics backend selection

class GraphicsBackend:
    BACKENDS = {
        'd3dmetal': {
            'path': 'lib64/apple_gpt/wine/x86_64-windows/d3d11.dll',
            'description': 'DirectX 11/12 → Metal via GPTK',
            'performance': 'High',
            'requirements': ['GPTK4 optional']
        },
        'dxmt': {
            'path': 'lib/dxmt/x86_64-windows/d3d11.dll',
            'description': 'DirectX 11 → Metal translation',
            'performance': 'Best',
            'requirements': ['-force-d3d11 flag']
        },
        'dxvk': {
            'path': 'lib/dxvk/x86_64-windows/d3d11.dll',
            'description': 'DirectX → Vulkan → MoltenVK',
            'performance': 'Medium',
            'requirements': ['Vulkan support']
        }
    }
```python

#### Anti-Cheat Components

```python

# dw-proton integration

class DWProtonIntegration:
    """Integration of dw-proton ACE patches"""
    
    def __init__(self):
        self.patches = {
            'kernel32': 'int3 dispatcher spoof',
            'ntdll': 'NtDelayExecution QPC timing',
            'ntoskrnl': '17 kernel backports'
        }
    
    def apply_patches(self):
        """Apply dw-proton patches to CrossOver Wine"""
        for module, description in self.patches.items():
            apply_dwproton_patch(module, description)
```python

---

## Testing Procedures

### Test Suite Structure

#### Unit Tests

```python

# tests/test-msync-waitall.py

import unittest
from unittest.mock import patch, MagicMock

class TestMSyncWaitAll(unittest.TestCase):
    """Test MSync waitall functionality"""
    
    def setUp(self):
        """Set up test fixtures"""
        self.mock_ntdll = MagicMock()
        self.mock_kernel32 = MagicMock()
        self.mock_ntoskrnl = MagicMock()
    
    def test_msync_waitall_success(self):
        """Test successful MSync waitall operation"""
        with patch('module.ntdll', self.mock_ntdll):
            result = msync_waitall(1000)
            self.assertTrue(result)
    
    def test_msync_waitall_timeout(self):
        """Test MSync waitall timeout"""
        with patch('module.ntdll', self.mock_ntdll):
            self.mock_ntdll.NtDelayExecution.side_effect = TimeoutError
            result = msync_waitall(100)
            self.assertFalse(result)
    
    def test_msync_waitall_invalid_parameter(self):
        """Test MSync waitall with invalid parameter"""
        with self.assertRaises(ValueError):
            msync_waitall(-1)
```python

#### Integration Tests

```python

# tests/test-integration.py

import unittest
import subprocess
import tempfile
import os

class TestEndfieldIntegration(unittest.TestCase):
    """Integration tests for Endfield_FineWine"""
    
    def setUp(self):
        """Set up integration test environment"""
        self.temp_dir = tempfile.mkdtemp()
        self.bottle_path = os.path.join(self.temp_dir, "test_bottle")
        
    def tearDown(self):
        """Clean up test environment"""
        import shutil
        shutil.rmtree(self.temp_dir)
    
    def test_full_launch_sequence(self):
        """Test complete launch sequence"""

# Create test bottle

        self.create_test_bottle()
        
# Build patched Wine

        build_result = self.build_patched_wine()
        self.assertTrue(build_result)
        
# Swap modules

        swap_result = self.swap_modules()
        self.assertTrue(swap_result)
        
# Launch game

        launch_result = self.launch_game()
        self.assertTrue(launch_result)
    
    def create_test_bottle(self):
        """Create a test bottle for integration testing"""

# Implementation details

        pass
    
    def build_patched_wine(self):
        """Build patched Wine for testing"""

# Implementation details

        pass
    
    def swap_modules(self):
        """Swap modules into test CrossOver"""

# Implementation details

        pass
    
    def launch_game(self):
        """Launch Endfield for testing"""

# Implementation details

        pass
```bash

### Test Scripts

#### Development Test Script

```bash

# !/bin/bash

# scripts/test-dev-build.sh

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"

log() {
    local level="$1"
    shift
    local message="$*"
    
    case "$level" in
        "ERROR") echo "❌ $message" >&2 ;;
        "WARN") echo "⚠️ $message" >&2 ;;
        "INFO") echo "ℹ️ $message" ;;
        "SUCCESS") echo "✅ $message" ;;
        *) echo "📝 $message" ;;
    esac
}

test_patched_wine() {
    log "INFO" "Testing patched Wine build..."
    
# Test 1: Verify Wine binary exists

    if [[ ! -f "$PROJECT_ROOT/build/wine-build64/bin/wine" ]]; then
        log "ERROR" "Patched Wine binary not found"
        return 1
    fi
    log "SUCCESS" "Patched Wine binary found"
    
# Test 2: Verify Wine version

    if ! "$PROJECT_ROOT/build/wine-build64/bin/wine" --version > /dev/null 2>&1; then
        log "ERROR" "Patched Wine --version failed"
        return 1
    fi
    log "SUCCESS" "Patched Wine --version works"
    
# Test 3: Verify Wine can list modules

    if ! "$PROJECT_ROOT/build/wine-build64/bin/wine" --listdlls > /dev/null 2>&1; then
        log "WARN" "Patched Wine --listdlls failed (may be normal)"
    fi
    
    log "SUCCESS" "Patched Wine build tests passed"
}

test_module_swap() {
    log "INFO" "Testing module swap functionality..."
    
# Test 1: Verify patched modules exist

    local modules=(
        "x86_64-unix/ntdll.so"
        "x86_64-windows/kernel32.dll"
        "x86_64-windows/ntoskrnl.exe"
    )
    
    for module in "${modules[@]}"; do
        if [[ ! -f "$PROJECT_ROOT/build/wine-build64/dlls/$module" ]]; then
            log "ERROR" "Patched module $module not found"
            return 1
        fi
    done
    
    log "SUCCESS" "All patched modules found"
    
# Test 2: Verify module signatures

    for module in "${modules[@]}"; do
        if ! codesign --verify --deep --strict "$PROJECT_ROOT/build/wine-build64/dlls/$module" > /dev/null 2>&1; then
            log "WARN" "Module $module signature verification failed (may be normal for ad-hoc)"
        fi
    done
    
    log "SUCCESS" "Module swap tests passed"
}

run_all_tests() {
    log "INFO" "Running all development tests..."
    
    test_patched_wine || return 1
    test_module_swap || return 1
    
    log "SUCCESS" "All development tests passed!"
}

run_all_tests
```python

---

## CI/CD Pipeline

### GitHub Actions Workflow

#### Build Workflow

```yaml

# .github/workflows/build.yml

name: Build Endfield_FineWine

on:
  push:
    branches: [main, release/*]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-14 # macOS Sonoma (required for CrossOver 27)
    strategy:
      matrix:
        arch: [arm64]
    
    steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - name: Set up environment
