# Endfield_FineWine Troubleshooting Documentation

## Overview

This document provides comprehensive troubleshooting guidance for **Arknights: Endfield** running on Apple Silicon macOS via the FineWine-patched CrossOver Wine. It covers common errors, diagnostic procedures, installation issues, runtime problems, configuration, and compatibility concerns.

---

## 🔧 Common Error Messages and Solutions

| Error Message | Cause | Solution |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code-signature seal after module swapping | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"err:ntoskrnl:KeBugCheckEx 65636157"** | ACE-CORE driver bugcheck on DriverInit return address | Ensure `ace-core/0003` patch is applied (sets bits 48-63 of return address). See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) |
| **"err:ntoskrnl:KeBugCheckEx 65636154"** | ACE-CORE driver "Tace" watchdog timeout | This is cosmetic—gameplay continues. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md) |
| **Black screen after game update** | Renderer reset to DirectX 12 | Re-select "Launch with DirectX 11" in launcher dropdown or add `-force-d3d11` launch option |
| **White/blank screen** | DX12 path not supported under CrossOver 26.3 | Force DirectX 11 via `-force-d3d11` or use Vulkan with patched MoltenVK |
| **Game crashes immediately on launch** | Missing patched modules or broken seal | Verify all 3 patched modules present: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`. Re-seal bundle |
| **"d3d11.dll is missing expected entry point"** (EFMI/XXMI) | Module-name collision with Wine builtin | Apply `d3dcompiler_47=n,b` override or switch bottle backend to DXMT |
| **Launcher window closes immediately** | QtWebEngine renderer crash under Wine | Use direct `wine --cx-app` path instead of GUI Start button. See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) |
| **Memory-pressure freeze (16 GB Macs)** | Unified memory exhaustion | Quit background apps, cap FPS at 60, lower texture quality, enable MSync off if needed |
| **DLSS turns scene black** | DXMT 0.80 NGX resource-parameter bug | Use TAAU or AMD FSR3 on stock DXMT. DLSS requires NGX fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) |
| **ARM bottle logo freeze** | `RtlWalkFrameChain` missing NULL check | Apply `ArmNtdllFix` patch. See [17-arm-logo-freeze.md](project-information/17-arm-logo-freeze.md) |
| **Server connection timeout** | DXMT stalls with MSync on | Try MSync off: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |

---

## 🔍 Diagnostic Steps and Tools

### Capture Failure Logs

```bash

# Full CrossOver log with debug channels

CX_LOG="$OUTDIR/cxlog.txt" \
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+seh,+unwind,+loaddll" \
--wait-children --cx-app "$TARGET" > wine.log 2>&1

# Lightweight err+all log

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

### Working Methods (Corrected 2026-09)

- **With `CX_LOG` set**: CrossOver enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll` and appends `--debugmsg` channels
- **Without `CX_LOG`**: Plain `WINEDEBUG` is overwritten by CrossOver's Perl wrapper — captures almost nothing
- **Direct `bin/wine` call**: Exported `WINEDEBUG` never reaches Wine; must use `--debugmsg` flag

### Key Diagnostic Commands

```bash

# Check swap paths and module loading

./scripts/notproton-register.sh

# Verify patched modules

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app

# Check bottle configuration

cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Monitor system resources

sysctl vm.swapusage
memory_pressure | tail -1
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-game CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Sample call stacks

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

### Metal Performance HUD

Enable via **Tools → Metal HUD…** in the patcher app, or set `METAL_HUD=1` when running `scripts/create-bottle.sh`.

---

## 📦 Installation and Setup Issues

### Fresh Install Order Matters

1. **Patch CrossOver first**, then create the bottle and install the Gryphline launcher
2. Stock CrossOver stamps launchers with its bundle identifier — delete stock launchers from `~/Applications/CrossOver/`
3. Re-create launchers from the patched app (`CrossOver_Endfield_Patch.app`)

### Requirements Checklist

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk / time** | ~5 GB build tree; ~20–60 min build time |
| **GPTK4** *(highly recommended)* | For 120 FPS, ~50% less RAM |

### Build and Deploy Steps

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # builds patched Wine

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# 4. Install Gryphline launcher

# Download from endfield.gryphline.com, use CrossOver → Arknights Endfield → Install Application

# 5. Run the game

# From Gryphline launcher: choose "Launch with DirectX 11" from dropdown next to Start

```text

### Manual Build and Installation

#### Dependencies

| Category | Items |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required |
| **CrossOver** | **26.3**, licensed |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `bison` (≥3.0, must be first on PATH), `mingw-w64`, `meson`, `pkg-config` |

#### Build Steps

```bash

# Step-by-step (if needed)

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts-build-wine.sh build      # make -j
```bash

#### Manual Module Swap

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for cxcompatdb → gnutls → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### GPTK4 Installation (Optional but Recommended)

```bash

# Mount Apple "Evaluation environment for Windows games" DMG

# Then apply via script:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or manual steps (see graphics-performance.md for full details)

```sql

### Bottle Creation Issues

- **Create bottle with patched app AFTER patching**: CrossOver writes creating app's bundle ID into launchers
- **Delete stock launchers** from `~/Applications/CrossOver/` if installed before patching
- **MSync toggle**: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` to disable
- **Metal HUD**: `METAL_HUD=1 ./scripts/create-bottle.sh` (or toggle in patcher app under Tools → Metal HUD…)
- **Backend selection**: GUI → Advanced Settings → Graphics, or set `CX_GRAPHICS_BACKEND` in `cxbottle.conf`

---

## ⚡ Runtime and Performance Problems

### Frame Rate and Settings

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| M3 base (8-core), 14" MBP, 24 GB | Custom; D3DMetal or DXMT — cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

### Thermal and CPU Behavior

- **CPU Utilization**: Expect complete max-out. Rosetta 2 JIT translation + Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures**: ~90 °C under sustained play on actively cooled machines. Normal for this workload; Apple Silicon chips designed for 100–105 °C before throttling.
- **Swap Pressure**: Performance almost entirely dictated by CPU single-core strength and RAM capacity/bandwidth, not GPU. Unified memory means GPU VRAM allocations (5–6 GB) compete directly with OS and game.

### Memory Constraints (16 GB Macs)

- **Quit background apps** before launching (browsers, Discord, Creative Cloud, AI assistants)
- **Cap frame rate** at 60 FPS via in-game setting or `D3DM_MAX_FPS=60`
- **Lower render resolution** to 1080p-class or 70–80% render scale
- **Lower Texture Quality** to Medium or Low (main memory lever)
- **Set Volumetric Fog/Cloud to Very Low/Off** (most expensive GPU effects)
- **Close `Games.exe` (~1 GB)** and `PlatformProcess.exe` (~1.16 GB) resident alongside other apps

### Memory-Pressure Freeze Diagnosis

```bash

# Check swap and free memory

sysctl vm.swapusage
memory_pressure | tail -1

# GPU status

ioreg -r -d
