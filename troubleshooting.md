# Endfield_FineWine — Comprehensive Troubleshooting Guide

This guide consolidates known issues, error messages, diagnostic procedures, and solutions for running **Arknights: Endfield** on Apple Silicon macOS via the FineWine‑patched CrossOver Wine. It is organised by problem category and follows a “symptom → diagnosis → solution” structure.

---

## 1. Common Error Messages and Solutions

| Error / Symptom | Likely Cause | Solution |
|-----------------|--------------|----------|
| **“CrossOver.app is version X, expected 26.3”** | The swap script requires a matching Wine ABI. | Install **CrossOver 26.3** specifically (licensed copy from CodeWeavers). |
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeatedly) / binaries killed with exit 137 | The patched bundle’s signature seal is missing or broken. | Click **Cancel** (not *Move to Trash*), then re‑run `./scripts/swap-into-crossover.sh`. If you edited files manually, re‑seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13” comes back** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify the swap paths and ensure you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver. |
| **Clicking a bottle’s program opens the *stock* CrossOver** | CrossOver bakes the creating app’s bundle ID into program stubs. | Delete the stubs under `~/Applications/CrossOver/…`, then recreate the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. |
| **Windows program returns `11`, only `msync:` lines in dialog** | The dialog truncates the real error; `11` = `SIGSEGV`. | Run the same program through Terminal: `<CXR>/bin/wine --bottle "Arknights Endfield" --debugmsg err+all --wait-children <installer.exe>`. |
| **Gryphline launcher opens then immediately closes** | Chromium/QtWebEngine renderer crashes on the GUI Start path. | Start the launcher via the **direct wine path** (see §5). The game itself is unaffected. |
| **Game stopped launching; log ends in `err:ntoskrnl:KeBugCheckEx 65636157`** | Late‑2026 update introduced `ACE‑CORE*.sys` driver that aborts during `DriverEntry`. | Fixed by the `ace-core/0001–0014` patches. Ensure they are applied and the bottle is recreated. |
| **`err:ntoskrnl:KeBugCheckEx 65636154` and ACE‑CORE services report `STOPPED`/`1067`** | Harmless for gameplay; the kernel component watchdog times out. | Game plays normally. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md). |
| **DXMT: enabling DLSS turns scene black (`NGX: missing evaluation parameter Color`)** | CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug. | Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS via MetalFX. |
| **White / blank screen after a game update** | The game reset its renderer to **DirectX 12**, which fails under CrossOver (`vkd3d` can’t compile DXIL shaders). | Run the game in **DirectX 11**: use the launcher’s “Launch with DirectX 11” (dropdown next to Start) or pass `-force-d3d11`. |
| **Vulkan mode: logged out after teleporting to Snowy Forest** | GPU hang that makes macOS kill WindowServer. | The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons** | Stale Vulkan pipeline cache. | Delete `…/vulkan_pso_cache.bin` and let the game rebuild it. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure, usually from swapping graphics DLLs or launching without the launcher’s working directory. | Restore CrossOver’s default `d3d11/d3d12/dxgi.dll` and launch via the Gryphline launcher. |
| **High Resolution Mode renders a white screen** | Known issue (#2). | Leave it off. |
| **Black screen on later launches** | Registry data corruption. | Delete the game’s registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Two copies of the game running** | Direct launch plus launcher start. | Quit both and start only one. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md)). | Force‑quit `Endfield.exe`, free memory, relaunch. |

---

## 2. Diagnostic Steps and Tools

### 2.1 Capture Logs

| Method | Command | Use |
|--------|---------|-----|
| **Light debug** (Wine errors only) | `DEBUG=light ./scripts/launch-endfield.sh` | Cheap enough to leave on while playing. |
| **Full debug** (heavy) | `DEBUG=1 ./scripts/launch-endfield.sh` | For detailed diagnosis; large output. |
| **Manual wine with debug channels** | `<CXR>/bin/wine --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11` | When you need specific channels. |
| **Capture failure script** | `./scripts/01-capture-failure.sh` | Automates a full capture (CX_LOG + debug channels). |
| **macOS console log** | `log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info` | Correlate Wine output with system events. |

### 2.2 Real‑Time Performance Monitoring

```bash

# Swap usage and memory pressure

sysctl vm.swapusage
memory_pressure | tail -1

# GPU utilisation and VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per‑thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5‑second call‑stack sample (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

**Metal Performance HUD** – enable via **Tools → Metal HUD…** in the patcher app, or set `METAL_HUD=1` when running `./scripts/create-bottle.sh`.

---

## 3. Installation and Setup Issues

### 3.1 Prerequisites Checklist

| Requirement | Check |
|-------------|-------|
| **Mac** | Apple Silicon (M‑series). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk space** | ~5 GB for the build tree. |
| **GPTK4 (optional)** | Download from Apple; not bundled. |

### 3.2 Fresh Install Order (Critical)

1. **Patch CrossOver first** – `./scripts/swap-into-crossover.sh` produces `/Applications/CrossOver_Endfield_Patch.app`.
2. **Create the bottle from the patched app** – `./scripts/create-bottle.sh` (Windows 11 64‑bit, D3DMetal + DLSS + MSync).
3. **Install the Gryphline launcher** *inside the bottle* using the patched CrossOver’s GUI (or the direct wine command).
4. **Run the game** via `./scripts/launch-endfield.sh` (or the direct wine path).

> ⚠️ CrossOver stamps every launcher it creates with the bundle ID of the CrossOver that created it. A bottle or launcher made in the **stock** app will keep opening the stock CrossOver. Delete any such launchers and recreate them from the patched copy.

### 3.3 Manual Build & Swap

If you prefer the command line:

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Install the game (via CrossOver GUI or direct wine)

# 5. Run the game

./scripts/launch-endfield.sh
```text

Full details: [installation.md](installation.md).

---

## 4. Runtime and Performance Problems

### 4.1 Renderer Choice

| Renderer | Status | Notes |
|----------|--------|-------|
| **DirectX 11** (`-force-d3d11`) | ✅ **Recommended** | Uses D3DMetal/DXMT → Metal. Most tested. |
| **Vulkan** (`-force-vulkan`) | ✅ Works | Through patched MoltenVK (bundled by Patcher). |
| **DirectX 12** | ❌ Broken | `vkd3d` can’t compile DXIL shaders → white screen. |

**If the white screen returns after a game update**, the renderer was reset to DX12. Re‑select DX11 in the launcher or pass `-force-d3d11`.

### 4.2 Backend Selection

Set the bottle’s graphics backend in **Advanced Settings → Graphics** or via `cxbottle.conf`:

| Backend | Key | When to use |
|---------|-----|-------------|
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` | Default; good for unmodded play. |
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` | Better memory usage (~8–12 GB vs ~16 GB); recommended for 16 GB Macs. |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | Fallback if DXMT fails; extra Vulkan hop, no DLSS. |

Enable **MSync** (`WINEMSYNC=1`) for smoother frame pacing.

### 4.3 Performance on 16 GB Macs

- **Memory is the limit**, not the GPU. The game’s GPU allocations (5–6 GB) share unified memory.
- **Quit all background apps** (browsers, Discord, etc.) before launching.
- **Recommended settings:** Graphics Quality *Very Low* or *Low*; Texture Quality *Medium*; Volumetric Fog off; Shadow Quality *Very Low*; Vegetation Density *Low*; DLSS/DLAA for upscaling; cap FPS at 60–120.
- **Watch for the memory‑pressure freeze:** swap climbs to several GB, free memory near zero, picture freezes while sound continues. Force‑quit and relaunch.

Full breakdown: [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md).

### 4.4 Thermal Note

**MacBook Air is OFF‑LIMITS** (no active cooling). Expect ~90 °C on actively cooled machines; this is normal. Performance is CPU + RAM bound.

---

## 5. Configuration and Environment Issues

### 5.1 Bottle Configuration

The bottle’s `cxbottle.conf` (in `~/Library/Application Support/CrossOver/Bottles/<name>/`) holds key settings:

| Key | Values | Purpose |
|-----|--------|---------|
| `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` | Graphics backend. |
| `D3DM_ENABLE_METALFX` | `0`/`1` | DLSS (MetalFX) for D3DMetal. |
| `DXMT_ENABLE_NVEXT` | `0`/`1` | DLSS (MetalFX) for DXMT (needs NGX fix). |
| `WINEMSYNC` | `0`/`1` | Enable MSync. |
| `ROSETTA_ADVERTISE_AVX` | (set automatically) | AVX2 advertisement (Rosetta 2 on macOS 15+). |

Use `UPDATE=1 ./scripts/create-bottle.sh` to re‑apply settings to an existing bottle.

### 5.2 GPTK4 (Optional Upgrade)

GPTK4 upgrades the bundled D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame generation). It is **not required** for DXMT.

**Apply via script:**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
Or manually replace the two D3DMetal libraries and re‑seal the bundle (see [graphics-performance.md](graphics-performance.md)).

### 5.3 Environment Variables

| Variable | Effect |
|----------|--------|
| `CX_GRAPHICS_BACKEND` | Override the bottle’s backend for the current process. |
| `WINEMSYNC` | Enable/disable MSync. |
| `GFXARGS` | Extra launch arguments (e.g., `-force-d3d11`). |
| `DEBUG` / `DEBUG=light` | Enable Wine debug logging. |
| `METAL_HUD=1` | Enable Metal Performance HUD overlay. |
| `MSYNC=0` | Disable MSync (useful for troubleshooting). |
| `BACKEND=d3dmetal` | Set backend when re‑applying bottle settings. |

---

## 6. Debugging Procedures

### 6.1 Capturing a Failure
