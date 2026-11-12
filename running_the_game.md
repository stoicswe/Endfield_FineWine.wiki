# Running the Game — Getting Started

This page covers everything you need to know about launching **Arknights: Endfield** after the patched CrossOver Wine is installed. It assumes you have already completed the [installation](installation.md) steps and have a working bottle named `Arknights Endfield`.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Quick launch checklist

| Step | Action |
|---|---|
| 1 | Confirm you're using `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver) |
| 2 | Launch the **Gryphline launcher** from the bottle's page |
| 3 | Select **Launch with DirectX 11** from the dropdown next to Start |
| 4 | Play — the game defaults to DX12, which does not work under CrossOver 26.3 |

---

## 1. Launching the game

### Recommended: via the Gryphline launcher

The launcher sets up the game's working directory and session state, and it's the only supported way to start the game.

1. Open the patched CrossOver app:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
2. In the bottle page for **Arknights Endfield**, click **Start** to open the Gryphline launcher.
3. Log in with your Gryphline account.
4. In the launcher, next to the **Start** button, open the dropdown and choose **Launch with DirectX 11**.
5. The game will download/update as needed and launch.

**Why DirectX 11?** Endfield defaults to DirectX 12, which fails under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen). DirectX 11 uses the mature D3DMetal/DXMT path. A game update can reset the renderer back to DirectX 12 — that's the usual cause when the white screen "comes back"; just re-select DirectX 11.

### Direct launch (unsupported — reference only)

Starting `Endfield.exe` directly, without the Gryphline launcher, is **not a supported way to use FineWine**. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> [!NOTE]
> The launcher passes `-force-d3d11` at spawn. A direct `Endfield.exe` launch does **not** inherit the launcher's DirectX-11 setting — Unity defaults to Vulkan without it.

### The launcher window closes immediately

If the launcher's window closes within ~1–2 seconds, the launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. This is unrelated to the ACE fixes and no bottle setting fixes it. **It does stay up via the direct `wine --cx-app` path:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Use this command to install, update, and play. Details: [15 — The Gryphline launcher crash](project-information/15-launcher-qtwebengine-crash.md).

---

## 2. Graphics backends

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Upscaling | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | TAAU / FSR3; DLSS via MetalFX with NGX fix | ⭐ **Recommended.** Best performance, lowest RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | DLSS via MetalFX | Works but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | None | Heavy shader compilation stutter; EFMI won't load |
| **DirectX 12** | *(default)* | ❌ Broken | N/A | White screen — `Cannot load DXIL conversion library` |

### DXMT + `-force-d3d11` (recommended)

DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction D3DMetal introduces. On the reference M4 Pro this yields **~120 FPS on Max settings** with roughly **8–12 GB RAM** — up to a 50% reduction vs. the D3DMetal path.

```bash

# In the Gryphline launcher dropdown next to Start: "Launch with DirectX 11"

# or add the flag to launch options:

-force-d3d11
```text

### DLSS and upscaling

| DXMT build | DLSS support | Recommended upscaler |
|---|---|---|
| Stock CrossOver 26.3 / DXMT 0.80 | ❌ Black screen (`NGX: missing evaluation parameter Color`) | **TAAU** or **AMD FSR3** |
| DXMT with NGX fix (3Shain/dxmt#235) | ✅ DLSS via MetalFX | **DLSS** |

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. FineWine 1.2.3 does not ship that DXMT fix. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### Vulkan

Vulkan renders through the patched MoltenVK the patcher bundles, so **Vulkan works out of the box**. There's no DLSS under Vulkan; the game offers TAAU and AMD FSR3 instead (FSR3 *Native AA* looked best). Vulkan can feel smoother than DX11 with better frame pacing, and uses about half the GPU memory — but the first Vulkan launch compiled shaders for ~10 minutes on a 16 GB M4.

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

> [!WARNING]
> **Do NOT overwrite** `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies to "fix" the white screen. Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism; dropping them in breaks `unityplayer.dll` init (Windows error **1114**).

---

## 3. Performance tuning

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

### Tips to improve performance

- **Close browsers, Discord, and other heavy background apps** before launching. Every gigabyte another app holds is a gigabyte the compressor has to juggle.
- **Cap the frame rate.** Set in-game **60 FPS**; with the D3DMetal backend you can also export **`D3DM_MAX_FPS=60`**. At 67–99% GPU utilisation a capped frame loop paces far more evenly than an uncapped, GPU-saturated one.
- **Lower the render load.** Drop to a **1080p-class resolution** (or ~70–80% render scale) and lower **Texture Quality** — resolution/AA is GPU work and textures are the main *memory* lever. **Volumetric Fog and Volumetric Cloud** are the most expensive GPU effects; set them low or off.
- **Prefer the DXMT backend for memory headroom.** On DXMT the game uses roughly **half the RAM** of the D3DMetal path.
- **Enable MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).

### Thermal behaviour

- **CPU Utilization:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with the Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Swap Pressure:** Even an M4 Pro experiences significant swap pressure under sustained play. **Quit background applications** before launching.

### ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

## 4. Debug logging

To capture a debug log from the launcher or game, use the patched app's `wine` wrapper. **Important:** CrossOver's wrapper overwrites an exported `WINEDEBUG` variable — pass channels with `--debugmsg` instead.

```bash

# Full CrossOver log (heavy — leave off while playing):

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+seh,+unwind,+process,+module,+loaddll,+ntoskrnl" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Lightweight (Wine errors only — cheap enough to leave on while playing):

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > ~/endfield-debug/wine.log 2>&1
```bash

Useful channels:

| Channel | Purpose |
|---|---|
| `+seh,+unwind` | Exception handling — the stage-1 protector loop shows up here |
| `+ntoskrnl` | Kernel emulation — ACE driver calls and `KeBugCheckEx` |
| `+loaddll,+module` | Module loads — verify the patched `ntdll.so`/`kernel32.dll`/`ntoskrnl.exe` are loaded |
| `+process` | Process lifecycle — confirms the backend was applied (`set_graphics_backend using …`) |

For a failure report, capture a log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh).

---

## 5. Troubleshooting

### White / blank screen (very common after a game update)

The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3. **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. **Vulkan also works** through the patched MoltenVK.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

Details: [05 — Swapping Modules into CrossOver](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

### Clicking a bottle's program opens the *stock* CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub it generates. Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

### Black window when starting `Endfield.exe` directly

Direct launches (including `scripts/launch-endfield.sh`) are not a supported way to use FineWine, and on recent game builds they can stop here. Start the game from the Gryphline launcher instead.

### Freeze with sound still playing on a 16 GB Mac

The memory-pressure freeze described in [14 — Performance on 1
