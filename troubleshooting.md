# Endfield_FineWine — Comprehensive Troubleshooting Guide

This guide covers common issues, diagnostic procedures, and solutions for running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine. Each section follows a clear **Problem → Diagnosis → Solution** structure.

---

## Table of Contents

1. [Common Error Messages and Solutions](#1-common-error-messages-and-solutions)
2. [Diagnostic Steps and Tools](#2-diagnostic-steps-and-tools)
3. [Installation and Setup Issues](#3-installation-and-setup-issues)
4. [Runtime and Performance Problems](#4-runtime-and-performance-problems)
5. [Configuration and Environment Issues](#5-configuration-and-environment-issues)
6. [Debugging Procedures](#6-debugging-procedures)
7. [Log Analysis Guidance](#7-log-analysis-guidance)
8. [System Requirements Troubleshooting](#8-system-requirements-troubleshooting)
9. [Integration and Compatibility Issues](#9-integration-and-compatibility-issues)
10. [Escalation and Support Contact Information](#10-escalation-and-support-contact-information)

---

## 1. Common Error Messages and Solutions

### 1.1 "CrossOver.app is version X, expected 26.3"

**Problem:** The patcher or swap script refuses to proceed because your CrossOver version doesn't match.

**Diagnosis:**
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```bash

**Solution:** Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match the build's Wine 11.0 ABI.

---

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** macOS reports the patched bundle as damaged, and binaries are killed with exit code 137.

**Diagnosis:** The bundle's code signature seal is missing or broken.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run the swap script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files inside the patched app manually, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Reference:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 1.3 ACE "driver error 13"

**Problem:** The ACE anti-cheat fails with a driver error during initialization.

**Diagnosis:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly.

**Solution:**
1. Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
2. Check the swap paths in `scripts/swap-into-crossover.sh`
3. Ensure the three patched modules are in place:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

---

### 1.4 "d3d11.dll is missing expected entry point"

**Problem:** Mod injection (XXMI/EFMI) fails with this error.

**Diagnosis:** Wine is serving its builtin `d3d11.dll` instead of the mod's native DLL — a module-name collision.

**Solution:**
1. Set DLL overrides: `d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b`
2. Delete `nvapi64.dll` from the EFMI folder
3. If using CrossOver 26.3, consider backporting the Wine 11.6 heuristic (see [02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md))

**Reference:** XXMI issue [#51](https://github.com/SpectrumQT/XXMI-Launcher/issues/51)

---

### 1.5 "Cannot load DXIL conversion library"

**Problem:** White screen when the game runs in DirectX 12 mode.

**Diagnosis:** `vkd3d` cannot compile the game's DXIL/SM6 shaders.

**Solution:** Force DirectX 11 mode:
- Use the launcher's **Launch with DirectX 11** dropdown, or
- Launch with `-force-d3d11` flag

**Reference:** [graphics-performance.md → Run Endfield in DirectX 11](graphics-performance.md#️-run-endfield-in-directx-11-or-experimentally-vulkan)

---

### 1.6 "An exception occurred when the game security component was running" (1-1812-1020)

**Problem:** ACE Center dialog appears and the game exits.

**Diagnosis:** The new `ACE-CORE*.sys` driver has a timed watchdog that bugchecks after ~1 second.

**Solution:** This is currently a **cosmetic** issue — the user-mode ACE path keeps the game playable. The kernel component is non-functional but gameplay continues. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for the full analysis.

---

## 2. Diagnostic Steps and Tools

### 2.1 Essential Diagnostic Commands

```bash

# Check CrossOver/Wine version

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check macOS version and hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check GPU utilization and memory

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Sample call stacks (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### 2.2 Log Capture Methods

**Method 1: Using the capture script (recommended)**
```bash
DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh         # Full CrossOver log
```bash

**Method 2: Direct wine invocation with debug channels**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+ntoskrnl,+module,+loaddll,+seh,+process" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Method 3: OS-level tracing**
```bash

# File system activity

sudo fs_usage -f filesys

# Network activity

sudo fs_usage -f network

# Process monitoring

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield"'
```bash

### 2.3 Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| Patched app signature | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | "patched app verifies" |
| Bundle seal | `spctl -a -vv /Applications/CrossOver_Endfield_Patch.app` | accepted |
| Module swap | `shasum` the three patched modules against build output | Match |
| rpath injection | `otool -l ntdll.so \| grep -A2 LC_RPATH` | Contains `@loader_path/../../../lib64` |
| Backend selection | Check `cxbottle.conf` | `CX_GRAPHICS_BACKEND` set correctly |

---

## 3. Installation and Setup Issues

### 3.1 Build Dependencies Missing

**Problem:** Build fails due to missing tools.

**Required dependencies:**
```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (https://brew.sh)

# Install build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

**Common issue:** macOS ships bison 2.3, but Wine needs ≥3.0:
```bash
brew install bison

# Ensure Homebrew's bison is first on PATH

echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
```bash

### 3.2 Build Fails with "Your bison version is too old"

**Problem:** Configure dies after a multi-hour build.

**Solution:**
```bash
which bison  # Must NOT be /usr/bin/bison
brew install bison
export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

### 3.3 "Operation not permitted" when modifying the app

**Problem:** macOS App Management protects the bundle.

**Solution:** Use the scripted path (`swap-into-crossover.sh`), which builds a fresh copy in `$TMPDIR` and moves it into place.

### 3.4 Bottle Creation Fails

**Problem:** `create-bottle.sh` fails to create the bottle.

**Solution:**
```bash

# Try with MSync disabled

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Or manually create the bottle:

# CrossOver → New Bottle → Windows 11 64-bit → Name: "Arknights Endfield"

# Then set Graphics → D3DMetal, DLSS → on, MSync → on

```bash

### 3.5 Gryphline Launcher Not Found in Bottle

**Problem:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher.

**Solution:** Re-register the launcher shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## 4. Runtime and Performance Problems

### 4.1 White/Blank Screen

**Problem:** Game launches but shows a white or blank screen.

**Diagnosis:** The game is running in Vulkan or DirectX 12 mode, which doesn't render properly under CrossOver 26.3.

**Solution:** Force DirectX 11:
- Use the launcher's **Launch with DirectX 11** dropdown, or
- Launch with `-force-d3d11` flag via `scripts/launch-endfield.sh`

**Note:** A game update can reset the renderer back to Vulkan/DX12 — re-select DirectX 11.

### 4.2 Black Screen with DLSS Enabled

**Problem:** Enabling DLSS in-game causes a black screen.

**Diagnosis:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug.

**Solution:** Use **TAAU** or **AMD FSR3** instead of DLSS with stock DXMT. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

### 4.3 Vulkan Mode: Black Screen After FPS/V-Sync Change

**Problem:** Screen goes black after changing FPS or V-Sync in Vulkan mode.

**Diagnosis:** CrossOver's MoltenVK doesn't survive swapchain recreation.

**Solution:**
1. Kill the game process:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
     CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Install MoltenVK 1.4.2 or the patched version (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer))
3. Or play in DirectX 11 mode

### 4.4 Vulkan Mode: Logout After Teleporting to Snowy Forest

**Problem:** macOS kills WindowServer, logging you out.

**Diagnosis:** GPU hang in MoltenVK.

**Solution:** Use the patched MoltenVK (see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)) or play that area in DirectX 11.

### 4.5 Memory-Pressure Freeze (16 GB Macs)

**Problem:** Game freezes with sound still playing on a 16 GB Mac.

**Diagnosis:** The memory-pressure freeze — unified memory means GPU VRAM (5–6 GB) competes with the OS and game for the same RAM pool.

**Solution:**
1. Force-quit `Endfield.exe` (progress is saved server-side)
2. Free memory by quitting background apps
3. Relaunch with optimized settings (see [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md))

**Warning signs:** Swap climbing past ~6 GB with free memory near zero.

### 4.6 Performance is CPU/RAM Bound, Not GPU

**Problem:** Low FPS despite high-end GPU.

**Diagnosis:** Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:
1. Rosetta 2 JIT overhead — every x86_64 instruction block is translated to ARM64
2. Unity IL2CPP single-threaded render dispatch — the game's main thread is extremely hot
3. Unified memory pressure — 5–6 GB GPU VRAM competes directly with system RAM

**Solution:**
- Close browsers, Discord, and other heavy background apps
- Use `-force-d3d11` launch flag
- Set in-game resolution to 1080p or use 70–80% render scale
- Enable MSync in CrossOver bottle settings

---

## 5. Configuration and Environment Issues

### 5.1 High Resolution Mode Causes White Screen

**Problem:** Enabling High Resolution Mode in CrossOver settings causes a white screen.

**Solution:** Leave High Resolution Mode **off**. See [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

### 5.2 Graphics Backend Not Applying

**Problem:** Changing the graphics backend in CrossOver settings doesn't take effect.

**Diagnosis:** The `cxcompatdb.so` library fails to load due to missing rpath.

**Solution:** Ensure `ntdll.so` has the correct rpath:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

**Verification:** Check the log for `set_graphics_backend using d3dmetal as the graphics backend`.

### 5.3 Bottle Backend Configuration

**Problem:** Need to verify or change the bottle's graphics backend.

**Solution:** Edit `cxbottle.conf` in the bottle directory:
```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```text

Set these keys:
```text
"CX_GRAPHICS_BACKEND" = "dxmt"           # or "d3dmetal", "dxvk", "wined3d"
"DXMT_ENABLE_NVEXT" = "1"                # Enable DLSS via MetalFX (DXMT)
"D3DM_ENABLE_METALFX" = "1"              # Enable DLSS via MetalFX (D3DMetal)
"WINEMSYNC" = "1"                        # Enable MSync
```text

### 5.4 Two Copies of the Game Running

**Problem:** Two instances of Endfield are running simultaneously.

**Solution:** Quit both instances and start only one. They fight over the same files
