# FineWine Troubleshooting Documentation

Comprehensive troubleshooting guide for **FineWine** (standalone) and **FineWine Patcher** (CrossOver patching) on Apple Silicon Macs.

---

## Table of Contents

1. [Quick Diagnosis](#quick-diagnosis)
2. [Installation & Setup Issues](#installation--setup-issues)
3. [Common Error Messages & Solutions](#common-error-messages--solutions)
4. [Runtime & Performance Problems](#runtime--performance-problems)
5. [Configuration & Environment Issues](#configuration--environment-issues)
6. [Graphics & Rendering Issues](#graphics--rendering-issues)
7. [Anti-Cheat & Launcher Issues](#anti-cheat--launcher-issues)
8. [Debugging Procedures](#debugging-procedures)
9. [Log Analysis Guidance](#log-analysis-guidance)
9. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
10. [Integration & Compatibility Issues](#integration--compatibility-issues)
11. [Escalation & Support](#escalation--support)

---

## Quick Diagnosis

### Identify Your Setup

| Question | FineWine Standalone | FineWine Patcher |
|----------|---------------------|------------------|
| **What are you running?** | Menu bar app (`FineWine.app`) | Patched CrossOver (`CrossOver_Endfield_Patch.app`) |
| **Games supported** | Many (Endfield, ZZZ, Genshin, Control, Cities: Skylines II, Minecraft, Roblox) | **Arknights: Endfield only** |
| **Requires CrossOver?** | No | Yes, CrossOver 26.3 (licensed) |
| **Requires Rosetta 2?** | No (uses FEX) | Yes |
| **macOS minimum** | 26 (Tahoe) | 15 (Sequoia) |
| **Architecture** | Native ARM64 Wine + FEX | x86_64 Wine under Rosetta 2 |

### First Steps for Any Issue

1. **Check versions** — FineWine app, CrossOver (if patcher), macOS, game version
2. **Capture logs** — Use the built-in log capture or `scripts/01-capture-failure.sh`
3. **Verify basics** — Rosetta 2 installed, licensed CrossOver (patcher), game ownership
4. **Check known issues** — Search [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

---

## Installation & Setup Issues

### FineWine Standalone

| Problem | Cause | Solution |
|---------|-------|----------|
| **"FineWine.app is damaged and can't be opened"** | Gatekeeper quarantine on downloaded app | Right-click → Open, or run: `xattr -drs com.apple.quarantine /Applications/FineWine.app` |
| **App won't start on macOS 15 or older** | Minimum macOS is 26 (Tahoe) | Upgrade to macOS 26+ or use FineWine Patcher instead |
| **Prefix creation fails** | Wine runtime not found or corrupted | Settings → Runtimes → Re-download built-in runtime; or add external runtime via `runtime.json` |
| **32-bit programs fail to run** | 32-bit support requires specific runtime patches | Ensure runtime includes patches 0043, 0048, 0053, 0054; FEX patches 0011, 0012 |
| **Steam bridge not working** | Steam client not running or wrong path | Ensure Steam is running; check `~/Library/Application Support/Steam` exists |

### FineWine Patcher (CrossOver)

| Problem | Cause | Solution |
|---------|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Wrong CrossOver version installed | Install **exactly CrossOver 26.3** from CodeWeavers |
| **"CrossOver_Endfield_Patch is damaged"** | Bundle signature seal broken | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle); or manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Rosetta 2 not installed** | Required for x86_64 Wine | Run: `softwareupdate --install-rosetta --agree-to-license` |
| **Automated Setup fails at GPTK4 step** | GPTK DMG not mounted or wrong version | Mount "Evaluation environment for Windows games 4.x" DMG from Apple Developer; ensure macOS 27+ for GPTK4 |
| **Bottle creation fails** | CrossOver 26.3 not licensed or not patched | License CrossOver first, then patch; create bottle **from patched app only** |
| **Old launchers open stock CrossOver** | Bundle ID baked into launchers | Delete `~/Applications/CrossOver/…` stubs; re-create launchers from patched app |

### Fresh Install Order (Critical for Patcher)

> **⚠️ ORDER MATTERS:** Patch CrossOver **first**, then create bottle and install launcher **from patched app**.

```bash

# Correct order:

1. Install CrossOver 26.3 + Rosetta 2
2. Run FineWine Patcher → Automated Setup… (patches CrossOver, creates bottle, installs launcher)
3. Launch game from patched app's Gryphline launcher
```text

---

## Common Error Messages & Solutions

### Startup & Launch Errors

| Error Message | Context | Solution |
|---------------|---------|----------|
| `wine: Call from ... to unimplemented function ntoskrnl.exe.<name>, aborting` | Missing kernel exports (ACE-CORE) | Ensure all `ace-core` patches applied; rebuild Wine modules; verify `ntoskrnl.exe` swapped |
| `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` | ACE-CORE driver entry bug check | Apply `ace-core/0003` (DriverInit return address fix) + `ace-core/0007` (lsass.exe stub) |
| `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` ("Tace") | ACE-CORE watchdog timeout (cosmetic) | Game plays normally; kernel component not running. See [14-ace-core-regression.md §13.9] |
| `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268` | VMProtect/TenProtect NOP fault (stage 1) | Apply `stage1-macos/0001` (0F 1F NOP skip in `signal_x86_64.c`) |
| `EXCEPTION_ILLEGAL_INSTRUCTION` on `mov rbx, cr3` | Rosetta mis-classifies privileged instruction | Apply `stage1-macos/0001` (privileged instruction → `EXCEPTION_PRIV_INSTRUCTION`) |
| `unimplemented function msimg32.dll.AlphaBlend` | Separate GE-Proton regression | Not FineWine's primary blocker; ensure Wine 11.21+ with proper stubs |
| `0xe0000008` in `QtWebEngineProcess.exe` | Chromium renderer OOM (launcher crash) | **Workaround:** Launch via `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of GUI Start button |
| `stack overflow` / `collided unwind` | Protector SEH handler re-entrancy | Fixed by stage 1 patches; ensure `signal_x86_64.c` patches applied |

### Bottle & Prefix Errors

| Error Message | Context | Solution |
|---------------|---------|----------|
| `Unable to find the 'default' bottle` | Using CrossOver's `wine` wrapper directly | Use FineWine's own runtime; or `wine --bottle "Arknights Endfield" ...` |
| `GRYPHLINK isn't listed in the bottle` | Shortcuts not registered | Run: `cxmenu --bottle "Arknights Endfield" --install` |
| `Program stubs reported as damaged` | CrossOver stub signatures don't verify | Launch from CrossOver window, not `~/Applications/CrossOver/` stubs |
| `wine: Call from ... to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus` | Missing stub | Apply `ace-core/0006` (real `PsGetProcessExitStatus` implementation) |

### Graphics Errors

| Error Message | Context | Solution |
|---------------|---------|----------|
| `Cannot load DXIL conversion library` | Game running DirectX 12 (vkd3d failure) | **Force DirectX 11:** Launcher → "Launch with DirectX 11" or `-force-d3d11` |
| `NGX: missing evaluation parameter Color` | DLSS on stock DXMT 0.80 | Use **TAAU** or **AMD FSR3**; DLSS requires DXMT with NGX fix (3Shain/dxmt#235) |
| `White screen` / `Blank screen` | Renderer reset to DX12 after update | Re-select "Launch with DirectX 11" in launcher |
| `Lost VkDevice ... Internal Error` | MoltenVK swapchain recreation bug | Use patched MoltenVK 1.4.2 (bundled in Patcher) or DXMT |
| `vulkan_pso_cache.bin` stale | MoltenVK updated, pipeline cache invalid | Delete: `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` |
| `unityplayer.dll` error 1114 | D3DMetal DLLs swapped incorrectly | Restore stock `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |

---

## Runtime & Performance Problems

### Memory Issues (Critical on 16 GB Macs)

| Symptom | Diagnosis | Solution |
|---------|-----------|----------|
| **Freeze with sound playing** | Memory-pressure freeze (swap >6 GB, free ~0 MB) | Force-quit `Endfield.exe`; close background apps; relaunch |
| **Stuttering, high swap usage** | Unified memory pressure (GPU + CPU share 16 GB) | Quit browsers, Discord, Creative Cloud; lower Texture Quality; use DXMT (½ RAM vs D3DMetal) |
| **Frame rate drops after minutes** | Thermal throttling (MacBook Air) | Use actively cooled Mac; lower settings; cap FPS at 60; MetalFX upscaling |
| **`MTLCompilerService` 100%+ CPU** | Pipeline compilation stutter | Let shader cache warm up; cap FPS; prefer DXMT for memory headroom |

### Performance Tuning by Mac Tier

| Mac Tier | Recommended Settings | Expected FPS |
|----------|---------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| **Base M3 (8-core), 24 GB** | Custom, cap 60 FPS, 1080p, DXMT or D3DMetal | 45–60 FPS |
| **Base M1/M2/M3/M4 (16 GB)** | Medium/Low, DXMT + TAAU, quit background apps | 45–60 FPS |
| **MacBook Air (any chip)** | **Not recommended** — no fan, thermal throttling | Use MacBook Pro / Mac Studio / Mac mini |

### Key Performance Levers

1. **Cap frame rate** — In-game 60 FPS cap or `D3DM_MAX_FPS=60` (D3DMetal)
2. **Lower Texture Quality** — Main memory lever (unified memory)
3. **Prefer DXMT** — ~50% less RAM than D3DMetal
4. **Disable Volumetric Fog/Cloud** — Expensive GPU effects
5. **Close background apps** — Every GB helps on 16 GB machines

### Diagnostic Commands

```bash

# Memory pressure

sysctl vm.swapusage
memory_pressure | tail -1

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5-second call stack sample (look for MTLCompiler/AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1

# Metal Performance HUD (real-time FPS, frame timing)

# Patcher: Tools → Metal HUD…

# Script: UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh

```yaml

---

## Configuration & Environment Issues

### Bottle/Prefix Settings

| Setting | Location | Recommended Value | Notes |
|---------|----------|-------------------|-------|
| **Graphics Backend** | Advanced Settings → Graphics / `CX_GRAPHICS_BACKEND` | `dxmt` (preferred) / `d3dmetal` | DXMT = lower RAM, better FPS |
| **MSync** | Advanced Settings / `WINEMSYNC` | `1` (on) | Turn off (`0`) if launcher crashes leave processes |
| **DLSS/MetalFX** | Advanced Settings / `D3DM_ENABLE_METALFX` or `DXMT_ENABLE_NVEXT` | On for D3DMetal; **Off for stock DXMT 0.80** (use TAAU/FSR3) | DLSS broken on stock DXMT |
| **High Resolution Mode** | Advanced Settings | **Off** | Causes white screen |
| **Windows Version** | Configuration → Windows | Windows 11 (build 22000 or 26100) | ARM bottles: 26100 (24H2) |
| **FPS Cap (D3DMetal)** | `D3DM_MAX_FPS` | `60` for steadier pacing | Patcher: Tools → Bottle Settings… |

### Environment Variables

| Variable | Purpose | When to Set |
|----------|---------|-------------|
| `CX_GRAPHICS_BACKEND=dxmt` | Force DXMT backend | Per-bottle or launch |
| `WINEMSYNC=1` | Enable MSync | Default on; `0` for launcher crash workaround |
| `ROSETTA_ADVERTISE_AVX=1` | Advertise AVX2 to Rosetta | CrossOver sets automatically |
| `DXMT_ENABLE_NVEXT=1` | Enable DLSS via MetalFX (DXMT) | Only with fixed DXMT build |
| `D3DM_ENABLE_METALFX=1` | Enable DLSS via MetalFX (D3DMetal) | Default on for D3DMetal |
| `FINEWINE_ZERO_PAGES=1` | Zero-page memory backing (experimental) | 16 GB Macs; off by default |
| `FEX_COMPACTBLOCKRECORDS=1` | Compact FEX block records (experimental) | Off by default |
| `FINEWINE_METAL_HUD=1` | Enable Metal HUD | Debugging only |

### FineWine Standalone Prefix Settings

Configure via FineWine app → Prefix → Configuration:

- **Direct3D Backend**: DXMT (default), DXVK, WineD3D
- **Direct3D 9**: WineD3D, DXVK (Vulkan), mtld3d (Metal)
- **Vulkan Driver**: MoltenVK (default), KosmicKrisp (macOS 26+)
- **Direct3D 12**: Wine vkd3d, vkd3d-proton (needs KosmicKrisp)
- **Mac Integration**: Native menus, controls, file dialogs, message boxes, Dock progress, Game Mode
- **Compatibility**: Hide Wine exports, known game fixes, processor count limit

---

## Graphics & Rendering Issues

### Backend Selection Guide

| Backend | Renderer | Mods (EFMI) | Performance | Best For |
|---------|----------|-------------|-------------|----------|
| **DXMT** | `-force-d3d11` | ✅ Working | ⭐ Best (120 FPS on M4 Pro) | **Recommended for Endfield** |
| **D3DMetal** | `-force-d3d11` | ✅ Working |
