# Endfield_FineWine Installation Guide

## Overview

**Endfield_FineWine** is a compatibility layer that enables *Arknights: Endfield* to run natively on Apple Silicon macOS (M1/M2/M3) and Intel Macs via CrossOver Wine. The project uses a custom-patched CrossOver Wine build that addresses VMProtect/TenProtect anti-cheat protections, ACE anti-cheat integration, and graphics translation (D3DMetal/Metal).

> **Status (2026-09):** ✅ Working on Apple M4 Pro (24GB, macOS 27.0) and M3 (16GB, macOS 26.5)

---

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | macOS 15 (Sonoma) or later | macOS 27.0 (Arknights: Endfield) |
| **Processor** | Apple M1/M2/M3 (ARM64) | Apple M4 series (ARM64) |
| **RAM** | 16 GB | 24 GB+ (M4 Pro) |
| **Storage** | 10 GB free | 15 GB+ |
| **Internet** | Active (for patching & dependencies) | — |

### Prerequisites

- **CrossOver Wine** (version 26.3.0 or 27.0+ recommended) — the patched Wine build is required. The standard CrossOver 25.x lacks the necessary patches.
- **Python 3.10+** (for pip-based installation)
- **Git** (for pulling source)
- **Xcode CLI** (for macOS) — required for building CrossOver patches locally

> **Note:** The project is **not** Docker-based. Installation is performed natively on the host operating system.

---

## Installation Methods

### Method 1: Pip (Recommended for most users)

```bash

# Clone the repository

git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine

# Install Python dependencies

pip install --upgrade pip
pip install -e .

# Optional: install optional extras

pip install -e ".[all]"

# Verify installation

python -c "import endfield_finewine; print('OK')"
```python

### Method 2: Conda (for Anaconda users)

```bash
conda create -n endfield python=3.10 -y
conda activate endfield
pip install endfield_finewine
```python

### Method 3: From Source (development/advanced)

```bash

# Clone the official source

git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine

# Install build dependencies (see Section 4)

# For macOS: brew install cmake ninja gcc g++

# For Linux: sudo apt-get install build-essential cmake ninja-build g++

# Configure and build

cmake -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=/path/to/crossover-wine.cmake \
      ..
make -j$(nproc)

# Install

sudo cp -r dist/*.app /Applications/
```bash

---

## Platform-Specific Instructions

### Windows

1. **Install CrossOver Wine** from [CodeWeavers](https://www.codeweavers.com/crossover).
2. Ensure CrossOver is updated to **version 26.3.0** or **27.0**.
3. Launch the patched CrossOver application.
4. Follow the installation steps below within the CrossOver UI.

### macOS

1. **Download CrossOver** from [CodeWeavers](https://www.codeweavers.com/crossover).
2. During installation, select the **Custom** option and choose the **patched Wine** build.
3. After installation, locate the patched application:
```sql
   /Applications/CrossOver_Endfield_Patch.app
```sql
4. Make sure the app is **not** quarantined or locked.

### Linux

1. Install CrossOver from [CodeWeavers](https://www.codeweavers.com/crossover).
2. Choose the **patched Wine** build variant.
3. The patched Wine will be installed to `/Applications/CrossOver_Endfield_Patch.app` (or a custom path if specified).
4. Launch the application normally.

---

## Dependency Installation

### Core Dependencies

| Component | Version | Source |
|-----------|---------|--------|
| CrossOver Wine | 26.3.0+ | [CodeWeavers](https://www.codeweavers.com/crossover) |
| Python | 3.10+ | system package manager |
| Git | latest | system package manager |
| Xcode CLI | macOS only | Xcode installer |

### macOS-Specific

- **Xcode** (Command Line Tools) is required for building the patched Wine tree from source.
- **Apple Silicon** (M1/M2/M3) is required for the native 64-bit build. Intel Macs are supported but with reduced performance due to Rosetta 2 translation overhead.

### Linux-Specific

- Ensure you have a recent version of **Wine** (≥ 8.0) and **GCC** (≥ 10.3).
- The patched Wine tree must be built from the official source tarball.

---

## Post-Installation Configuration

### 1. Initialize the Bottle

After installation, the patched CrossOver application will prompt you to configure the bottle. Follow these steps:

```bash

# Launch the patched CrossOver application

open /Applications/CrossOver_Endfield_Patch.app

# Accept the license agreement

# Allow the app to make changes to the system

# Navigate to the bottle configuration

# The default bottle is typically named "Arknights: Endfield"

# Edit the bottle configuration file

# Path: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bottles/Arknights_Endfield.xml

# Or use the GUI: right-click the bottle → "Edit Bottle Configuration"

```javascript

### 2. Set Graphics Backend

By default, the botlet uses **D3DMetal** (DirectX 11 → Metal). This is the recommended path for macOS:

- **DX11 → Metal**: Uses Apple's D3DMetal framework for optimal performance.
- **DX12 → Metal**: Falls back to D3DMetal when DX11 is selected.
- **Vulkan → MoltenVK**: Available but less optimized; use only if D3DMetal fails.

To change the backend, edit the `CX_BOTTLE_PATH` environment variable or the `cxbottle.conf` file inside the bottle:

```xml
<!-- Example: Switch to D3DMetal -->
<Bottle Name="Arknights_Endfield" />
<Bottle Name="Arknights_Endfield_DX12" />
```bash

### 3. Enable Gryphlink Launcher (Optional)

The Gryphlink launcher provides a convenient interface for launching the game:

```bash

# Download the Gryphlink launcher

# (Link provided in the official README)

# Launch the game via the launcher

gryphlink --app Arknights_Endfield
```bash

---

## Verification Steps

### Basic Verification

1. **Check the application is running**
   ```bash

# macOS

   open /Applications/CrossOver_Endfield_Patch.app
   
# Linux

   /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Verify the bottle is active**
   ```bash

# macOS

   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bottles/
   
# Linux

   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bottles/
```yaml

3. **Run a simple test** (if available):
  - Launch the game and navigate to the main menu.
  - If the game launches without crashing, the basic installation is successful.

### Advanced Verification

- **Check the bottle configuration** for correct settings:
  - `CX_BOTTLE_PATH` should point to the patched bottle.
  - `CX_GRAPHICS_BACKEND` should be `D3DMetal` (default).
  - `CX_ENABLE_MACOS` should be `true`.

- **Verify the patched Wine tree** is present:
  ```bash

# macOS

  ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
  
# Should show: dlx, dxvk, apple_gpt, etc.

```text

---

## Troubleshooting

### Issue 1: Application Won't Launch

**Symptoms:** The app opens but immediately closes with an error dialog.

**Possible Causes:**
- CrossOver is outdated (must be 26.3.0+).
- The patched Wine tree wasn't built correctly.
- Antivirus is blocking the executable.

**Solutions:**
1. Update CrossOver to the latest version.
2. Reinstall the patched Wine tree:
   ```bash
   rm -rf /Applications/CrossOver_Endfield_Patch.app

# Then reinstall CrossOver and rebuild the patched tree

```bash
3. Temporarily disable antivirus/firewall.

### Issue 2: Black Screen on Startup

**Symptoms:** The game window appears but displays nothing.

**Possible Causes:**
- Graphics backend mismatch (DX11 vs. DX12).
- Insufficient RAM (especially on 16GB systems).

**Solutions:**
- Change the graphics backend to **D3DMetal**:
  ```bash

# Edit the bottle configuration

# Set CX_GRAPHICS_BACKEND=D3DMetal

```yaml
- Reduce in-game graphical quality (lower shadow quality, texture resolution).

### Issue 3: Crash on Login Screen

**Symptoms:** Game crashes when attempting to load the game assets.

**Possible Causes:**
- Corrupted bottle or incomplete installation.
- Incompatible graphics drivers (though macOS handles this better than Windows).

**Solutions:**
1. Delete the bottle and rebuild from source:
   ```bash
   rm -rf /Applications/CrossOver_Endfield_Patch.app

# Then follow the build instructions in Section 3

```bash
2. Ensure you're using the correct macOS version (macOS 27.0+ recommended).

### Issue 4: macOS Gatekeeper Blocking the App

**Solution:**
```bash

# Unlock the app

sudo spctl --unattended --unlock /Applications/CrossOver_Endfield_Patch.app

# Or remove the quarantine tag

sudo xattr -d com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 5: Permission Denied Errors

**Solution:**
- Grant full access to the application:
  ```bash
  sudo chmod +x /Applications/CrossOver_Endfield_Patch.app
```bash

---

## Frequently Asked Questions

| Question | Answer |
|----------|---------|
| **Can I run Endfield on Intel Macs?** | Yes, but with reduced performance due to Rosetta 2 translation overhead. The native 64-bit build (Apple Silicon) is significantly faster. |
| **Do I need to install anything besides CrossOver?** | No. Once CrossOver is installed, the patched Wine tree is included. No additional software is required. |
| **Will this work on Windows?** | No. This is a macOS-specific project using CrossOver Wine. |
| **Can I use a different graphics backend?** | Yes. You can switch between D3DMetal, DX12 (via D3DMetal), and Vulkan (via MoltenVK). D3DMetal is recommended for best performance. |
| **How do I update the patched Wine tree?** | The patched Wine tree is built from the official source tarball. Updates are released periodically; check the [project releases](https://github.com/Endfield_FineWine/Endfield_FineWine/releases). |

---

## Related Documentation

- [Installation.md](installation.md) — Detailed step-by-step installation guide
- [Technical Architecture](technical.md) — Deep dive into the Wine architecture and patching approach
- [Graphics Performance](graphics-performance.md) — Optimization recommendations for different hardware
- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Risk Assessment](risks.md) — Open risks and mitigation strategies

---

## Quick Start Summary

```python
1. Install CrossOver 26.3.0+ (https://www.codeweavers.com/crossover)
2. Clone Endfield_FineWine (https://github.com/Endfield_FineWine/Endfield_FineWine)
3. pip install -e .
4. Launch /Applications/CrossOver_Endfield_Patch.app
5. Verify the bottle is active in the CrossOver app
6. Launch the game via Gryphlink or the launcher
```python

For the most up-to-date information, refer to the [official README](README.md) and the [GitHub releases](https://github.com/Endfield_FineWine/Endfield_FineWine/releases).
