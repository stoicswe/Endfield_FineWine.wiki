# Running the Game — Endfield_FineWine

> **Section:** Getting Started  
> **Page:** `running_the_game`  
> **Status:** ✅ Working (verified on Apple M4 Pro, macOS 27.0, CrossOver 26.3)

This page covers everything you need to know to **launch and play Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver build produced by this project. It assumes you have already completed the build and deployment steps described in [installation.md](installation.md).

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Launch Methods](#launch-methods)
  - [Method 1: Double-clickable Launcher App (Recommended)](#method-1-double-clickable-launcher-app-recommended)
  - [Method 2: Direct Game Launch](#method-2-direct-game-launch)
  - [Method 3: CrossOver GUI Start Button](#method-3-crossover-gui-start-button)
3. [Graphics Configuration](#graphics-configuration)
4. [Step-by-Step: First Launch](#step-by-step-first-launch)
5. [Troubleshooting While Running](#troubleshooting-while-running)
6. [Performance Expectations](#performance-expectations)
7. [Related Documentation](#related-documentation)

---

## Prerequisites

Before attempting to run the game, confirm the following are in place:

| Requirement | Detail |
|-------------|--------|
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` exists and verifies with `codesign --verify --deep --strict` |
| **Bottle** | `Arknights Endfield` bottle created under `~/Library/Application Support/CrossOver/Bottles/` |
| **Game installed** | Gryphline launcher installed into the bottle and Endfield downloaded through it |
| **Graphics backend** | Bottle set to `DXMT` (recommended) or `D3DMetal` via `CX_GRAPHICS_BACKEND` |
| **Launch flag** | `-force-d3d11` (Endfield must run in DirectX 11 mode) |

If any of these are missing, return to [installation.md](installation.md) and complete steps 1–5 first.

---

## Launch Methods

There are three ways to start the game. **Method 1 is the recommended daily driver.**

### Method 1: Double-clickable Launcher App (Recommended)

The installer and `scripts/make-launcher-app.sh` create a double-clickable **`Arknights Endfield.app`** next to the patched CrossOver (typically in `/Applications`).

```bash

# (Re)create the launcher app at any time

./scripts/make-launcher-app.sh
```bash

**What it does:** Opens the Gryphline launcher (`Launcher.exe`) through the **direct wine path** (`wine --bottle ... --cx-app ...`), bypassing the CrossOver GUI's bottle *Start* button.

**Why this path matters:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from the CrossOver app's bottle *Start* button. It stays up reliably via the direct path. See [docs/15](docs/project-information/15-launcher-qtwebengine-crash.md) for the full investigation.

**Usage:**
1. Double-click **`Arknights Endfield.app`**.
2. The Gryphline launcher opens — log in, install/update the game, and click **Launch**.
3. In the launcher, use the dropdown next to **Start** and select **Launch with DirectX 11** (passes `-force-d3d11`).

> **Tip:** To point the alias at the game executable directly (skipping the launcher once the game is installed):
> ```bash
> ./scripts/make-launcher-app.sh \
>   --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
>   --gfxargs "-force-d3d11"
> ```

### Method 2: Direct Game Launch

Once the game is installed, you can skip the launcher entirely and start `Endfield.exe` directly. This is useful for faster iteration, debugging, or when you don't need the launcher's update flow.

**Using the helper script (recommended):**

```bash

# Light debug logging (Wine errors only — cheap enough to leave on while playing)

./scripts/launch-endfield.sh

# Full CrossOver log (heavy — use for debugging captures)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

**Using wine directly:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

The `launch-endfield.sh` script handles `wineserver` cleanup, graphics arguments, and debug logging for you. See [installation.md → Debug logging](installation.md#debug-logging) for channel details.

### Method 3: CrossOver GUI Start Button

You can launch from the CrossOver GUI by selecting the **Arknights Endfield** bottle and clicking **Start**, but this is **not recommended** for the Gryphline launcher because of the QtWebEngine crash described above.

If you use this path for the game executable directly, ensure the bottle is configured with:
- Graphics backend: `DXMT` or `D3DMetal`
- Launch arguments: `-force-d3d11`

---

## Graphics Configuration

Endfield defaults to **Vulkan/DirectX 12**, both of which fail or render poorly under CrossOver 26.3. You **must** run the game in **DirectX 11**.

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT 0.80); DLSS via MetalFX with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **GPTK4** | Optional — upgrades the separate D3DMetal backend; not required for DXMT |

### Backend Comparison

| Backend | Flag | 3D Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|--------------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full | ✅ Working | ⭐ Best | **Recommended.** Thinnest D3D11→Metal layer |
| **D3DMetal** | `-force-d3d11` | ✅ Full | ✅ Working | 🔶 OK | Functional, but DXMT outperforms it |
| **D3DMetal** | `-force-metal` | ✅ Full | ✅ Working | 🔶 Slower | DirectX 12 path; higher CPU overhead |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS / Upscaling Notes

- **CrossOver 26.3's bundled DXMT 0.80** has an NGX resource-parameter bug that causes a black screen with DLSS. Use **TAAU** or **AMD FSR3** on that build.
- A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS upscaling through MetalFX. FineWine 1.2.3 does **not** ship that DXMT fix.
- GPTK4 upgrades the separate D3DMetal backend; it is **not** loaded by DXMT and should not be expected to change DXMT FPS or shader behavior.

See [graphics-performance.md](graphics-performance.md) for the full backend deep dive and [technical.md](technical.md) for DLSS internals.

---

## Step-by-Step: First Launch

1. **Verify the patched app**
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "OK"
```javascript

2. **Open the launcher**
   Double-click **`Arknights Endfield.app`** (created next to the patched app by the installer).

3. **Install/update the game**
   In the Gryphline launcher, log in and let it download Endfield. Keep the default install location:
```javascript
   C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe
```javascript

4. **Set the renderer to DirectX 11**
   In the launcher, open the dropdown next to **Start** and choose **Launch with DirectX 11**. This persists the `-force-d3d11` flag.

5. **Launch the game**
   Click **Start**. The game should reach the login screen.

6. **(Optional) Launch directly next time**
   ```bash
   ./scripts/launch-endfield.sh
```bash

---

## Troubleshooting While Running

### Launcher opens and immediately closes

**Cause:** The CrossOver GUI's bottle *Start* button crashes the launcher's Chromium/QtWebEngine renderer.

**Fix:** Use the double-clickable **`Arknights Endfield.app`** (Method 1) or `scripts/launch-endfield.sh` (Method 2), both of which use the direct `wine --cx-app` path. See [docs/15](docs/project-information/15-launcher-qtwebengine-crash.md).

### White / blank screen after launch

**Cause:** A game update reset the renderer to Vulkan or DirectX 12.

**Fix:** Force DirectX 11:
- Launcher: dropdown next to Start → **Launch with DirectX 11**
- Direct: add `-force-d3d11` (see Method 2 above)

Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with Apple GPTK copies — that breaks `unityplayer.dll` (Windows error 1114).

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` without the launcher's working directory.

**Fix:** Restore CrossOver's default DLLs and launch via the Gryphline launcher or `launch-endfield.sh` (which sets the correct working directory).

### ACE "driver error 13"

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock CrossOver app instead of the patched one.

**Fix:** Verify you are running `/Applications/CrossOver_Endfield_Patch.app`, not `/Applications/CrossOver.app`. Re-run `./scripts/swap-into-crossover.sh` if the swap was interrupted.

### Game stops launching after an update (`KeBugCheckEx 65636157`)

**Cause:** Late-2026 update replaced `ACE-BASE.sys` with `ACE-CORE*.sys`, which aborts during `DriverEntry`.

**Fix:** Apply the `ace-core/0001–0014` patches (see [docs/14](docs/project-information/14-ace-core-regression.md)). Capture a failure log with `scripts/01-capture-failure.sh` if it persists.

### Two copies of the game running

**Symptom:** `The process cannot access the file…` in `Player.log`.

**Fix:** Quit all Wine processes and start only one instance:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

### Freeze with sound still playing (16 GB Macs)

**Cause:** Memory-pressure freeze; unified memory means GPU VRAM (5–6 GB) competes with system RAM.

**Fix:** Force-quit, close background apps (browsers, Discord, etc.), and relaunch. Lower Texture Quality to Medium or Low. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

### Capture logs for a bug report

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only

# or

DEBUG=1 ./scripts/launch-endfield.sh       # full CrossOver log
```html

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`. For deeper captures, see [scripts/01-capture-failure.sh](../scripts/01-capture-failure.sh).

---

## Performance Expectations

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3:

| Metric | DXMT + `-force-d3d11` + TAAU |
|--------|------------------------------|
| **Max Settings FPS** | ~120 FPS (occasional minor stutters) |
| **RAM Usage** | ~8–12 GB (fluctuates) |
| **GPU Busy** | 55–65% |
| **CPU** | At least one core pinned at ~100% (Rosetta 2 JIT + Unity IL2CPP) |
| **Temperatures** | ~90 °C on actively cooled machines (normal) |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** No active cooling means severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

Performance is **CPU and RAM bound**, not GPU bound. Close browsers, Discord, and other heavy background apps before launching.

See [performance.md](performance.md) and [1
