# Running the Game

> **Section:** Getting Started · **Page:** `running_the_game` · **Project:** Endfield_FineWine
>
> This page covers everything you need to know to **launch and play Arknights: Endfield** on Apple Silicon macOS once the patched CrossOver build and bottle are in place. It assumes you have already completed the steps in [installation.md](installation.md) — i.e. you have `/Applications/CrossOver_Endfield_Patch.app`, the `Arknights Endfield` bottle, and the game installed via the Gryphline launcher.

---

## 1. Before You Launch

Make sure the following are true:

| Requirement | Detail |
|-------------|--------|
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` exists and verifies (`codesign --verify --deep --strict`). Do **not** use the stock `CrossOver.app`. |
| **Bottle** | A bottle named `Arknights Endfield` (Windows 11 64-bit) exists under `~/Library/Application Support/CrossOver/Bottles/`. |
| **Game installed** | The Gryphline launcher has been installed into the bottle and has downloaded the game files. |
| **Graphics backend** | The bottle is set to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) with **DLSS (MetalFX)** enabled if you have a DXMT build with the NGX fix; otherwise use **TAAU** or **AMD FSR3**. See [Graphics & Performance](graphics-performance.md). |
| **Rosetta 2** | Installed (`softwareupdate --install-rosetta --agree-to-license`). |

> [!IMPORTANT]
> **MacBook Air is OFF-LIMITS.** The Air has no active cooling. Sustained Rosetta 2 translation drives the chip to ~90 °C and causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## 2. Launch Methods

There are three supported ways to start the game, in order of recommendation.

### Method A — Double-click `Arknights Endfield.app` (Recommended)

The installer/Patcher creates a double-clickable **`Arknights Endfield.app`** next to the patched CrossOver (typically in `/Applications`). You can also (re)create it at any time:

```bash
./scripts/make-launcher-app.sh
```bash

**What it does:** opens the **Gryphline launcher** (`Launcher.exe`) through the *direct* wine path (`wine --bottle … --cx-app …`), bypassing the CrossOver GUI's bottle **Start** button.

**Why this path matters:** the launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from the CrossOver app's bottle Start button. The direct path stays up, so you can install, update, and start the game from the launcher normally.

> See [docs/15 — Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md) for the full investigation.

**To point the alias at the game executable instead of the launcher** (once the game is installed and you want to skip the launcher):

```bash
./scripts/make-launcher-app.sh \
  --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --gfxargs "-force-d3d11"
```bash

---

### Method B — `scripts/launch-endfield.sh` (Direct Game Launch)

Use this to start **`Endfield.exe` directly**, skipping the launcher entirely. The script handles `wineserver` cleanup, graphics arguments, and optional debug logging.

```bash

# Default run (errors-only logging, cheap enough to leave on while playing)

./scripts/launch-endfield.sh

# Full CrossOver log (heavy — use for debugging only)

DEBUG=1 ./scripts/launch-endfield.sh

# Light Wine error logging

DEBUG=light ./scripts/launch-endfield.sh
```bash

The script appends `-force-d3d11` automatically. You can override graphics args with the `GFXARGS` environment variable:

```bash
GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh   # experimental Vulkan path
```bash

> [!TIP]
> If you launch `bin/wine` yourself, pass debug channels with `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG`. CrossOver's wrapper overwrites `WINEDEBUG` with its own default channel list.

---

### Method C — Invoke Wine Directly

For advanced users who want full control:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

To kill a stuck game or launcher process:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" \
"$CXR/bin/wineserver" -k
```bash

---

## 3. Graphics Configuration (Critical)

Endfield **must** run in **DirectX 11** mode under CrossOver. The game defaults to Vulkan/DirectX 12, both of which fail to render (white screen, `Cannot load DXIL conversion library`, or MoltenVK swapchain bugs).

### Recommended Setup (October 2026)

| Setting | Value |
|---------|-------|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **Bottle backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT 0.80); DLSS via MetalFX only with the NGX fix |
| **GPTK4** | Optional; upgrades the separate D3DMetal backend, not DXMT |

### How to Set DirectX 11

**Option 1 — From the Gryphline launcher:**
1. Double-click `Arknights Endfield.app`.
2. In the launcher, click the dropdown next to **Start**.
3. Select **Launch with DirectX 11** (this passes `-force-d3d11`).
4. Click **Start**.

**Option 2 — From `launch-endfield.sh`:**
The script already adds `-force-d3d11`. Just run:

```bash
./scripts/launch-endfield.sh
```python

**Option 3 — Bottle backend (CrossOver GUI):**
1. Open `CrossOver_Endfield_Patch.app`.
2. Select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**.
3. Set **Graphics Backend** to `DXMT`.
4. Enable **MSync**.
5. Enable **DLSS (MetalFX)** only if you are using a DXMT build containing the [NGX resource-parameter fix](https://github.com/3Shain/dxmt/pull/235); otherwise use TAAU or FSR3 in-game.

> [!IMPORTANT]
> Setting the CrossOver backend to D3DMetal is **not** enough to reroute a DX12 game off vkd3d. The game itself must run in DirectX 11 via `-force-d3d11`.

### Backend Comparison

| Backend | Launch Flag | 3D Rendering | Mods (EFMI) | Performance | Notes |
|---------|-------------|--------------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full | ✅ Working | ⭐ Best | **Recommended.** ~8–12 GB RAM, ~120 FPS on M4 Pro |
| **D3DMetal** | `-force-d3d11` | ✅ Full | ✅ Working | 🔶 OK | Functional, but DXMT outperforms it |
| **D3DMetal** | `-force-metal` | ✅ Full | ✅ Working | 🔶 Slower | Higher CPU overhead |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `Cannot load DXIL conversion library` |

> [!NOTE]
> DXMT with no launch flag renders **2D only** (black/grey screen). You must use `-force-d3d11` for 3D.

---

## 4. First Run — Step-by-Step

1. **Open the patched CrossOver** (not the stock app):
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```javascript

2. **Launch the Gryphline launcher:**
   Double-click **`Arknights Endfield.app`** (created next to the patched app). This opens the launcher via the direct wine path.

3. **Log in and update:**
  - Log into the Gryphline launcher.
  - Let it download/update Arknights: Endfield if needed.

4. **Start the game in DirectX 11:**
  - In the launcher, use the dropdown next to **Start** → **Launch with DirectX 11**.
  - Or close the launcher and run `./scripts/launch-endfield.sh`.

5. **Configure in-game graphics:**
  - Graphics Quality: Low/Medium (start low on 16 GB Macs).
  - Resolution: 1080p or 70–80% render scale if you experience stutters.
  - Upscaling: TAAU or AMD FSR3 (stock DXMT); DLSS only with the NGX fix.
  - V-Sync: Off (for higher FPS).
  - FPS cap: 120 (or 60 for steadier pacing).

6. **Play.** Expect ~90 °C thermals on actively cooled Macs — this is normal.

---

## 5. Debug Logging

If something goes wrong, capture logs before opening an issue.

### Using the launcher script

```bash

# Light: Wine errors only (safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full: complete CrossOver log (heavy — debug sessions only)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

### Capturing a failure

For crashes or launch failures, use the dedicated capture script:

```bash
./scripts/01-capture-failure.sh
```bash

For ACE-related failures, add ntoskrnl channels:

```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```bash

> See [Debug logging](installation.md#debug-logging) in [installation.md](installation.md) for full details.

---

## 6. Troubleshooting (Running Issues)

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Launcher opens then immediately closes** | Chromium/QtWebEngine renderer crash on the CrossOver GUI Start path | Use `Arknights Endfield.app` (direct wine path) instead of the bottle Start button. See [docs/15](project-information/15-launcher-qtwebengine-crash.md). |
| **White / blank screen** | Game reset to Vulkan or DirectX 12 after an update | Force DirectX 11: launcher dropdown → **Launch with DirectX 11**, or `-force-d3d11`. |
| **`unityplayer.dll` missing or corrupt (error 1114)** | D3D DLLs swapped incorrectly, or launching `Endfield.exe` without the launcher's working directory | Restore stock `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher or `launch-endfield.sh`. |
| **ACE "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify you launched the **patched** app, not stock CrossOver. Re-run `./scripts/swap-into-crossover.sh`. |
| **`KeBugCheckEx 65636157` (late-2026 update)** | New `ACE-CORE*.sys` driver aborts during `DriverEntry` | Apply the `ace-core/0001–0014` patches. See [docs/14](project-information/14-ace-core-regression.md). |
| **`KeBugCheckEx 65636154` + services STOPPED / exit 1067** | Harmless ACE-CORE watchdog timeout; user-mode ACE still works | Safe to ignore for gameplay. See [docs/14 §13.9](project-information/14-ace-core-regression.md). |
| **Two copies of the game running** | Direct launch + launcher running simultaneously | Quit both; start only one. They fight over the same files. |
| **Freeze with sound still playing (16 GB Mac)** | Memory-pressure freeze | Quit background apps, free memory, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). |
| **Black screen on later launches** | Corrupted game registry/settings | Delete `HKCU\Software\Gryphline\Endfield` via CrossOver → Run Command → `regedit`, then log in again. |
| **`CrossOver_Endfield_Patch is damaged`** | Broken code-signature seal | Re-run `./scripts/swap-into-crossover.sh` (re-seals the bundle). Do not just delete the seal. |

> For the full troubleshooting reference, see [troubleshooting.md](troubleshooting.md).

---

## 7. Performance Tips

### General

- **Close browsers, Discord, and other heavy background apps** before launching. Unified memory means GPU VRAM (5–6 GB) competes directly with system RAM.
- **Use `-force-d3d11`** (or "Launch with DirectX 11" in the launcher).
- **Set resolution to 1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure.
- **Enable MSync** in the bottle settings (already configured by `create-bottle.sh`).
- **Keep High Resolution Mode OFF** (causes a white screen and quadruples pixel count).

### Expected Performance (Reference: M4 Pro, 24 GB, macOS 27.0, CrossOver 26.3)

| Configuration | Expected FPS |
|---------------|--------------|
| Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| Medium, 100% render scale, D3DMetal | ~60 FPS |
| Medium/Low, DXMT + `-force-d3d11` + TAAU (16 GB Macs) | ~45–60 FPS |
| MacBook Air (any chip) | ❌ Not recommended |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX bug** that causes a black screen with DLSS. Use **TAAU** or **AMD FSR3** on that build. DLSS via MetalFX requires the DXMT fix from [3Shain/dxmt#235](https
