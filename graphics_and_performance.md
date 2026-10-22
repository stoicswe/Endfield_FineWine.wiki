# Graphics & Performance

This page covers how to configure and tune the graphics backends for **Arknights: Endfield** on Apple Silicon macOS, the optional GPTK4 upgrade, and the real-world performance characteristics measured on Apple Silicon Macs.

For the anti-cheat and Wine-module fixes that make the game launch at all, see [Technical Architecture](technical.md). For memory-constrained Macs, see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

---

## TL;DR

- **Recommended setup:** `DXMT` backend + `-force-d3d11` launch flag → **~120 FPS on Max settings** on an M4 Pro.
- **GPTK4 is optional for DXMT** — DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the separate D3DMetal backend.
- **DLSS on stock DXMT (CrossOver 26.3) is broken** — use **TAAU** or **AMD FSR3** instead. A DXMT build with the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) can run DLSS via MetalFX.
- **MacBook Air is off-limits** — no active cooling means severe thermal throttling.
- **Performance is CPU + RAM bound**, not GPU. Quit background apps and expect ~90 °C thermals.

---

## Renderer: DirectX 11 (recommended) or Vulkan

Endfield defaults to **Vulkan/DX12**. DirectX 12 fails under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen). **DirectX 11** uses the mature D3DMetal/DXMT path and is the most-tested choice.

### Forcing DirectX 11

- **Via the Gryphline launcher:** use the dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`).
- **Via the launch script:** [`scripts/launch-endfield.sh`](../scripts/launch-endfield.sh) appends `-force-d3d11` by default.
- **Via direct wine invocation:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```

> **⚠️ A game update can reset the renderer back to DirectX 12** — that's the usual cause when the white screen "comes back." Re-select DirectX 11.

### The Vulkan renderer

Vulkan renders through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK, so Vulkan works out of the box.

- **CrossOver's stock MoltenVK (1.2.10)** also renders, but once the game recreates its swapchain (changing FPS or V-Sync does) the window stays black and the game has to be force-closed ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)). `swap-into-crossover.sh` downloads **1.4.2** by default (set `MVK_VER` to pin another release), which includes the fix.
- **Stock MoltenVK 1.4.2** fixes the black screen. Known remaining issues ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)): teleporting to Snowy Forest can hang the GPU (macOS then kills WindowServer), TAAU/FSR3 artifacts near Recycling Stations, and stutter until Metal's pipeline cache is built.
- **This repo's patched MoltenVK** (`patches/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) fixes those three. The FineWine Patcher ships it from 1.1.0 on.

Launch with:

```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```

> **⚠️ After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache** — `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` was compiled by the previous module build and can draw meshes with wrong shader/descriptor data. Delete it manually and let the game rebuild it.

---

## Pick the graphics backend

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Description | DLSS | Notes |
|---|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal, with DLSS upscaling served by MetalFX | ✅ | CrossOver 26.3 bundles D3DMetal 3.0. |
| **DXMT** | DirectX 11 → Metal; supports DLSS upscaling through MetalFX when its NGX resource-parameter fix is present | ✅ (with fix) | **Recommended.** Thinner translation layer, lower memory usage. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS) | ❌ | Functional but slower. |

**Enable MSync.** For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

The `cxbottle.conf` keys (verified against CrossOver 26.3.0):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

[`scripts/create-bottle.sh`](../scripts/create-bottle.sh) sets these for you. AVX2 (from Rosetta 2 on macOS 15+, not from GPTK) needs no setting — CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

---

## Installing GPTK4 (optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

> **[FineWine Patcher.app](../patcher-app/README.md) can do this for you:** mount the *"Evaluation environment for Windows games …"* DMG and the patcher's optional **GPTK4 / D3DMetal** step installs it into the copy it creates (only `lib64/apple_gptk/external/` is replaced). It is never bundled or redistributed — the app reads the DMG you supplied.

### 1. Download from Apple

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)). Sign in with an Apple ID. The file you want is **"Evaluation environment for Windows games 4.x"** — its DMG holds the D3DMetal redistributable in `redist/lib/external/`. Mount the `.dmg`.

### 2. Apply it to your **patched** CrossOver copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```

(Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.)

**Manual:**

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```

**CXPatcher / Procyon (easier):** [CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically. Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4. These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy.

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26, stay on the bundled D3DMetal 3.0.**
- Apple Silicon only; Rosetta 2 required.

---

## Performance notes

### Reference hardware

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM. Also tested on M3 / macOS 26.5.

### Bottleneck summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

### Thermal & CPU behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload.
- **Swap Pressure:** Even an M4 Pro experiences significant swap pressure under sustained play. **Quit background applications** (browsers, Discord, heavy apps) before launching.

### ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

### Tips to improve performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher). Vulkan is also supported.
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).

---

## DLSS under DXMT: stock and patched builds

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233), reported by LANCYPANCY; windlandneko supplied the PR and an Endfield A/B gameplay test on DXMT 0.80.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

For a stock installation, follow the upstream PR and CrossOver release notes for inclusion of the fix. GPTK updates affect the separate D3DMetal backend; this DXMT fix belongs in `nvngx.dll`.

---

## See also

- [Technical Architecture](technical.md) — the full engineering write-up, including the Rosetta 2 bug fixes and anti-cheat patch ports.
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, and settings that play well.
- [Installation & setup](installation.md) — full requirements, building, deploying, and running the game.
- [Troubleshooting](troubleshooting.md) — common failures and fixes.