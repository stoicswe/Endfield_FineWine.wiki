# Endfield_FineWine — Comprehensive Troubleshooting Guide

## Overview

This document provides systematic troubleshooting for Arknights: Endfield running on Apple Silicon macOS through the patched CrossOver Wine build. It covers installation, runtime issues, performance problems, and debugging procedures.

---

## 1. Common Error Messages & Solutions

### 1.1 "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires a specific CrossOver version for Wine ABI compatibility.

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Fix by reinstalling CrossOver 26.3

# Or manually replace the app

```text

**Prevention:** Always use CrossOver 26.3 specifically.

---

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** Broken signature seal on the patched bundle.

**Solution:**
```bash

# Click Cancel (not Move to Trash)

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

**Prevention:** Never edit files inside the patched app manually. Use the scripted approach.

---

### 1.3 "ACE 'driver error 13' comes back"

**Problem:** ACE kernel driver fails to load.

**Solution:**
```bash

# Verify you're using the patched app

ls -la /Applications/CrossOver_Endfield_Patch.app

# Check logs for specific error

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```text

**Prevention:** Ensure you're launching the patched app, not stock CrossOver.

---

### 1.4 "The game stopped launching after a late-2026 update"

**Problem:** New ACE-CORE driver causes abort during DriverEntry.

**Solution:**
```bash

# Apply the ace-core patches

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# Verify the patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```html

**Prevention:** Keep patches updated with the latest releases.

---

### 1.5 "The launcher opens and then immediately closes"

**Problem:** QtWebEngine renderer crashes on CrossOver GUI path.

**Solution:**
```bash

# Use the direct wine path instead

open /Applications/CrossOver_Endfield_Patch.app

# Or use the dedicated launcher app

open /Applications/CrossOver_Endfield_Patch.app/Arknights\ Endfield.app

# For direct game launch

./scripts/launch-endfield.sh
```text

**Prevention:** Always use the direct wine path for launcher operations.

---

## 2. Diagnostic Steps & Tools

### 2.1 Basic System Check

```bash

# Check macOS version

sw_vers -productVersion

# Check Rosetta status

sysctl kern.osrelease | grep -i rosetta

# Check available memory

vm_stat

# Check disk space

df -h
```bash

### 2.2 CrossOver Environment Check

```bash

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# List installed modules

find /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver -name "*.so" -o -name "*.dll" -o -name "*.exe" | sort
```bash

### 2.3 Wine Debug Logging

```bash

# Lightweight logging (errors only)

WINEDEBUG=err ./scripts/launch-endfield.sh

# Full logging (heavy)

WINEDEBUG=all ./scripts/launch-endfield.sh

# Specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh

# Using CrossOver's wrapper (preferred)

CX_LOG=1 ./scripts/launch-endfield.sh
```text

---

## 3. Installation & Setup Issues

### 3.1 Build Failures

**Problem:** Wine build fails with "bison version too old"

**Solution:**
```bash

# Install required dependencies

brew install bison mingw-w64 meson pkg-config

# Ensure bison is first in PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Retry build

./scripts/build-wine.sh deps
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

### 3.2 Module Swap Failures

**Problem:** Patched modules don't appear in CrossOver

**Solution:**
```bash

# Verify build directory

ls -la build/wine-build64/dlls/ntdll/ntdll.so

# Check swap script paths

./scripts/swap-into-crossover.sh --help

# Manual verification

cp build/wine-build64/dlls/ntdll/ntdll.so /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/
```bash

### 3.3 Bottle Creation Issues

**Problem:** Bottle creation fails or bottle is corrupted

**Solution:**
```bash

# Remove existing bottle

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield

# Recreate bottle

./scripts/create-bottle.sh

# Verify bottle contents

ls -la ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/
```text

---

## 4. Runtime & Performance Problems

### 4.1 White Screen / No Rendering

**Problem:** Game launches but shows white screen

**Solution:**
```bash

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Or use launcher with DX11

# In Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# Check graphics backend

WINEDEBUG=+process ./scripts/launch-endfield.sh | grep "using.*backend"
```text

**Root Cause:** Endfield defaults to Vulkan/DX12 which fail under CrossOver 26.3

---

### 4.2 Performance Issues

**Problem:** Low FPS, stutters, or freezes

**Solution:**
```bash

# Close background applications

# Quit browsers, Discord, etc.

# Optimize in-game settings

# Lower texture quality, shadows, etc.

# Check system resources

top -l 1 -o cpu -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization %"

# Monitor swap usage

sysctl vm.swapusage
```text

**Performance Tips:**
- Use `-force-d3d11` for best performance
- Close browsers and other memory-intensive apps
- Set in-game resolution to 1080p or use render scale
- Enable MSync in bottle settings

---

### 4.3 Memory Pressure Freezes

**Problem:** Game freezes with sound still playing

**Solution:**
```bash

# Force quit the game

# Free memory

# Relaunch with reduced settings

# Check memory usage

ps -M -p $(pgrep -f 'Endfield[.]exe' | head -1)

# Monitor system memory

memory_pressure | tail -1
```bash

**Prevention:** Quit background apps before launching, monitor swap usage.

---

## 5. Configuration & Environment Issues

### 5.1 Graphics Backend Selection

**Problem:** Wrong graphics backend selected

**Solution:**
```bash

# Check current backend

WINEDEBUG=+process ./scripts/launch-endfield.sh | grep "using.*backend"

# Set backend to DXMT (recommended)

MSYNC=1 BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Or D3DMetal

MSYNC=1 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### 5.2 Missing GPTK4

**Problem:** GPTK4 not installed for better performance

**Solution:**
```bash

# Download GPTK4 from Apple

# Mount the DMG and point swap script at it

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use the patcher app

# Mount "Evaluation environment for Windows games ..." DMG

# Run FineWine Patcher.app

```text

---

## 6. Debugging Procedures

### 6.1 Capturing Failure Logs

**Problem:** Need detailed logs for bug reports

**Solution:**
```bash

# Use the built-in capture script

./scripts/01-capture-failure.sh

# Or manual capture

mkdir -p ~/endfield-debug/$(date +%Y%m%d-%H%M%S)
cd ~/endfield-debug/$(date +%Y%m%d-%H%M%S)

# Full debug log

CX_LOG=1 ./scripts/launch-endfield.sh > cxlog.txt 2>&1 &

# Wait for game to launch, then stop

# Check logs in the directory

```bash

### 6.2 Wine Debug Channels

**Problem:** Need specific debug information

**Solution:**
```bash

# Common useful channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process,+threadname

# For ACE issues

WINEDEBUG=+ntoskrnl,+module,+loaddll

# For graphics issues

WINEDEBUG=+d3d11,+dxgi,+opengl

# For launcher issues

WINEDEBUG=+winhttp,+chromium
```text

---

## 7. Log Analysis Guidance

### 7.1 Interpreting Wine Logs

**Key Log Patterns:**

```bash

# ACE kernel driver loading

err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0

# Protector fault

seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268

# Collided unwind

seh:unwind_exception_handler detected collided unwind

# Graphics backend

using d3dmetal as the graphics backend
using dxmt as the graphics backend
```text

**Analysis Steps:**
1. Identify the first error in the log
2. Search for related patterns
3. Match error codes to solutions
4. Check for timing-related issues

---

### 7.2 ACE Driver Analysis

**ACE Driver Status Indicators:**

```bash

# Look for these patterns in logs

err:ntoskrnl:KeBugCheckEx 65636157  # Wace bug check
err:ntoskrnl:KeBugCheckEx 65636154  # Tace bug check
warn:module:import_dll No implementation for ntoskrnl.exe.<function>
```python

**Interpretation:**
- `65636157` = DriverInit return address check (ACE-CORE)
- `65636154` = Watchdog timeout (ACE-CORE)
- Missing exports = Need em-backports

---

## 8. System Requirements Troubleshooting

### 8.1 Rosetta 2 Requirements

**Problem:** Rosetta 2 not installed or not working

**Solution:**
```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify installation

sysctl hw.optional.rosetta
```bash

### 8.2 Memory Requirements

**Problem:** Insufficient RAM for Endfield

**Solution:**
```bash

# Check system memory

system_profiler SPHardwareDataType | grep "Memory:"

# Recommended minimum

# 16 GB RAM for basic play

# 24 GB+ for max settings

# Free up memory before launch

# Quit browsers, IDEs, other applications

```bash

### 8.3 Disk Space Requirements

**Problem:** Not enough disk space

**Solution:**
```bash

# Check available space

df -h /Applications

# Clean up temporary files

rm -rf ~/Library/Caches/com.apple.safari/Downloads/*
rm -rf ~/Library/Containers/com.apple.Safari/Data/Library/Caches/*

# Free up space in /Applications

# Move large files to external drive if needed

```text

---

## 9. Integration & Compatibility Issues

### 9.1 Mod Loader Integration (EFMI)

**Problem:** Mods not loading

**Solution:**
```bash

# Check EFMI configuration

cat ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# Verify mod chain is applied

grep -A5 -B5 "proxy_d3d11" ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# Test mod loading

# Launch game via XXMI with mods active

# Check EFMI/d3d11_log.txt for "Proxy loading active"

```bash

### 9.2 CrossOver Version Conflicts

**Problem:** CrossOver version mismatch

**Solution:**
```bash

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# If wrong version, reinstall

# Download correct version from codeweavers.com

```bash

### 9.3 Bottle Conflicts

**Problem:** Multiple bottles interfering

**Solution:**
```bash

# List all bottles

ls -la ~/Library/Application\ Support/CrossOver/Bottles/

# Use correct bottle name

./scripts/launch-endfield.sh --bottle "Arknights Endfield"

# Or set environment variable

export CX_BOTTLE="Arknights Endfield"
```text

---

## 10. Escalation & Support

### 10.1 Information to Collect

**When reporting issues, include:**

1. **System Information:**
  - macOS version
  - CrossOver version
  - Apple Silicon chip model
  - Available RAM and disk space

2. **Game Information:**
  - Endfield version
  - Graphics settings used
  - Whether using launcher or direct launch

3. **Error Logs:**
  - Full `cxlog.txt` from `~/endfield-debug/`
  - `Player.log` from the game
  - Wine debug output

4. **Steps to Reproduce:**
  - Exact commands used
  - Any recent changes made
  - When the issue occurs (first launch, after update, etc.)

### 10.2 Support Resources

**Primary Resources:**
- **GitHub Issues:** https://github.com/stoicswe/Endfield_FineWine/issues
- **Documentation:** https://github.com/stoicswe/Endfield_FineWine/wiki
- **Community:** Discord/Reddit communities for Endfield FineWine

**When to Escalate:**
- Issues with ACE anti-cheat that persist after applying all patches
- Graphics rendering problems that affect gameplay
- System compatibility issues on specific macOS versions
- Performance problems that cannot be resolved through configuration

**Include in Bug Reports:**
- Full system specifications
- Exact error messages
- Log files (anonymized if necessary)
- Steps to reproduce
- Any workarounds attempted

---

## Quick Reference Guide

### Common Commands

```bash

# Build and deploy

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Capture failure logs

./scripts/01-capture-failure.sh

# Make launcher app

./scripts/make-launcher-app.sh
```text

### Error Code Reference

| Error Code | Description | Solution |
|------------|-------------|----------|
| `65636157` | ACE "Wace" bug check | Apply ACE-CORE patches |
| `65636154` | ACE "Tace" bug check | Implement process/thread notify routines |
| `c0000005` | Access violation | Fix protector exception handling |
| `0xe0000008` | Chromium OOM | Use direct wine path |
| `1114` | unityplayer.dll error | Restore default D3D DLLs |

### Troubleshooting Flowchart

1. **Game won't launch?** → Check logs → Verify patched app → Apply missing patches
2. **White screen?** → Force DX11 → Check graphics backend → Verify GPTK4
3. **Low FPS?** → Close background apps → Optimize settings → Check system resources
4. **Mods not loading?** → Verify mod chain → Check EFMI config → Test with simple mod
5. **ACE errors?** → Check driver status → Verify all patches applied → Review logs

---

## Additional Resources

- **Documentation:** [docs/](docs/) - Technical documentation and research
- **Scripts:** [scripts/](scripts/) - All build and deployment scripts
- **Patches:** [patches/](patches/) - Wine compatibility patches
- **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues) - Community support

This troubleshooting guide should help you resolve most issues encountered while running Arknights: Endfield on Apple Silicon macOS through the patched CrossOver Wine build. Remember to always start with the most basic checks and work your way up to more complex solutions.
