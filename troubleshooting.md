# Endfield_FineWine Troubleshooting Documentation

## Overview

This comprehensive troubleshooting guide covers common issues, diagnostic procedures, and solutions for running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. The documentation is organized by problem category with step-by-step solutions.

---

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [Anti-Cheat & Launch Failures](#anti-cheat--launch-failures)
3. [Graphics & Rendering Problems](#graphics--rendering-problems)
4. [Modding & Injection Issues](#modding--injection-issues)
5. [Performance & System Resource Problems](#performance--system-resource-problems)
6. [Configuration & Environment Issues](#configuration--environment-issues)
7. [Debugging Procedures](#debugging-procedures)
8. [Log Analysis Guide](#log-analysis-guide)
9. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
10. [Integration & Compatibility Issues](#integration--compatibility-issues)
11. [Escalation & Support](#escalation--support)

---

## Setup & Deployment Issues

### "CrossOver.app is version X, expected 26.3"

**Problem:** The swap requires a matching Wine ABI. CrossOver 26.3 is mandatory.

**Solution:**
```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# If not 26.3, download and install CrossOver 26.3 from codeweavers.com

```text

**Diagnostic Steps:**
1. Verify CrossOver version matches requirements
2. Ensure Rosetta 2 is installed (`softwareupdate --install-rosetta --agree-to-license`)
3. Check that the patched app is being used, not the stock CrossOver

---

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If manually edited files, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Diagnostic Steps:**
1. Check bundle signature with `codesign --verify --deep --strict`
2. Look for quarantine attributes with `xattr -l`
3. Verify the bundle identifier matches expected value

---

### Bottle Creation Issues

**Problem:** Bottle created in stock CrossOver instead of patched app.

**Solution:**
1. Quit both CrossOver apps
2. Delete existing stubs under `~/Applications/CrossOver/…`
3. Recreate bottle from `CrossOver_Endfield_Patch.app`

**Diagnostic Steps:**
1. Check `~/Applications/CrossOver/` for existing stubs
2. Verify bottle creation source
3. Ensure patched app is running when creating bottles

---

## Anti-Cheat & Launch Failures

### ACE "Driver Error 13" Recurrence

**Problem:** ACE driver fails to load with error 13.

**Solution:**
1. Verify the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are loaded
2. Ensure you're launching from the patched app, not stock CrossOver
3. Check that the bottle is configured correctly

**Diagnostic Steps:**
```bash

# Check loaded modules

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all

# Look for ACE-related errors in logs

grep -i "ace\|driver error 13" ~/Library/Logs/CrossOver/*.log
```bash

---

### "Game stopped launching after a late-2026 update"

**Problem:** Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Solution:** Apply the `ace-core/0001–0014` patches. The game now launches and is playable.

**Diagnostic Steps:**
1. Capture failure log with `scripts/01-capture-failure.sh`
2. Look for `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` in logs
3. Check for `ACE-CORE*.sys` driver loading attempts

---

### ACE-CORE Regression (Oct 2026)

**Problem:** New `ACE-CORE*.sys` driver bugchecks with `0x65636157` ("Wace").

**Solution:** Apply the downstream fix from `mary-ext/crossover-wine-endfield`:
1. Port `dwproton/0004` (DriverInit return-address kernel bits)
2. Port `macos/0007` (lsass.exe stub)
3. Port MDL implementations (`upstream/0037–0042`)

**Diagnostic Steps:**
1. Look for `KeBugCheckEx 65636157` in logs
2. Check for `ACE-CORE*.sys` loading attempts
3. Verify `lsass.exe` is running in the bottle

---

## Graphics & Rendering Problems

### White/Blank Screen After Game Update

**Problem:** Game reset renderer to DirectX 12, which fails under CrossOver 26.3.

**Solution:** Run the game in DirectX 11:
1. Use the Gryphline launcher's **Launch with DirectX 11** option
2. Or launch with `-force-d3d11` flag
3. Or use Vulkan renderer with patched MoltenVK

**Diagnostic Steps:**
1. Check renderer selection in game settings
2. Look for `Cannot load DXIL conversion library` errors
3. Verify graphics backend settings in bottle

---

### Vulkan Mode Issues

**Problem 1:** Black screen after teleporting to Snowy Forest (GPU hang).

**Solution:** Use patched MoltenVK bundled by the Patcher. With older/stock MoltenVK, play that area in DirectX 11.

**Problem 2:** Stale Vulkan pipeline cache causing rendering issues.

**Solution:**
```bash

# Delete pipeline cache to force rebuild

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

**Diagnostic Steps:**
1. Check for `VkShaderModule ... 'sampler' attribute parameter is out of bounds` logs
2. Look for `Device Utilization %` in `ioreg` output
3. Check `Player.log` for Vulkan-specific errors

---

### DLSS Configuration Issues

**Problem:** DLSS turns scene black with `NGX: missing evaluation parameter Color`.

**Solution:** Use TAAU or AMD FSR3 with CrossOver 26.3's bundled DXMT 0.80. For DLSS with the NGX fix, use a DXMT build containing the fix from 3Shain/dxmt#235.

**Diagnostic Steps:**
1. Check for `NGX: missing evaluation parameter Color` in logs
2. Verify DXMT version and configuration
3. Check graphics backend settings

---

## Modding & Injection Issues

### XXMI/EFMI Mod Loading Failures

**Problem:** XXMI launcher crashes immediately or mods don't load.

**Solution:** Use the direct wine path instead of GUI launcher:
```bash

# Install/update game via direct wine path

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Launch game directly (skip launcher)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Diagnostic Steps:**
1. Check for `d3d11.dll is missing expected entry point` error
2. Look for `Proxy loading active, Forcing load_library_redirect=0` in `EFMI/d3d11_log.txt`
3. Verify mod chain configuration in `d3dx.ini`

---

### Module-Name Collision

**Problem:** `d3d11.dll` collision between Wine builtin and mod loader.

**Solution:** Use `[System] proxy_d3d11` chain option in `d3dx.ini` to point to CrossOver's backend `d3d11.dll`.

**Diagnostic Steps:**
1. Check `WINEDEBUG=+loaddll` for duplicate `d3d11.dll` loads
2. Look for `original_d3d11.dll` sentinel in logs
3. Verify `proxy_d3d11` setting in `d3dx.ini`

---

## Performance & System Resource Problems

### Memory-Pressure Freezes

**Problem:** Game freezes while sound plays on 16 GB Macs.

**Solution:**
1. Force-quit `Endfield.exe` (progress saved server-side)
2. Free memory by quitting background applications
3. Consider running with lower graphics settings

**Diagnostic Steps:**
```bash

# Check system state during freeze

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

### Performance on 16 GB Macs

**Problem:** Endfield runs but memory is the limit, not GPU.

**Solution:** Optimize settings for 16 GB Macs:
- Lower texture quality first
- Reduce volumetric fog/cloud settings
- Use 1080p resolution or 70-80% render scale
- Close background applications before launching

**Diagnostic Steps:**
1. Monitor `Endfield.exe` memory usage with `top`
2. Check GPU memory usage with `ioreg`
3. Look for swap usage with `sysctl vm.swapusage`

---

## Configuration & Environment Issues

### Graphics Backend Selection

**Problem:** Wrong graphics backend selected for optimal performance.

**Solution:** Choose based on your hardware and preferences:
- **DXMT + `-force-d3d11`**: Best performance, lower RAM usage (~8-12 GB)
- **D3DMetal**: Works but slower, higher RAM usage (~16 GB)
- **Vulkan**: Smooth frame pacing, half GPU memory usage

**Diagnostic Steps:**
1. Check bottle settings: `CrossOver → Arknights Endfield → Advanced → Graphics`
2. Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf`
3. Test different backends systematically

---

### GPTK4 Integration

**Problem:** GPTK4 not properly integrated with patched CrossOver.

**Solution:** Use the scripted approach:
```bash

# Mount GPTK DMG and apply to patched copy

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Diagnostic Steps:**
1. Verify GPTK4 libraries are in place
2. Check for `D3DMetal.framework` and `libd3dshared.dylib`
3. Test graphics performance after integration

---

## Debugging Procedures

### Debug Logging Setup

**Problem:** Insufficient information when debugging issues.

**Solution:** Use appropriate debug logging levels:
```bash

# Lightweight: Wine errors only

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Wine-specific debugging

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

**Diagnostic Steps:**
1. Set appropriate debug level
2. Capture logs to `~/endfield-debug/<timestamp>/`
3. Look for specific error patterns in logs

---

### Instrumented Wine Syscalls

**Problem:** Need to debug specific Wine behavior.

**Solution:** Use custom instrumentation for specific syscalls:
```bash

# Example: Instrument NtCreateSection for debugging

# Add to ntoskrnl.c and rebuild

```javascript

**Diagnostic Steps:**
1. Add instrumentation to specific Wine functions
2. Rebuild and redeploy patched modules
3. Analyze instrumented output

---

## Log Analysis Guide

### CrossOver Log Format

**Problem:** Difficulty parsing CrossOver logs.

**Solution:** Understand log format and key patterns:
```bash

# CrossOver log structure

timestamp|pid|thread|component|level|message

# Key components to watch

+process      - Process creation
+module       - Module loading
+seh          - Structured exception handling
+loaddll      - DLL loading
+ntoskrnl     - NT kernel calls
+virtual      - Memory management
```text

**Diagnostic Steps:**
1. Parse logs for error patterns
2. Correlate timestamps across components
3. Identify root cause from stack traces

---

### ACE Log Analysis

**Problem:** Difficulty analyzing ACE-related logs.

**Solution:** Look for specific patterns:
```bash

# ACE-related log patterns

grep -i "ace\|ACE-" ~/Library/Logs/CrossOver/*.log

# Driver loading

grep -i "driver.*load\|ACE.*sys" ~/Library/Logs/CrossOver/*.log

# Bug checks

grep -i "KeBugCheckEx" ~/Library/Logs/CrossOver/*.log
```text

**Diagnostic Steps:**
1. Filter logs for ACE-related entries
2. Look for driver loading/unloading patterns
3. Analyze bug check codes and contexts

---

## System Requirements Troubleshooting

### Rosetta 2 Issues

**Problem:** Rosetta 2 not properly installed or configured.

**Solution:**
```bash

# Install Rosetta

softwareupdate --install-rosetta --agree-to-license

# Verify installation

sysctl sysctl.proc_translated
```text

**Diagnostic Steps:**
1. Check Rosetta installation status
2. Verify x86_64 binaries run correctly
3. Check for Rosetta-specific error messages

---

### Memory Constraints

**Problem:** Insufficient memory for optimal performance.

**Solution:**
1. Close background applications
2. Reduce in-game graphics settings
3. Use lower resolution settings
4. Monitor memory usage during gameplay

**Diagnostic Steps:**
```bash

# Monitor memory usage

top -l 1 -o mem -n 10 -stats command,mem

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1
```text

---

## Integration & Compatibility Issues

### CrossOver Version Compatibility

**Problem:** Incompatible CrossOver versions.

**Solution:** Ensure all components match:
- CrossOver version: 26.3
- Wine version: 11.0
- Rosetta 2: installed
- GPTK4: optional, macOS 27+ required

**Diagnostic Steps:**
1. Verify all component versions
2. Check for version mismatches
3. Ensure compatibility matrix is followed

---

### Graphics Driver Compatibility

**Problem:** Graphics driver compatibility issues.

**Solution:** Test different graphics configurations:
- Try different backends (DXMT, D3DMetal, DXVK)
- Test with and without GPTK4
- Verify MoltenVK version compatibility

**Diagnostic Steps:**
1. Test different graphics backends
2. Check for driver version conflicts
3. Verify compatibility with macOS version

---

## Escalation & Support

### When to Escalate

**Contact support if:**
1. You cannot resolve a specific error after trying documented solutions
2. You encounter new error messages not covered in this guide
3. Performance issues persist after optimization attempts
4. Integration problems with third-party tools

### Information to Provide

When reporting issues, include:
1. macOS version and build number
2. CrossOver version and Wine version
3. Endfield version
4. Complete error messages and logs
5. Steps to reproduce the issue
6. Any custom configurations or modifications

### Support Resources

- **GitHub Issues:** Report bugs and feature requests
- **Community Forums:** Get help from other users
- **CodeWeavers Support:** For CrossOver-specific issues
- **Apple Developer Support:** For macOS compatibility issues

---

## Quick Reference Commands

### Common Commands

```bash

# Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Verify patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Capture debug logs

DEBUG=light ./scripts/launch-endfield.sh

# Check loaded modules

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all

# Delete Vulkan cache

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```bash

### Troubleshooting Checklist

- [ ] Verify CrossOver version matches requirements
- [ ] Check bundle signature and quarantine status
- [ ] Verify bottle creation source
- [ ] Check graphics backend settings
- [ ] Monitor system resources during gameplay
- [ ] Review debug logs for error patterns
- [ ] Test different graphics configurations
- [ ] Close background applications
- [ ] Verify all components are properly integrated
- [ ] Document steps to reproduce any issues

---

This comprehensive troubleshooting guide should help you resolve most issues encountered when running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. Remember to capture detailed logs when troubleshooting, and don't hesitate to seek help from the community or support channels when needed.
