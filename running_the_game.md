# Running the Game — Getting Started

> **Page:** `running_the_game`  
> **Section:** Getting Started  
> **Project:** [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified on Apple M4 Pro, M3, and base M4 with 16 GB)

This page covers how to **launch and run** Arknights: Endfield on your Apple Silicon Mac after you have built the patched Wine, deployed it into CrossOver, and created the game bottle. If you have not completed installation yet, start with **[Installation & setup](installation.md)** first.

---

## Before You Begin

Make sure the following are in place before attempting to launch the game:

| Requirement | Details |
|-------------|---------|
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` (CrossOver 26.3 with FineWine patches applied). **Do not use the stock `CrossOver.app`.** |
| **Bottle created** | A bottle named `Arknights Endfield` (Windows 11 64-bit) created from the patched app. |
| **Game installed** | Arknights: Endfield installed via the Gryphline launcher into that bottle. |
| **Rosetta 2** | Installed and active: `softwareupdate --install-rosetta --agree-to-license` |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0. |
| **Hardware** | Apple Silicon (M-series) Mac with **active cooling** (MacBook Pro, Mac Studio, Mac mini). MacBook Air is not supported. |

> [!IMPORTANT]  
> **Always launch from the patched app.** CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. A bottle or launcher made in the stock app keeps opening the stock CrossOver, which does **not** contain the anti-cheat patches and will fail to launch the game.

---

## Launching the Game

There are two ways to start Endfield. Only one is supported.

### Method 1: Gryphline Launcher (Supported)

This is the **recommended and supported** way to run the game. The launcher handles installation, updates, and session management.

1. Open the patched CrossOver app:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
2. Select the **Arknights Endfield** bottle.
3. Click **Start** to open the Gryphline launcher.
4. From the dropdown next to **Start**, choose **Launch with DirectX 11**.
  - This passes `-force-d3d11` to the game, selecting the DirectX 11 renderer.
  - The plain **Start** button uses the game's default renderer (Vulkan/DX12), which does not work reliably under CrossOver.

> [!TIP]  
> If the launcher window closes immediately when started from the CrossOver GUI, the launcher's Chromium/QtWebEngine renderer is crashing on that GUI path. Start it directly through Wine instead (see the command in [Method 2](#method-2-direct-launch-unsupported-reference) below, substituting `Launcher.exe` for `Endfield.exe`).

### Method 2: Direct Launch (Unsupported / Reference)

Starting `Endfield.exe` directly bypasses the Gryphline launcher. This is **not supported** by FineWine and can stop at a black window on recent game builds. It is kept for reference and debugging only.

```bash

# Using the helper script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke Wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> [!WARNING]  
> Do not run two copies of the game simultaneously (e.g. one from the launcher and one from `launch-endfield.sh`). They will fight over the same files and produce `"The process cannot access the file…"` errors in `Player.log`.

---

## Graphics Configuration

Endfield's engine is Unity IL2CPP with a customised renderer. The graphics setup has two independent dials:

1. **Game renderer** (DX11 vs Vulkan/DX12) — set in-game or via launch flag.
2. **CrossOver bottle backend** (D3DMetal, DXMT, DXVK) — set in CrossOver bottle settings.

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---------|-------|-------|
| **Game renderer** | DirectX 11 (`-force-d3d11`) | Most-tested path. DX12 white-screens under CrossOver 26.3. |
| **Bottle backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Thinnest D3D11→Metal translation; best FPS and lowest RAM. |
| **Upscaling** | TAAU or AMD FSR3 | Use these on stock CrossOver 26.3 DXMT 0.80. |
| **DLSS (MetalFX)** | Only with DXMT NGX fix | Stock DXMT 0.80 has a black-screen bug with DLSS. See below. |
| **MSync** | Enabled (`WINEMSYNC=1`) | Set by `scripts/create-bottle.sh` by default. |
| **GPTK4** | Optional | Upgrades the separate D3DMetal backend. Not loaded by DXMT. |

### Selecting the Backend in CrossOver

1. Open the patched CrossOver app.
2. Select the **Arknights Endfield** bottle.
3. Go to **Advanced Settings → Graphics**.
4. Set **Graphics backend** to **DXMT**.
5. Enable **MSync**.
6. For DLSS, enable **DLSS (MetalFX)** only if you are using a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). Otherwise use TAAU or AMD FSR3.

### DLSS Compatibility Note

CrossOver 26.3 bundles **DXMT 0.80**, which has a parameter-conversion bug that causes a black scene when DLSS is enabled (`NGX: missing evaluation parameter Color`).

- **Stock DXMT 0.80:** Use **TAAU** or **AMD FSR3**.
- **DXMT with the fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in-game.
- FineWine 1.2.3 does **not** ship this DXMT fix.

> [!IMPORTANT]  
> GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader behaviour.

---

## Performance Expectations

Endfield is **CPU and RAM bound**, not GPU bound, because of Rosetta 2 translation overhead and Unity IL2CPP single-threaded render dispatch.

### Measured Targets (Reference: M4 Pro, 24 GB, macOS 27.0)

| Configuration | Expected FPS |
|---------------|--------------|
| Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core), Custom, 1080p-class, cap 60 FPS | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB), Medium/Low, DXMT + TAAU | ~45–60 FPS |

> [!WARNING]  
> **MacBook Air is OFF-LIMITS.** No active cooling means severe thermal throttling, stuttering, and freezes very quickly. An actively cooled Mac is required.

### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` (or "Launch with DirectX 11" in the launcher).
- Set in-game resolution to **1080p** or use **70–80% render scale** if you experience VRAM-induced stutters.
- Enable **MSync** in the bottle settings.
- On 16 GB Macs, prefer **DXMT** for memory headroom (roughly half the RAM of D3DMetal).
- Enable the **Metal Performance HUD** for on-screen FPS and GPU metrics:
  ```bash
  METAL_HUD=1 ./scripts/create-bottle.sh
```bash
  Or toggle it in the patcher app under **Tools → Metal HUD…**. Restart the bottle after toggling.

> [!NOTE]  
> Expect CPU to be completely maxed out and temperatures to reach ~90 °C under sustained play on actively cooled machines. This is normal for this workload.

---

## Debug Logging While Running

If the game misbehaves, capture a debug log. CrossOver's `bin/wine` wrapper overwrites `WINEDEBUG`, so use `--debugmsg` instead.

```bash

# Lightweight: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full: heavy CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Or invoke wine directly with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --cx-app "…/Endfield.exe" -force-d3d11
```bash

Full output of every build step is always written to `build/<step>.log`. For failure capture, see [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh).

---

## Troubleshooting While Running

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **White / blank screen** | Game updated and reset renderer to DirectX 12 | Launch with **DirectX 11** from the launcher dropdown, or add `-force-d3d11`. |
| **Black screen on DLSS** | Stock DXMT 0.80 NGX bug | Switch to **TAAU** or **AMD FSR3**. |
| **Game freezes, sound keeps playing (16 GB Mac)** | Memory-pressure freeze | Force-quit `Endfield.exe`, close background apps, relaunch. Progress is saved server-side. |
| **Launcher closes immediately** | QtWebEngine renderer crash on GUI path | Start `Launcher.exe` directly via `wine --bottle … --cx-app …` instead of the GUI Start button. |
| **`unityplayer.dll` missing or corrupt (error 1114)** | Graphics DLLs overwritten or direct launch without working directory | Restore stock `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher. |
| **Bushes/grass stretched polygons (Vulkan)** | Stale Vulkan pipeline cache | Delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` and let the game rebuild it. |
| **Game won't launch after update** | ACE-CORE regression or renderer reset | Check [troubleshooting.md](troubleshooting.md) for `KeBugCheckEx` codes and renderer reset steps. |

For deeper issues, see the full **[Troubleshooting](troubleshooting.md)** page.

---

## Related Documentation

| Doc | What it covers |
|-----|----------------|
| [Installation & setup](installation.md) | Build, deploy, bottle creation, and initial game install. |
| [Graphics & performance](graphics-performance.md) | Backend selection, GPTK4 upgrade, DLSS/DXMT details. |
| [Hardware specs & real-world performance](performance.md) | Per-chip FPS targets, thermals, memory pressure. |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes during setup and runtime. |
| [Technical architecture](technical.md) | Under-the-hood: Rosetta fixes, ACE port, module swap. |
| [16 GB Mac performance](14-performance-on-16gb-macs.md) | Memory-constrained Mac tuning and the memory-pressure freeze. |

---

## Quick Reference Cheat Sheet

```bash

# 1. Open the patched app (never the stock one)

open /Applications/CrossOver_Endfield_Patch.app

# 2. Launch via Gryphline launcher → "Launch with DirectX 11"

# (dropdown next to Start in the bottle page)

# 3. Direct launch (reference only, unsupported)

./scripts/launch-endfield.sh

# 4. Enable Metal HUD for on-screen metrics

METAL_HUD=1 ./scripts/create-bottle.sh

# 5. Capture a debug log

DEBUG=light ./scripts/launch-endfield.sh
```html

---

> **Need help?** Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue on the [Endfield_FineWine repository](https://github.com/stoicswe/Endfield_FineWine/issues). Include your Mac model, macOS version, CrossOver build, and the relevant log excerpt.
