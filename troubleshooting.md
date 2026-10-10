# Endfield_FineWine Troubleshooting Documentation

## Overview

This document provides comprehensive troubleshooting guidance for running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine build. It covers common errors, diagnostic steps, installation issues, runtime problems, and debugging procedures.

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [Graphics & Rendering Problems](#graphics--rendering-problems)
3. [Anti-Cheat & Launch Failures](#anti-cheat--launch-failures)
4. [Performance & Memory Issues](#performance--memory-issues)
5. [Configuration & Environment Issues](#configuration--environment-issues)
6. [Debug Logging & Analysis](#debug-logging--analysis)
7. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
8. [Integration & Compatibility Issues](#integration--compatibility-issues)
9. [Escalation & Support](#escalation--support)

---

## Setup & Deployment Issues

### CrossOver Version Mismatch

**Problem:** "CrossOver.app is version X, expected 26.3"
- **Solution:** Install CrossOver 26.3 specifically. The patched Wine modules must match the build's Wine 11.0 ABI.
- **Reference:** [installation.md](installation.md#requirements) specifies CrossOver 26.3 is required.

### Patched CrossOver Bundle Damaged

**Problem:** "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly) / binaries killed with exit 137
- **Root Cause:** The patched bundle's signature seal is missing or broken. macOS protects bundles with broken seals.
- **Solution:**
  1. Click **Cancel** (not *Move to Trash*) when the error appears
  2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle
  3. If you edited files inside the patched app by hand, re-seal it manually:
     ```bash
     codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
- **Reference:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### Two Copies of Game Running

**Problem:** Two copies of the game running simultaneously (e.g., direct `launch-endfield.sh` start plus one from the launcher)
- **Symptom:** "The process cannot access the file…" in `Player.log`
- **Solution:** Quit both instances and start only one.

### Code-Signing & Quarantine Issues

**Problem:** Bundle gets flagged as "damaged" on every launch
- **Root Cause:** macOS quarantine attributes or broken code signature
- **Solution:**
  ```bash
  xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
  xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
  codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash
- **Reference:** [installation.md](installation.md#debug-logging) and [05-swapping-into-crossover.md](05-swapping-into-crossover.md)

---

## Graphics & Rendering Problems

### White/Blank Screen After Game Update

**Problem:** White/blank screen very common after a game update
- **Root Cause:** Game shipped an update that reset its renderer to Vulkan or DirectX 12, neither of which works well under CrossOver 26.3
- **Solution:**
  - Run the game in **DirectX 11** mode
  - Use the Gryphline launcher's **Launch with DirectX 11** dropdown next to the Start button
  - Or launch `Endfield.exe` with `-force-d3d11` flag
  - **Do NOT** try to fix by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` init (Windows error **1114**)

### Vulkan Mode Black Screen After FPS/V-Sync Change

**Problem:** Screen goes black after changing FPS or V-Sync in Vulkan mode
- **Root Cause:** CrossOver's bundled MoltenVK doesn't survive the game recreating its swapchain
- **Solution:**
  1. Force-close the game:
     ```bash
     CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
     WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
  2. Install MoltenVK 1.4.2 or the patched version, or play in DirectX 11 mode
  - **Reference:** [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)

### Vulkan Mode: Stretched Polygons After MoltenVK Update

**Problem:** Bushes/grass render as odd, stretched polygons after updating patched MoltenVK
- **Root Cause:** Game's Vulkan pipeline cache is stale (compiled under previous module build)
- **Solution:**
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
  Delete the cache and let the game rebuild it on next launch.
- **Note:** This project deliberately does NOT delete the cache automatically.

### Vulkan Mode: Pipeline Compilation Failures

**Problem:** "VkShaderModule ... 'sampler' attribute parameter is out of bounds: must be between 0 and 15"
- **Root Cause:** MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers disabled), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit
- **Solution:**
  - These are usually unused material permutations
  - If a visible object is missing or black, this is the cause
  - Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture
  - **DirectX 11 mode is not affected**

### NVIDIA DLSS Causes Black Screen

**Problem:** Enabling NVIDIA DLSS in graphics settings causes complete black screen
- **Root Cause:** DLSS requires actual NVIDIA hardware tensor cores; the MetalFX "spoof" is not available through DXMT code path
- **Solution:**
  - **Do NOT** enable NVIDIA DLSS in in-game settings
  - Use **TAAU** or **AMD FSR3** for upscaling instead
  - **Reference:** [graphics-performance.md](graphics-performance.md#⚠️-critical-nvidia-dlss-causes-black-screen)

### High Resolution Mode White Screen

**Problem:** High Resolution Mode (bottle's Advanced Settings) renders a white screen
- **Solution:** Leave High Resolution Mode **off** (known issue, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### Black Screen on Later Launches

**Problem:** Black screen on later launches after initial success
- **Solution:**
  1. Delete the game's registry data via CrossOver → *Run Command* → `regedit`
  2. Remove `HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` (settings and login cache)
  3. Log in again to reset in-game settings
- **Reference:** [troubleshooting.md](troubleshooting.md#black-screen-on-later-launches)

---

## Anti-Cheat & Launch Failures

### ACE "Driver Error 13"

**Problem:** ACE "driver error 13" comes back
- **Root Cause:** Patched `ntdll.so`/`ntoskrnl.exe` aren't loading
- **Solution:**
  1. Verify the swap paths are correct
  2. Ensure you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
  3. Check that the three patched modules are properly deployed:
    - `lib/wine/x86_64-unix/ntdll.so` (Rosetta signal fixes + QPC timing)
    - `lib/wine/x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
    - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 ntoskrnl backports)

### ACE Blocks DLL Injection

**Problem:** EFMI mod injection fails due to ACE detection
- **Root Cause:** ACE detects foreign DLLs and blocks injection
- **Solution:**
  1. Ensure the game is running in DirectX 11 mode (`-force-d3d11`)
  2. Use TAAU or AMD FSR3 for upscaling (not NVIDIA DLSS)
  3. For mod loading issues, refer to [mod-injection research](mod-injection/README.md)

### Start from CrossOver Window, Not Stub

**Problem:** "Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`"
- **Root Cause:** Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged
- **Solution:** Always start Endfield from the CrossOver_Endfield_Patch.app bottle interface

---

## Performance & Memory Issues

### Memory-Pressure Freeze

**Problem:** Freeze with sound still playing on a 16 GB Mac
- **Root Cause:** Memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)
- **Solution:**
  1. Force-quit `Endfield.exe` (progress is saved server-side)
  2. Free memory
  3. Relaunch the game
  4. **Early warning:** swap climbing past ~6 GB with free memory near zero

### Thermal Throttling on MacBook Air

**Problem:** MacBook Air is OFF-LIMITS (no active cooling)
- **Root Cause:** Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling
- **Solution:**
  - Only use **actively cooled Macs** (MacBook Pro, Mac Studio, Mac mini)
  - Expect ~90 °C thermals under sustained play
  - **MacBook Air will thermal-throttle into heavy stuttering, freezes, and stalls very quickly**

### High FPS Cap Issues

**Problem:** Game reports "Device Load: Hardware overloaded" warning
- **Root Cause:** Game judging the spoofed NVIDIA adapter and Rosetta-bound main thread
- **Solution:** This warning can be ignored when using the patched build; performance is CPU and RAM bound, not GPU

### 16 GB Mac Performance Limitations

**Problem:** Game runs but with memory constraints on 16 GB Macs
- **Root Cause:** Unified memory means game's 5-6 GB GPU allocations share the same pool as OS and other apps
- **Solution:**
  - Quit other apps before playing (browsers, Discord, Creative Cloud, AI assistants)
  - Use `-force-d3d11` with GPTK4 for ~50% RAM reduction
  - Lower Texture Quality first if large areas hitch or freeze
  - See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements

---

## Configuration & Environment Issues

### Two Graphics Backends

**Problem:** Confusion between D3DMetal, DXMT, and DXVK backends
- **Solution:**
  - **Recommended:** `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` with GPTK4
  - **D3DMetal:** Works but noticeably lower FPS than DXMT path
  - **DXVK:** Extra hop (DX→Vulkan→MoltenVK), no DLSS, shader compilation stutters
  - **Reference:** [graphics-performance.md](graphics-performance.md#pick-the-graphics-backend)

### GPTK4 Installation

**Problem:** Need to install Apple Game Porting Toolkit v4 for best performance
- **Solution:**
  1. Download GPTK from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  2. Mount the "Evaluation environment for Windows games …" DMG
  3. Apply via scripted path: `GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh`
  4. Or manual: replace D3DMetal.framework and libd3dshared.dylib, then re-seal bundle
- **Reference:** [graphics-performance.md](graphics-performance.md#installing-gptk4-optional)

### Bottle Backend Configuration

**Problem:** Need to set bottle backend to DXMT
- **Solution:**
  - In CrossOver_Endfield_Patch.app, set bottle backend to DXMT
  - Or set environment: `CX_GRAPHICS_BACKEND=dxmt`
  - In launcher: dropdown next to Start → "Launch with DirectX 11"
  - Or add `-force-d3d11` flag

### EFMI Mod Chain Issues

**Problem:** Mod chain not working correctly
- **Solution:**
  1. Ensure `[System] proxy_d3d11` is set in `d3dx.ini`
  2. Use copy mode: copy backend `d3d11.dll` into EFMI folder as `d3d11_cx.dll` and set `proxy_d3d11=d3d11_cx.dll`
  3. Or use path mode: set `proxy_d3d11` to full path in-bottle
  4. **Reference:** [08-patcher-integration-plan.md](08-patcher-integration-plan.md) for detailed mod chain integration

---

## Debug Logging & Analysis

### Capturing Debug Logs

**Problem:** Need to capture failure logs for bug reports
- **Solution:**
  ```bash

# Light: Wine errors only (cheap enough to leave on while playing)

  DEBUG=light ./scripts/launch-endfield.sh
  
# Full: Heavy CrossOver log

  DEBUG=1 ./scripts/launch-endfield.sh
  
# Direct wine invocation

  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### CrossOver Log Channels

**Problem:** CrossOver's wrapper overwrites `WINEDEBUG` variable
- **Solution:**
  - Use `DEBUG` env var or `CX_LOG` instead of `WINEDEBUG`
  - With `CX_LOG` set, CrossOver enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` plus your requested channels
  - `--wait-children` keeps wrapper attached until game's children exit
  - `--debugmsg "+..."` appends channels to the default list

### Failure Capture Script

**Problem:** Need systematic way to capture failure
- **Solution:** Use `scripts/01-capture-failure.sh` which:
  - Uses `CX_LOG` + `--wait-children` for proper log capture
  - Pass channels with `--debugmsg` (not `WINEDEBUG`)
  - See [10-milestone-1-results.md](10-milestone-1-results.md) for how the capture loop was used to find the original failure

### Log Analysis

**Problem:** How to analyze captured logs
- **Solution:**
  1. Look for `err:winediag` or `err:module` lines
  2. Check for `unimplemented function` messages
  3. Identify `collided unwind` or `stack overflow` patterns
  4. Note `0x6CD268` execute-fault addresses (stage-1 protector)
  5. Check `KiUser*Dispatcher` GetProcAddress calls (stage-2 anti-cheat)
  6. Reference [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) for error string patterns

---

## System Requirements Troubleshooting

### Hardware Requirements

**Problem:** System doesn't meet minimum requirements
- **Reference:** [installation.md](installation.md#requirements) specifies:
  - **Mac:** Apple Silicon (M-series); Intel not supported
  - **macOS:** 15 (Sequoia) or newer — tested on 27.0 / 26.5
  - **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
  - **CrossOver:** 26.3, licensed, from codeweavers.com
  - **
