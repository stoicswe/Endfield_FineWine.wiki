# Running the Game

This guide covers how to launch and run **Arknights: Endfield** using the FineWine-patched CrossOver. The game must be launched through the Gryphline launcher for a supported, stable experience.

---

## Supported Launch Method: Gryphline Launcher

The **only supported way** to run Endfield with FineWine is through the Gryphline launcher installed in your CrossOver bottle.

### Step-by-Step Launch

1. **Open the patched CrossOver app**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```python
   > ⚠️ **Important:** Always use `CrossOver_Endfield_Patch.app`, not the stock `CrossOver.app`. The patched app contains the anti-cheat fixes.

2. **Select your bottle**
  - In CrossOver, choose the **Arknights Endfield** bottle you created during installation.

3. **Start the Gryphline Launcher**
  - Click **Start** (or **Run Command** → select `GRYPHLINK Launcher`).
  - The launcher window will open.

4. **Launch with DirectX 11**
  - In the launcher, click the **dropdown arrow next to the Start button**.
  - Select **Launch with DirectX 11**.
  - This passes the `-force-d3d11` flag to the game, which is required for the D3DMetal/DXMT graphics path.

   ![Launcher dropdown showing "Launch with DirectX 11"](docs/screenshot_launcher_dx11.png)

5. **Log in and play**
  - Sign in with your Gryphline/Hypergryph account.
  - The launcher will download/update the game if needed.
  - Click **Start** in the launcher to enter the game.

---

## Why DirectX 11 is Required

| Renderer | Status | Notes |
|----------|--------|-------|
| **DirectX 11** (`-force-d3d11`) | ✅ **Supported** | Uses D3DMetal/DXMT → Metal translation. Best performance and stability. |
| **Vulkan** | ⚠️ Works* | Runs via MoltenVK. Requires patched MoltenVK 1.4.2+. No DLSS support. |
| **DirectX 12** | ❌ Broken | `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen. |

> The game defaults to Vulkan/DirectX 12. You **must** select "Launch with DirectX 11" in the launcher dropdown, or the game will fall back to a broken renderer.

---

## Launch Options Reference

| Option | Purpose | How to Set |
|--------|---------|------------|
| `-force-d3d11` | Forces Unity to use DirectX 11 renderer | **Launcher dropdown: "Launch with DirectX 11"** |
| `-force-vulkan` | Forces Vulkan renderer (unsupported path) | `GFXARGS=-force-vulkan scripts/launch-endfield.sh` |
| `-force-metal` | Forces D3DMetal backend directly | Not recommended; use DX11 path instead |

---

## If the Launcher Crashes on Start

The Gryphline launcher uses QtWebEngine/Chromium, which can crash on the GUI "Start" path in CrossOver. This is a **known, unresolved issue** ([docs/15](project-information/15-launcher-qtwebengine-crash.md)).

### Workaround: Launch Launcher via Command Line

If clicking **Start** in CrossOver closes the launcher immediately:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This bypasses the CrossOver GUI launcher stub and runs the launcher directly through Wine. The launcher will stay open, and you can then use **Launch with DirectX 11** from its dropdown.

---

## Unsupported: Direct Game Launch

> ⚠️ **Not supported.** Starting `Endfield.exe` directly (bypassing the Gryphline launcher) is not a supported way to use FineWine. On recent game builds, it can stop at a black window.

The following commands are kept for reference only:

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Why this isn't supported:**
- The launcher sets up the game's working directory and session state.
- Direct launches can hit `unityplayer.dll` initialization failures (Windows error 1114).
- Game updates may break direct-launch compatibility without notice.

---

## Graphics Backend Configuration

Ensure your bottle is configured for the correct graphics backend. This is set during bottle creation (`scripts/create-bottle.sh`) but can be verified/changed:

### Via CrossOver GUI

1. Open **CrossOver_Endfield_Patch.app**
2. Select **Arknights Endfield** bottle → **Advanced Settings** → **Graphics**
3. Set **Graphics Backend** to:
  - **DXMT** (recommended for best performance) → requires `-force-d3d11`
  - **D3DMetal** (fallback) → requires `-force-d3d11`
4. Enable **MSync** (WINEMSYNC=1)
5. For DLSS upscaling:
  - **D3DMetal**: Enable **DLSS (MetalFX)**
  - **DXMT**: Enable **DLSS (MetalFX)** — *requires DXMT with NGX fix; see below*

### Via Command Line

```bash

# Set backend to DXMT (recommended)

UPDATE=1 BACKEND=dxmt ./scripts/create-bottle.sh

# Set backend to D3DMetal

UPDATE=1 BACKEND=d3dmetal ./scripts/create-bottle.sh

# Disable MSync if experiencing launcher instability

UPDATE=1 MSYNC=0 BACKEND=d3dmetal ./scripts/create-bottle.sh
```text

---

## DLSS Compatibility Note

| Backend | CrossOver 26.3 Stock DXMT | DXMT with NGX Fix |
|---------|---------------------------|-------------------|
| **DXMT** | ❌ Black screen (`NGX: missing evaluation parameter Color`) | ✅ DLSS via MetalFX works |
| **D3DMetal** | ✅ DLSS via MetalFX works | N/A |

> **Stock CrossOver 26.3 bundles DXMT 0.80**, which has an NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** upscaling in-game until a fixed DXMT build is available. See [technical.md#dlss-under-dxmt-stock-and-patched-builds](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Debug Logging

If you need to capture logs for troubleshooting:

### Light Debug (errors only, low overhead)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
Writes to `~/endfield-debug/<timestamp>/cxlog.txt`

### Full Debug (verbose, heavy)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Custom Wine Debug Channels

When running via `wine` command directly:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg "+seh,+loaddll,+process,+module,+ntoskrnl" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** Use `--debugmsg`, not `WINEDEBUG` environment variable. CrossOver's wine wrapper overwrites `WINEDEBUG`.

---

## Common Launch Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to DirectX 12 after update | Use launcher dropdown → **Launch with DirectX 11** |
| **Launcher opens then closes** | QtWebEngine renderer crash on GUI path | Launch launcher via `wine --cx-app` command (see workaround above) |
| **"CrossOver_Endfield_Patch is damaged"** | Bundle signature broken | Re-run `./scripts/swap-into-crossover.sh` to re-seal |
| **Opens stock CrossOver instead of patched** | Launcher stubs bound to old bundle ID | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **Black window on direct launch** | Unsupported launch method | Use Gryphline launcher with **Launch with DirectX 11** |
| **Two game instances running** | Direct launch + launcher launch | Quit both; start only via launcher |
| **Freeze with sound playing (16 GB Mac)** | Memory pressure freeze | Force-quit, close background apps, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

---

## Performance Tips

- **Close background apps** (browsers, Discord, etc.) before launching — unified memory pressure is the main bottleneck.
- **Use DXMT backend** (`CX_GRAPHICS_BACKEND=dxmt`) for ~50% less RAM usage vs D3DMetal.
- **Cap FPS at 60** in-game for steadier frame pacing on base M-series chips.
- **Lower Texture Quality first** if experiencing memory pressure — it's the main memory lever.
- **Enable Metal HUD** for real-time metrics: `METAL_HUD=1 ./scripts/create-bottle.sh` or use **Tools → Metal HUD** in the Patcher app.

---

## Next Steps

- [Installation Guide](installation.md) — Full setup from scratch
- [Graphics & Performance](graphics-performance.md) — Backend details, GPTK4, benchmarks
- [Troubleshooting](troubleshooting.md) — Common issues and fixes
- [Technical Architecture](technical.md) — How the patches work under the hood
- [NotProton Integration](notproton.md) — Running via Steam/NotProton

---

## Quick Reference Card

```bash

# 1. Open patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# 2. If launcher crashes on GUI start, use CLI:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# 3. In launcher: Dropdown next to Start → "Launch with DirectX 11"

# 4. Play!

```text
