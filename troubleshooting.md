# FineWine Troubleshooting Guide

Comprehensive troubleshooting documentation for **FineWine** (standalone) and **FineWine Patcher** (patched CrossOver) — running Windows games on Apple Silicon Macs.

---

## Table of Contents

1. [Quick Diagnosis](#quick-diagnosis)
2. [Installation & Setup Issues](#installation--setup-issues)
3. [Common Error Messages & Solutions](#common-error-messages--solutions)
4. [Runtime & Performance Problems](#runtime--performance-problems)
5. [Graphics & Rendering Issues](#graphics--rendering-issues)
6. [Anti-Cheat & Launcher Problems](#anti-cheat--launcher-problems)
7. [Configuration & Environment Issues](#configuration--environment-issues)
8. [Debugging Procedures](#debugging-procedures)
9. [Log Analysis Guidance](#log-analysis-guidance)
10. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
11. [Integration & Compatibility Issues](#integration--compatibility-issues)
12. [Escalation & Support](#escalation--support)

---

## Quick Diagnosis

### Identify Your Setup

| Setup Type | Description | Primary Docs |
|------------|-------------|--------------|
| **FineWine Standalone** | Menu bar app with own Wine runtime (ARM64 + FEX), no CrossOver needed | [finewine-app/README.md](../finewine-app/README.md) |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield only | [patcher-app/README.md](../patcher-app/README.md) |
| **Patched CrossOver (Scripted)** | Manual build/deploy via scripts | [installation.md](../docs/installation.md) |

### First Steps for Any Issue

1. **Check versions** — macOS, CrossOver (if applicable), FineWine build
2. **Capture logs** — Use `scripts/01-capture-failure.sh` (patched CrossOver) or FineWine's **Collect Logs** (standalone)
3. **Verify basics** — Rosetta 2 installed, licensed CrossOver 26.3 (patcher), game ownership
4. **Check known issues** — Search [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

---

## Installation & Setup Issues

### FineWine Standalone

| Problem | Cause | Solution |
|---------|-------|----------|
| App won't open / "damaged" | Gatekeeper quarantine | Right-click → **Open**, or `xattr -drs com.apple.quarantine /Applications/FineWine.app` |
| "macOS 26 or newer required" | Running on macOS 15 or older | FineWine standalone requires **macOS 26 (Tahoe)+**; use FineWine Patcher on macOS 15+ |
| Prefix creation fails | Wine runtime missing/corrupt | Settings → **Runtimes** → re-download built-in runtime or add custom `runtime.json` |
| "No runtime found" | Runtime folder structure invalid | Ensure `runtime.json` at root with valid `loader`, `server`, `lib/wine` |
| CrossOver bottle import fails | Bottle path/permissions | Use **Add New → Import CrossOver Bottle…**; ensure bottle not running |

### FineWine Patcher / Patched CrossOver

| Problem | Cause | Solution |
|---------|-------|----------|
| "CrossOver.app is version X, expected 26.3" | Wrong CrossOver version | Install **CrossOver 26.3 exactly** from CodeWeavers |
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle); never edit inside app manually |
| Rosetta 2 not installed | Required for x86_64 Wine | `softwareupdate --install-rosetta --agree-to-license` |
| Bottle/launcher opens stock CrossOver | Bundle ID baked into launchers | **Delete** `~/Applications/CrossOver/…` stubs; recreate bottle/launcher **from patched app only** |
| Program stubs reported damaged | Stub signatures don't verify | Launch from CrossOver window, not `~/Applications/CrossOver/` stubs |
| GPTK4 install fails | DMG not mounted / wrong path | Mount Apple's "Evaluation environment for Windows games 4.x" DMG; point `GPTK_DIR` to `redist/lib/external` |
| `swap-into-crossover.sh` fails | SIP / permissions / provenance | Run on fresh copy; script stages in `$TMPDIR`; avoid AI-agent shells that add `com.apple.provenance` |

### Fresh Install Order (Critical)

> **Patch CrossOver FIRST**, then create bottle and install launcher **from patched app**.
> CrossOver stamps launchers with creating app's bundle ID. Stock app's launchers open stock CrossOver.

```bash

# Correct order:

1. Install CrossOver 26.3 + Rosetta 2
2. Run FineWine Patcher → Automated Setup… (or ./scripts/swap-into-crossover.sh)
3. Create bottle & install Gryphline launcher FROM patched app
4. Launch game from patched app's bottle
```text

---

## Common Error Messages & Solutions

### Setup & Deployment Errors

| Error | Meaning | Fix |
|-------|---------|-----|
| `CrossOver.app is version X, expected 26.3` | Wine ABI mismatch | Install CrossOver 26.3 exactly |
| `CrossOver_Endfield_Patch is damaged` | Bundle seal broken | Re-run `swap-into-crossover.sh`; it re-seals correctly |
| `ACE "driver error 13"` | Patched modules not loading | Verify `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` in patched app; launch patched app |
| `wine: Call from ... to unimplemented function ntoskrnl.exe.X, aborting` | Missing kernel exports | Ensure `ace-core` patches applied (CrossOver 26.3 + patched modules) |
| `err:ntoskrnl:KeBugCheckEx 65636157` | ACE-CORE driver entry check failed | Update to latest FineWine (includes `ace-core/0003` return-address fix) |
| `err:ntoskrnl:KeBugCheckEx 65636154` ("Tace") | ACE-CORE watchdog timeout | **Cosmetic** — game plays; kernel component not running. See [14-ace-core-regression.md](../docs/project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake-new-2026-10-15) |

### Launcher & Startup Errors

| Error | Meaning | Fix |
|-------|---------|-----|
| Launcher opens then immediately closes | QtWebEngine renderer crash on GUI path | **Workaround**: Launch via `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` ([installation.md#5-run-the-game](../docs/installation.md#5-run-the-game)) |
| Launcher inconsistent, leaves `winedevice` processes | Rosetta/ACE timing + MSync | `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| Launcher never shows window (D3DMetal) | D3DMetal 4.0b3 + 3.0 DLL mismatch | Patcher: **Repair D3DMetal** button; Script: re-patch with GPTK DMG mounted |
| Game stopped launching after update; `KeBugCheckEx 65636157` | New `ACE-CORE*.sys` driver | Update FineWine (includes `ace-core` patches 0001–0020) |
| Black window on direct `Endfield.exe` launch | Unsupported launch method | **Use Gryphline launcher** with **Launch with DirectX 11** |

### In-Game Graphics Errors

| Error | Meaning | Fix |
|-------|---------|-----|
| White/blank screen | Game reset to DirectX 12 (unsupported) | **Launch with DirectX 11** in Gryphline launcher dropdown |
| DXMT white after resolution/V-Sync change | Swapchain recreation bug | Use **Fullscreen Window**; avoid changing V-Sync. Patcher: **Reset V-Sync to On** |
| DXMT DLSS → black screen, `NGX: missing evaluation parameter Color` | DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3**; fixed DXMT needed for DLSS |
| Vulkan: logged out at Snowy Forest | GPU hang → WindowServer kill | Use patched MoltenVK (bundled in Patcher) or play area in DX11 |
| Vulkan: bushes/grass as stretched polygons | Stale `vulkan_pso_cache.bin` | Delete cache: `rm ".../LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| `unityplayer.dll` missing/corrupt (error 1114) | Swapped graphics DLLs / wrong working dir | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |
| White screen with High Resolution Mode | Known issue | **Leave High Resolution Mode OFF** |

### General Runtime Errors

| Error | Meaning | Fix |
|-------|---------|-----|
| Two game instances running | Direct launch + launcher launch | Quit both; start one via launcher |
| Freeze with sound playing (16 GB Mac) | Memory pressure freeze | Force-quit `Endfield.exe`; close background apps; relaunch |
| Program returns `11` with only `msync:` lines | Wine crash (SIGSEGV), dialog truncated | Run via Terminal: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe` |
| `GRYPHLINK` not listed in bottle | Shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` |

---

## Runtime & Performance Problems

### Performance by Mac Tier (Patched CrossOver)

| Mac Tier | Expected FPS (Max Settings, DXMT + `-force-d3d11`) | Notes |
|----------|---------------------------------------------------|-------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | ~120 FPS | Occasional minor stutters |
| M4 Pro / M3 Pro (D3DMetal) | ~60 FPS | Medium settings |
| **Base M3 (8-core), 24 GB** | ~45–60 FPS | GPU co-bottleneck above 1440p; **cap at 60 FPS** |
| Base M1/M2/M3/M4 (16 GB) | ~45–60 FPS | Medium/Low; see [14-performance-on-16gb-macs.md](../docs/14-performance-on-16gb-macs.md) |
| MacBook Air (any chip) | **Not recommended** | No fan → thermal throttling |

### Memory Pressure (16 GB Macs)

**Symptoms:** Swap >6 GB, free memory ~80 MB, compressor holding 8+ GB, eventual freeze with sound playing.

**Fixes (in order):**
1. **Quit background apps** (browsers, Discord, Creative Cloud, AI tools)
2. **Cap frame rate** — In-game 60 FPS or `D3DM_MAX_FPS=60`
3. **Lower Texture Quality** (main memory lever)
4. **Prefer DXMT** — Uses ~50% less RAM than D3DMetal
5. **Lower resolution / render scale** (1080p or 70–80%)
6. **Disable Volumetric Fog/Cloud**

**Permanent freeze recovery:** Force-quit `Endfield.exe` (progress saved server-side), free memory, relaunch.

### Base M3 / 8-Core Macs (Measured)

| Metric | Value |
|--------|-------|
| GPU utilisation | 67–99% |
| GPU memory | ~6.2 GB |
| `Endfield.exe` footprint | ~11.8 GB |
| Free memory | 32–151 MB |
| Compressed memory | ~9.3 GB |
| Page-ins | ~1,300/s |
| Load average | 13–16 (8 cores) |
| `MTLCompilerService` | 126–218% CPU continuous |

**Root causes:** Pipeline compilation stalls + memory reclaim stalls.

### Thermal & CPU Behaviour

- **CPU maxed out** — Rosetta 2 translation + Unity IL2CPP main thread
- **~90 °C sustained** — Normal for Apple Silicon under load (throttles at 100–105 °C)
- **Swap pressure** — Dictated by CPU single-core + RAM, not GPU

### Performance Tuning Checklist

- [ ] Close browsers, Discord, heavy background apps
- [ ] Use **Launch with DirectX 11** (passes `-force-d3d11`)
- [ ] Set resolution to 1080p or 70–80% render scale
- [ ] Keep **MSync ON** (default in `create-bottle.sh`)
- [ ] Cap FPS at 60 if unstable
- [ ] Use **TAAU** or **AMD FSR3** on stock DXMT (DLSS broken in CrossOver 26.3's DXMT 0.80)
- [ ] Enable **MetalFX upscaling** (automatic on FineWine standalone)

---

## Graphics & Rendering Issues

### Renderer Selection (Critical)

| Game Renderer | Status | How to Enable |
|---------------|--------|---------------|
| **DirectX 11** | ✅ Recommended, most tested | Gryphline launcher → **Launch with DirectX 11** |
| **Vulkan** | ✅ Works (patched MoltenVK 1.4.2+) | Launcher → plain **Start** (default) |
| **DirectX 12** | ❌ Broken (`vkd3d` DXIL failure) | **Do not use** — white screen |

> **Game updates can reset renderer to DX12** → white screen returns. Re-select DX11.

### Backend Comparison (Patched CrossOver)

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | DXMT outperforms |
| **DXMT** | (none) | ⚠️ 2D only | ❌ N/A | N/A | Black screen without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

### DLSS Under DXMT

| DXMT Build | Upscaling Options |
|------------|-------------------|
| **Stock CrossOver 26.3 (0.80)** | TAAU, AMD FSR3 only (DLSS → black screen) |
| **DXMT with NGX fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) | DLSS via MetalFX works |

> FineWine Patcher keeps source CrossOver's DXMT — **does not install NGX fix**.

### GPTK4 (Optional)

- **Upgrades D3DMetal backend only** (DirectX 12 → Metal 4, MetalFX frame gen, HDR)
- **DXMT does not use GPTK4** — no effect on DXMT path
- **macOS 27+ required** — on macOS 26, stay on bundled D3DMetal 3.0
- **Install via Patcher** (Automated Setup → GPTK4 step) or `GPTK_DIR=... ./scripts/swap-into-crossover.sh`
- **D3DMetal 4
