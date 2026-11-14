# Running the Game

How to launch and play **Arknights: Endfield** on your Apple Silicon Mac using the patched CrossOver build.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Launching via the Gryphline Launcher (Recommended)](#launching-via-the-gryphline-launcher-recommended)
3. [Launch Options and Graphics Settings](#launch-options-and-graphics-settings)
4. [Direct Game Launch (Unsupported)](#direct-game-launch-unsupported)
5. [Selecting a Graphics Backend](#selecting-a-graphics-backend)
6. [In-Game Graphics Settings](#in-game-graphics-settings)
7. [Troubleshooting Launch Issues](#troubleshooting-launch-issues)
8. [Performance Tips](#performance-tips)

---

## Prerequisites

Before you can run the game, ensure you have completed the [installation steps](installation.md):

- ✅ **Patched CrossOver** installed at `/Applications/CrossOver_Endfield_Patch.app`
- ✅ **Bottle** named `Arknights Endfield` created (Windows 11 64-bit)
- ✅ **Gryphline launcher** installed into the bottle
- ✅ **Game files** downloaded by the launcher
- ✅ **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)

> [!IMPORTANT]
> Always start the game from the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), **not** the stock CrossOver. The stock app does not contain the anti-cheat patches.

---

## Launching via the Gryphline Launcher (Recommended)

The **supported** way to run the game is through the Gryphline launcher, which handles game updates, working directory setup, and session management.

### Step-by-Step

1. **Open the patched CrossOver app:**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Navigate to the bottle:** In the CrossOver window, click on the **Arknights Endfield** bottle.

3. **Start the launcher:** Click the **Start** button next to the GRYPHLINK entry.

   > ⚠️ **Known Issue:** The launcher may crash when started through the CrossOver GUI's Start button due to a Chromium/QtWebEngine renderer issue. See [Troubleshooting](#the-gryphline-launcher-closes-immediately) for the workaround.

4. **Select DirectX 11:** In the launcher's dropdown next to the Start button, choose **"Launch with DirectX 11"**.

```sql
   ┌─────────────────────────────────────┐
   │  [Start ▼]                          │
   │  └─ Launch with DirectX 11  ◄── SELECT THIS
   │  [Settings]  [Exit]                 │
   └─────────────────────────────────────┘
```sql

5. **Log in and play:** The game will launch. Log in with your account and start playing.

### Why DirectX 11?

Endfield defaults to **DirectX 12** or **Vulkan**, but:

- **DirectX 12** fails under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL shaders → white/blank screen)
- **Vulkan** works through MoltenVK but has known issues with swapchain recreation
- **DirectX 11** uses the mature D3DMetal/DXMT translation path and is the most-tested configuration

> [!NOTE]
> A game update can reset the renderer back to DirectX 12, causing a white screen. If this happens, re-select **Launch with DirectX 11**.

---

## Launch Options and Graphics Settings

### CrossOver Bottle Settings

Before launching, verify your bottle's graphics settings. Open the bottle's **Advanced Settings → Graphics**:

| Setting | Recommended Value | Notes |
|---|---|---|
| **Graphics Backend** | `d3dmetal` or `dxmt` | See [Selecting a Graphics Backend](#selecting-a-graphics-backend) |
| **DLSS (MetalFX)** | `On` (D3DMetal) or `On` (DXMT with NGX fix) | DLSS through MetalFX; see below |
| **MSync** | `On` | Improves performance and stability |
| **High Resolution Mode** | `Off` | Causes a white screen |

These settings are stored in the bottle's `cxbottle.conf`:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
"DXMT_ENABLE_NVEXT" = "1"    # For DXMT backend
"D3DM_ENABLE_METALFX" = "1"  # For D3DMetal backend
```python

### DLSS Under DXMT

> [!IMPORTANT]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug** that causes a black screen when DLSS is enabled in Endfield. Use **TAAU** or **AMD FSR3** with that build.
>
> A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine does not ship that DXMT fix.

### Command-Line Launch Options

When launching via the direct `wine` command, you can pass additional flags:

```bash

# Force DirectX 11 (recommended)

wine Endfield.exe -force-d3d11

# Force Vulkan

wine Endfield.exe -force-vulkan

# Debug logging

WINEDEBUG=+all wine Endfield.exe -force-d3d11
```bash

---

## Direct Game Launch (Unsupported)

> ⚠️ **Not supported:** Starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

### Launch Script

The repository includes a launch script that handles wineserver cleanup, graphics args, and debug logging:

```bash
./scripts/launch-endfield.sh
```bash

### Manual Direct Launch

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch with DirectX 11

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11

# With debug logging

DEBUG=1 "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug Logging

To capture a debug log from a direct launch:

```bash

# Light logging (errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

When launching via the `wine` command directly, pass channels with `--debugmsg` (e.g., `--debugmsg err+all`), **not** `WINEDEBUG`. CrossOver's wrapper overwrites that variable.

---

## Selecting a Graphics Backend

CrossOver supports multiple graphics backends. Choose based on your needs:

### Backend Comparison

| Backend | Flag | Rendering | Mod Support | Performance | Best For |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** — smooth, fast, lower memory |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 Slower | DLSS via MetalFX, GPTK4 upgrade path |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Not recommended for Endfield |
| **Vulkan** | `-force-vulkan` | ✅ Full 3D | N/A | 🔶 Good | Alternative renderer via MoltenVK |

### Setting the Backend

**Via CrossOver GUI:**
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Choose your backend from the dropdown

**Via `cxbottle.conf`:**
```bash

# Edit the bottle's config file

nano ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

# Set or change:

"CX_GRAPHICS_BACKEND" = "dxmt"
```bash

**Via script (after bottle creation):**
```bash
BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```bash

### DXMT vs D3DMetal

| Metric | D3DMetal | DXMT |
|---|---|---|
| RAM Usage | ~16 GB | ~8–12 GB |
| Max Settings FPS | Playable but lower | **120 fps** |
| Upscaling | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |
| GPTK4 Required | Recommended | Not required |

> [!TIP]
> **DXMT is recommended** for most users. It uses significantly less memory (up to 50% reduction), making the game viable on 16 GB machines. GPTK4 is not required for DXMT since it has its own D3D11→Metal implementation.

---

## In-Game Graphics Settings

Once the game is running, adjust these settings for best performance:

### Recommended Settings (16 GB Macs)

Based on [measured performance on 16 GB Macs](14-performance-on-16gb-macs.md):

| Setting | Recommended Value |
|---|---|
| **Graphics Quality** | Very Low (then customize) |
| **Resolution** | 1800×1169 or 1080p-class |
| **FPS Cap** | 60 or 120 |
| **Texture Quality** | Medium (main memory lever) |
| **Volumetric Fog/Cloud** | Off or Very Low |
| **Shadow Quality** | Very Low |
| **Ambient Occlusion** | Very Low |
| **Screen Space Reflections** | Off |
| **Image Enhancement** | DLSS → DLAA (D3DMetal) or TAAU (DXMT) |
| **NVIDIA Reflex** | On |

### Settings to Avoid on Memory-Constrained Macs

- **High Texture Quality** — textures live in unified memory
- **High Resolution/AA** — GPU work, but the GPU has headroom on most Macs
- **Volumetric Fog and Cloud** — expensive GPU effects

> [!NOTE]
> The in-game **"Device Load: Hardware overloaded"** warning can be ignored. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread — it's not an actual problem.

---

## Troubleshooting Launch Issues

### The Gryphline Launcher Closes Immediately

**Symptom:** The launcher opens for 1–2 seconds then closes when started from the CrossOver GUI's Start button.

**Root Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path with `0xe0000008` (Chromium's out-of-memory fatal code). Instrumented Wine syscalls show **no failing call** — this is a Chromium-under-Wine renderer incompatibility, not an ACE or Wine module issue.

**Workaround:** Start the launcher through the direct `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This invocation stays up, while the GUI path dies. Use it to install, update, and play.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

### White or Blank Screen

**Symptom:** The game launches but shows a white/blank screen.

**Cause:** A game update reset the renderer to **DirectX 12**, which does not work under CrossOver 26.3.

**Fix:** Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to Start)
- Or launch with `-force-d3d11`

**Do NOT** "fix" this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

### Black Screen on Direct Launch

**Symptom:** Starting `Endfield.exe` directly (including `scripts/launch-endfield.sh`) results in a black window.

**Fix:** Direct launches are not a supported way to use FineWine. Start the game from the Gryphline launcher instead.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** macOS reports the patched app as damaged, or binaries are killed with exit 137.

**Cause:** The patched bundle's signature seal is missing or broken.

**Fix:** Re-run the swap script:

```bash
./scripts/swap-into-crossover.sh
```bash

This re-seals the bundle. If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md)

### ACE "Driver Error 13"

**Symptom:** The game fails to launch with an ACE driver error.

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock CrossOver instead of the patched one.

**Fix:**
1. Verify you are launching from `CrossOver_Endfield_Patch.app`, not `CrossOver.app`
2. Verify the swap paths — the patched modules should be at:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

### Game Runs But Log Shows `KeBugCheckEx 65636154`

**Symptom:** `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` in the log, but the game plays normally.

**Status:** **Harmless for gameplay.** `65636154` decodes to `"Tace"` — ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is **not** actually running.

**Details:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md)

### DXMT: DLSS Turns the Scene Black

**Symptom:** Enabling DLSS with DXMT produces `NGX: missing evaluation parameter Color` and a black scene.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers.

**Fix:** Use **TAAU** or **AMD FSR3** instead of DLSS with the stock DXMT build.

**Details:** [technical.md → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds)

### Two Copies of the Game Running

**Symptom:** Two instances of the game are running simultaneously.

**Cause:** An unsupported direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files.

**Fix:** Quit both and start only one.

### Freeze with Sound Still Playing (16 GB Macs)

**Symptom:** The game freezes while audio continues playing.

**Cause:** The [memory-pressure freeze](14-performance-on-16gb-macs.md#the-memory-pressure-freeze). Swap climbs to several GB with free memory near zero.

**Fix:** Force-quit `Endfield.exe` (progress is saved server-side), free memory by closing background apps, and relaunch.

---

## Performance Tips
