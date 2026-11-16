# Running the Game

Once [installation](installation.md) is complete and the game is installed, this guide covers how to actually launch and play **Arknights: Endfield** on your Apple Silicon Mac using the patched CrossOver build.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Launching via the Gryphline Launcher (Recommended)](#launching-via-the-gryphline-launcher-recommended)
3. [Direct Launch (Unsupported)](#direct-launch-unsupported)
4. [Graphics Backend Selection](#graphics-backend-selection)
5. [In-Game Graphics Settings](#in-game-graphics-settings)
6. [Performance Optimization](#performance-optimization)
7. [Troubleshooting Launch Issues](#troubleshooting-launch-issues)
8. [Debug Logging](#debug-logging)

---

## Prerequisites

Before running the game, ensure the following are in place:

| Requirement | Status |
|---|---|
| Patched CrossOver app | `/Applications/CrossOver_Endfield_Patch.app` |
| Game bottle | `Arknights Endfield` (Windows 11 64-bit) |
| Gryphline launcher installed | Via CrossOver → *Install Application into Bottle* |
| Game files downloaded | Via the Gryphline launcher |
| Rosetta 2 | Installed (`softwareupdate --install-rosetta --agree-to-license`) |

> **⚠️ Important:** Always use the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), **not** the stock `CrossOver.app`. The stock app does not contain the anti-cheat patches.

---

## Launching via the Gryphline Launcher (Recommended)

The Gryphline launcher is the **supported** way to start the game. It handles updates, working directory setup, and passes the correct renderer flags.

### Step-by-Step

1. **Open the patched CrossOver app:**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Navigate to the bottle:**
  - In the CrossOver window, locate the **`Arknights Endfield`** bottle.
  - Click on it to open the bottle's control panel.

3. **Start the launcher:**
  - Click the **Start** button (or double-click `GRYPHLINK` in the programs list).
  - The launcher window should appear.

   > **⚠️ Known Issue:** The launcher may close immediately when started via the GUI's Start button due to a Chromium/QtWebEngine renderer crash under Wine. See [Troubleshooting](#the-launcher-closes-immediately) for the workaround.

4. **Select DirectX 11:**
  - In the launcher, click the dropdown next to the **Start** button.
  - Select **"Launch with DirectX 11"**.

```sql
   ┌─ Gryphline Launcher ──────────────────────┐
   │                                           │
   │  [ Start ▼ ]                              │
   │       └─ Launch with DirectX 11  ← SELECT │
   │       └─ Launch with Vulkan               │
   │                                           │
   └───────────────────────────────────────────┘
```sql

   > **Why DirectX 11?** The game defaults to DirectX 12, which does **not** work under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL shaders → white screen). DirectX 11 uses the mature D3DMetal/DXMT translation path. See [graphics-performance.md](graphics-performance.md) for details.

5. **Log in and play:**
  - Log into your account.
  - The game will download resources and launch.

### Launcher Workaround (CLI)

If the launcher closes immediately when started from the GUI, use the direct `wine` command:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This bypasses the CrossOver GUI's Start path and runs the launcher directly through Wine. The launcher stays up via this path (verified).

---

## Direct Launch (Unsupported)

> **⚠️ Not supported:** Starting `Endfield.exe` directly, without the Gryphline launcher, is **not a supported way to use FineWine**. On recent game builds it can stop at a black window. These commands are kept for reference only.

### Launch Script

The repository includes a launch script that handles Wine server cleanup, graphics arguments, and debug logging:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Kills any leftover `wineserver` processes
- Appends `-force-d3d11` to the command line
- Optionally captures debug logs (see [Debug Logging](#debug-logging))

You can override the graphics arguments:

```bash
GFXARGS="-force-d3d11 -force-vulkan" ./scripts/launch-endfield.sh
```bash

### Manual Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Graphics Backend Selection

CrossOver supports multiple graphics backends. The backend is selected **per bottle** in `cxbottle.conf` or via the GUI.

### Backend Options

| Backend | Flag | Renderer | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | `Cannot load DXIL conversion library` — white screen |

### Setting the Backend

**Via GUI:**
1. Open the bottle's **Advanced Settings**
2. Go to **Graphics**
3. Select the backend from the dropdown:
  - `Auto` | `DXMT` | `D3DMetal` | `DXVK` | `Wine (wined3d)`

**Via `cxbottle.conf`:**
Edit the bottle's configuration file:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"      # or "d3dmetal", "dxvk"
"WINEMSYNC" = "1"                    # Enable MSync for better sync performance
"DXMT_ENABLE_NVEXT" = "1"            # Enable DLSS via MetalFX (DXMT only)
"D3DM_ENABLE_METALFX" = "1"          # Enable DLSS via MetalFX (D3DMetal only)
```bash

**Via script:**
```bash

# Re-apply bottle settings with a specific backend

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```bash

### DLSS Compatibility

DLSS (Deep Learning Super Sampling) upscaling works through MetalFX, but compatibility depends on the DXMT build:

| DXMT Build | DLSS Status | Recommendation |
|---|---|---|
| **Stock CrossOver 26.3 (DXMT 0.80)** | ❌ Broken (`NGX: missing evaluation parameter Color`) | Use **TAAU** or **AMD FSR3** |
| **DXMT with NGX fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) | ✅ Working | Enable `DXMT_ENABLE_NVEXT=1` and select DLSS in-game |

> FineWine 1.2.3 does **not** ship the DXMT NGX fix. See [technical.md → DLSS under DXMT](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds) for details.

---

## In-Game Graphics Settings

Once the game is running, here are recommended settings for different hardware tiers.

### Recommended Settings (M4 Pro / 24 GB+)

| Setting | Value |
|---|---|
| **Graphics Quality** | Max |
| **Resolution** | Native (2560×1600 or higher) |
| **FPS Cap** | 120 |
| **V-Sync** | Off |
| **Upscaling** | TAAU (stock DXMT) or DLSS (patched DXMT) |
| **Texture Quality** | High |
| **Volumetric Fog/Cloud** | High |
| **Shadow Quality** | High |
| **Anti-Aliasing** | As desired |
| **NVIDIA Reflex** | On |

**Expected:** ~120 FPS on M4 Pro with DXMT + `-force-d3d11`.

### Recommended Settings (16 GB Macs)

| Setting | Value |
|---|---|
| **Graphics Quality** | Very Low → Custom |
| **Resolution** | 1800×1169 ("More Space") or Default |
| **FPS Cap** | 60–120 |
| **V-Sync** | Off |
| **Upscaling** | DLSS → DLAA (D3DMetal) or TAAU (DXMT) |
| **Texture Quality** | **Medium** (main memory lever) |
| **Volumetric Fog/Cloud** | Off / Very Low |
| **Shadow Quality** | Very Low |
| **Scene/Ambient Details** | Low |
| **Vegetation Density** | Low |
| **Screen Space Reflections** | Off |
| **Chromatic Aberration** | Off |

**Expected:** ~45–60 FPS on base M1/M2/M3/M4 with 16 GB.

See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for the full breakdown.

### Settings to Watch

- **Texture Quality** is the main *memory* lever — textures live in unified memory. Drop it first if you experience hitching or freezes.
- **Resolution / anti-aliasing** is GPU work — the GPU usually has headroom.
- **Volumetric Fog and Volumetric Cloud** are expensive GPU effects.
- **"Device Load: Hardware overloaded"** warning can be ignored — the game judges the spoofed NVIDIA adapter and a Rosetta-bound main thread.

---

## Performance Optimization

### General Tips

1. **Close background apps** — browsers, Discord, chat apps. Every gigabyte another app holds is a gigabyte the memory compressor has to juggle.
2. **Use `-force-d3d11`** (or select "Launch with DirectX 11" in the Gryphline launcher).
3. **Enable MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).
4. **Cap the frame rate** to 60 or 120 in-game for steadier pacing.
5. **Quit the launcher** after the game starts if memory is tight (the launcher's `Games.exe` uses ~1 GB).

### DXMT vs D3DMetal

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod Support** | ✅ | ✅ |

DXMT uses roughly **half the RAM** of D3DMetal, making it viable on 16 GB machines.

### Thermal Note

Expect CPU to be **completely maxed out** under Rosetta 2 translation. Temperatures of **~90 °C** are normal on actively cooled machines (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is OFF-LIMITS** (no active cooling).

---

## Troubleshooting Launch Issues

### The Launcher Closes Immediately

**Symptom:** The Gryphline launcher window appears for 1–2 seconds then closes when started from the CrossOver GUI's Start button.

**Root cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path with `0xe0000008` (Chromium's out-of-memory fatal). Instrumented Wine syscalls show **no failing Wine call** — this is a Chromium-on-Wine renderer incompatibility, not an ACE or Wine module issue.

**Workaround:** Start the launcher through the direct `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) for the full investigation.

### White / Blank Screen

**Symptom:** The game launches but shows a white or blank screen.

**Root cause:** A game update reset the renderer to **DirectX 12**, which does not work under CrossOver 26.3.

**Fix:**
1. Run the game in **DirectX 11** — select "Launch with DirectX 11" in the launcher, or pass `-force-d3d11`.
2. **Vulkan** also works through the patched MoltenVK.

> Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

### Black Window on Direct Launch

**Symptom:** Starting `Endfield.exe` directly (without the launcher) results in a black window.

**Fix:** Use the Gryphline launcher instead. Direct launches are not supported and can stop at a black window on recent game builds.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** macOS reports the patched app as damaged on launch.

**Fix:** The bundle's signature seal is missing or broken. Re-run the swap script:

```bash
./scripts/swap-into-crossover.sh
```bash

This re-seals the bundle. If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Game Launched from Stock CrossOver

**Symptom:** Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the **stock** CrossOver.

**Fix:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Delete the stock app's launchers from `~/Applications/CrossOver/…` and re-create the bottle and launcher from `CrossOver_Endfield_Patch.app`.

### Two Copies of the Game Running

**Symptom:** Two instances of the game are running simultaneously.

**Fix:** They fight over the same files. Quit both and start one.

### ACE "Driver Error 13"

**Symptom:** The game fails with an ACE anti-cheat error.

**Fix:** Verify that:
1. You are launching from the **patched** CrossOver app
2. The patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are in place
3. The bottle was created **after** patching

### DXMT: Enabling DLSS Turns the Scene Black

**Symptom:** With DXMT and DLSS enabled, the scene goes black with `NGX: missing evaluation parameter Color`.

**Fix:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** instead.

### Memory-Pressure Freeze

**Symptom:** The game freezes while sound continues playing, especially on
