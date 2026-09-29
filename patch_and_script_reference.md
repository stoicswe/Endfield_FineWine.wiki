# Patch and Script Reference

## Overview

This page provides comprehensive reference documentation for the **patches** and **scripts** used in the Endfield_FineWine project. These components work together to enable Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine environment.

## Patch Reference

### Patch Categories

#### Stage 1 Patches (macOS-specific fixes)

**Location:** `patches/stage1-macos/`

| Patch File | Purpose | Description |
|------------|---------|-------------|
| `signal_x86_64.c.patch` | Rosetta 2 NOP handling | Fixes Rosetta 2's illegal instruction fault on multi-byte `0F 1F` NOPs emitted by VMProtect |
| `signal_x86_64.c.patch` | Rosetta 2 privileged instruction handling | Fixes Rosetta 2's misclassification of privileged `mov rbx, cr3` instructions |

#### Stage 2 Patches (dw-proton ACE compatibility)

**Location:** `patches/stage2-dwproton/`

| Patch File | Purpose | Description |
|------------|---------|-------------|
| `0001-em-backports/` | ntoskrnl.exe kernel functions | Implements 17 missing NT kernel functions required by ACE |
| `0002-misc/` | Anti-cheat compatibility | Includes int3 dispatcher spoof and NtDelayExecution QPC timing |

### Patch Application

#### Applying Patches to Wine Source

```bash

# Navigate to Wine source directory

cd /path/to/wine-src

# Apply all patches

git apply patches/stage1-macos/*.patch
git apply patches/stage2-dwproton/*.patch

# Verify patch application

git status
```text

#### Patch Details

**Stage 1: Rosetta 2 Fixes**

```c
// signal_x86_64.c - NOP handling fix
case 0x1F:
    // Decode multi-byte NOP (0F 1F /0, /1, /2, /3)
    // Advance RIP past the instruction
    break;

// signal_x86_64.c - Privileged instruction fix
if (is_privileged_instr(opcode)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION instead of EXCEPTION_ILLEGAL_INSTRUCTION
    // For Rosetta 2's mov rbx, cr3 misclassification
}
```python

**Stage 2: dw-proton ACE Patches**

```c
// kernel32/module.c - KiUser*Dispatcher int3 spoof

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    // Check if process is Endfield.exe or EM-Win64-Shipping.exe
    // or PROTON_ENABLE_INT3_HACK environment variable is set
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

// ntdll/unix/sync.c - NtDelayExecution QPC timing
else if (timeout->QuadPart < 0) {
    // Reimplement relative waits using NtQueryPerformanceCounter
    // Instead of NtQuerySystemTime for timing-sensitive ACE
}
```html

## Script Reference

### Build and Deployment Scripts

#### Core Scripts

| Script | Purpose | Description |
|---------|---------|-------------|
| `scripts/build-wine.sh` | Build patched Wine | Complete build pipeline (deps → fetch → patch → configure → build) |
| `scripts/swap-into-crossover.sh` | Deploy to CrossOver | Replace Wine modules in CrossOver.app with patched versions |
| `scripts/create-bottle.sh` | Create game bottle | Set up CrossOver bottle with optimal settings for Endfield |
| `scripts/launch-endfield.sh` | Launch game | Handles wineserver cleanup and graphics arguments |

#### Script Usage Examples

**1. Building Patched Wine**

```bash

# Full build (all dependencies)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure Wine
./scripts/build-wine.sh build     # Compile Wine
```bash

**2. Deploying to CrossOver**

```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 integration

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip GPTK (use stock D3DMetal)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

**3. Creating and Configuring Bottle**

```bash

# Create new bottle

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```bash

**4. Launching Endfield**

```bash

# Standard launch (DirectX 11)

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh

# With full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```javascript

### Script Functions

#### build-wine.sh Functions

```bash

# Build dependencies (Homebrew packages)

build_deps() {

# Install required packages: bison, mingw-w64, meson, pkg-config, etc.

}

# Download and prepare Wine source

fetch_wine() {

# Clone CrossOver 26.3 Wine source

# Apply git submodules if needed

}

# Apply all patches

apply_patches() {

# Apply stage1 and stage2 patches

# Verify patch application

}

# Configure Wine build

configure_wine() {

# Set up 64-bit-only build under Rosetta

# Configure with optimal flags for macOS

}

# Compile Wine

build_wine() {

# Run make with appropriate CPU cores

}
```javascript

#### swap-into-crossover.sh Functions

```bash

# Main deployment function

deploy_to_crossover() {

# Copy CrossOver.app to staging area

# Backup original Wine modules

# Copy patched modules

# Apply rpath fixes to ntdll.so

# Re-sign and verify bundle

}

# Module swapping

swap_modules() {

# Replace ntdll.so, kernel32.dll, ntoskrnl.exe

# Preserve original files as backups

}

# Code signing and verification

seal_bundle() {

# Remove quarantine attributes

# Apply ad-hoc signature

# Verify bundle integrity

}
```bash

### Script Parameters

#### build-wine.sh Parameters

```bash

# Usage: ./scripts/build-wine.sh [target]

# Targets:

# deps      - Install build dependencies

# fetch     - Download Wine source

# apply     - Apply patches

# configure - Configure Wine build

# build     - Compile Wine

# all       - Run complete build pipeline

```python

#### swap-into-crossover.sh Parameters

```bash

# Usage: ./scripts/swap-into-crossover.sh [options]

# Options:

# SKIP_GPTK=1    - Skip GPTK4 integration (use stock D3DMetal)

# GPTK_DIR=...   - Path to GPTK4 DMG mount point

# DRY_RUN=1      - Show what would be changed without making changes

```bash

#### create-bottle.sh Parameters

```bash

# Usage: ./scripts/create-bottle.sh [options]

# Options:

# UPDATE=1      - Update existing bottle settings

# BOTTLE_NAME=... - Custom bottle name

# GRAPHICS=...   - Override graphics backend (d3dmetal, dxmt, dxvk)

```bash

## Patch and Script Integration

### Complete Workflow

```bash

# 1. Clone repository

git clone <repo-url> Endfield_FineWine
cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all

# 3. Deploy to CrossOver

./scripts/swap-into-crossover.sh

# 4. Create game bottle

./scripts/create-bottle.sh

# 5. Install game via launcher

# (Manual step: use CrossOver GUI or wine command)

# 6. Launch Endfield

./scripts/launch-endfield.sh
```bash

### Troubleshooting Scripts

#### Debug Logging

```bash

# Enable Wine debug logging

export CX_LOG="$HOME/endfield-debug.log"
./scripts/launch-endfield.sh

# Or use specific debug channels

./scripts/launch-endfield.sh --debugmsg "+seh,+module,+ntoskrnl"
```bash

#### Failure Capture

```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Manual failure capture

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/failure-log.txt" \
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

## References and Related Documentation

### Related Documentation

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics Performance](graphics-performance.md)** - Graphics backend optimization
- **[Technical Architecture](technical.md)** - Deep technical overview
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions

### Primary Sources

- **[dw-proton ACE Patches](02-dwproton-ace-patches.md)** - Original dw-proton patch inventory
- **[Building CrossOver Wine](04-building-crossover-wine.md)** - Wine build instructions
- **[Swapping into CrossOver](05-swapping-into-crossover.md)** - Module deployment details

### Key Files and Directories

```text
Endfield_FineWine/
├── patches/
│   ├── stage1-macos/          # macOS-specific fixes
│   └── stage2-dwproton/       # dw-proton ACE compatibility
├── scripts/                   # Build and deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── docs/                     # Documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   └── technical.md
└── README.md                 # Quick start guide
```text

## License and Attribution

### Patches License

- **Stage 1 Patches:** Original fixes for Rosetta 2 bugs (LGPL-2.1-or-later, as they modify Wine)
- **Stage 2 Patches:** dw-proton ACE patches (retains upstream authors' rights)

### Scripts License

- **MIT License:** All scripts and documentation in this repository

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** - ACE compatibility patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** - Base Wine distribution
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** - D3DMetal graphics
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** - Vulkan on Metal layer

## Additional Resources

### Build Troubleshooting

```bash

# Common build issues and solutions

# Bison version too old

brew install bison
export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Missing mingw-w64

brew install mingw-w64

# Xcode command line tools

xcode-select --install

# Rosetta 2 requirement

softwareupdate --install-rosetta --agree-to-license
```bash

### Runtime Troubleshooting

```bash

# Check if patched app is being used

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify Wine modules

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "rosetta"

# Check graphics backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process"
```bash

This reference page provides comprehensive documentation for both the patches and scripts used in the Endfield_FineWine project, enabling users to understand, modify, and troubleshoot the compatibility layer for running Arknights: Endfield on Apple Silicon macOS.
