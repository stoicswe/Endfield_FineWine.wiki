# Graphics Backends

> **Engineering Reference** · Endfield_FineWine
>
> This page documents the graphics translation backends available for running **Arknights: Endfield** on Apple Silicon macOS, how to select and configure them, and the trade-offs between them. It is written for users and contributors who need to understand the DirectX → Metal translation stack behind the patched CrossOver build and the FineWine standalone runtime.

---

## 1. Overview

Endfield is a **Unity IL2CPP** game that offers three renderers: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. On Apple Silicon there is no native DirectX, so every DirectX call must be translated to **Metal** by a compatibility layer. The choice of backend determines:

- Which renderer the game can use successfully
- Frame rate and frame pacing
- Memory (unified RAM) usage
- Upscaling options (DLSS, TAAU, FSR3)
- Mod compatibility (EFMI / 3DMigoto)

> [!IMPORTANT]
> Graphics configuration only matters **after** the game passes the VMProtect/TenProtect protector and the ACE anti-cheat. If Endfield will not launch at all, see [installation.md](../installation.md) and [troubleshooting.md](../troubleshooting.md) first.

---

## 2. Supported Backends

CrossOver 26 exposes five per-bottle graphics backends in **Advanced Settings → Graphics**:

| Backend | `CX_GRAPHICS_BACKEND` value | Translation path | Best for |
|---|---|---|---|
| **DXMT** | `dxmt` | DirectX 10/11 → Metal (direct) | **Endfield with `-force-d3d11`** — recommended |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via D3DMetal.framework / GPTK) | DirectX 12 titles, GPTK4 systems |
| **DXVK** | `dxvk` | DirectX 9/10/11 → Vulkan → MoltenVK → Metal | Fallback; extra translation hop |
| **WineD3D** | `wined3d` | DirectX → OpenGL → Metal | Legacy; not recommended for Endfield |
| **Auto** | *(key absent)* | CrossOver chooses per bottle | Usually DXMT or D3DMetal |

### DXMT (DirectX-to-Metal Translation) — Recommended for Endfield

DXMT (`3Shain/dxmt`) is an open-source, Metal-based D3D11/D3D10 translation layer. It maps Direct3D 11 API calls almost 1:1 to Metal, which makes it thinner and faster than the multi-hop alternatives.

- **Feature level:** D3D11.1
- **Shader conversion:** `airconv` transpiles DXBC → LLVM IR / Apple AIR
- **DLSS:** Supported through MetalFX when `nvngx.dll` contains the NGX resource-parameter fix (see §7)
- **Mods:** EFMI's `d3d11.dll` wrapper chains cleanly through DXMT

**Recommended Endfield configuration:**
- Backend: **DXMT**
- Game renderer: **DirectX 11** (`-force-d3d11`)
- Upscaling: **TAAU** or **AMD FSR3** on stock DXMT 0.80; **DLSS via MetalFX** with the NGX fix

### D3DMetal (Game Porting Toolkit)

D3DMetal is Apple's closed-source framework (part of the Game Porting Toolkit) that translates Direct3D 11 and 12 directly to Metal.

- CrossOver 26.3 bundles **D3DMetal 3.0**
- **GPTK4** upgrades this to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR)
- Higher CPU sync overhead than DXMT for modern D3D12 pipelines
- On **CrossOver ARM**, D3DMetal is **x86_64-only** and cannot be used by an ARM64 process

### DXVK (DirectX-to-Vulkan)

DXVK translates DirectX 9/10/11 to Vulkan, which MoltenVK then translates to Metal. This is an extra translation hop compared with DXMT or D3DMetal.

- No DLSS
- Heavy shader-compilation stutter
- EFMI injection fails under this path
- Not recommended for Endfield unless DXMT and D3DMetal both fail

### Vulkan via MoltenVK

Endfield's **native Vulkan renderer** runs through **MoltenVK** (Vulkan → Metal), independent of the bottle's `CX_GRAPHICS_BACKEND` setting.

- Works out of the box with the patched MoltenVK 1.4.2 bundled by the FineWine Patcher
- Stock CrossOver MoltenVK 1.2.10 goes black after swapchain recreation (FPS/V-Sync changes)
- Uses about half the GPU memory of DX11/DXMT on 16 GB Macs
- No DLSS; game offers TAAU and AMD FSR3 instead

Launch with Vulkan:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash
> Direct launches are **unsupported** and can stop at a black window on recent game builds. Prefer the Gryphline launcher.

### DirectX 12 — Not Supported

Endfield defaults to Vulkan/DX12. **DirectX 12 fails under CrossOver 26.3** because `vkd3d` cannot compile the game's DXIL/SM6 shaders, producing a white screen (`Cannot load DXIL conversion library`).

Setting the CrossOver backend to D3DMetal does **not** reroute DX12 away from `vkd3d` — the game itself must run in DirectX 11 or Vulkan.

---

## 3. Backend Comparison

| Backend | Flag | 3D Rendering | Mods (EFMI) | Performance | DLSS | Notes |
|---|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full | ✅ Working | ⭐ Best | Via MetalFX (with NGX fix) | **Recommended for Endfield** |
| **D3DMetal** | `-force-metal` | ✅ Full | ✅ Working | 🔶 Slower | Via MetalFX | GPTK4 upgrades this path |
| **D3DMetal** | `-force-d3d11` | ✅ Full | ✅ Working | 🔶 OK | Via MetalFX | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | N/A | Black/grey screen without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | No | Extra hop; shader stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | No | `Cannot load DXIL conversion library` |
| **Vulkan** | `-force-vulkan` | ✅ Full | ⚠️ Limited | 🔶 Good | No | Via MoltenVK; lower GPU memory |

---

## 4. Selecting a Backend

### In the CrossOver GUI

1. Open **CrossOver_Endfield_Patch.app**
2. Select the **Arknights Endfield** bottle
3. Choose **Advanced Settings → Graphics**
4. Select the backend (e.g. **DXMT** or **D3DMetal**)
5. Enable **MSync**
6. Enable **DLSS (MetalFX)** if using a DXMT build with the NGX fix or D3DMetal with GPTK4

### In `cxbottle.conf`

The GUI stores settings in the bottle's `[EnvironmentVariables]` section:

```text
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```text

| GUI setting | Key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Example:
```text
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```text

The [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) script writes these keys automatically.

### Environment variables

- `ROSETTA_ADVERTISE_AVX=1` — set automatically by CrossOver's `bin/wine` wrapper on macOS 15+; no manual key needed
- `CX_LOG` — enables CrossOver's default debug channels (`+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`) when set
- `WINEDEBUG` — **overwritten** by CrossOver's wrapper; use `--debugmsg` instead

### FineWine standalone (`runtime.json`)

For the standalone FineWine app, backends are declared in `runtime.json` under the `graphics` object:

```json
"graphics": {
  "dxmt": { "dllPath": "lib/dxmt", "overrides": { "d3d11": "n,b" } }
}
```javascript

- `dllPath` — folder of Wine DLLs relative to the build; added to `WINEDLLPATH`
- `overrides` — added to `WINEDLLOVERRIDES`
- A prefix set to a backend the runtime does not list uses Wine's own Direct3D

See [finewine-runtime-format.md](../finewine-runtime-format.md#graphics-backends) for the full format.

---

## 5. Launching Endfield with the Correct Renderer

The in-game graphics settings have no API option, and the plain **Start** button uses the default renderer (Vulkan/DX12).

### DirectX 11 (recommended)

Start the game with the Gryphline launcher's **Launch with DirectX 11** option (dropdown next to Start), which passes `-force-d3d11`.

Or launch directly (unsupported):
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Vulkan

Leave the game on its default Vulkan renderer, or launch with:
```bash
GFXARGS=-force-vulkan scripts/launch-endfield.sh
```bash

### DirectX 12 (avoid)

Do not use DirectX 12. If a game update resets the renderer to DX12, you will see a white screen. Re-select DirectX 11 in the launcher.

> [!TIP]
> A game update can reset the renderer back to DirectX 12
