# Graphics & Performance (D3DMetal, DX11, GPTK4)

## Overview

This page covers the graphics backend configuration, performance optimization, and GPTK4 integration for **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine build from Endfield_FineWine.

> **Key Principle:** Endfield defaults to **Vulkan**, but the mature macOS translation paths are DirectX→Metal. The practical choice once ACE is satisfied is forcing **DirectX 11** and using **DXMT** or **D3DMetal**, or running **Vulkan** through **MoltenVK**.

---

## Renderer: DirectX 11 (recommended) or Vulkan

### DirectX 11 is the most-tested renderer

The game defaults to Vulkan/DX12. **DX12 fails** under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen). Setting the CrossOver *backend* to D3DMetal is **not** enough to reroute the game's DX12 off vkd3d — the game itself must run in **DirectX 11** or **Vulkan**:

- Start it with the Gryphline launcher's **Launch with DirectX 11** (in the dropdown next to Start), which passes `-force-d3d11`. This is the supported way, **or**
- Launch `Endfield.exe` with `-force-d3d11` yourself (`scripts/launch-endfield.sh` does). This direct launch is not supported and can stop at a black window on recent game builds.

The in-game graphics settings have no API option, and the plain Start button uses the default renderer. A game update can reset the renderer back to DirectX 12 — that's the usual cause when the white screen "comes back".

### The Vulkan renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK, so **Vulkan works out of the box**:

- **CrossOver's stock MoltenVK (1.2.10)** also renders, but once the game recreates its swapchain (changing FPS or V-Sync does) the window stays black and the game has to be force-closed (`KhronosGroup/MoltenVK#2722`). `swap-into-crossover.sh` downloads **1.4.2** by default (set `MVK_VER` to pin another release), which includes the fix.
- **Stock MoltenVK 1.4.2** fixes the black screen. Remaining issues (teleporting to Snowy Forest can hang the GPU, TAAU/FSR3 artifacts near Recycling Stations, stutter until Metal's pipeline cache is built) are documented in issue [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22).
- **This repo's patched MoltenVK** (`patches/x64/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) is meant to fix those three. The FineWine Patcher ships it from 1.1.0 on (nightlies included), so you don't need to build it. To build it yourself, use `scripts/build-moltenvk.sh` (needs full Xcode), then `scripts/package.sh` and `scripts/apply-modules.sh`.
- **After swapping MoltenVK** (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache — `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` was compiled by the previous module build and can be reused after the change, drawing some meshes with wrong shader/descriptor data (e.g. bushes/grass as odd, stretched polygons). It is not cleared automatically; delete it manually and let the game rebuild it.

Launch it with `GFXARGS=-force-vulkan scripts/launch-endfield.sh`. This uses the direct launch, which is not supported and can stop at a black window on recent game builds.

On a 16 GB M4 (CrossOver 26.2, stock MoltenVK 1.4.2): the first Vulkan launch compiled shaders for ~10 minutes (~3–4 the next time), frame pacing felt smoother than DX11, and it used about half the GPU memory. There's no DLSS under Vulkan; the game offers TAAU and AMD FSR3 instead (FSR3 *Native AA* looked best, and FSR Frame Generation made it slower).

---

## Pick the graphics backend

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

> **16 GB Macs:** Endfield fits, but only just — the game's GPU allocations share unified memory with everything else, so memory, not the GPU, is the limit. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

### Enable MSync

For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3's stock DXMT 0.80, use **TAAU** or **AMD FSR3** until that fix is included; FineWine 1.2.3 preserves the source app's DXMT modules. [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) can set the backend and backend-specific toggle (the `cxbottle.conf` keys are listed in [06-graphics-and-gptk.md → Selecting a backend](06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26)). AVX2 (from Rosetta 2 on macOS 15+, not from GPTK) needs no setting: CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

---

## CrossOver ARM (experimental): recommended settings

These are for an `arm64` bottle made by the FineWine Patcher from **CrossOver Preview ARM** (preview 20261111, build 27.0.0.41303), which runs Endfield with no Rosetta. They come from testing on one machine on 2026-11-11, and they differ from x64:

| Setting | ARM | Why |
|---|---|---|
| Graphics backend | **Auto** (no `CX_GRAPHICS_BACKEND`) | The game's Vulkan renderer runs through MoltenVK. **DXMT** renders, but the game stalls every few seconds: in testing, 59 waits of 5 s or more in a 10-minute session, enough to cause hitching and `Server connection timed out`. **D3DMetal** isn't available on ARM: Apple ships it for x86_64 only. |
| MSync | **Off** (`WINEMSYNC = "0"`) | With DXMT, turning it off cut the stalls about threefold. |
| Renderer | The launcher's plain **Start** (Vulkan) | Don't use **Launch with DirectX 11** here; on ARM the DirectX 11 paths are the ones that stall. |
| Upscaling | **TAAU** or **AMD FSR3** | There's no DLSS under Vulkan, so `DXMT_ENABLE_NVEXT` and `D3DM_ENABLE_METALFX` aren't needed. With them on, CrossOver tries to redirect `nvngx.dll` to D3DMetal's x86_64-only copy. |

In the bottle's `cxbottle.conf`, the `[EnvironmentVariables]` section then holds just:

```ini
"WINEMSYNC" = "0"
```

Automated Setup also sets ARM bottles to report Windows 11 24H2 (build 26100) instead of the template's 22000.

Things to expect:

- **The first launch looks frozen** for several minutes while every pipeline is compiled through MoltenVK (`vulkan_pso_cache.bin` doesn't exist yet). Later launches are faster.
- **The patcher replaces CrossOver ARM's stock MoltenVK 1.2.10** with this repo's patched 1.4.2, built for arm64. Copies patched before that still have 1.2.10, where changing FPS or V-Sync can leave the window black, and some UI elements drew as **white blocks**; re-patch to get the fixes. With the patched build the world rendered correctly in testing (2026-11-12).
- **ACE's kernel drivers don't load on ARM.** The game still logged in and played in testing, with no ACE message, but longer sessions are untested.
- **Entering the world could crash or hang** in copies patched before 2026-11-12, from a stack-walk bug in CrossOver ARM's `ntdll.dll`. The patcher now fixes it; re-patch if you still see it.

Details and measurements: [19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md).

---

## Installing GPTK4 (optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

> **[FineWine Patcher.app](../patcher-app/README.md) can do this for you:** mount the *"Evaluation environment for Windows games …"* DMG and the patcher's optional **GPTK4 / D3DMetal** step installs it into the copy it creates (`lib64/apple_gptk/external/`, plus the D3DMetal DLLs from the DMG's `redist/lib/wine/`). It is never bundled or redistributed — the app reads the DMG you supplied. The manual steps below are the equivalent if you prefer the shell script or a CXPatcher/Procyon workflow.

### 1. Download from Apple

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)). Sign in with an Apple ID (a free Apple Developer account has historically been enough). The file you want is **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x") — its DMG holds the D3DMetal redistributable in `redist/lib/external/`. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

### 2. Apply it to your **patched** CrossOver copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended)** — point the swap script at the DMG's `redist/lib/external` and it rebuilds the patched app with D3DMetal and its DLLs (from the sibling `redist/lib/wine`) replaced, Apple's signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```

(Copy the DMG's whole `redist/lib` to `~/Downloads/GPTK_4/redist/lib` — the script's default `GPTK_DIR` is its `external` — and later rebuilds pick it up without the DMG.)

**Manual** — replace the two D3DMetal libraries and the D3DMetal DLLs (keep the `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"; done
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```

If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

(The folder is `apple_gptk`, with a trailing **k**. Only `redist/lib/external/` and the DLLs in `redist/lib/wine/x86_64-windows/` are needed — ignore the DMG's Homebrew/Wine path, which is for *standalone* GPTK. The DLLs go into `apple_gptk/wine/`, never into `lib/wine/`. CrossOver's own `apple_gptk/wine/` DLLs are Apple's D3DMetal glue too, built for