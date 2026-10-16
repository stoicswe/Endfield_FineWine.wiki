# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" status that CodeWeavers assigned to the game on macOS.

**Key Features:**
- Patches CrossOver Wine to bypass ACE anti-cheat restrictions
- Implements two novel Rosetta 2 bug fixes
- Provides surgical module replacement for minimal compatibility
- Supports multiple graphics backends (D3DMetal, DXMT, DXVK)
- Includes comprehensive testing and CI/CD infrastructure

---

## 1. Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS

macOS 15 (Sequoia) or newer recommended
Apple Silicon (M-series) - Intel not supported
24 GB+ RAM recommended for optimal performance

# Development Tools

brew install git cmake make pkg-config bison
brew install mingw-w64 meson

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

#### CrossOver Installation

```bash

# Licensed CrossOver 26.3 (required for Wine ABI compatibility)

# Download from: https://www.codeweavers.com/crossover

# Install to /Applications/CrossOver.app

```bash

#### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Development Environment Setup Script

```bash

# !/bin/bash

# setup-dev-env.sh - Complete development environment setup

set -e

echo "🔧 Setting up Endfield_FineWine development environment..."

# Check macOS version

if [[ $(sw_vers -productVersion) < "15" ]]; then
    echo "❌ macOS 15+ required. Please upgrade."
    exit 1
fi

# Check for Rosetta 2

if ! arch -x86_64 true 2>/dev/null; then
    echo "❌ Rosetta 2 not installed. Please install:"
    echo "   softwareupdate --install-rosetta --agree-to-license"
    exit 1
fi

# Check for Homebrew

if ! command -v brew &> /dev/null; then
    echo "❌ Homebrew not found. Please install from https://brew.sh"
    exit 1
fi

# Install dependencies

echo "📦 Installing dependencies..."
brew install git cmake make pkg-config bison
brew install mingw-w64 meson

# Verify installations

echo "✅ Verifying installations..."
arch -x86_64 cmake --version
arch -x86_64 make --version
arch -x86_64 meson --version

echo "🎉 Development environment setup complete!"
echo "📝 Next steps:"
echo "   1. Clone the repository"
echo "   2. Run ./scripts/build-wine.sh all"
echo "   3. Run ./scripts/swap-into-crossover.sh"
```python

---

## 2. Coding Standards and Guidelines

### Language Standards

#### Python (Scripts)

```python

# !/usr/bin/env python3

"""
Endfield_FineWine - Arknights: Endfield compatibility patches
Copyright (C) 2026 The Endfield_FineWine Contributors
License: MIT
"""

import os
import sys
import argparse
import logging
from pathlib import Path
from typing import Optional, List, Dict, Any

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

class EndfieldPatcher:
    """Main patcher class for Endfield compatibility."""
    
    def __init__(self, config_file: Optional[str] = None):
        self.config = self._load_config(config_file)
        self.logger = logging.getLogger(self.__class__.__name__)
    
    def _load_config(self, config_file: Optional[str]) -> Dict[str, Any]:
        """Load configuration from file or defaults."""
        default_config = {
            'verbose': False,
            'backup': True,
            'dry_run': False
        }
        
        if config_file and Path(config_file).exists():

# Load from config file (implementation depends on format)

            pass
            
        return {**default_config, **(config_file or {})}
    
    def apply_patches(self, target_path: str) -> bool:
        """Apply patches to target path."""
        try:
            self.logger.info(f"Applying patches to {target_path}")

# Implementation here

            return True
        except Exception as e:
            self.logger.error(f"Failed to apply patches: {e}")
            return False
```bash

#### Shell Scripts (Primary Build System)

```bash

# !/bin/bash

# scripts/build-wine.sh - Build CrossOver Wine with patches

set -euo pipefail

# Configuration

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly REPO_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
readonly BUILD_DIR="$REPO_ROOT/build"
readonly WINE_SRC_DIR="$BUILD_DIR/wine-src"

# Colors for output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Logging functions

log_info() {
    echo -e "${GREEN}[INFO]${NC} $*"
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $*"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $*"
}

# Main build stages

build_deps() {
    log_info "Building dependencies..."

# Implementation for dependency installation

}

fetch_wine() {
    log_info "Fetching CrossOver Wine source..."

# Implementation for Wine source download

}

apply_patches() {
    log_info "Applying patches to Wine source..."

# Implementation for patch application

}

configure_wine() {
    log_info "Configuring Wine build..."

# Implementation for Wine configuration

}

build_wine() {
    log_info "Building Wine..."

# Implementation for Wine compilation

}

# Stage execution

case "${1:-all}" in
    deps)
        build_deps
        ;;
    fetch)
        fetch_wine
        ;;
    apply)
        apply_patches
        ;;
    configure)
        configure_wine
        ;;
    build)
        build_wine
        ;;
    all)
        build_deps
        fetch_wine
        apply_patches
        configure_wine
        build_wine
        ;;
    *)
        log_error "Unknown stage: $1"
        log_error "Usage: $0 {deps|fetch|apply|configure|build|all}"
        exit 1
        ;;
esac
```python

### Code Style Guidelines

#### File Naming Conventions

- **Scripts**: `scripts/*.sh` (snake_case for functions)
- **Python**: `scripts/*.py` (snake_case for modules)
- **Documentation**: `docs/*.md` (kebab-case)
- **Configuration**: `*.conf`, `*.json`, `*.yaml` (snake_case)

#### Directory Structure

```javascript
Endfield_FineWine/
├── scripts/              # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── patches/              # Wine patches
│   ├── stage1-macos/
│   └── stage2-dwproton/
├── docs/                 # Documentation
│   ├── installation.md
│   ├── technical.md
│   └── performance.md
├── .github/             # CI/CD configuration
│   ├── workflows/
│   └── scripts/
├── tests/               # Test suite
└── README.md
```yaml

### Documentation Standards

#### Markdown Formatting

- Use heading hierarchy: `#`, `##`, `###`, etc.
- Code blocks: Use backticks for inline code, triple backticks for blocks
- Tables: Use GitHub-flavored markdown tables
- Lists: Use proper indentation for nested lists
- Links: Use descriptive text, absolute paths preferred

#### Comment Standards

```python

# Good: Clear, descriptive comment

def apply_patches(self, target_path: str) -> bool:
    """Apply patches to target path.
    
    Args:
        target_path: Path to target application
        
    Returns:
        bool: True if patches applied successfully, False otherwise
    """
    try:
        self.logger.info(f"Applying patches to {target_path}")

# Implementation here

        return True
    except Exception as e:
        self.logger.error(f"Failed to apply patches: {e}")
        return False

# Bad: Vague comment

def apply_patches(self, target_path):  # unclear what happens

# apply patches

```python

---

## 3. Project Structure and Architecture

### Core Components

#### 1. Wine Build System

```mermaid
graph TB
    A[Homebrew Dependencies] --> B[Custom Wine Build]
    B --> C[Minimal 64-bit Wine]
    C --> D[Three Patched Modules]
    D --> E[ntdll.so - Rosetta fixes + QPC timing]
    D --> F[kernel32.dll - int3 dispatcher spoof]
    D --> G[ntoskrnl.exe - 17 em-backports]
    
    H[CrossOver.app] --> I[Module Swap]
    I --> J[Patched CrossOver_Endfield_Patch.app]
    J --> K[Bottle Creation]
    K --> L[Game Installation]
```python

#### 2. Module Swap Architecture

```python
class ModuleSwap:
    """Handles surgical module replacement in CrossOver."""
    
    def __init__(self, crossover_path: str):
        self.crossover_path = crossover_path
        self.backup_dir = f"{crossover_path}_backup"
        
    def swap_modules(self):
        """Swap the three core Wine modules with patched versions."""
        modules = {
            'x86_64-unix/ntdll.so': 'dlls/ntdll/ntdll.so',
            'x86_64-windows/kernel32.dll': 'dlls/kernel32/x86_64-windows/kernel32.dll',
            'x86_64-windows/ntoskrnl.exe': 'dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe'
        }
        
        for crossover_path, source_path in modules.items():
            full_crossover_path = f"{self.crossover_path}/Contents/SharedSupport/CrossOver/lib/wine/{crossover_path}"
            full_source_path = f"{self.repo_root}/{source_path}"
            
# Backup original

            if os.path.exists(full_crossover_path):
                os.rename(full_crossover_path,
                         f"{self.backup_dir}/{os.path.basename(full_crossover_path)}.cxorig")
            
# Copy patched module

            os.makedirs(os.path.dirname(full_crossover_path), exist_ok=True)
            shutil.copy2(full_source_path, full_crossover_path)
            
# Apply rpath for ntdll.so

            if crossover_path == 'x86_64-unix/ntdll.so':
                self._add_rpath(full_crossover_path)
    
    def _add_rpath(self, module_path: str):
        """Add required rpath for cxcompatdb.so loading."""

# Implementation using install_name_tool

        pass
```python

#### 3. Graphics Backend System

```python
class GraphicsBackend:
    """Manages graphics backend selection and configuration."""
    
    BACKENDS = {
        'd3dmetal': {
            'path': 'lib64/apple_gptk/wine/x86_64-windows/d3d11.dll',
            'description': 'DirectX 11 → Metal via Apple\'s GPTK',
            'requirements': ['GPTK4 optional']
        },
        'dxmt': {
            'path': 'lib/dxmt/x86_64-windows/d3d11.dll',
            'description': 'DirectX 11 → Metal via DXMT',
            'requirements': ['GPTK4 not required']
        },
        'dxvk': {
            'path': 'lib/dxvk/x86_64-windows/d3d11.dll',
            'description': 'DirectX 11 → Vulkan → MoltenVK',
            'requirements': ['GPTK4 not required']
        }
    }
    
    def __init__(self, backend_name: str = 'd3dmetal'):
        if backend_name not in self.BACKENDS:
            raise ValueError(f"Unsupported backend: {backend_name}")
        
        self.backend_name = backend_name
        self.config = self.BACKENDS[backend_name]
    
    def get_backend_path(self, crossover_root: str) -> str:
        """Get full path to backend DLL."""
        return f"{crossover_root}/{self.config['path']}"
    
    def validate_requirements(self) -> bool:
        """Validate backend requirements."""

# Implementation for checking GPTK4 availability, etc.

        pass
```html

### Architecture Documentation

#### Technical Architecture Overview

```mermaid
flowchart TD
    A[Game] --> B[Endfield.exe]
    B --> C[Unity Engine]
    C --> D[Graphics Renderer]
    D --> E{Renderer Choice}
    E --> F[DirectX 11 - Force]
    E --> G[DirectX 12 - White Screen]
    E --> H[Vulkan - Experimental]
    
    F --> I[CrossOver Backend]
    G --> I
    H --> I
    
    I --> J{Backend Type}
    J --> K[D3DMetal]
    J --> L[DXMT]
    J --> M[DXVK]
    
    K --> N[Apple D3DMetal Framework]
    L --> O[DXMT Translation Layer]
    M --> P[DXVK → MoltenVK]
    
    N --> Q[Apple Silicon GPU]
    O --> Q
    P --> R[Apple Silicon GPU]
    
    S[ACE Anti-Cheat] --> T[Patched Wine Modules]
    T --> U[Rosetta 2 Bug Fixes]
    T --> V[dw-proton Anti-Cheat Port]
    U --> W[VMProtect NOP Handling]
    U --> X[Privileged Instruction Classification]
    V --> Y[17 ntoskrnl.exe Backports]
    V --> Z[KiUser*Dispatcher Int3 Spoof]
    V --> AA[NtDelayExecution QPC Timing]
```html

---

## 4. Testing Procedures

### Test Suite Structure

#### Test Categories

```python
class TestCategories:
    """Test category definitions."""
    
    UNIT_TESTS = [
        'tests/test_ntdll_patches.py',
        'tests/test_kernel32_patches.py',
        'tests/test_ntoskrnl_patches.py',
        'tests/test_rosetta_fixes.py'
    ]
    
    INTEGRATION_TESTS = [
        'tests/test_module_swap.py',
        'tests/test_crossover_integration.py',
        'tests/test_bottle_creation.py'
    ]
    
    PERFORMANCE_TESTS = [
        'tests/test_fps_performance.py',
        'tests/test_memory_usage.py',
        'tests/test_thermal_behavior.py'
    ]
    
    COMPATIBILITY_TESTS = [
        'tests/test_graphics_backends.py',
        'tests/test_mod_support.py',
        'tests/test_ace_compatibility.py'
    ]
```python

#### Unit Test Example

```python
import unittest
from unittest.mock import patch, MagicMock
import sys
import os

# Add project root to path

sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))

from scripts.build_wine import WineBuilder
from scripts.swap_into_crossover import ModuleSwapper

class TestWineBuilder(unittest.TestCase):
    """Test Wine builder functionality."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.builder = WineBuilder()
        self.test_dir = "/tmp/test_wine_build"
        
    def tearDown(self):
        """Clean up after tests."""
        import shutil
        if os.path.exists(self.test_dir):
            shutil.rmtree(self.test_dir)
    
    def test_build_deps(self):
        """Test dependency installation."""
        with patch('scripts.build_wine.brew') as mock_brew:
            self.builder.build_deps()
            mock_brew.install.assert_called()
    
    def test_fetch_wine(self):
        """Test Wine source fetching."""
        with patch('scripts.build_wine.download') as mock_download:
            self.builder.fetch_wine()
            mock_download.assert_called_once()
    
    def test_apply_patches(self):
        """Test patch application."""
        with patch('scripts.build_wine.git') as mock_git:
            self.builder.apply_patches()
            mock_git.apply.assert_called()
    
    def test_configure_wine(self):
        """Test Wine configuration."""
        with patch('scripts.build_wine.subprocess') as mock_subprocess:
            self.builder.configure_wine()
            mock_subprocess.run.assert_called()
    
    def test_build_wine(self):
        """Test Wine compilation."""
        with patch('scripts.build_wine.subprocess') as mock_subprocess:
            self.builder.build_wine()
            mock_subprocess.run.assert_called()

class TestModuleSwapper(unittest.TestCase):
    """Test module swapping functionality."""
    
    def setUp(self):
        """Set up test fixtures."""
        self.swapper = ModuleSwapper("/tmp/test_crossover")
        self.test_backup_dir = "/tmp/test_crossover_backup"
        
    def tearDown(self):
        """Clean up after tests."""
        import shutil
        if os.path.exists(self.test_backup_dir):
            shutil.rmtree(self.test_backup_dir)
    
    def test_swap_modules(self):
        """Test module swapping."""
        with patch.object(self.swapper, '_add_rpath'):
            self.swapper.swap_modules()
            
# Verify modules were swapped

            self.assertTrue(os.path.exists("/tmp/test_crossover/lib/wine/x86_64
