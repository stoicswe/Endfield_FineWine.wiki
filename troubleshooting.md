# Endfield_FineWine — Troubleshooting Documentation

## Overview

This comprehensive troubleshooting guide covers common issues, diagnostic procedures, and solutions for running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine. This documentation is organized by problem category with clear step-by-step solutions.

---

## 1. Common Error Messages and Solutions

### 1.1 "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires a specific CrossOver version for Wine ABI compatibility.

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Install required version

# Download from https://www.codeweavers.com/crossover

```bash

**Fix:** Ensure you have CrossOver 26.3 installed before running the swap script.

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:**
```bash

# Click Cancel (not Move to Trash)

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### 1.3 "ACE 'driver error 13' comes back"

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading correctly.

**Solution:**
```bash

# Verify swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Check if modules are present

ls x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe
```bash

### 1.4 "The Gryphline launcher opens and then immediately closes"

**Problem:** The Chromium/QtWebEngine renderer crashes on the GUI path.

**Solution:**
```bash

# Use the direct wine path instead

# Double-click Arknights Endfield.app (created by installer)

# Or use scripts/launch-endfield.sh

```bash

### 1.5 "Game stopped launching after a late-2026 update — log ends in err:ntoskrnl:KeBugCheckEx 65636157"

**Problem:** ACE-CORE driver regression.

**Solution:**
```bash

# Capture failure log

./scripts/01-capture-failure.sh

# Check if patched modules are present

ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

---

## 2. Diagnostic Steps and Tools

### 2.1 System Information Collection

**Collect system specs:**
```bash

# Hardware information

sysctl -n machdep.cpu.brand_string
sysctl -n hw.ncpu
sysctl -n hw.memorysize

# macOS version

sw_vers -productVersion

# CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

**Check CrossOver Wine version:**
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 2.2 Wine Debug Logging

**Enable comprehensive logging:**
```bash

# For lightweight logging (errors only)

CX_LOG=light ./scripts/launch-endfield.sh

# For full logging

CX_LOG=1 ./scripts/launch-endfield.sh

# Or use direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg "+all"
```bash

### 2.3 Diagnostic Scripts

**Available diagnostic scripts:**
```bash

# Capture failure logs

./scripts/01-capture-failure.sh

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Verify module swap

./scripts/verify-modules.sh
```text

---

## 3. Installation and Setup Issues

### 3.1 Build Failures

**Issue:** Build fails due to missing dependencies.

**Solution:**
```bash

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Ensure bison is first in PATH

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# Retry build

./scripts/build-wine.sh deps
```bash

### 3.2 Module Swap Failures

**Issue:** Patched modules not swapping correctly.

**Solution:**
```bash

# Verify build output

ls -la build/wine-build64/dlls/ntdll/ntdll.so

# Check file hashes

shasum -a 256 build/wine-build64/dlls/ntdll/ntdll.so

# Re-run swap script

./scripts/swap-into-crossover.sh
```bash

### 3.3 Bottle Creation Issues

**Issue:** Bottle creation fails or has incorrect settings.

**Solution:**
```bash

# Create bottle with correct settings

./scripts/create-bottle.sh

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Fix if needed

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```text

---

## 4. Runtime and Performance Problems

### 4.1 White/Blank Screen Issues

**Problem:** Game renders white screen after update.

**Solution:**
```bash

# Force DirectX 11 via launcher

# Select "Launch with DirectX 11" in Gryphline launcher

# Or use launch script

./scripts/launch-endfield.sh -force-d3d11

# Check renderer setting

reg query "HKCU\Software\Gryphline\Endfield" /v Renderer
```bash

### 4.2 Performance Issues

**Problem:** Poor FPS or memory issues.

**Solution:**
```bash

# Check system resources during gameplay

top -l 1 -o cpu -n 10 -stats command,mem

# Monitor GPU usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Adjust graphics settings

# In-game: Lower texture quality, shadow quality, etc.

# Bottle: Reduce graphics quality in CrossOver settings

```bash

### 4.3 Memory Pressure Freeze

**Problem:** Game freezes with sound playing during large area transitions.

**Solution:**
```bash

# Force quit and free memory

# Quit Endfield.exe completely

# Close background applications

# Relaunch with reduced settings

```yaml

---

## 5. Configuration and Environment Issues

### 5.1 Graphics Backend Problems

**Issue:** Wrong graphics backend selected.

**Solution:**
```bash

# Check current backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep CX_GRAPHICS_BACKEND

# Set to DXMT (recommended)

# In CrossOver GUI: Bottle → Advanced Settings → Graphics → DXMT

# Or via script

./scripts/create-bottle.sh --backend dxmt

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11
```bash

### 5.2 NVIDIA DLSS Issues

**Problem:** NVIDIA DLSS causes black screen under DXMT.

**Solution:**
```bash

# Disable DLSS in game settings

# Use TAAU or AMD FSR3 instead

# In CrossOver: Disable DLSS for DXMT backend

```bash

### 5.3 MSync Configuration

**Issue:** MSync causing problems.

**Solution:**
```bash

# Disable MSync for troubleshooting

MSYNC=0 ./scripts/create-bottle.sh

# Re-enable if needed

./scripts/create-bottle.sh
```bash

---

## 6. Debugging Procedures

### 6.1 Debug Logging Setup

**Enable comprehensive debugging:**
```bash

# Create debug directory

mkdir -p ~/endfield-debug
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUTDIR=~/endfield-debug/$TIMESTAMP

# Run with full logging

CX_LOG=1 ./scripts/launch-endfield.sh

# Check logs

ls -la $OUTDIR/
cat $OUTDIR/cxlog.txt | head -50
```bash

### 6.2 Process Inspection

**Check running processes:**
```bash

# List Wine processes

ps aux | grep wine

# Check for specific processes

pgrep -f Endfield.exe
pgrep -f QtWebEngineProcess.exe

# Monitor resource usage

top -l 10 -sort cpu
```bash

### 6.3 File System Diagnostics

**Check file permissions and access:**
```bash

# Verify CrossOver bundle

codesign -dv /Applications/CrossOver_Endfield_Patch.app

# Check bottle files

ls -la ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# Verify module signatures

codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

---

## 7. Log Analysis Guidance

### 7.1 Common Log Patterns

**Search for specific error patterns:**
```bash

# Look for unimplemented functions

grep -i "unimplemented function" ~/endfield-debug/*/cxlog.txt

# Check for ACE errors

grep -i "driver error" ~/endfield-debug/*/cxlog.txt

# Find stack overflows

grep -i "stack overflow" ~/endfield-debug/*/cxlog.txt

# Check for collided unwind

grep -i "collided unwind" ~/endfield-debug/*/cxlog.txt
```text

### 7.2 Error Code Reference

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 0x65636157 | ACE-CORE bugcheck | Update patches |
| 0xe0000008 | Chromium OOM | Use direct wine path |
| c0000005 | Access violation | Check module swap |
| 80004005 | D3D device creation | Fix rpath in ntdll.so |

### 7.3 Timeline Analysis

**When analyzing logs, look for:**
1. Process startup sequence
2. Module loading order
3. Exception patterns
4. Resource usage trends
5. Network/file access patterns

---

## 8. System Requirements Troubleshooting

### 8.1 Minimum Requirements

**Verified working configuration:**
- Apple M4 Pro (24 GB) - 120 FPS on Max settings
- macOS 27.0
- CrossOver 26.3/26.3
- Rosetta 2 installed

**Troubleshooting steps:**
```bash

# Check Rosetta status

softwareupdate --install-rosetta --agree-to-license

# Verify macOS compatibility

sw_vers -productVersion

# Check available memory

vm_stat
```bash

### 8.2 Performance Optimization

**For 16 GB Macs:**
```bash

# Close background applications

# Use lower graphics settings

# Monitor swap usage

sysctl vm.swapusage

# Optimize memory usage

memory_pressure | tail -1
```text

---

## 9. Integration and Compatibility Issues

### 9.1 Mod Integration

**Issue:** Mods not loading properly.

**Solution:**
```bash

# Check mod chain configuration

cat ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# Verify proxy_d3d11 setting

grep "proxy_d3d11" ~/Library/Application\ Support/XXMI\ Launcher/EFMI/d3dx.ini

# Test mod loading

# Launch game with XXMI and check EFMI/d3d11_log.txt

```bash

### 9.2 CrossOver Version Compatibility

**Issue:** Incompatible CrossOver versions.

**Solution:**
```bash

# Check version compatibility

./scripts/build-wine.sh --check-version

# Upgrade/downgrade CrossOver as needed

# Backup existing installation first

```bash

### 9.3 Bottle Migration

**Issue:** Moving bottles between systems.

**Solution:**
```bash

# Export bottle

cp -r ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield ~/backup/

# Import bottle

mkdir -p ~/Library/Application\ Support/CrossOver/Bottles/
cp -r ~/backup/Arknights\ Endfield ~/Library/Application\ Support/CrossOver/Bottles/
```python

---

## 10. Escalation and Support Contact Information

### 10.1 Information to Collect

**When reporting issues, include:**
1. System specifications
2. macOS version
3. CrossOver version
4. Game version
5. Full debug logs
6. Error messages and stack traces
7. Steps to reproduce
8. Any custom configurations

### 10.2 Support Channels

**Primary support resources:**
- GitHub Issues: https://github.com/stoicswe/Endfield_FineWine/issues
- Documentation: https://github.com/stoicswe/Endfield_FineWine/wiki
- Community: Discord/Reddit (search for Endfield_FineWine)

**When contacting support:**
```bash

# Include this information in your bug report

./scripts/01-capture-failure.sh
cat ~/endfield-debug/*/cxlog.txt | head -100
```yaml

### 10.3 Debugging Checklist

**Before escalating, verify:**
- [ ] CrossOver version is 26.3
- [ ] Rosetta is installed and working
- [ ] Debug logs are captured
- [ ] All required modules are present
- [ ] Bottle configuration is correct
- [ ] Graphics backend is set to DXMT or D3DMetal
- [ ] DirectX 11 is forced via -force-d3d11

---

## Additional Resources

### Quick Reference Commands

**Common operations:**
```bash

# Build patched Wine

./scripts/build-wine.sh all

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Capture failure

./scripts/01-capture-failure.sh
```yaml

### Configuration Files

**Key configuration files:**
- `cxbottle.conf` - Bottle settings
- `d3dx.ini` - Mod configuration
- `user.reg` - Wine registry
- `cxlog.txt` - Debug logs

---

## Conclusion

This troubleshooting documentation provides comprehensive guidance for resolving common issues with Endfield_FineWine. The key to successful troubleshooting is:

1. **Collecting detailed logs** before seeking help
2. **Following the structured diagnostic approach** outlined in each section
3. **Verifying system requirements** before attempting fixes
4. **Documenting all changes** made during troubleshooting

For the most current information and additional support, refer to the official documentation and GitHub repository.
