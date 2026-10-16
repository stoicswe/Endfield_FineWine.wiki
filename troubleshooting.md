# Endfield_FineWine Troubleshooting Documentation

## Overview

This document provides comprehensive troubleshooting guidance for **Arknights: Endfield** running on Apple Silicon macOS via the patched CrossOver Wine build (Endfield_FineWine). It covers common errors, diagnostic procedures, installation issues, runtime problems, configuration, and support escalation.

---

## Common Error Messages and Solutions

| Error Message | Cause | Solution |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code signature after module swap | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0"** | ACE-CORE driver bugcheck on `DriverInit` return address | Apply `ace-core/0003` patch (sets bits 48-63 of return address). See [14-ace-core-regression.md](14-ace-core-regression.md) |
| **"err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0"** (Tace) | ACE-CORE watchdog timeout after driver init | Apply `ace-core/0010` (MDL implementations) + `dwproton/0007` (section views). See [14-ace-core-regression.md](14-ace-core-regression.md) |
| **White/blank screen after game update** | Renderer reset to Vulkan/DX12 | Force DirectX 11: use launcher's "Launch with DirectX 11" dropdown, or add `-force-d3d11` flag. See [troubleshooting.md](troubleshooting.md#in-game-graphics) |
| **Black screen on DXMT with DLSS** | DXMT 0.80 NGX resource-parameter bug | Use TAAU or AMD FSR3 with stock DXMT 0.80. For DLSS, need DXMT build with NGX fix (3Shain/dxmt#235). See [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Game runs but ACE reports STOPPED/exit 1067** | ACE-CORE watchdog timeout (harmless for gameplay) | This is benign — user-mode ACE process stays connected. See [14-ace-core-regression.md §13.9](14-ace-core-regression.md) |
| **Launcher crashes immediately (QtWebEngine)** | Chromium renderer incompatibility under Wine | Use direct `wine --cx-app` path instead of CrossOver GUI Start button. Double-click generated `Arknights Endfield.app`. See [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) |
| **High Resolution Mode white screen** | Quadruples pixel count, causes crash | Keep High Resolution Mode off. See [troubleshooting.md](troubleshooting.md#in-game-graphics) |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | DLL init failure from graphics DLL swapping | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`. Launch via Gryphline launcher only. See [troubleshooting.md](troubleshooting.md#in-game-graphics) |
| **Freeze with sound still playing** | Memory-pressure freeze (16 GB Macs) | Force-quit, free memory, relaunch. Swap past ~6 GB swap usage. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Two copies of game running** | Direct launch + launcher both active | Quit both instances, start one. See [troubleshooting.md](troubleshooting.md#general) |

---

## Diagnostic Steps and Tools

### Capture Failure Logs

```bash

# Full CrossOver log (lightweight)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1

# With CX_LOG set, CrossOver enables: +timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname

# Plus appended --debugmsg channels

```python

### Key Debug Channels

| Channel | Purpose |
|---|---|
| `+loaddll` | Every module load — most useful for DLL resolution |
| `+module` | Module initialization and unloading |
| `+ntoskrnl` | ntoskrnl.exe function calls and imports |
| `+seh` | Structured exception handling |
| `+process` | Process creation and termination |
| `+relay` | Full Wine relay trace (very large) |
| `+virtual` | Virtual memory operations |
| `+threadname` | Thread naming |

### Scripts

| Script | Purpose |
|---|---|
| `scripts/01-capture-failure.sh` | Capture failure logs with proper CX_LOG setup |
| `scripts/launch-endfield.sh` | Launch game with `-force-d3d11` and debug logging |
| `scripts/build-wine.sh` | Build patched Wine from source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver |
| `scripts/create-bottle.sh` | Create game bottle with settings |
| `scripts/make-launcher-app.sh` | Create launcher alias |

### System Tracing

```bash

# File system operations (definitive)

sudo fs_usage -f filesys

# Process monitoring

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Memory pressure

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# GPU statistics

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```text

---

## Installation and Setup Issues

### Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `brew.sh` (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |
| **The game** | Licensed Arknights: Endfield |
| **GPTK4** | Highly recommended for 120 FPS, ~50% less RAM |

### Build and Deploy

```bash

# Clone and build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Manual Build Steps (if needed)

```bash

# Step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### Code Signing and SIP

- **SIP does not protect `CrossOver.app`** — no `csrutil disable` needed
- **Code-signing integrity** is the real barrier
- **Verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4):**
  ```bash
  xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
  xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
  codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
  codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```bash
- **Never strip the seal** then re-run — the script moves old copies to Trash first
- **Nested binaries** keep CodeWeavers signatures; only outer bundle gets ad-hoc sign

### Bundle Identifier Separation

- Patched app uses `CFBundleIdentifier: com.codeweavers.CrossOvEF` (not stock `com.codeweavers.CrossOver`)
- Seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) patched to target `com.codeweavers.CrossOvEF`
- Ensures bottle launchers always route to patched CrossOver, not stock

---

## Runtime and Performance Problems

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

### Thermal & CPU Behaviour

- **CPU Utilization:** Expect CPU completely maxed out (Rosetta 2 JIT + Unity IL2CPP render thread ~100% sustained)
- **Temperatures:** ~90 °C under sustained play on actively cooled machines (normal; Apple Silicon designed for 100–105 °C before throttling)
- **Swap Pressure:** Performance dictated by CPU single-core strength and RAM capacity/bandwidth, not GPU
- **Unified memory:** 5–6 GB GPU VRAM competes with system RAM for same pool

### Performance Tips

1. **Close background apps** (browsers, Discord, Creative Cloud) before launching
2. **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11" in Gryphline launcher)
3. **Set resolution to 1080p** or use 70–80% render scale to reduce GPU memory pressure
4. **Enable MSync** in bottle settings (already configured by `create-bottle.sh`)
5. **Texture Quality** is main memory lever — Low or Medium on 16 GB Macs; drop first if large areas hitch/freeze

### Memory-Pressure Freeze (16 GB Macs)

- **Symptom:** Picture freezes, sound keeps playing; game thread at ~99–100% CPU for 5+ minutes
- **During freeze:** GPU memory collapses from 5.4 GB to 0.4 GB; GPU mostly idle; no GPU hang/restart in system log
- **Recovery:** Force-quit `Endfield.exe` (progress saved server-side), free memory, relaunch
- **Early warning:** Swap climbing past ~6 GB with free memory near zero

### Vulkan Mode Issues

| Problem | Solution |
|---|---|
| Black screen after FPS/V-Sync change | Force-quit wineserver: `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k` Then install MoltenVK 1.4.2 or play in DX11 |
| GPU hang → macOS kills WindowServer (Snowy Forest) | Use patched MoltenVK (patches/moltenvk); with stock MoltenVK, play Snowy Forest in DX11 |
| Pipelines fail to compile (sampler out of bounds) | Delete vulkan_pso_cache.bin and let game rebuild: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| Bushes/grass render odd after MoltenVK update | Delete pipeline cache (see above) — only Vulkan affected |

### DLSS/FSR Configuration

| Backend | Recommended Upscaler |
|---|---|
| **DXMT (stock 0.80)** | TAAU or AMD FSR3 |
| **DXMT (with NGX fix)** | DLSS via MetalFX |
| **D3DMetal** | DLSS via MetalFX |
| **All backends** | MSync enabled (already configured) |

---

## Configuration and Environment Issues

### Graphics Backend Selection

CrossOver → bottle → Advanced Settings → Graphics:

| Backend | Flag | When to Use |
|---|---|---|
| **D3DMetal** | `-force-metal` / `-force-d3d11` | Default; GPTK4 upgrade for best performance |
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | **Recommended.** Best performance, lower RAM usage (~8–12 GB vs ~16 GB) |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | Experimental; Vulkan → MoltenVK hop; no DLSS |
| **Wine (wined3d)** | Auto/unset | Only if other backends fail |

### Bottle Configuration Keys (from `cxbottle.conf`)

| GUI Setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | — | Disabled (causes white screen) |

### GPTK4 Installation (Optional)

```bash

# Scripted (recommended)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Manual

GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_
