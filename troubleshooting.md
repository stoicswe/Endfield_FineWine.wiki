# Endfield_FineWine — Comprehensive Troubleshooting Guide

This document provides systematic troubleshooting procedures for **Arknights: Endfield** running on Apple Silicon macOS through the patched CrossOver Wine build. It covers common failures, diagnostic approaches, and escalation paths.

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

### 1. "CrossOver.app is version X, expected 26.3"

**Problem:** Module swap requires matching Wine ABI version.
**Solution:** Ensure you're using CrossOver 26.3 specifically. Install or update to CrossOver 26.3 from codeweavers.com.

**Verification:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** Broken signature seal on the patched bundle.
**Solution:** Re-run the swap script or manually re-seal the bundle.

**Steps:**
```bash

# Option 1: Re-run the swap script

./scripts/swap-into-crossover.sh

# Option 2: Manual re-seal

APP="/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3. ACE "driver error 13"

**Problem:** ACE kernel driver fails to load.
**Solution:** Verify you're using the patched app and modules.

**Check:**
```bash

# Verify patched modules are in place

ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/"*ntdll.so
ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/"*kernel32.dll
ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/"*ntoskrnl.exe
```html

### 4. "The launcher opens and then immediately closes"

**Problem:** QtWebEngine renderer crash in the Gryphline launcher.
**Solution:** Use the direct wine path instead of the CrossOver GUI Start button.

**Workaround:**
- Double-click `Arknights Endfield.app` (created by the installer)
- Use `scripts/launch-endfield.sh` for direct game launch

### 5. "Game stopped launching after a late-2026 update"

**Problem:** ACE-CORE driver bugcheck `0x65636157`.
**Solution:** Apply the ACE-CORE patches (`ace-core/0001-0014`).

**Fix:** The patches are already included in the FineWine build.

### 6. "The game runs, but shows KeBugCheckEx 0x65636154"

**Problem:** ACE-CORE watchdog timeout.
**Solution:** Apply the full ACE-CORE patch suite (`ace-core/0001-0017`).

**Note:** This is cosmetic for gameplay but indicates the kernel component isn't running.

### 7. "White / blank screen (very common after a game update)"

**Problem:** Game resets renderer to Vulkan/DX12.
**Solution:** Force DirectX 11 mode.

**Methods:**
```bash

# Using launcher

- Select "Launch with DirectX 11" from the dropdown next to Start

# Using script

./scripts/launch-endfield.sh

# Direct wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 8. "DXMT: enabling DLSS turns the scene black"

**Problem:** CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug.
**Solution:** Use TAAU or AMD FSR3 with that build.

**Alternative:** Use a DXMT build with the fix from 3Shain/dxmt#235.

---

## Diagnostic Steps and Tools

### 1. System Information Capture

```bash

# Capture system specs

sysctl -n machdep.cpu.brand_string
sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check installed CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleShortVersionString
```bash

### 2. Wine Debug Logging

```bash

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom channels

WINEDEBUG=+ntoskrnl,+module,+seh ./scripts/launch-endfield.sh

# CrossOver wrapper logging

CX_LOG="$HOME/endfield-debug/cxlog.txt" ./scripts/launch-endfield.sh
```bash

### 3. Bottle Configuration Check

```bash

# Examine bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Check installed modules

"$CXR/bin/wine" --bottle "Arknights Endfield" --version
"$CXR/bin/wineserver" -v
```bash

### 4. Process Monitoring

```bash

# Monitor game processes

ps aux | grep -i endfield

# Check for leftover Wine processes

ps aux | grep wineserver

# Monitor memory usage

top -l 1 -o mem -n 10 -stats command,mem
```bash

---

## Installation and Setup Issues

### 1. Build Failures

**Problem:** Build fails due to missing dependencies.
**Solution:** Install required dependencies.

```bash

# Install Homebrew dependencies

brew install bison mingw-w64 meson pkg-config

# Ensure bison is first on PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Build with proper environment

export CC="$(brew --prefix)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### 2. Module Swap Failures

**Problem:** Swapped modules don't load correctly.
**Solution:** Verify module integrity and paths.

```bash

# Check module signatures

codesign -dv --verbose=3 "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Verify rpath is set correctly

otool -l "$CXR/lib/wine/x86_64-unix/ntdll.so" | grep -A3 LC_RPATH
```bash

### 3. Code Signing Issues

**Problem:** Bundle verification fails.
**Solution:** Re-sign with proper entitlements.

```bash

# Remove quarantine and re-sign

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

---

## Runtime and Performance Problems

### 1. Memory-Pressure Freeze

**Problem:** Game freezes with sound still playing on 16GB Macs.
**Symptoms:** Swap usage climbs past ~6GB with free memory near zero.

**Solution:**
```bash

# Force quit and free memory

pkill -f "Endfield.exe"

# Close background applications

# Relaunch with reduced settings

```text

**Prevention:**
- Close browsers, Discord, and other heavy apps before launching
- Use lower graphics settings
- Monitor swap usage with `sysctl vm.swapusage`

### 2. Performance Issues on 16GB Macs

**Problem:** Game becomes unplayable due to memory constraints.
**Solution:** Optimize settings for memory-constrained systems.

**Recommended settings (from performance.md):**
- Graphics Quality: Very Low → Custom
- Texture Quality: Medium (first lever to drop)
- Shadows, Scene Details, Vegetation Density: Low
- Resolution: 1080p or use 70-80% render scale
- Anti-aliasing: DLAA (native-resolution AA)
- DLSS: DLAA (sharpest) or FSR3 Native AA

### 3. Thermal Throttling

**Problem:** Performance degrades due to heat.
**Solution:** Ensure proper cooling and reduce workload.

```bash

# Monitor temperatures

ioreg -r -d 1 -w 0 -c "IOAccelerator" | grep "Temperature"

# Force-quit if overheating

sudo pkill -f "Endfield.exe"
```bash

---

## Configuration and Environment Issues

### 1. Graphics Backend Selection

**Problem:** Wrong backend selected for optimal performance.
**Solution:** Choose appropriate backend based on system capabilities.

| Backend | When to Use | Command |
|---------|-------------|---------|
| **DXMT** | Best performance, GPTK4 optional | `CX_GRAPHICS_BACKEND=dxmt` |
| **D3DMetal** | Works without GPTK4 | Default (set in bottle) |
| **DXVK** | Fallback option | `CX_GRAPHICS_BACKEND=dxvk` |

### 2. MSync Configuration

**Problem:** MSync causing issues.
**Solution:** Toggle MSync based on symptoms.

```bash

# Disable MSync if experiencing issues

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable MSync for better performance

MSYNC=1 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### 3. Rosetta 2 Configuration

**Problem:** Rosetta-related performance issues.
**Solution:** Ensure Rosetta is properly configured.

```bash

# Check Rosetta status

softwareupdate --install-rosetta --agree-to-license

# Verify x86_64 Wine

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine
```bash

---

## Debugging Procedures

### 1. Initial Debugging Steps

```bash

# 1. Capture full debug log

mkdir -p "$HOME/endfield-debug"
DEBUG=1 ./scripts/launch-endfield.sh

# 2. Check for leftover processes

ps aux | grep wineserver | grep -v grep

# 3. Examine game logs

tail -f "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/Player.log"

# 4. Check system resources

top -l 1 -o cpu -n 10
```bash

### 2. Advanced Debugging

```bash

# Enable Wine debugging

export WINEDEBUG=+all

# Capture with CrossOver wrapper

CX_LOG="$HOME/endfield-debug/cxlog.txt" ./scripts/launch-endfield.sh

# Monitor specific Wine modules

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh

# Check for specific errors

grep -i "error\|fail\|crash" "$HOME/endfield-debug/cxlog.txt" | head -20
```bash

---

## Log Analysis Guidance

### 1. Understanding Wine Logs

**Key log patterns to look for:**

```bash

# ACE-related errors

grep -i "ace\|anticheat" "$LOG_FILE"

# Module loading issues

grep -i "loaddll\|module\" loaded" "$LOG_FILE"

# Kernel driver issues

grep -i "ntoskrnl\|kebugcheck" "$LOG_FILE"

# Graphics backend issues

grep -i "d3dmetal\|dxmt\|dxvk" "$LOG_FILE"

# Rosetta-specific issues

grep -i "rosetta\|0f 1f\|privileged" "$LOG_FILE"
```bash

### 2. Log File Locations

- **CrossOver log:** `~/endfield-debug/cxlog.txt`
- **Game log:** `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/Player.log`
- **Wine debug:** `$HOME/endfield-debug/wine.log`

### 3. Log Analysis Checklist

1. **Check for unimplemented functions:** `grep "unimplemented function" "$LOG_FILE"`
2. **Look for error codes:** `grep -E "0x[0-9a-f]{8}" "$LOG_FILE"`
3. **Monitor ACE status:** `grep -i "ace\|driver" "$LOG_FILE"`
4. **Check for crashes:** `grep -i "crash\|abort\|fatal" "$LOG_FILE"`

---

## System Requirements Troubleshooting

### 1. macOS Version Issues

**Problem:** Incompatible macOS version.
**Solution:** Ensure macOS 15 (Sequoia) or newer.

```bash

# Check macOS version

sw_vers -productVersion

# Minimum requirement

awk '{print ($1 < 15)}' <(echo "$(sw_vers -productVersion | cut -d. -f1)")
```bash

### 2. Rosetta 2 Issues

**Problem:** Rosetta 2 not installed or misconfigured.
**Solution:** Install Rosetta 2.

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify installation

arch -x86_64 uname -a
```bash

### 3. Memory Issues

**Problem:** Insufficient RAM for Endfield.
**Solution:** Add more RAM or reduce game settings.

```bash

# Check system memory

sysctl hw.memsize

# Monitor memory usage

vm_stat
```yaml

---

## Integration and Compatibility Issues

### 1. XXMI/EFMI Mod Loading Issues

**Problem:** Mods not loading correctly.
**Solution:** Ensure proper chain configuration.

```bash

# Check d3dx.ini for proxy_d3d11

grep -A5 "\[System\]" ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# Verify backend path

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf" | grep CX_GRAPHICS_BACKEND
```bash

### 2. Graphics Driver Compatibility

**Problem:** Graphics driver conflicts.
**Solution:** Update graphics drivers or use alternative backends.

```bash

# Check for graphics driver updates

softwareupdate --install --all

# Try different backend

"$CXR/bin/wine" --bottle "Arknights Endfield" reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v "CX_GRAPHICS_BACKEND" /d "dxmt" /f
```bash

### 3. Wine Version Compatibility

**Problem:** Incompatible Wine version.
**Solution:** Ensure correct Wine version is used.

```bash

# Check Wine version

"$CXR/bin/wine" --version

# Verify CrossOver version

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleShortVersionString
```bash

---

## Escalation and Support Contact Information

### 1. When to Escalate

- **Persistent issues** after trying all documented solutions
- **New error messages** not covered in this guide
- **Hardware-specific problems** (e.g., specific Mac models)
- **Integration issues** with third-party tools

### 2. Information to Collect

```bash

# System information

uname -a
sw_vers -productVersion
sysctl hw.model hw.ncpu hw.memsize

# CrossOver information

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleShortVersionString
"$CXR/bin/wine" --version

# Game information

"$CXR/bin/wine" --bottle "Arknights Endfield" reg query "HKCU\\Software\\Gryphline\\Endfield" /v "Version"

# Debug logs

tar -czf endfield-debug.tar.gz ~/endfield-debug/
```bash

### 3. Support Channels

- **GitHub Issues:** [Endfield_FineWine Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Community Support:** Stack Overflow with tags `wine`, `crossover`, `endfield`
- **Development Discord:** [Discord Invite](https://discord.gg/YOUR_SERVER)

### 4. Bug Report Template

```markdown

## Bug Report

### System Information

- macOS version: [version]
- CrossOver version: [version]
- Wine version: [version]
- Hardware: [specs]
- Rosetta: [status]

### Steps to Reproduce

1. [step 1]
2. [step 2]
3. [step 3]

### Expected Behavior

[what should happen]

### Actual Behavior

[what actually happens]
- Error messages: [list]
- Log excerpts: [relevant log lines]

### Debug Information

- Debug log: [link to cxlog.txt]
- Game log: [link to Player.log]
- System logs: [relevant system logs]

### Attempts to Fix

[what you tried and what happened]

### Additional Context

[Any other relevant information]
```bash

---

## Quick Reference Commands

### Common Commands

```bash

# Launch game with DirectX 11

./scripts/launch-endfield.sh

# Re-seal patched app

./scripts/swap-into-crossover.sh

# Update bottle settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Capture debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Check system resources

top -l 1 -o mem -n 10 -stats command,mem
```bash

### Troubleshooting Commands

```bash

# Check for leftover processes

ps aux | grep wineserver | grep -v grep

# Monitor memory usage

sysctl vm.swapusage
memory_pressure | tail -1

# Check graphics
