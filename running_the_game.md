# Running Arknights: Endfield

This guide covers launching and playing **Arknights: Endfield** on Apple Silicon Macs using the FineWine project. Choose the method that matches your setup: **FineWine (standalone)** or **FineWine Patcher (patched CrossOver)**.

---

## Quick Reference

| Method | Best For | Requirements |
|--------|----------|--------------|
| **FineWine (standalone)** | Most users; no CrossOver license needed | macOS 26+, Apple Silicon |
| **FineWine Patcher** | Existing CrossOver 26.3 license holders | macOS 15+, CrossOver 26.3 (licensed), Rosetta 2 |

---

## Method 1: FineWine (Standalone) — Recommended

FineWine is a self-contained menu bar app with its own Wine runtime (ARM64 Wine + FEX for x64). It requires **no CrossOver license** and **no Rosetta 2**.

### Prerequisites

- **macOS 26 (Tahoe) or newer**
- **Apple Silicon Mac** (M1/M2/M3/M4)
- **Arknights: Endfield** Windows installer (from [endfield.gryphline.com](https://endfield.gryphline.com))

### Step-by-Step

#### 1. Install FineWine

```bash

# Download from releases

# https://github.com/stoicswe/Endfield_FineWine/releases/latest

# Unzip and move to Applications

mv FineWine.app /Applications/
```text

#### 2. Create a Prefix

1. Open **FineWine** from the menu bar → **Manager Window**
2. Click **New Prefix**
3. Choose profile: **Arknights: Endfield** (optimized defaults) or **Standard**
4. Name it (e.g., `Endfield`)
5. Click **Create**

#### 3. Install the Game

1. Right-click your prefix → **Run Installer…**
2. Select the downloaded `GRYPHLINK_<version>.exe`
3. Complete the Gryphline launcher installation (default path is fine)
4. The launcher appears in the prefix's program list

#### 4. Launch the Game

**From FineWine Manager:**
- Select the prefix → double-click **GRYPHLINK Launcher** → in launcher, choose **Launch with DirectX 11** from the dropdown next to **Start**

**From Menu Bar:**
- Click FineWine menu bar icon → **Endfield** → **GRYPHLINK Launcher** → **Launch with DirectX 11**

**Create a Dock/Launchpad App (Optional):**
- Right-click the launcher in the prefix → **Make Shortcut App**
- Appears in `~/Applications/FineWine/` for Finder, Launchpad, and Dock

---

## Method 2: FineWine Patcher (Patched CrossOver)

Use this if you own a **CrossOver 26.3 license**. The patcher creates a patched copy of CrossOver that runs Endfield's ACE anti-cheat.

### Prerequisites

- **macOS 15 (Sequoia) or newer**
- **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Rosetta 2** installed: `softwareupdate --install-rosetta --agree-to-license`
- **Arknights: Endfield** Windows installer

### Step-by-Step

#### 1. Install CrossOver 26.3 and Rosetta 2

```bash

# Install Rosetta 2 (required for x86_64 translation)

softwareupdate --install-rosetta --agree-to-license

# Install CrossOver 26.3 from CodeWeavers

# https://www.codeweavers.com/crossover

```text

#### 2. Run FineWine Patcher

1. Download **FineWine Patcher** from [releases](https://github.com/stoicswe/Endfield_FineWine/releases/latest)
2. Open **FineWine Patcher.app**
3. Choose **Automated Setup…** (recommended for fresh installs)
  - Creates patched copy: `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally installs GPTK4/D3DMetal 4 (mount Apple's DMG when prompted)
  - Creates bottle `Arknights Endfield` in the patched app
  - Starts the Gryphline installer
4. Or choose **Create Patched Copy…** only, then manually create bottle

> **⚠️ Critical: Order Matters**
> Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps every launcher with the creating app's bundle ID. Launchers made in stock CrossOver will open stock CrossOver.

#### 3. Launch the Game

1. Open **CrossOver_Endfield_Patch.app** (not the original CrossOver)
2. Select bottle **Arknights Endfield**
3. Click **Start** next to **GRYPHLINK Launcher** → choose **Launch with DirectX 11** from dropdown

**If launcher window closes immediately:**
The Chromium/QtWebEngine renderer crashes on the GUI path. Use the command line instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Launch Options & Graphics Settings

### Required: DirectX 11

Endfield defaults to Vulkan/DirectX 12, which **does not work** under CrossOver/Wine on macOS. You **must** use DirectX 11:

- **In Gryphline Launcher:** Dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`)
- **Command line:** Add `-force-d3d11` to `Endfield.exe` launch arguments

### Recommended Graphics Backend

| Backend | Setting | Performance | Notes |
|---------|---------|-------------|-------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | ⭐ Best (120 FPS on M4 Pro) | Direct D3D11→Metal; use TAAU/FSR3 on stock DXMT |
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` + `-force-d3d11` | Good | Apple's D3DMetal; enable DLSS via MetalFX |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` + `-force-d3d11` | Slower | D3D11→Vulkan→MoltenVK; no DLSS |

**FineWine (standalone):** DXMT is default. Select in prefix settings → Graphics → **DXMT**.

**FineWine Patcher:** Set in CrossOver bottle → Advanced Settings → Graphics → **DXMT**.

### Upscaling

| Backend | Upscaler | How to Enable |
|---------|----------|---------------|
| DXMT (stock) | **TAAU** or **AMD FSR3** | In-game settings → Image Enhancement |
| DXMT (patched NGX fix) | **DLSS via MetalFX** | Bottle setting: `DXMT_ENABLE_NVEXT=1` + in-game DLSS |
| D3DMetal | **DLSS via MetalFX** | Bottle setting: `D3DM_ENABLE_METALFX=1` + in-game DLSS |
| Vulkan | **TAAU** or **AMD FSR3** | In-game settings (no DLSS) |

> **Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS. Use TAAU/FSR3 until fixed. See [technical.md#dlss-under-dxmt](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Other Recommended Settings

- **MSync:** Enable (default in FineWine; `WINEMSYNC=1` in bottle)
- **High Resolution Mode:** **Disable** (causes white screen)
- **Frame Rate Cap:** 60 FPS recommended for stability on base M-series
- **Texture Quality:** Medium/Low on 16 GB Macs (main memory lever)
- **Volumetric Fog/Cloud:** Low or Off (expensive GPU effects)

---

## Performance Expectations

| Mac Tier | Settings | Expected FPS |
|----------|----------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + TAAU | 45–60 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

> **MacBook Air Warning:** No active cooling → severe thermal throttling. Expect 90°C, frame rates that start high and drop after minutes. Use 16 GB+ RAM, lower settings, frame cap, cooling pad.

### 16 GB Macs — Memory Pressure

On 16 GB unified memory, the game's GPU allocations (5–6 GB) compete with system RAM. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for:
- Settings that play well (Very Low + Texture Medium + DLSS DLAA)
- Recognizing the **memory-pressure freeze** (picture freezes, sound continues, swap >6 GB)
- Workarounds: quit background apps, cap FPS at 60, lower render scale

---

## Troubleshooting Quick Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to DirectX 12 after update | Use **Launch with DirectX 11** in launcher |
| **Black screen with DLSS on DXMT** | CrossOver 26.3 DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3** instead |
| **Launcher opens then closes** | QtWebEngine renderer crash on GUI path | Launch via `wine --cx-app Launcher.exe` command |
| **Opens stock CrossOver** | Launcher created before patching | Delete `~/Applications/CrossOver/*`, reinstall from patched app |
| **"Damaged app" / exit 137** | Broken code signature | Re-run `swap-into-crossover.sh` or re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Patched modules not loading | Verify patched app launched; check `ntdll.so` rpath |
| **Freeze with sound (16 GB)** | Memory pressure freeze | Force-quit, free RAM, relaunch; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Vulkan: bushes/grass stretched** | Stale pipeline cache after MoltenVK update | Delete `vulkan_pso_cache.bin` in prefix's `LocalLow/Gryphline/Endfield/` |

---

## Advanced: Command Line Launch

### FineWine (standalone)

```bash

# Via FineWine's wine (from menu bar → prefix → Run Command)

wine "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

### FineWine Patcher (patched CrossOver)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch launcher (recommended)

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Direct game launch (UNSUPPORTED — may black screen on new builds)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Light (errors only — safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full (heavy — for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom channels via wine directly

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+seh,+loaddll" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** Use `--debugmsg` not `WINEDEBUG` — CrossOver's wrapper overwrites `WINEDEBUG`.

---

## Steam / NotProton Integration

Run Endfield through Steam using NotProton with the FineWine-patched CrossOver:

```bash

# Register FineWine as a Steam compatibility tool

./scripts/notproton-register.sh

# Then in Steam:

# 1. Right-click Endfield → Properties → Compatibility

# 2. Check "Force compatibility tool" → Select "CrossOver 26.3 - Endfield FineWine - Rosetta"

# 3. Launch Options: -force-d3d11 (ONLY this, no %command% or env vars)

# 4. Play

```bash

See [notproton.md](notproton.md) for full details.

---

## Mods (EFMI / XXMI Launcher)

Character mods via 3DMigoto/EFMI work on **DXMT + DirectX 11**:

1. Install XXMI Launcher + EFMI in the prefix
2. Configure `d3dx.ini` `[System] proxy_d3d11` to chain to CrossOver's DXMT `d3d11.dll`
3. Enable **Launch with DirectX 11** in Gryphline launcher
4. Mods load on first character view (brief shader compile flash)

See [mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md) for chain configuration.

---

## Related Documentation

| Document | Covers |
|----------|--------|
| [installation.md](installation.md) | Full build/deploy/bottle creation (scripted + manual) |
| [graphics-performance.md](graphics-performance.md) | Backend comparison, GPTK4, Vulkan, performance tuning |
| [troubleshooting.md](troubleshooting.md) | Detailed failure modes and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac settings and freeze diagnosis |
| [technical.md](technical.md) | Architecture, Rosetta fixes, anti-cheat patches, graphics pipeline |
| [notproton.md](notproton.md) | Steam/NotProton integration |

---

## Support & Reporting Issues

1. **Capture a failure log:**
   ```bash
   ./scripts/01-capture-failure.sh
```bash
2. **Include:**
  - macOS version (`sw_vers`)
  - CrossOver/FineWine version
  - Chip (M1/M2/M3/M4, Pro/Max/base)
  - RAM
  - Which method (FineWine standalone / Patcher)
  - Launch path (launcher / direct / Steam)
3. **Open issue:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

---

## Ethics & Legal Reminder

> ⚠️ **This is compatibility work (like Valve's Proton), not a cheat or bypass.**
> - No in-game advantage, no modified game logic, no DRM circumvention
> - Runs the game's own anti-cheat (ACE) uninterrupted
> - May violate Terms of Service — use at your own risk
> - Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
> - You must own the game
