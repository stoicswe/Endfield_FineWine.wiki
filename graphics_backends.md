# Graphics Backends

This document describes the graphics backends available in **CrossOver** on Apple Silicon and how they affect **Arknights: Endfield**. The anti-cheat fixes get Endfield past ACE; this page is about making it *render well*.

> **TL;DR:** Endfield must run in **DirectX 11** mode. Under CrossOver 26.2, Vulkan/DX12 default renderers fail (white screen). Choose a backend that supports DX11 → Metal, and force the game into DX11 (via the launcher’s “Launch with DirectX 11” or `-force-d3d11`).

## Overview

CrossOver on macOS provides several graphics translation layers to run Windows DirectX/Vulkan games on Apple Silicon’s Metal GPU. Each backend is a different trade‑off between compatibility, performance, and feature support. The **Endfield** game is a Unity IL2CPP build with a heavily‑customized renderer; it only reliably renders under **DirectX 11** on CrossOver 26.2.

| Backend | Translation path | DirectX support | Vulkan support | Typical use‑case |
|---|---|---|---|---|
| **D3DMetal** | DirectX → Metal (Apple’s GPTK) | DX11, DX12 (GPTK4) | N/A | Native macOS path; best performance for DX11/DX12 titles |
| **DXMT** | DirectX 11/10 → Metal (airconv) | DX11, DX10 | N/A | Good for DX11‑only games; lightweight |
| **DXVK** | DirectX 9/10/11 → Vulkan → MoltenVK | DX11, DX10, DX9 | N/A (DX12 not supported) | Broad compatibility; extra hop adds overhead |
| **MoltenVK** | Vulkan → Metal (standalone) | N/A | Vulkan | Only useful if the game ships a Vulkan binary (Endfield defaults to Vulkan) |
| **GPTK4** | DirectX 12 → Metal 4 (Apple’s latest) | DX12, DX11 (fallback) | N/A | Best performance for modern DX12 titles; requires macOS 27+ |

**Endfield’s renderers:** Vulkan (default), DirectX 12, DirectX 11.  
**CrossOver 26.2 behavior:** Vulkan → MoltenVK fails; DX12 → vkd3d fails (missing DXIL); DX11 → D3DMetal/DXMT works.

## Backend selection in CrossOver

CrossOver 26’s **Advanced Settings → Graphics** expose five per‑bottle backends:

```sql
Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)
```text

The GUI stores the choice in the bottle’s `cxbottle.conf` under `CX_GRAPHICS_BACKEND`:

| GUI setting | Key | Values | Default |
|---|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` | *absent* → **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` | *absent* |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` | *absent* |
| MSync | `WINEMSYNC` | `1` | *absent* |

**Important:** Enabling D3DMetal or DXVK applies to *all* apps in the bottle. The `cxbottle.conf` is located at:

```python
~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf
```python

### Example: Create a bottle with D3DMetal + DLSS + MSync

The project ships a helper script (`scripts/create-bottle.sh`) that writes the keys for you:

```bash

# Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

./scripts/create-bottle.sh
```bash

If you need to reapply or modify settings later:

```bash

# Update an existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```bash

## How to force Endfield into DirectX 11

Endfield defaults to Vulkan/DX12. The only reliable way to get a rendered frame on CrossOver 26.2 is to **force DirectX 11**:

### Via the Gryphline launcher (recommended)

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Double‑click **GRYPHLINK** (the launcher).
4. In the launcher UI, use the **dropdown next to the Start button → “Launch with DirectX 11”**.  
  - The plain **Start** button uses the game’s default renderer (Vulkan/DX12) and will white‑screen.
  - The DX11 path passes `-force-d3d11` to the game process.

### Via command line

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Note:** Launching `Endfield.exe` directly without `-force-d3d11` will fall back to Vulkan and white‑screen. The launcher sets the working directory and passes the DX11 flag; it also avoids the “unityplayer.dll missing or corrupt” (error 1114) that can happen when you drop custom graphics DLLs into the prefix.

## Backend performance & feature comparison

### D3DMetal (GPTK 3.0 bundled in CrossOver 26)

- **Pros:** Direct DX→Metal translation, lowest latency, supports DLSS‑via‑MetalFX, MSync integration.
- **Cons:** CPU‑heavy sync model; only DX11/DX12; no Vulkan path.
- **Best for:** DX11/DX12 titles that need the fastest Metal path.

### DXMT

- **Pros:** Open‑source, good DX11 performance, supports DLSS‑MetalFX toggle.
- **Cons:** No DX12 support, newer than CrossOver 26 (v0.72+); may lag behind D3DMetal optimizations.
- **Best for:** DX11‑only games where you want an open‑source stack.

### DXVK + MoltenVK

- **Pros:** Broad DX9‑DX11 support, well‑tested.
- **Cons:** Two‑hop translation (DX→Vulkan→Metal), higher CPU overhead, no DX12, no DLSS.
- **Best for:** Legacy DX9/10 titles; not recommended for Endfield.

### GPTK4 (optional upgrade)

- **Pros:** DX12 → Metal 4, MetalFX frame generation, HDR, best performance for modern titles.
- **Cons:** Requires macOS 27+ and manual integration; not bundled in CrossOver 26.
- **Best for:** If you have macOS 27 and want the absolute best DX12 performance.

## Practical workflow

1. **Build & swap the patched Wine** (see `docs/installation.md`).
2. **Create the bottle** (`scripts/create-bottle.sh`).
3. **Install the Gryphline launcher** into the bottle (use CrossOver GUI or command line).
4. **Launch Endfield** via the launcher’s “Launch with DirectX 11”.
5. **If you need a different backend**, edit the bottle’s `cxbottle.conf` (or re‑run the script with `UPDATE=1` and adjust the keys).
6. **Debug logging** – use `DEBUG=light ./scripts/launch-endfield.sh` for Wine errors only, or `DEBUG=1` for full CrossOver logs.

## Troubleshooting common graphics failures

| Symptom | Likely cause | Fix |
|---|---|---|
| **White / blank screen** (very common after a game update) | Endfield reset to Vulkan/DX12; CrossOver 26.2 cannot translate those paths. | Force DirectX 11 via launcher’s “Launch with DirectX 11” or `-force-d3d11`. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | You overwrote CrossOver’s default `d3d11/d3d12/dxgi.dll` with GPTK copies. | Restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`). |
| **High Resolution Mode** (bottle Advanced Settings) renders a white screen | Endfield’s Unity renderer does not support 192 DPI scaling under CrossOver. | Leave **High Resolution Mode off** (see issue #2). |
| **Black screen on later launches** | Game reset renderer; registry data stale. | Delete the game’s registry (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → Run Command → `regedit`, then log in again. |
| **D3DMetal reports “failed to create device and context (80004005)”** | `ntdll.so` missing `@loader_path/../../../lib64` rpath → cxcompatdb fails to load → backend never applied. | Re‑seal the patched app with `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` (automated in `scripts/swap-into-crossover.sh`). |
| **GPU utilization low / stutter on 16 GB Macs** | Memory pressure; unified memory shared between CPU and GPU. | Quit other apps, lower in‑game texture quality, enable DLSS/DLAA, keep free memory > 2 GB. |

## Debugging graphics issues

CrossOver’s `bin/wine` wrapper overwrites `WINEDEBUG`. Use `--debugmsg` to request specific channels:

```bash

# Lightweight: only errors

./scripts/launch-endfield.sh --debugmsg err+all

# Full CrossOver log (heavy)

CX_LOG=1 ./scripts/launch-endfield.sh
```text

Look for these log lines:

- `using d3dmetal as the graphics backend` – D3DMetal is active.
- `Using the Vulkan renderer for d3d10/11 applications` – wined3d fallback (bad).
- `Cannot load DXIL conversion library` – vkd3d DX12 failure.

## When to upgrade to GPTK4

GPTK4 is only worth the manual integration if you need:

- **macOS 27+** (it’s the first version that ships D3DMetal 4).
- **DX12 performance** – Endfield can be forced into DX12 mode (via `-force-d3d12` if you build a custom launcher) and benefit from Metal 4.
- **MetalFX frame generation** – DLSS‑like upscaling built into Metal.

If you are on macOS 26, stick with the bundled D3DMetal 3.0; it already renders Endfield well.

## Summary checklist

- [ ] Build the patched Wine (`scripts/build-wine.sh all`).
- [ ] Swap into CrossOver (`scripts/swap-into-crossover.sh`).
- [ ] Create the bottle (`scripts/create-bottle.sh`).
- [ ] Install the Gryphline launcher.
- [ ] Launch Endfield via the launcher’s **Launch with DirectX 11** (or `-force-d3d11`).
- [ ] If you need a different backend, edit `cxbottle.conf` (keys: `CX_GRAPHICS_BACKEND`, `D3DM_ENABLE_METALFX`, `DXMT_ENABLE_NVEXT`, `WINEMSYNC`).
- [ ] Use `DEBUG=light ./scripts/launch-endfield.sh` for troubleshooting.

## See also

- [installation.md](installation.md) – full build & deployment guide.
- [graphics-performance.md](graphics-performance.md) – deeper dive into D3DMetal vs. DXMT vs. DXVK.
- [troubleshooting.md](troubleshooting.md) – common failures and fixes.
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) – measured performance on memory‑constrained Macs.
