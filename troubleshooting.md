# Endfield_FineWine Troubleshooting Documentation

## Overview

This comprehensive troubleshooting guide covers **Arknights: Endfield** running on Apple Silicon macOS through **Endfield_FineWine** — a custom-patched CrossOver Wine build. The documentation addresses compatibility issues, runtime problems, and integration challenges specific to this project.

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

### Error: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched CrossOver bundle's signature seal is missing or broken.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If manually edited files inside the patched app, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Error: "Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`"

**Problem:** ACE-CORE driver regression — new driver aborts during `DriverEntry`.

**Solution:**
1. Apply `ace-core/0003` patch (DriverInit return-address fix)
2. Apply `ace-core/0007` patch (lsass.exe stub)
3. Ensure `ace-core/0014` (PsGetContextThread) is applied

### Error: "The launcher opens and then immediately closes when started from the CrossOver app's bottle Start button"

**Problem:** Gryphline launcher's Chromium/QtWebEngine renderer crashes on GUI path.

**Solution:**
1. Use direct wine path: `wine --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`
2. Launch game directly with `scripts/launch-endfield.sh` to bypass launcher

### Error: "DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`"

**Problem:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX\'s `SetVoidPointer`.

**Solution:**
1. Use **TAAU** or **AMD FSR3** with stock DXMT
2. Install DXMT with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) for DLSS support

### Error: "White / blank screen (very common after a game update)"

**Problem:** Game reset renderer to DirectX 12, which fails under CrossOver 26.3.

**Solution:**
1. Run game in DirectX 11 mode with `-force-d3d11`
2. Use launcher\'s **Launch with DirectX 11** option
3. Alternatively, run in Vulkan mode with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`

---

## Diagnostic Steps and Tools

### Basic System Diagnostics

```bash

# Check system resources

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Sample game threads

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### CrossOver-Specific Diagnostics

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Check CrossOver version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check Wine modules

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --debugmsg +module,+loaddll
```bash

### ACE-Specific Diagnostics

```bash

# Check ACE driver status

WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/launch-endfield.sh

# Capture full debug log

CX_LOG=1 scripts/launch-endfield.sh
```text

---

## Installation and Setup Issues

### Issue: "CrossOver.app is version X, expected 26.3"

**Problem:** The swap needs a matching Wine ABI.

**Solution:**
1. Install CrossOver 26.3 specifically from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Ensure exact version match before running swap scripts

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened (over and over)"

**Problem:** Bundle signature issues during initial setup.

**Solution:**
1. Delete the damaged app from Trash
2. Re-run `./scripts/swap-into-crossover.sh`
3. Verify with `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

### Issue: "GRYPHLINK isn't listed in the bottle (CrossOver shows only 'Uninstall GRYPHLINK')"

**Problem:** Launcher shortcuts not registered with CrossOver menus.

**Solution:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

### Issue: "Fresh installs: order matters"

**Problem:** Need to patch CrossOver first, then create bottle and install launcher from patched app.

**Solution:**
1. Run `./scripts/swap-into-crossover.sh` first
2. Create bottle using patched app: `open /Applications/CrossOver_Endfield_Patch.app`
3. Install Gryphline launcher from patched CrossOver, not stock

---

## Runtime and Performance Problems

### Performance Issue: "Freeze with sound still playing on a 16 GB Mac"

**Problem:** Memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

**Solution:**
1. Force-quit `Endfield.exe`
2. Free memory by closing background applications
3. Relaunch with reduced settings:
  - Lower texture quality
  - Disable volumetric fog/cloud
  - Reduce resolution or use render scale

### Performance Issue: "Momentary freezes on 8-core M3"

**Problem:** Pipeline compilation stutter + memory-reclaim stalls.

**Solution:**
1. Cap frame rate: `D3DM_MAX_FPS=60` or in-game 60 FPS
2. Lower render load: 1080p-class resolution or 70-80% render scale
3. Close background apps before launching
4. Monitor with `top -l 1 -o mem -n 10 -stats command,mem`

### Runtime Issue: "Two copies of the game running"

**Problem:** Conflicting processes accessing same files.

**Solution:**
1. Quit both instances
2. Start one instance only
3. Use `scripts/launch-endfield.sh` for consistent launching

### Runtime Issue: "Vulkan mode: logged out with every app closed after teleporting to Snowy Forest"

**Problem:** GPU hang causing macOS to kill WindowServer.

**Solution:**
1. Use patched MoltenVK bundled by the Patcher
2. Play that area in DirectX 11 if using older MoltenVK
3. Ensure `scripts/swap-into-crossover.sh` downloads MoltenVK 1.4.2+

---

## Configuration and Environment Issues

### Configuration Issue: "High Resolution Mode renders a white screen"

**Problem:** High Resolution Mode causes white screen (issue #2).

**Solution:**
1. Leave High Resolution Mode off
2. Use macOS Displays → Default size instead of "More Space"
3. Keep High Resolution Mode off in CrossOver bottle settings

### Configuration Issue: "DXMT: no DLSS support on stock build"

**Problem:** CrossOver 26.3's DXMT 0.80 lacks NGX resource-parameter fix.

**Solution:**
1. Use TAAU or AMD FSR3 with stock DXMT
2. Install DXMT with fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) for DLSS
3. Enable DLSS in bottle settings: `DXMT_ENABLE_NVEXT=1`

### Configuration Issue: "GPTK4 not working on macOS 26"

**Problem:** GPTK4 requires macOS 27 (beta).

**Solution:**
1. Stay on bundled D3DMetal 3.0 on macOS 26
2. Install GPTK4 only on macOS 27+
3. Use `GPTK_DIR` environment variable to point to GPTK DMG

### Configuration Issue: "ACE 'driver error 13' comes back"

**Problem:** Patched ntdll.so/ntoskrnl.exe not loading.

**Solution:**
1. Verify swap paths are correct
2. Ensure patched app is launched (not stock CrossOver)
3. Check logs for `err:ntoskrnl:KeBugCheckEx` messages

---

## Debugging Procedures

### Step-by-Step Debugging Process

1. **Capture Initial State**
   ```bash

# Record system state before testing

   scripts/01-capture-failure.sh
```bash

2. **Reproduce the Issue**
   ```bash

# Use launch script with debug flags

   DEBUG=light scripts/launch-endfield.sh
```bash

3. **Collect Comprehensive Logs**
   ```bash

# Full CrossOver log

   CX_LOG=1 scripts/launch-endfield.sh
   
# Wine-specific debugging

   WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh scripts/launch-endfield.sh
```bash

4. **Analyze Logs**
   ```bash

# Search for specific error patterns

   grep -i "error\|fail\|crash\|bugcheck" ~/endfield-debug/*/cxlog.txt
```bash

5. **Isolate Variables**
   ```bash

# Test one variable at a time

   MSYNC=0 BACKEND=d3dmetal ./scripts/create-bottle.sh
   MSYNC=1 BACKEND=dxmt ./scripts/create-bottle.sh
```bash

### Debugging Tools and Commands

#### Wine Debugging

```bash

# Module loading order

WINEDEBUG=+loaddll scripts/launch-endfield.sh

# Exception handling

WINEDEBUG=+seh scripts/launch-endfield.sh

# Ntoskrnl-specific debugging

WINEDEBUG=+ntoskrnl scripts/launch-endfield.sh
```bash

#### System Monitoring

```bash

# Real-time system monitoring

watch -n 1 'top -l 1 -o cpu | head -20'

# Memory pressure monitoring

watch -n 1 'memory_pressure | tail -1'

# GPU utilization

watch -n 1 'ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization %"'
```bash

#### Log Analysis Scripts

```bash

# Extract error patterns

grep -E "error|fail|crash|bugcheck|exception" ~/endfield-debug/*/cxlog.txt | head -50

# Find specific module loads

grep "module.*EndfieldBase" ~/endfield-debug/*/cxlog.txt

# Check ACE driver status

grep -i "ACE\|ace" ~/endfield-debug/*/cxlog.txt
```text

---

## Log Analysis Guidance

### Understanding CrossOver Logs

#### Log Structure

```bash
[timestamp] [process] [module] [level] message
```bash

#### Key Log Patterns

**ACE-Related Patterns:**
```bash

# ACE driver loading

err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0
```bash

**Graphics Backend Patterns:**
```bash

# D3DMetal backend

using d3dmetal as the graphics backend

# DXMT backend

using dxmt as the graphics backend

# Vulkan backend

using vulkan as the graphics backend
```bash

**Rosetta-Specific Patterns:**
```bash

# Multi-byte NOP faults

err:ntdll:illegal instruction at 0x... (0F 1F)
```bash

### Log Analysis Workflow

1. **Identify Error Type**
  - Kernel errors (`ntoskrnl`)
  - Module loading (`module`)
  - Exception handling (`seh`)
  - Graphics backend (`process`)

2. **Correlate Timestamps**
   ```bash

# Find related events within 5 seconds

   awk '$1 ~ /[^0-9]*[0-9]{2}:[0-9]{2}:[0-9]{2}/ {print $0}' log.txt
```bash

3. **Check for Patterns**
   ```bash

# Look for repeated failures

   grep -c "KeBugCheckEx" ~/endfield-debug/*/cxlog.txt
```bash

4. **Compare with Known Issues**
  - CrossOver 26.3 DXMT NGX bug
  - ACE-CORE regression (0x65636157)
  - Rosetta NOP handling

---

## System Requirements Troubleshooting

### Issue: "MacBook Air is OFF-LIMITS"

**Problem:** MacBook Airs have no active cooling fans.

**Solution:**
1. Use **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini)
2. Expect ~90°C thermals on M4 Pro
3. Performance is CPU + RAM bound, not GPU

### Issue: "16 GB Mac experiencing memory-pressure freeze"

**Problem:** Unified memory pressure with 5-6 GB GPU allocations.

**Solution:**
1. **Quit background apps** before launching
2. Use **DXMT backend** (uses ~8-12 GB vs D3DMetal's ~16 GB)
3. Lower in-game settings:
  - Texture Quality: Medium or lower
  - Volumetric Fog/Cloud: Off or Very Low
  - Resolution: 1080p-class or 70-80% render scale

### Issue: "Performance is CPU + RAM bound, not GPU"

**Problem:** Rosetta 2 JIT overhead + Unity IL2CPP main thread bottleneck.

**Solution:**
1. Close browsers, Discord, and other heavy apps
2. Use `-force-d3d11` launch flag
3. Monitor with `ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"`

---

## Integration and Compatibility Issues

### Integration Issue: "Mods not loading with EFMI"

**Problem:** XXMI/EFMI mod loader not working.

**Solution:**
1. Apply mod-chain support patches (`scripts/swap-into-crossover.sh` with `MOD_CHAIN=1`)
2. Uncomment `[System] proxy_d3d11` in `d3dx.ini`
3. Set correct backend target in `[System]` section

### Compatibility Issue: "Wine 11.6 heuristic backport needed"

**Problem:** Wine 11.6's `prefer_native_heuristics` helps mod loading.

**Solution:**
1. Backport Wine 11.6 heuristic to `ntdll.so`
2. Add `is_privileged_instr()` check in `segv_handler`
3. Test with `WINEDEBUG=+loaddll` to see if mod DLL wins

### Compatibility Issue: "CrossOver 27 vs 26.3 differences"

**Problem:** CrossOver 27 drops 32-bit bottles and changes Wine base.

**Solution:**
1. Stick to CrossOver 26.3 for now
2. Use `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` to avoid GPTK4
3. Monitor CodeWeavers release notes for arm64 support

---

## Escalation and Support Contact Information

### When to Escalate

Escalate issues when:

1. **ACE driver errors persist** after applying all patches
2. **Graphics rendering fails** despite correct backend configuration
3. **System resources are exhausted** despite optimization attempts
4. **CrossOver version incompatibilities** prevent patching

### Information to Collect

For support requests, include:

```bash

# System information

uname -a
sw_vers
sysctl hw.model hw.ncpu hw.memorysize

# CrossOver information

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion

# Game information

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/user.reg | grep -i "version\|build"

# Debug logs

ls -la ~/endfield-debug/
grep -l "error\|fail\|crash" ~/endfield-debug/*/cxlog.txt
```text

### Support Channels

1. **GitHub Issues**: [Endfield_FineWine Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
2. **Discord**: Official Discord server (if available)
3. **Reddit**: r/macgaming or r/Endfield subreddit
4. **CodeWeavers Support**: For CrossOver-specific issues

### Bug Report Template

```markdown

## Bug Report

### System Information

- macOS version: [version]
- CrossOver version: [version]
- Wine version: [version]
- Hardware: [M-series chip, GB RAM]
- Rosetta 2 status: [enabled]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Step 3]

### Expected Behavior

[Game should launch
