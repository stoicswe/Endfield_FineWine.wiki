# Endfield_FineWine Troubleshooting Documentation

## Overview

This document provides comprehensive troubleshooting guidance for **Arknights: Endfield** running on Apple Silicon macOS via the Endfield_FineWine patched CrossOver Wine build. It covers common errors, diagnostic procedures, installation issues, runtime problems, configuration, debugging, and support escalation.

> **⚠️ Important:** This documentation assumes you have a working Endfield_FineWine installation. If you're experiencing issues getting the game to launch, start with the [installation guide](installation.md) and [13-working-solution.md](13-working-solution.md).

---

## 1. Common Error Messages and Solutions

### 1.1 White/Blank Screen After Game Update

**Symptoms:** Game was working, then a late-2026 update reset the renderer to DirectX 12, resulting in a white/blank screen.

**Solution:**
- The game defaults to Vulkan/DX12; DX12 fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders → white screen).
- **Fix:** Run the game in DirectX 11 mode:
  - Use the Gryphline launcher's **Launch with DirectX 11** dropdown next to the Start button
  - Or launch with `-force-d3d11` flag
- If using Vulkan, ensure you have the patched MoltenVK 1.4.2+ (included by default via `swap-into-crossover.sh`)

### 1.2 Black Window When Starting `Endfield.exe` Directly

**Symptoms:** Launching `Endfield.exe` directly (without the Gryphline launcher) results in a black window that doesn't recover.

**Solution:**
- **Not supported:** Direct launches are not a supported way to use FineWine
- Start the game from the Gryphline launcher instead
- If the launcher's window closes immediately, use the direct `wine` path:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### 1.3 ACE "driver error 13"

**Symptoms:** Game fails to launch with ACE initialization failure.

**Solution:**
- Verify you're using the patched CrossOver (`CrossOver_Endfield_Patch.app`), not stock CrossOver
- Ensure all three patched modules are present: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
- Run `./scripts/notproton-register.sh` to verify module presence
- If the issue persists, capture a failure log with `scripts/01-capture-failure.sh`

### 1.4 DLSS Turns Scene Black

**Symptoms:** Enabling DLSS in-game turns the scene black with `NGX: missing evaluation parameter Color`.

**Solution:**
- CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug
- **Use TAAU or AMD FSR3** with stock DXMT 0.80
- For DLSS support, you need a DXMT build with the [NGX fix](https://github.com/3Shain/dxmt/pull/235)
- FineWine 1.2.3 alone does not include this DXMT fix

### 1.5 Vulkan Black Screen After FPS/V-Sync Change

**Symptoms:** Game launches in Vulkan but turns black after changing FPS or V-Sync settings.

**Solution:**
- Upgrade to MoltenVK 1.4.2+ (default in `swap-into-crossover.sh`)
- If using older MoltenVK, delete the game's pipeline cache:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
- With patched MoltenVK, Vulkan works but may have TAAU/FSR3 artifacts

### 1.6 Game Runs but Shows ACE Services as STOPPED

**Symptoms:** Game launches and is playable, but ACE services report as STOPPED with exit code 1067.

**Solution:**
- This is **harmless for gameplay** - the user-mode ACE process stays connected
- The kernel component (`ACE-CORE*.sys`) registers callbacks that Wine doesn't fully deliver, causing a timed watchdog bugcheck (`0x65636154`/"Tace")
- The `ace-core` patches in this repo address this, but even without them, gameplay continues normally
- See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for details

### 1.7 Launcher Crashes Immediately (QtWebEngine)

**Symptoms:** Gryphline launcher opens then immediately closes.

**Solution:**
- This is a Chromium/QtWebEngine renderer crash, **not** an ACE issue
- **Workaround:** Launch through the direct `wine` path instead of the GUI Start button:
  ```bash
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
- Or use `scripts/launch-endfield.sh` with appropriate flags

### 1.8 Memory-Pressure Freeze on 16 GB Macs

**Symptoms:** Game freezes while sound continues playing; swap usage climbs past 6 GB with near-zero free memory.

**Solution:**
- Force-quit `Endfield.exe` (progress is saved server-side)
- Relaunch with background apps closed
- Cap frame rate at 60 FPS or use `D3DM_MAX_FPS=60`
- Lower texture quality and resolution
- See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed analysis

### 1.9 High Resolution Mode Causes White Screen

**Symptoms:** Enabling High Resolution Mode in bottle settings results in a white screen.

**Solution:**
- Leave High Resolution Mode **off** (this is a known issue, documented in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### 1.10 Two Copies of Game Running

**Symptoms:** Both an unsupported direct `launch-endfield.sh` start and one from the launcher are running, fighting over files.

**Solution:**
- Quit both instances
- Start only one (preferably from the Gryphline launcher)

---

## 2. Diagnostic Steps and Tools

### 2.1 Capturing Failure Logs

#### Using `scripts/01-capture-failure.sh`

```bash
./scripts/01-capture-failure.sh
```python
- This script captures the full diagnostic log
- Uses `CX_LOG` + `--wait-children` for complete output
- Piped output gets plain logs; set `NO_UI=1` to force plain output

#### Manual Log Capture

```bash

# Full log with CX_LOG

CX_LOG="$HOME/endfield-cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+loaddll,+seh,+virtual" \
    --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
    > ~/endfield-launch.log 2>&1

# Lightweight: only error channels

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > wine.log 2>&1
```bash

### 2.2 System Monitoring Tools

#### Memory and Swap

```bash
sysctl vm.swapusage                           # Swap usage
memory_pressure | tail -1                     # System-wide free percentage
top -l 1 -o mem -n 10 -stats command,mem      # Biggest memory users
```bash

#### GPU Statistics

```bash
ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

#### Game Thread CPU

```bash
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

#### Sample Call Stacks

```bash
sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1   # 5s of call stacks
```bash

### 2.3 Metal Performance HUD

Enable real-time FPS, frame timing, and Metal memory:
- Via **Tools → Metal HUD…** in the FineWine Patcher app
- Or set `METAL_HUD=1` when running `scripts/create-bottle.sh`
- Restart the bottle after toggling

### 2.4 File System Tracing

```bash
sudo fs_usage -f filesys   # Monitor file system operations

# May need: sudo -v first to reuse ticket

```bash

---

## 3. Installation and Setup Issues

### 3.1 Fresh Install Order Matters

**Problem:** Installing the game before patching CrossOver creates launchers bound to the stock app.

**Solution:**
1. **Patch CrossOver first** using the FineWine Patcher or `./scripts/swap-into-crossover.sh`
2. Create the bottle and install the Gryphline launcher **from the patched app**
3. Delete any stock CrossOver launchers from `~/Applications/CrossOver/...`
4. Re-create launchers from `CrossOver_Endfield_Patch.app`

> **Automated Setup:** The Patcher's **Automated Setup…** does the whole fresh install: creates patched copy, optionally installs GPTK4, creates the bottle, and starts the installer.

### 3.2 Code-Signing and Bundle Seal Issues

**Problem:** `CrossOver_Endfield_Patch is damaged and can't be opened` / binaries killed with exit 137.

**Solution:**
- The patched bundle's signature seal must be valid
- Re-seal the bundle:
  ```bash
  xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
  xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
  codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash
- If macOS refuses modification (App Management), use the scripted path which builds a fresh copy
- Never just delete the seal - a broken seal gets flagged as "damaged" and kills all binaries

### 3.3 GPTK4 Installation

**Problem:** Needing Apple's Game Porting Toolkit 4 for best performance.

**Solution:**
- Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- Sign in with Apple ID (free Developer account historically sufficient)
- The file is **"Evaluation environment for Windows games 4.x"**
- **Scripted install:** Mount the DMG, then run:
  ```bash
  GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
- **Manual install:** Replace D3DMetal libraries and re-sign (see [technical.md](technical.md) for detailed steps)
- **CXPatcher/Procyon:** Alternative tools that handle GPTK integration

### 3.4 Bottle Creation Issues

**Problem:** Bottle created in stock CrossOver keeps opening the stock app.

**Solution:**
- Always create bottles with the **patched** CrossOver app
- If you installed the launcher before patching, remove stock launchers and re-create from `CrossOver_Endfield_Patch.app`
- Use `UPDATE=1 ./scripts/create-bottle.sh` to re-apply settings to an existing bottle

### 3.5 Launcher Registration in Steam (NotProton)

**Problem:** FineWine integration with Steam/NotProton not working.

**Solution:**
- Run `./scripts/notproton-register.sh` from the repository root
- Verify the patched CrossOver app path
- Restart Steam so it re-scans `compatibilitytools.d`
- Select "CrossOver 26.3 - Endfield FineWine - Rosetta" in Steam's compatibility dropdown

---

## 4. Runtime and Performance Problems

### 4.1 Frame Rate and Quality Settings

#### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with NGX fix |
| **MSync** | On (already configured by `create-bottle.sh`) |

#### Performance Tiers

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core, 24 GB) | Custom; D3DMetal or DXMT — cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

### 4.2 Thermal and CPU Behavior

#### Expected Behavior

- **CPU:** Expect to be **completely maxed out** — Rosetta 2 JIT translation + Unity
