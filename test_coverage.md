# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, including anti-cheat support and graphics optimization.

---

## 1. Development Environment Setup

### Prerequisites

#### System Requirements

- **macOS**: 15 (Sequoia) or newer (tested on 26.5, 27.0)
- **Hardware**: Apple Silicon (M-series), Intel not supported
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver**: Version 26.3 (licensed from codeweavers.com)

#### Development Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required Homebrew packages

brew install bison mingw-w64 meson pkg-config git make flex
```python

#### Python Environment

```bash

# Create and activate virtual environment

python3 -m venv endfield_env
source endfield_env/bin/activate

# Install project dependencies

pip install -r requirements.txt
```python

### Build Environment Setup

#### CrossOver Wine Build

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build patched Wine

./scripts/build-wine.sh all  # ~20-60 minutes

# Or step-by-step

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

#### Development Configuration

```bash

# Set environment variables

export CX_ROOT="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Verify setup

$CX_ROOT/bin/wine --version
```python

---

## 2. Coding Standards and Guidelines

### Python Standards

#### Style Guide

- **PEP 8 Compliance**: Use black formatter for code formatting
- **Type Hints**: Include type annotations for all public functions
- **Docstrings**: Follow Google style docstrings

#### Example Function

```python
def process_game_launch(
    bottle_name: str,
    graphics_backend: str = "d3dmetal",
    enable_msync: bool = True
) -> dict:
    """
    Process game launch configuration.
    
    Args:
        bottle_name: Name of the Wine bottle
        graphics_backend: Graphics backend to use
        enable_msync: Whether to enable MSync
        
    Returns:
        Dictionary with launch configuration
    """
    config = {
        "bottle": bottle_name,
        "backend": graphics_backend,
        "msync": enable_msync,
        "timestamp": datetime.now().isoformat()
    }
    return config
```python

### Shell Script Standards

#### Bash Conventions

- Use `#!/usr/bin/env bash` shebang
- Use `set -euo pipefail` for error handling
- Use functions for reusable code blocks
- Include usage documentation at the top

#### Example Script Structure

```bash

# !/usr/bin/env bash

set -euo pipefail

# Configuration

readonly SCRIPT_NAME="$(basename "$0")"
readonly LOG_FILE="logs/${SCRIPT_NAME}.log"

# Functions

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

error() {
    log "ERROR: $*"
    exit 1
}

# Main execution

main() {
    log "Starting $SCRIPT_NAME"

# Implementation here

}

# Execute main function

main "$@"
```javascript

### Documentation Standards

#### Markdown Documentation

- Use `#` for main headings, `##` for subheadings
- Maintain consistent heading hierarchy
- Include examples and code snippets with proper formatting
- Use tables for comparisons and configurations

---

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── scripts/              # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── patches/              # Wine patches
│   ├── x64/
│   │   ├── stage1-macos/
│   │   └── stage2-dwproton/
│   └── README.md
├── docs/                # Documentation
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── troubleshooting.md
├── patcher-app/         # GUI patcher
│   ├── Sources/
│   └── README.md
├── mod-injection/       # Modding research
├── project-information/ # Engineering notes
└── LICENSE, README.md
```python

### Core Components

#### Wine Module Swap Architecture

```python

# Core patched modules

PATCHED_MODULES = {
    "ntdll.so": {
        "path": "lib/wine/x86_64-unix/ntdll.so",
        "purpose": "Rosetta 2 signal handling fixes + NtDelayExecution QPC timing",
        "patches": ["signal_x86_64.c", "sync.c"]
    },
    "kernel32.dll": {
        "path": "lib/wine/x86_64-windows/kernel32.dll",
        "purpose": "KiUser*Dispatcher int3 spoof",
        "patches": ["module.c"]
    },
    "ntoskrnl.exe": {
        "path": "lib/wine/x86_64-windows/ntoskrnl.exe",
        "purpose": "17 ntoskrnl.exe em-backports",
        "patches": ["ntoskrnl.c", "sync.c"]
    }
}
```python

#### Graphics Backend Configuration

```python

# Graphics backend enum

class GraphicsBackend(Enum):
    D3DMETAL = "d3dmetal"
    DXMT = "dxmt"
    DXVK = "dxvk"
    AUTO = "auto"

# Backend-specific settings

BACKEND_CONFIGS = {
    GraphicsBackend.D3DMETAL: {
        "cx_backend": "d3dmetal",
        "dlss_enabled": True,
        "msync_enabled": True,
        "recommended_settings": "Very Low to Medium"
    },
    GraphicsBackend.DXMT: {
        "cx_backend": "dxmt",
        "dlss_enabled": False,  # Requires NGX fix
        "msync_enabled": True,
        "recommended_settings": "Low to Medium"
    }
}
```text

---

## 4. Testing Procedures

### Test Suite Structure

#### Test Categories

```python

# tests/test_endfield_integration.py

import pytest
from unittest.mock import patch, MagicMock

class TestEndfieldIntegration:
    """Integration tests for Endfield FineWine compatibility."""
    
    @pytest.fixture
    def mock_wine_environment(self):
        """Mock Wine environment for testing."""
        with patch('scripts.launch-endfield.sh.wine') as mock_wine:
            mock_wine.return_value = MagicMock()
            yield mock_wine
    
    def test_game_launch_with_d3dmetal(self, mock_wine_environment):
        """Test game launch with D3DMetal backend."""
        from scripts.launch-endfield.sh import launch_game
        
        result = launch_game(
            bottle_name="Arknights Endfield",
            graphics_backend="d3dmetal",
            force_d3d11=True
        )
        
        assert result["success"] == True
        assert result["backend"] == "d3dmetal"
        mock_wine_environment.assert_called_once()
    
    def test_ace_anti_cheat_initialization(self):
        """Test ACE anti-cheat initialization."""
        from scripts.build-wine.sh import apply_ace_patches
        
# Mock the Wine build process

        with patch('scripts.build-wine.sh.build_wine') as mock_build:
            apply_ace_patches()
            mock_build.assert_called_once_with("ace")
    
    def test_rosetta_signal_fixes(self):
        """Test Rosetta 2 signal handling fixes."""
        from patches.x64.stage1-macos import signal_fixes
        
# Verify NOP handling

        assert signal_fixes.handle_0f_1f_nop(0x0F, 0x1F, 0xC1) == True
        
# Verify privileged instruction detection

        assert signal_fixes.is_privileged_instruction(0x0F, 0x01) == True  # mov cr3
```bash

#### Test Scripts

##### Automated Test Runner

```bash

# !/usr/bin/env bash

# scripts/run-tests.sh

set -euo pipefail

# Colors for output

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${GREEN}Running Endfield_FineWine Tests...${NC}"

# Unit tests

echo -e "${YELLOW}Running unit tests...${NC}"
python -m pytest tests/ -v --tb=short

# Integration tests

echo -e "${YELLOW}Running integration tests...${NC}"
python -m pytest integration_tests/ -v --tb=short

# Build verification

echo -e "${YELLOW}Verifying build integrity...${NC}"
./scripts/build-wine.sh --verify

# Test results summary

echo -e "${GREEN}Test execution completed.${NC}"
echo "Results saved to: test-results.log"
```python

#### Test Coverage

```python

# tests/__init__.py

"""
Test suite for Endfield_FineWine compatibility layer.
"""

from .test_integration import TestEndfieldIntegration
from .test_wine_patches import TestWinePatches
from .test_graphics_backends import TestGraphicsBackends
from .test_ace_compatibility import TestACECompatibility

# Test configuration

TEST_CONFIG = {
    "test_root": "/path/to/tests",
    "coverage_threshold": 80,
    "timeout_seconds": 300,
    "parallel_tests": True
}
```python

---

## 5. CI/CD Pipeline

### GitHub Actions Workflow

#### Workflow Files

```yaml

# .github/workflows/build.yml

name: Endfield FineWine Build
on:
  push:
    branches: [main, develop]
  pull_request:
    types: [opened]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        
      - name: Set up environment
        run: |
          brew install bison mingw-w64 pkg-config
          export PATH="/usr/local/opt/bison/bin:$PATH"
          
      - name: Build Wine
        run: ./scripts/build-wine.sh all
        timeout: 60
        
      - name: Test patches
        run: ./scripts/test-patches.sh
        
      - name: Create bottle
        run: ./scripts/create-bottle.sh
        
      - name: Upload artifacts
        uses: actions/upload-artifact@v2
        with:
          name: endfield-build
          path: build/
```yaml

#### Test Workflow

```yaml

# .github/workflows/test.yml

name: Endfield FineWine Tests
on:
  pull_request:
    types: [opened]

jobs:
  unit-tests:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up Python
        run: |
          python3 -m venv venv
          ./venv/bin/pip install -r requirements.txt
          
      - name: Run unit tests
        run: |
          ./venv/bin/python -m pytest tests/ -v --cov=scripts --cov-report=xml
          
      - name: Upload test results
        uses: actions/upload-artifact@v2
        with:
          name: test-results
          path: test-results.xml
          
      - name: Notify on failure
        if: failure()
        run: |
          echo "Unit tests failed!"

# Send notification to Slack/Teams

```bash

### Continuous Integration Scripts

##### Build Verification Script

```bash

# !/usr/bin/env bash

# scripts/ci-verify.sh

set -euo pipefail

# Verify build integrity

verify_build() {
    local build_dir="$1"
    local required_files=(
        "bin/wine"
        "lib/wine/x86_64-unix/ntdll.so"
        "lib/wine/x86_64-windows/kernel32.dll"
        "lib/wine/x86_64-windows/ntoskrnl.exe"
    )
    
    for file in "${required_files[@]}"; do
        if [[ ! -f "$build_dir/$file" ]]; then
            echo "ERROR: Required file not found: $file"
            exit 1
        fi
    done
    
    echo "Build verification passed"
}

# Test patch application

test_patch_application() {
    local patch_dir="$1"
    local target_dir="$2"
    
    for patch_file in "$patch_dir"/*.patch; do
        if [[ ! -f "$patch_file" ]]; then continue; fi
        
        echo "Testing patch: $patch_file"
        if ! git apply --check "$patch_file" --directory="$target_dir"; then
            echo "ERROR: Patch application failed: $patch_file"
            exit 1
        fi
    done
    
    echo "Patch application verification passed"
}

# Main CI verification

main() {
    local build_dir="./build/wine-build64"
    local patches_dir="./patches"
    
    echo "Starting CI verification..."
    
    verify_build "$build_dir"
    test_patch_application "$patches_dir" "$build_dir"
    
    echo "CI verification completed successfully"
}

main "$@"
```bash

---

## 6. Contribution Guidelines

### Forking and Pull Requests

#### Contribution Process

```markdown
1. Fork the repository
2. Create feature branch from `develop`
3. Make your changes
4. Run tests locally
5. Commit changes with descriptive commit messages
6. Push to your fork
7. Create Pull Request
```text

#### Pull Request Template

```markdown
title: [Component] - [Description]
description: |
  Brief description of changes (max 50 words)
  
  Details:
  - List specific changes made
  - Any breaking changes
  - Testing performed
  - Related issues
  
tests:
  - Unit tests: ✅ passed
  - Integration tests: ✅ passed
  - Manual verification: ✅ completed
  
documentation:
  - API docs: ✅ updated
  - User guide: ✅ updated
  - Examples: ✅ added
  
breaking_changes: false
```json

### Code Review Checklist

#### Pull Request Review Criteria

```markdown

## Code Review Checklist

### ✅ Code Quality

- [ ] Code follows project style guidelines
- [ ] Type hints present for public functions
- [ ] Docstrings follow Google style
- [ ] No linting errors
- [ ] Tests cover new functionality

### ✅ Functionality

- [ ] New features work as expected
- [ ] Existing functionality preserved
- [ ] Edge cases handled
- [ ] Error conditions tested

### ✅ Documentation

- [ ] README updated if needed
- [ ] Docstrings updated
- [ ] Examples added/updated
- [ ] API documentation generated

### ✅ Testing

- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Performance benchmarks met

### ✅ Security

- [ ] No sensitive data exposed
- [ ] Dependencies updated
- [ ] Input validation present
```text

---

## 7. Debugging and Troubleshooting

### Common Issues and Solutions

#### Issue: Game Launch Fails with White Screen

```bash

# Debug script

scripts/debug-launch.sh "Arknights Endfield" "d3dmetal"

# Usage

./scripts/debug-launch.sh <bottle_name> <graphics_backend>
```python

#### Issue: ACE Anti-Cheat Errors

```python

# scripts/debug-ace.py

import subprocess
import json

def debug_ace_issues():
    """Debug ACE anti-cheat initialization problems."""
    
# Check Wine modules

    modules = ["ntdll.so", "kernel32.dll", "ntoskrnl.exe"]
    for module in modules:
        if not check_module_present(module):
            print(f"❌ Missing module: {module}")
            return False
    
# Check ACE services

    ace_services = check_ace_services()
    if not ace_services["ace_setup"] or not ace_services["ace_service"]:
        print("❌ ACE services not running")
        return False
    
    print("✅ ACE initialization appears healthy")
    return True

def check_module_present(module_name):
    """Check if a Wine module is present in the bottle."""
    bottle_path = get_bottle_path("Arknights Endfield")
    module_path = f"{bottle_path}/drive_c/windows/system32/{module_name}"
    return os.path.exists(module_path)
```python

#### Issue: Graphics Backend Not Working

```bash

# scripts/debug-graphics.sh

# !/usr/bin/env bash

BOTTLE="Arknights Endfield"
LOG_FILE="graphics-debug.log"

echo "=== Graphics Debug Script ===" > "$LOG_FILE"
echo "Bottle: $BOTTLE" >> "$LOG_FILE"

# Check bottle configuration

if [[ -f "$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLE/cxbottle.conf" ]]; then
    echo "Bottle configuration:" >> "$LOG_FILE"
    cat "$HOME/Library/Application Support/CrossOver/Bottles/$BOTTLE/cxbottle.conf" >> "$LOG_FILE"
else
    echo "❌ Bottle configuration not found" >> "$LOG_FILE"
fi

# Check Wine logs

echo -e "\n=== Wine Logs ===" >> "$LOG_FILE"
if [[ -f "$HOME/Library/Logs/CrossOver/wine.log" ]]; then
    tail -50 "$HOME/Library/Logs/CrossOver/wine.log" >> "$LOG_FILE"
else
    echo "❌ Wine log not found" >> "$LOG_FILE"
fi

echo "Debug information written to: $LOG_FILE"
```bash

### Debugging Tools

#### Environment Setup for Debugging

```bash

# scripts/debug-env.sh

# !/usr/bin/env bash

#
