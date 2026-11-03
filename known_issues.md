# Known Issues - Troubleshooting Guide

## Overview

This document covers common failures and solutions when running **Arknights: Endfield** through the patched CrossOver Wine build on Apple Silicon macOS. It provides practical troubleshooting steps, debug logging instructions, and links to deeper technical documentation.

> **⚠️ Important**: Before troubleshooting, ensure you have the latest patched CrossOver build (`CrossOver_Endfield_Patch.app`) and that you're running the game from the patched app, not the stock CrossOver.

## Quick Start Troubleshooting

If you're experiencing issues, follow this prioritized approach:

```bash

# 1. Verify you're using the patched CrossOver

if [ "$APP_NAME" = "CrossOver.app" ]; then
    echo "ERROR: Using stock CrossOver. Launch from CrossOver_Endfield_Patch.app"
    exit 1
fi

# 2. Check basic system requirements

softwareupdate --install-rosetta --agree-to-license

# Ensure you have at least 16GB RAM for optimal performance

```bash

## Common Issues and Solutions

### 1. "CrossOver.app is version X, expected 26.3"

**Problem**: The swap requires a matching Wine ABI version.

**Solution**:
```bash

# Install the correct CrossOver version

# Download from: https://www.codeweavers.com/crossover

# Must be version 26.3 specifically

```text

**Prevention**: Always use CrossOver 26.3 for this build.

---

### 2. "CrossOver_Endfield_Patch is damaged and can\'t be opened"

**Problem**: The patched bundle's signature seal is missing or broken.

**Solution**:
```bash

# Re-seal the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

**Why this happens**: When you edit files inside a signed `.app`, you invalidate the bundle seal. macOS requires re-signing.

---

### 3. ACE "driver error 13" comes back

**Problem**: The patched `ntdll.so`/`ntoskrnl.exe` aren't loading properly.

**Solution**:
```bash

# Verify the swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# Check if you're launching the patched app

ps aux | grep Endfield.exe
```html

**Common cause**: Launching from the stock CrossOver instead of the patched version.

---

### 4. Launcher opens and immediately closes

**Problem**: The Gryphline launcher's QtWebEngine renderer crashes on the GUI path.

**Solution** (use direct wine command):
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Why this happens**: The Chromium/QtWebEngine renderer crashes on the GUI path, but works via the direct `wine --cx-app` path. This is unrelated to ACE fixes.

---

### 5. White/blank screen after game update

**Problem**: Endfield reset its renderer to DirectX 12, which doesn't work under CrossOver 26.3.

**Solution**:
```bash

# Force DirectX 11 via launcher

# In the launcher: select "Launch with DirectX 11" from the dropdown next to Start

# OR use command line:

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

**Alternative**: Use Vulkan renderer:
```bash

# Launch with Vulkan

GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

---

### 6. "Missing or corrupt unityplayer.dll" (error 1114)

**Problem**: DLL-init failure, usually from swapping graphics DLLs.

**Solution**:
```bash

# Restore CrossOver's default d3d11/d3d12/dxgi.dll

# Check current state

ls -la ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/drive_c/windows/system32/d3d11.dll

# If it's the wrong file, restore from stock CrossOver

# The default should be in: /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/

```text

---

### 7. High Resolution Mode renders white screen

**Problem**: The bottle's Advanced Settings → High Resolution Mode causes issues.

**Solution**: Leave it off (see issue #2 in the repository).

---

### 8. Black screen on later launches

**Problem**: Game stops launching after a late-2026 update.

**Solution**:
```bash

# Delete the game's registry data and log in again

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# And: HKCU\Software\Gryphline\sdk_data\...

```text

---

## Debug Logging

### Capturing Debug Logs

To capture debug logs for bug reports:

```bash

# Method 1: Using the capture script (recommended)

./scripts/01-capture-failure.sh

# Method 2: Manual with wine command

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > ~/endfield-debug.log 2>&1

# Method 3: Light logging (Wine errors only)

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Script Usage

The `01-capture-failure.sh` script provides a comprehensive debugging loop:

```bash

# Run the capture script

./scripts/01-capture-failure.sh

# It will:

# 1. Monitor for Endfield.exe processes

# 2. Capture debug logs when crashes occur

# 3. Save logs to ~/endfield-debug/ with timestamps

# 4. Provide analysis of the failure

```bash

---

## Troubleshooting Workflow

### Step 1: Verify Environment

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Check if using patched app

APP_NAME=$(osascript -e 'tell application "System Events" to name of first process whose unix id is (do shell script "pgrep -f Endfield.exe")')
if [ "$APP_NAME" = "CrossOver.app" ]; then
    echo "ERROR: Using stock CrossOver. Launch from CrossOver_Endfield_Patch.app"
fi
```bash

### Step 2: Check Module Swap

```bash

# Verify patched modules exist

REQUIRED_MODULES=(
    "x86_64-unix/ntdll.so"
    "x86_64-windows/kernel32.dll"
    "x86_64-windows/ntoskrnl.exe"
)

for module in "${REQUIRED_MODULES[@]}"; do
    if [ ! -f "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/$module" ]; then
        echo "ERROR: Missing patched module: $module"
    fi
done
```bash

### Step 3: Check Bottle Configuration

```bash

# Check bottle settings

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg +process \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Step 4: Check Graphics Backend

```bash

# Verify graphics backend

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg +process \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  | grep "graphics backend"
```bash

---

## Advanced Troubleshooting

### Checking for Rosetta Issues

```bash

# Check Rosetta signal handling fixes

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

### Checking Memory Pressure

```bash

# Monitor memory usage during gameplay

top -l 1 -o mem -n 10 -stats command,mem

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1
```bash

### Checking GPU Usage

```bash

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

---

## Getting Help

### When to Open an Issue

1. **Capture logs first** using `./scripts/01-capture-failure.sh`
2. **Include these details**:
  - macOS version
  - CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
  - Game version
  - Full debug log
  - Steps to reproduce

### Common Issue Patterns

- **White screen**: Check renderer (DX11 vs DX12/Vulkan)
- **Black window**: Check if using patched CrossOver
- **Launcher crashes**: Use direct wine command instead of GUI
- **Performance issues**: Check memory pressure and background apps

---

## Related Documentation

For deeper technical understanding, see these related documents:

- **[Installation Guide](installation.md)**: Complete setup instructions
- **[Graphics Performance](graphics-performance.md)**: Backend selection and optimization
- **[Technical Architecture](technical.md)**: How the patches work under the hood
- **[Troubleshooting](troubleshooting.md)**: Detailed technical troubleshooting
- **[Performance on 16GB Macs](14-performance-on-16gb-macs.md)**: Memory-constrained machine optimization

---

## Emergency Recovery

If the game is completely broken:

```bash

# 1. Delete the bottle

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"

# 2. Recreate with default settings

./scripts/create-bottle.sh

# 3. Reinstall the game from scratch

# (Follow the installation guide again)

```text

---

## Final Tips

1. **Always use the patched CrossOver** (`CrossOver_Endfield_Patch.app`)
2. **Keep background apps closed** for better performance
3. **Use DirectX 11** for the most stable experience
4. **Capture logs** before reporting issues
5. **Check for updates** regularly - the game may change its renderer

This page will be updated as new issues are discovered and resolved. For the most current information, check the repository's issues and the main documentation.
