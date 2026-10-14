# Endfield_FineWine Troubleshooting Documentation

## Overview

This comprehensive troubleshooting guide covers **Arknights: Endfield** running on Apple Silicon macOS through **Endfield_FineWine** - a custom-patched CrossOver Wine build. This documentation addresses the compatibility layer that enables the game to bypass anti-cheat protections and render correctly on macOS.

---

## Table of Contents

1. [Common Error Messages and Solutions](#common-error-messages-and-solutions)
2. [Diagnostic Steps and Tools](#diagnostic-steps-and-tools)
3. [Installation and Setup Issues](#installation-and-setup-issues)
4. [Runtime and Performance Problems](#runtime-and-performance-problems)
5. [Configuration and Environment Issues](#configuration-and-environment-issues)
6. [Debugging Procedures](#debugging-procedures)
7. [Log Analysis Guidance](#log-analysis-guidance)
8. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
9. [Integration and Compatibility Issues](#integration-and-compatibility-issues)
10. [Escalation and Support Contact Information](#escalation-and-support-contact-information)

---

## Common Error Messages and Solutions

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched CrossOver app has an invalid signature or corrupted bundle.

**Solution:**
1. Cancel the "Move to Trash" dialog
2. Re-run `./scripts/swap-into-crossover.sh` to rebuild and re-sign the app
3. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

**Alternative:** Use the FineWine Patcher.app GUI for easier re-signing.

### "CrossOver.app is version X, expected 26.3"

**Problem:** Version mismatch between CrossOver and the patched Wine build.

**Solution:**
1. Uninstall current CrossOver
2. Install **CrossOver 26.3** specifically (required for Wine 11.0 ABI compatibility)
3. Re-run the patching scripts

### "ACE 'driver error 13' comes back"

**Problem:** Anti-cheat driver initialization failure.

**Solution:**
1. Verify you're launching the **patched** CrossOver_Endfield_Patch.app, not stock CrossOver
2. Check that the patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe) are correctly swapped
3. Ensure the patched app has been re-signed properly

### "White / blank screen (very common after a game update)"

**Problem:** Game renderer reset to Vulkan/DX12 which don't work well under CrossOver 26.3.

**Solution:**
1. Launch with **DirectX 11** mode:
  - Use the Gryphline launcher's "Launch with DirectX 11" dropdown
  - Or run with `-force-d3d11` flag
2. Do NOT try to fix by overwriting CrossOver's d3d11/d3d12/dxgi.dll with apple_gptk copies

### "unityplayer.dll 'missing or corrupt' (error 1114)"

**Problem:** DLL initialization failure, often from graphics DLL tampering.

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
2. Launch via the Gryphline launcher (not directly from file)
3. Ensure you're using the patched CrossOver app, not stock CrossOver

### "High Resolution Mode renders a white screen"

**Problem:** macOS High Resolution Mode conflicts with CrossOver rendering.

**Solution:** Leave High Resolution Mode **OFF** (see issue #2 in documentation).

### "Black screen on later launches"

**Problem:** Game registry corruption or settings reset.

**Solution:**
1. Delete game registry data via CrossOver → Run Command → `regedit`
2. Clear: `HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`
3. Log in again to reset in-game settings

---

## Diagnostic Steps and Tools

### Capturing Failure Logs

**Primary Tool:** `scripts/01-capture-failure.sh`

```bash

# Basic capture (Wine errors only)

./scripts/01-capture-failure.sh

# Full debug capture (CrossOver log)

DEBUG=1 ./scripts/01-capture-failure.sh

# Lightweight capture (only errors)

DEBUG=light ./scripts/01-capture-failure.sh
```bash

**Manual Capture:**
```bash

# For direct wine calls

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --debugmsg "+loaddll,+seh,+process,+module" -force-d3d11
```bash

### CrossOver Debug Logging

**Environment Variables:**
- `CX_LOG=1` - Enable full CrossOver logging
- `WINEDEBUG=+loaddll,+seh,+process,+module` - Wine debug channels
- `DEBUG=1` - Full debug mode
- `DEBUG=light` - Lightweight debug mode

**Key Log Files:**
- `~/endfield-debug/<timestamp>/cxlog.txt` - CrossOver logs
- `~/Library/Logs/CrossOver/` - CrossOver system logs
- `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` - Bottle logs

### System Diagnostic Commands

```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check top memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game processes

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Installation and Setup Issues

### CrossOver Version Mismatch

**Problem:** The patching scripts require CrossOver 26.3 specifically.

**Solution:**
1. Uninstall any existing CrossOver
2. Download and install **CrossOver 26.3** from CodeWeavers
3. Verify installation: `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString`

### Rosetta 2 Requirements

**Problem:** The patched Wine is x86_64 and requires Rosetta 2.

**Solution:**
```bash

# Install Rosetta 2 if not already installed

softwareupdate --install-rosetta --agree-to-license

# Verify Rosetta is active

arch -x86_64 uname -m  # Should return x86_64
```bash

### Build Dependencies

**Problem:** Missing Homebrew dependencies for building Wine.

**Solution:**
```bash

# Required Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Ensure bison is first in PATH

export PATH="/opt/homebrew/bin:$PATH"

# Verify versions

bison --version  # Should be >= 3.0
```bash

### Build Script Failures

**Problem:** Build script fails during Wine compilation.

**Solution:**
```bash

# Run build script with error handling

./scripts/build-wine.sh deps     # Install dependencies
./scripts/build-wine.sh fetch    # Download CrossOver Wine source
./scripts/build-wine.sh apply    # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build    # Build Wine
```yaml

**Common Build Issues:**
- **Bison version too old:** `brew reinstall bison`
- **Missing mingw-w64:** `brew install mingw-w64`
- **Insufficient disk space:** Clean up temporary files
- **Network issues:** Retry fetch step

### Module Swap Failures

**Problem:** Patched Wine modules fail to swap into CrossOver.

**Solution:**
```bash

# Verify build directory exists

ls -la build/wine-build64/dlls/ntdll/ntdll.so

# Check CrossOver structure

ls -la /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/

# Manual swap (if script fails)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Runtime and Performance Problems

### Performance Issues on 16 GB Macs

**Problem:** Memory-pressure freeze where the game becomes unresponsive.

**Symptoms:**
- One game thread at ~99-100% CPU for 5+ minutes
- GPU memory collapses from 5.4 GB to 0.4 GB
- No `Player.log` output after area assets finish loading
- Swap climbing past ~6 GB with free memory near zero

**Solution:**
1. **Quit background applications** (browsers, Discord, Creative Cloud, AI assistants)
2. **Use lower graphics settings** - Texture Quality is the main memory lever
3. **Monitor system resources:**
   ```bash

# Check swap usage

   sysctl vm.swapusage
   
# Check memory pressure

   memory_pressure | tail -1
   
# Check game memory usage

   top -l 1 -o mem -n 10 -stats command,mem | grep Endfield
```bash
4. **Force quit and relaunch** if freeze occurs

### FPS Issues and Stutters

**Problem:** Frame rate drops, stutters, or inconsistent performance.

**Solution:**
1. **Use DirectX 11 mode** (`-force-d3d11`) for best performance
2. **Enable MSync** in bottle settings
3. **Close background applications** before launching
4. **Use TAAU upscaler** instead of NVIDIA DLSS (causes black screen)
5. **Set appropriate resolution** - 1080p or use 70-80% render scale

### Graphics Rendering Issues

**Problem:** Various graphics glitches, missing textures, or rendering failures.

**Solutions by Symptom:**

#### White/Blank Screen

- Force DirectX 11 mode (`-force-d3d11`)
- Check game renderer settings in launcher

#### Missing Textures/Meshes

- Delete Vulkan pipeline cache: `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`
- Let game rebuild cache (slower first launch)

#### Odd/Stretched Polygons

- Same as above - delete pipeline cache after MoltenVK updates

#### DLSS Black Screen

- Disable NVIDIA DLSS in game settings
- Use TAAU or AMD FSR3 instead

### Memory Pressure Freeze Detection

**Early Warning Signs:**
```bash

# Monitor these indicators during gameplay

sysctl vm.swapusage                    # Swap climbing past ~6 GB
memory_pressure | tail -1              # Free memory near zero
top -l 1 -o mem -n 10 -stats command,mem | grep -E "(Endfield|Player.log)"
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Immediate Action:**
1. Force quit `Endfield.exe`
2. Free memory (quit apps)
3. Relaunch game
4. Consider lower graphics settings

---

## Configuration and Environment Issues

### Backend Selection

**Problem:** Wrong graphics backend selected causing rendering issues.

**Solution:**
```bash

# Check current backend

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process" --help

# Set backend to DXMT (recommended)

# In bottle settings: Advanced → Graphics → DXMT

# Or via environment:

export CX_GRAPHICS_BACKEND=dxmt
```text

**Backend Comparison:**
- **DXMT** (recommended): Best performance, DirectX 11 → Metal
- **D3DMetal**: Works but slower than DXMT
- **DXVK**: Experimental, extra Vulkan hop, no DLSS
- **Wined3d**: Fallback, poor performance

### GPTK4 Installation

**Problem:** GPTK4 (Game Porting Toolkit 4) not installing correctly.

**Solution:**
```bash

# Mount GPTK DMG and point to it

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manual installation

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<GPTK volume>"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Re-seal

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Bottle Configuration

**Problem:** Bottle settings not applied correctly.

**Solution:**
```bash

# Recreate bottle with correct settings

./scripts/create-bottle.sh    # Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```text

**Key Bottle Settings:**
- **Graphics:** D3DMetal (recommended) or DXMT
- **DLSS:** On (for D3DMetal/DXMT)
- **MSync:** On (Mach semaphore sync)
- **High Resolution Mode:** Off (causes white screen)

---

## Debugging Procedures

### Step-by-Step Debugging Process

1. **Capture Initial State**
   ```bash

# Create debug directory

   mkdir -p ~/endfield-debug/$(date +%Y%m%d-%H%M%S)
   cd ~/endfield-debug/$(date +%Y%m%d-%H%M%S)
   
# Capture system info

   system_profiler SPHardwareDataType > hardware.txt
   sw_vers > os.txt
   defaults read /Applications/CrossOver.app/Contents/Info > crossover_version.txt
```bash

2. **Run with Debug Logging**
   ```bash

# Full debug capture

   DEBUG=1 ./scripts/01-capture-failure.sh
   
# Or direct wine call

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
     --debugmsg "+loaddll,+seh,+process,+module,+ntoskrnl" -force-d3d11 \
     > wine.log 2>&1
```bash

3. **Analyze Logs**
   ```bash

# Look for key patterns

   grep -i "error" wine.log | head -20
   grep -i "exception" wine.log | head -20
   grep -i "driver error" wine.log
   grep -i "collided unwind" wine.log
   grep -i "stack overflow" wine.log
```text

4. **Reproduce the Issue**
  - Run the game multiple times
  - Try different launch methods (launcher vs direct)
  - Test with different graphics backends
  - Check after game updates

### Debugging Specific Issues

#### Protector Fault (Stage 1)

```bash

# Look for the specific pattern

grep -n "0x6CD268" ~/endfield-debug/*/cxlog.txt
grep -n "collided unwind" ~/endfield-debug/*/cxlog.txt
grep -n "stack overflow" ~/endfield-debug/*/cxlog.txt
```bash

#### ACE Driver Error 13

```bash

# Check for ACE-related errors

grep -i "ace" ~/endfield-debug/*/cxlog.txt
grep -i "driver error 13" ~/endfield-debug/*/cxlog.txt
grep -i "tpshell" ~/endfield-debug/*/cxlog.txt
```bash

#### Graphics/Backend Issues

```bash

# Check backend selection

grep -i "graphics backend" ~/endfield-debug/*/cxlog.txt
grep -i "using d3dmetal as the graphics backend" ~/endfield-debug/*/cxlog.txt
grep -i "d3d11: failed to create device" ~/endfield-debug/*/cxlog.txt
```sql

---

## Log Analysis Guidance

### Understanding CrossOver Logs

**Key Log Patterns:**

1. **Backend Selection**
```sql
   set_graphics_backend using d3dmetal as the graphics backend
   set_graphics_backend using dxmt as the graphics backend
```sql

2. **Module Loading**
```text
   load_dll: loading library C:\windows\system32\d3d11.dll
   load_dll: loading library C:\windows\system32\dxgi.dll
```text

3. **Exception Handling**
```text
   seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_V
