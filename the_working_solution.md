# The Working Solution

## Overview

The **Working Solution** represents the complete, tested setup that successfully runs **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This solution bypasses the game's anti-cheat (ACE), resolves VMProtect/TenProtect compatibility issues, and enables near-native macOS gaming performance.

**Key Achievement:** This is the first known working setup for Endfield on macOS, overcoming CodeWeavers' "Installs, Will Not Run" assessment through targeted Wine patches and CrossOver integration.

## Requirements

### Hardware & Software

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.2 (licensed) | From codeweavers.com |
| **Xcode CLT / Homebrew** | Installed | `xcode-select --install` · brew.sh |
| **Disk Space** | ~5 GB for build | ~10 min build time on 10-core M4 |

### Game & Dependencies

- Licensed copy of **Arknights: Endfield**
- Gryphline launcher (Windows version)
- Optional: Apple's Game Porting Toolkit 4 (GPTK4) for enhanced performance

## Step-by-Step Setup

### 1. Clone and Prepare Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 2. Build the Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step for troubleshooting

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure for 64-bit
./scripts/build-wine.sh build      # Compile
```yaml

**Build Notes:**
- The build runs under `arch -x86_64` (Rosetta host)
- Uses standard Homebrew toolchain (no custom `cx-llvm` needed)
- Produces minimal Wine build (no bundled graphics libs)
- Takes ~20-60 minutes depending on system

### 3. Deploy into CrossOver

```bash

# Automated deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for auditing)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Configure ntdll.so for CrossOver's rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 4. Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Update existing bottle settings

UPDATE=1 ./scripts/create-bottle.sh
```yaml

**Bottle Configuration:**
- Windows 11 64-bit
- Graphics: D3DMetal + DLSS + MSync
- High Resolution Mode: OFF

### 5. Install the Game

**Method A: Using CrossOver GUI**
1. Open `CrossOver_Endfield_Patch.app`
2. Select "Arknights Endfield" bottle
3. Choose "Install Application into Bottle"
4. Point to the downloaded GRYPHLINK launcher
5. Keep default installation location
6. Log in and let the launcher download the game

**Method B: Command Line**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### 6. Launch the Game

**Recommended: Using Gryphline Launcher**
1. Open `CrossOver_Endfield_Patch.app` (NOT stock CrossOver)
2. Select "Arknights Endfield" bottle
3. Double-click **GRYPHLINK**
4. Use dropdown next to Start → **"Launch with DirectX 11"**

**Alternative: Direct Launch**
```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Technical Details

### Graphics Configuration

**Critical: DirectX 11 Mode**
- Endfield defaults to Vulkan/DX12, which fail under CrossOver 26.2
- **Must use DirectX 11** for proper rendering
- Set via launcher dropdown or `-force-d3d11` parameter

**Backend Selection in CrossOver:**
1. Open bottle → Advanced Settings → Graphics
2. Set **Graphics Backend** to `D3DMetal`
3. Enable **DLSS (MetalFX)** and **MSync**
4. Disable **High Resolution Mode**

**GPTK4 Integration (Optional):**
```bash
GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Anti-Cheat Bypass

**Patched Modules:**
- `ntdll.so`: Rosetta signal fixes + NtDelayExecution QPC timing
- `kernel32.dll`: int3-stub `KiUser*Dispatcher` spoof
- `ntoskrnl.exe`: 17 em-backports for ACE kernel calls

**Key Fixes:**
1. **Rosetta NOP handling**: Skip `0F 1F` multi-byte NOPs that Rosetta faults on
2. **Privileged instruction delivery**: Convert `mov rbx, cr3` illegal instruction to `EXCEPTION_PRIV_INSTRUCTION`
3. **ACE dispatcher spoofing**: Return int3 stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`

### Performance Optimization

**Memory Management (16 GB Macs):**
```bash

# Monitor system state during gameplay

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Recommended Settings for 16 GB Macs:**
- Graphics Quality: Very Low → Medium
- Texture Quality: Medium (main memory consumer)
- Shadows/Scene Details/Vegetation: Low
- Resolution: 1800×1169 (More Space)
- DLSS: Enabled → DLAA for sharpness
- Frame Cap: 120 (or 60 for stability)

## Troubleshooting

### Common Issues & Solutions

**1. "CrossOver.app is version X, expected 26.2"**
- Ensure you're using CrossOver 26.2
- The swap requires matching Wine ABI

**2. "CrossOver_Endfield_Patch is damaged and can't be opened"**
```bash

# Cancel (not Move to Trash), then re-run swap script

./scripts/swap-into-crossover.sh
```bash

**3. ACE "driver error 13"**
- Verify you're launching the **patched** app
- Check that all three modules were swapped correctly

**4. White/Blank Screen**
- **Root cause**: Game reset renderer to Vulkan/DX12
- **Solution**: Force DirectX 11 via launcher dropdown or `-force-d3d11`
- Do NOT replace CrossOver's default graphics DLLs

**5. "unityplayer.dll missing or corrupt" (Error 1114)**
- Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
- Launch via Gryphline launcher (not direct executable)

**6. Memory-Pressure Freeze**
- Quit other applications before playing
- Monitor swap usage: `sysctl vm.swapusage`
- If swap > 6 GB with low free memory, force quit and free memory

### Debug Logging

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with custom channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app "$TARGET"
```bash

## Best Practices

### Build & Deployment

1. **Always use the scripted deployment** (`swap-into-crossover.sh`)
2. **Verify signatures** before first launch
3. **Keep backups** of original modules (`*.cxorig`)
4. **Document your build** for reproducibility

### Game Configuration

1. **Always use DirectX 11** mode
2. **Set graphics settings before playing** (game updates may reset them)
3. **Use the Gryphline launcher** for consistent working directory
4. **Monitor memory usage** during extended gameplay

### Maintenance

1. **Re-run swap script** after any CrossOver updates
2. **Update bottle settings** if game patches change renderer
3. **Keep documentation** of your specific configuration

## Related Documentation

### Core Documentation

- [Installation Guide](docs/installation.md) - Complete setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend details and GPTK4
- [Troubleshooting](docs/troubleshooting.md) - Common issues and fixes
- [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) - Memory optimization

### Technical Deep Dives

- [Working Solution](docs/13-working-solution.md) - Complete implementation details
- [ACE Anti-Cheat](docs/01-ace-anticheat-and-endfield.md) - Anti-cheat architecture
- [dw-proton Patches](docs/02-dwproton-ace-patches.md) - Patch-level inventory
- [Rosetta & Spoofing](docs/07-rosetta-and-windows-spoofing.md) - Environment detection

### Build & Architecture

- [Building CrossOver Wine](docs/04-building-crossover-wine.md) - Source compilation
- [CrossOver Wine Architecture](docs/03-crossover-wine-architecture.md) - Technical overview
- [Swapping into CrossOver](docs/05-swapping-into-crossover.md) - Deployment details

## Quick Reference

### One-Command Setup

```bash
git clone <repo> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
open /Applications/CrossOver_Endfield_Patch.app
```bash

### Launch Command

```bash
./scripts/launch-endfield.sh  # With DirectX 11
```bash

### Verification Commands

```bash

# Check patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Monitor performance

sysctl vm.swapusage
memory_pressure | tail -1

# Check graphics backend

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process"
```bash

---

**Status:** ✅ **WORKING** - Verified on M4 Pro (24 GB), M3, and M4 (16 GB) with macOS 27.0/26.5. The solution successfully bypasses ACE, runs VMProtect/TenProtect, and provides playable performance on Apple Silicon Macs.
