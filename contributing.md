# Endfield_FineWine - Development Documentation

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project solves complex compatibility challenges including VMProtect/TenProtect anti-tamper, ACE anti-cheat, and graphics translation for macOS.

---

## 1. Development Environment Setup

### Prerequisites

#### System Requirements

```bash

# macOS

macOS 15 (Sequoia) or newer recommended
Apple Silicon (M-series) - Intel not supported
Rosetta 2 required: softwareupdate --install-rosetta --agree-to-license

# Development Tools

Xcode Command Line Tools: xcode-select --install
Homebrew: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# CrossOver

CrossOver 26.3 (licensed) from https://www.codeweavers.com/crossover
```python

#### Python Environment

```bash

# Create virtual environment

python3 -m venv endfield_env
source endfield_env/bin/activate

# Install dependencies

pip install -r requirements.txt
pip install -r dev-requirements.txt
```python

#### Build Dependencies

```bash

# Core build tools

brew install bison cmake flex git make mingw-w64 meson pkg-config

# For Wine compilation

brew install gnutls sdl2 freetype

# For DXMT (if needed)

brew install glslang
```bash

### Development Setup Script

Create `scripts/setup-dev-env.sh`:
```bash

# !/bin/bash

set -e

echo "Setting up Endfield_FineWine development environment..."

# Check macOS version

if [[ $(sw_vers -productVersion | cut -d. -f1) -lt 15 ]]; then
    echo "Error: macOS 15 (Sequoia) or newer is required"
    exit 1
fi

# Check for Rosetta

if ! arch -x86_64 true 2>/dev/null; then
    echo "Error: Rosetta 2 is required but not installed"
    echo "Please install Rosetta: softwareupdate --install-rosetta --agree-to-license"
    exit 1
fi

# Check for CrossOver

if [[ ! -d "/Applications/CrossOver.app" ]]; then
    echo "Error: CrossOver not found at /Applications/CrossOver.app"
    echo "Please install CrossOver from https://www.codeweavers.com/crossover"
    exit 1
fi

# Create virtual environment

python3 -m venv endfield_env
source endfield_env/bin/activate

# Install Python dependencies

pip install --upgrade pip
pip install -r requirements.txt
pip install -r dev-requirements.txt

echo "✅ Development environment setup complete!"
echo "To activate the environment: source endfield_env/bin/activate"
```python

---

## 2. Coding Standards and Guidelines

### Python Style Guide

#### PEP 8 Compliance

```python

# Use black for code formatting

black --check .

# Use isort for import sorting

isort --check-only .

# Use flake8 for linting

flake8 scripts/ tests/ patcher-app/
```python

#### Example: Well-Structured Python Script

```python

# !/usr/bin/env python3

"""
Module: scripts/build-wine.sh

Description: Build script for patched Wine with Endfield compatibility.

Author: Endfield_FineWine Team
License: GNU GPL-3.0-or-later
"""

import argparse
import os
import sys
import logging
from pathlib import Path

# Configure logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('build.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger(__name__)

class WineBuilder:
    """Handles Wine building process with Endfield patches."""
    
    def __init__(self, build_dir: str = "build"):
        self.build_dir = Path(build_dir)
        self.build_dir.mkdir(exist_ok=True)
    
    def run_command(self, cmd: list, description: str) -> bool:
        """Execute build command with proper error handling."""
        logger.info(f"Running: {description}")
        logger.debug(f"Command: {' '.join(cmd)}")
        
        try:
            result = subprocess.run(
                cmd,
                check=True,
                capture_output=True,
                text=True
            )
            logger.info(f"✅ {description} completed successfully")
            return True
        except subprocess.CalledProcessError as e:
            logger.error(f"❌ {description} failed: {e}")
            logger.error(f"stderr: {e.stderr}")
            return False
    
    def build_wine(self, target: str = "all"):
        """Build Wine with Endfield patches."""
        stages = {
            "deps": [
                ["brew", "install", "bison", "mingw-w64", "meson", "pkg-config"]
            ],
            "fetch": [
                "git", "clone", "--depth", "1",
                "https://github.com/stoicswe/Endfield_FineWine.git",
                "wine-src"
            ],
            "apply": [
                "cd", "wine-src", "&&", "git", "apply", "../patches/*.patch"
            ],
            "configure": [
                "cd", "wine-src", "&&",
                "arch", "-x86_64", "./configure",
                "--enable-win64", "--with-vulkan", "--disable-tests"
            ],
            "build": [
                "cd", "wine-src", "&&",
                "make", "-j", str(os.cpu_count())
            ]
        }
        
        if target == "all":
            targets = ["deps", "fetch", "apply", "configure", "build"]
        else:
            targets = [target]
        
        for stage in targets:
            if stage in stages:
                if not self.run_command(stages[stage], f"Stage: {stage}"):
                    return False
        
        return True

def main():
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Build Endfield FineWine")
    parser.add_argument("target", nargs="?", default="all",
                       help="Build target (deps, fetch, apply, configure, build, all)")
    
    args = parser.parse_args()
    
    builder = WineBuilder()
    if builder.build_wine(args.target):
        logger.info("🎉 Build completed successfully!")
        sys.exit(0)
    else:
        logger.error("💥 Build failed!")
        sys.exit(1)

if __name__ == "__main__":
    main()
```yaml

### Swift (Patcher App) Standards

#### SwiftLint Configuration

```yaml

# .swiftlint.yml

disabled_rules:
  - line_length
  - function_body_length
  - trailing_whitespace

included:
  - 'PatcherEngine/'
  - 'Sources/'

analyzer_rules:
  - force_cast: error
  - force_try: warning
  - implicit_return: error
```python

#### Swift Code Example

```swift
// PatcherEngine.swift - Main application logic
import Cocoa

class PatcherEngine: NSApplicationDelegate {
    private var window: NSWindow?
    private let statusBarItem = NSStatusBar.system.statusItem(withLength: NSStatusItem.variableLength)
    
    func applicationDidFinishLaunching(_ notification: Notification) {
        createWindow()
        setupMenu()
        checkForUpdates()
    }
    
    private func createWindow() {
        let window = NSWindow(
            contentRect: NSRect(x: 0, y: 0, width: 800, height: 600),
            styleMask: [.titled, .closable, .miniaturizable, .resizable],
            backing: .buffered,
            defer: false
        )
        
        window.center()
        window.setTitle("Endfield FineWine Patcher")
        window.makeKeyAndOrderFront(self)
        self.window = window
    }
    
    private func setupMenu() {
        statusBarItem.button?.title = "Endfield Patcher"
        statusBarItem.menu = NSMenu(named: "main")
        
        let aboutItem = NSMenuItem("About")
        aboutItem.action = #selector(showAbout(_:))
        statusBarItem.menu?.addItem(aboutItem)
        
        statusBarItem.menu?.addItem(NSMenuItem.separator())
        
        let quitItem = NSMenuItem("Quit")
        quitItem.action = #selector(NSApplication.shared.terminate(_:))
        statusBarItem.menu?.addItem(quitItem)
    }
}

// ContentView.swift - UI components
import SwiftUI

struct ContentView: View {
    @StateObject var engine = PatcherEngine()
    
    var body: some View {
        VStack(spacing: 20) {
            Image(systemName: "wine")
                .font(.largeTitle)
                .foregroundColor(.primary)
            
            Text("Endfield FineWine Patcher")
                .font(.title)
                .fontWeight(.bold)
            
            Text("Run Arknights: Endfield on Apple Silicon")
                .font(.subheadline)
                .foregroundColor(.secondary)
            
            VStack(spacing: 16) {
                Button(action: engine.startPatching) {
                    HStack {
                        Image(systemName: "hammer.fill")
                        Text("Start Patching")
                    }
                    .frame(maxWidth: .infinity)
                    .padding()
                    .background(Color.blue)
                    .foregroundColor(.white)
                    .cornerRadius(8)
                }
                
                Button(action: engine.showSettings) {
                    HStack {
                        Image(systemName: "gearshape.fill")
                        Text("Settings")
                    }
                    .frame(maxWidth: .infinity)
                    .padding()
                    .background(Color.gray.opacity(0.2))
                    .cornerRadius(8)
                }
            }
            .padding(.horizontal, 40)
            
            Spacer()
            
            Text("Version 1.2.3")
                .font(.caption)
                .foregroundColor(.tertiary)
        }
        .padding()
    }
}
```text

---

## 3. Project Structure and Architecture

### Directory Structure

```text
Endfield_FineWine/
├── .github/
│   └── workflows/              # CI/CD workflows
├── docs/                       # Documentation
│   ├── installation.md
│   ├── technical.md
│   ├── performance.md
│   └── ... (more docs)
├── patcher-app/                # GUI application
│   ├── Sources/
│   │   └── FineWinePatcher/
│   │       ├── PatcherEngine.swift
│   │       ├── ContentView.swift
│   │       └── ModChain.swift
│   └── FineWinePatcher.xcodeproj/
├── scripts/                    # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (more scripts)
├── patches/                    # Wine patches
│   ├── stage1-macos/           # Rosetta fixes
│   ├── stage2-dwproton/        # ACE anti-cheat patches
│   └── README.md
├── tests/                      # Test suite
│   ├── test-msync-waitall.py
│   └── ... (more tests)
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
└── pyproject.toml
```text

### Architecture Overview

#### Core Components

1. **Patcher Application** (`patcher-app/`):
  - GUI for managing CrossOver patches
  - Handles code signing and deployment
  - Manages GPTK4 installation
  - Provides progress tracking

2. **Build System** (`scripts/`):
  - `build-wine.sh`: Compiles patched Wine
  - `swap-into-crossover.sh`: Deploys patches to CrossOver
  - `create-bottle.sh`: Creates game bottle with settings
  - `launch-endfield.sh`: Launches the game with proper flags

3. **Patch System** (`patches/`):
  - `stage1-macos/`: Rosetta 2 bug fixes
  - `stage2-dwproton/`: dw-proton ACE patches
  - Applied during Wine compilation

4. **Testing Infrastructure**:
  - Unit tests for scripts
  - Integration tests for patching process
  - CI/CD pipeline validation

### Module Dependencies

```mermaid
graph TD
    A[Endfield_FineWine] --> B[patcher-app]
    A --> C[scripts]
    A --> D[patches]
    A --> E[tests]
    
    B --> B1[PatcherEngine]
    B --> B2[ContentView]
    B --> B3[ModChain]
    
    C --> C1[build-wine.sh]
    C --> C2[swap-into-crossover.sh]
    C --> C3[create-bottle.sh]
    C --> C4[launch-endfield.sh]
    
    D --> D1[stage1-macos]
    D --> D2[stage2-dwproton]
    
    E --> E1[Python Tests]
    E --> E2[Integration Tests]
```python

---

## 4. Testing Procedures

### Test Suite Structure

#### Python Tests

```python

# tests/test_msync_waitall.py

import unittest
import subprocess
import tempfile
import os
from pathlib import Path

class TestMSyncWaitAll(unittest.TestCase):
    """Test MSync waitall functionality."""
    
    def setUp(self):
        """Set up test environment."""
        self.temp_dir = tempfile.mkdtemp()
        self.test_script = Path(self.temp_dir) / "test_msync.py"
        
    def tearDown(self):
        """Clean up test environment."""
        import shutil
        shutil.rmtree(self.temp_dir)
    
    def test_msync_basic_functionality(self):
        """Test basic MSync functionality."""
        test_code = '''
import time
import subprocess
import sys

def test_msync():

# Test MSync initialization

    result = subprocess.run([
        sys.executable, "-c",
        "import wineserver; wineserver.init(); print('MSync initialized')"
    ], capture_output=True, text=True)
    
    assert result.returncode == 0
    assert "MSync initialized" in result.stdout
    
if __name__ == "__main__":
    test_msync()
'''
        
        self.test_script.write_text(test_code)
        result = subprocess.run(
            [sys.executable, str(self.test_script)],
            capture_output=True,
            text=True
        )
        
        self.assertEqual(result.returncode, 0)
        self.assertIn("MSync initialized", result.stdout)
    
    def test_msync_timeout_handling(self):
        """Test MSync timeout handling."""
        test_code = '''
import signal
import subprocess
import sys
import time

def timeout_handler(signum, frame):
    raise TimeoutError("Test timeout")

def test_msync_timeout():
    signal.signal(signal.SIGALRM, timeout_handler)
    signal.alarm(1)  # 1 second timeout
    
    try:
        result = subprocess.run([
            sys.executable, "-c",
            "import time; time.sleep(5); print('Should not reach here')"
        ], capture_output=True, text=True)
        
        self.fail("Should have timed out")
    except TimeoutError:
        pass  # Expected
    
    signal.alarm(0)  # Cancel timeout

if __name__ == "__main__":
    test_msync_timeout()
'''
        
        self.test_script.write_text(test_code)
        result = subprocess.run(
            [sys.executable, str(self.test_script)],
            capture_output=True,
            text=True
        )
        
        self.assertIn("Test timeout", result.stderr)

if __name__ == "__main__":
    unittest.main()
```python

#### Integration Tests

```python

# tests/integration_test.py

import unittest
import subprocess
import tempfile
import os
from pathlib import Path
import json

class IntegrationTests(unittest.TestCase):
    """Integration tests for Endfield FineWine."""
    
    def setUp(self):
        """Set up integration test environment."""
        self.temp_dir = tempfile.mkdtemp()
        self.test_results = []
        
    def tearDown(self):
        """Clean up integration test environment."""
        import shutil
        shutil.rmtree(self.temp_dir)
    
    def run_script(self, script_path: str, args: list = None) -> dict:
        """Run a script and capture results."""
        cmd = [sys.executable, script_path]
        if args:
            cmd.extend(args)
        
        try:
            result = subprocess.run(
                cmd,
                capture_output=True,
                text=True,
                timeout=300,  # 5 minute timeout
                cwd=self.temp_dir
            )
            
            return {
                "returncode": result.returncode,
                "stdout": result.stdout,
                "stderr": result.stderr,
                "success": result.returncode == 0
            }
        except subprocess.TimeoutExpired:
            return {
                "returncode": -1,
                "stdout": "",
                "stderr": "Test timed out after 5 minutes",
                "success": False
            }
    
    def test_build_wine_script(self):
        """Test the build-wine.sh script."""

# Create a minimal test version

        test_script = Path(self.temp_dir) / "build-wine.sh"
        test_script.write_text('''#!/bin/bash
echo "Testing build-wine.sh..."
echo "Build completed successfully!"
exit 0
