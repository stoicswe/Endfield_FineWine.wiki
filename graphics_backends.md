# Graphics Backends

How Endfield_FineWine gets a Windows game's Direct3D or Vulkan calls onto an Apple Silicon GPU — which translation layer does what, how each one is selected, and what to do when a backend misbehaves.

**Applies to:** FineWine (standalone) and FineWine Patcher (patched CrossOver).
**Audience:** anyone tuning a game that already launches, and anyone debugging a black screen, a white screen, or a stutter.

> [!NOTE]
> Graphics is a **downstream** concern. The anti-cheat work gets the game past ACE; this page is about making it *render well*. If the game does not start at all, start with [troubleshooting.md](../troubleshooting.md) instead.

---

## 1. The two families

Every backend in this project belongs to one of two families. The distinction explains almost every performance and compatibility difference you will see.

```mermaid
flowchart LR
    subgraph Direct["Direct to Metal (one hop)"]
        D3D11a["Direct3D 10/11"] --> DXMT["DXMT"]
        D3D11b["Direct3D 11/12"] --> D3DM["D3DMetal"]
        DXMT --> Metal1["Metal 3 / Metal 4"]
        D3DM --> Metal1
    end
    subgraph Via["Via Vulkan (two hops)"]
        D3D9["Direct3D 9 and older"] --> DXVK["DXVK"]
        D3D11c["Direct3D 10/11"] --> DXVK
        D3D12["Direct3D 12"] --> VKD3D["vkd3d"]
        VK["Vulkan"] --> MVK["MoltenVK"]
        DXVK --> VK
        VKD3D --> VK
        MVK --> Metal2["Metal 3"]
    end
```

| Family | Members | Character |
|---|---|---|
| **DirectX → Metal directly** | D3DMetal, DXMT | Fewer layers, lower CPU overhead, the faster path |
| **DirectX/Vulkan → Vulkan → Metal** | DXVK, vkd3d, MoltenVK | Broader API coverage, an extra hop, more shader-compilation cost |

> [!IMPORTANT]
> **GPTK / D3DMetal does not provide Vulkan.** It translates DirectX straight to Metal. Vulkan on Apple GPUs comes from **MoltenVK**, which CrossOver bundles and which this project patches. Conflating the two is the most common source of confusion when reading logs.

---

## 2. Backend catalogue

### 2.1 D3DMetal (Apple Game Porting Toolkit)

Apple's closed-source DirectX 11 and 12 → Metal translator. CrossOver ships it as a thin Windows-side shim plus a macOS framework.

| Property | Value |
|---|---|
| Translates | Direct3D 11 and 12 → Metal |
| Ships in | CrossOver at `lib64/apple_gptk/`; Apple's GPTK DMG |
| Version in CrossOver 26.3 | D3DMetal **3.0** (= GPTK 3.0) |
| Optional upgrade | GPTK 4 → D3DMetal **4** (DirectX 12 → **Metal 4**, MetalFX frame generation, HDR) |
| DLSS | Yes, served by MetalFX |
| Architecture | **x86_64 only** — cannot be loaded by an ARM64 process |

**The shim, not the implementation.** The `d3d11.dll` CrossOver installs for this backend is a ~114 KB forwarder into `D3DMetal.framework`. The real work happens on the macOS side of that boundary. This matters when you try to interpose a mod DLL (see [mod-injection/03](../mod-injection/03-crossover-backend-landscape.md)).

**GPTK4 is optional and macOS-27-era.** On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version and needs no action. GPTK4 wants macOS 27 and Metal 4.

> [!WARNING]
> **D3DMetal 4.0b3 and later must be installed with their own DLLs.** From 4.0b3 on, Apple's DLLs reach the framework through a jump table. CrossOver 26.3's D3DMetal 3.0 DLLs use `__wine_unix_call` instead, so they call the wrong functions with garbage arguments: every DirectX 11 program crashes inside `d3d11.dll` as it loads, then hangs on Wine's loader lock. 4.0b1 and 4.0b2 still work with the 3.0 DLLs.
>
> The FineWine Patcher installs the DMG's DLLs automatically and refuses a 4.0b3+ framework without them. See [18-d3dmetal-glue-mismatch.md](../project-information/18-d3dmetal-glue-mismatch.md).

### 2.2 DXMT

An open-source Direct3D 10/11 → Metal translator, funded by CodeWeavers. It is the recommended backend for Endfield on x64.

| Property | Value |
|---|---|
| Translates | Direct3D 10 and 11 → Metal (feature level 11.1) |
| Ships in | CrossOver at `lib/dxmt/`; FineWine's own runtime at `lib/dxmt` |
| Version in CrossOver 26.3 | DXMT **0.80** |
| Shader path | `airconv` transpiles DXBC → LLVM IR → Apple AIR |
| DLSS | Yes, via its own `nvngx.dll` → MetalFX temporal scaler |
| Architecture | ARM64X and x86_64 builds |

**Why it is usually the fastest path for Direct3D 11:**

1. It maps D3D11 calls close to 1:1 onto Metal, avoiding D3DMetal's heavier abstraction.
2. It uses roughly **half the RAM** of the D3DMetal path — the decisive factor on 16 GB Macs.
3. Frame pacing is stable; there is no DXVK-style shader-compilation stutter.
4. Its `d3d11.dll` is a full 4.7 MB implementation, so a mod's `d3d11.dll` wrapper has a normal module to chain to.

> [!WARNING]
> **DXMT 0.80 cannot run Endfield's DLSS.** The game stores input textures through NGX's `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion makes the lookup fail with `NGX: missing evaluation parameter Color` and a black scene. Use **TAAU** or **AMD FSR3** on that build. The fix is proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235); FineWine 1.2.3 alone does not replace DXMT with a fixed build.

### 2.3 DXVK

The classic Direct3D 9/10/11 → Vulkan translator, paired with MoltenVK.

| Property | Value |
|---|---|
| Translates | Direct3D 9, 10, 11 → Vulkan → MoltenVK → Metal |
| Ships in | CrossOver at `lib/dxvk/`; FineWine's runtime at `lib/dxvk` (Direct3D 9 only) |
| Version in CrossOver | DXVK **1.10.3** (the version CodeWeavers publishes with MoltenVK changes) |
| DLSS | No |
| Endfield | Heavy shader-compilation stutter; EFMI mods fail to load |

DXVK is a **fallback**, not a first choice. It is the closest structural analogue to the Linux/Proton setups where mod stacks are proven, which is why it appears in the mod-injection research — but for plain Endfield play, DXMT or D3DMetal wins.

### 2.4 MoltenVK (the Vulkan renderer)

MoltenVK is not a DirectX backend — it is the Vulkan → Metal layer that everything in the "via Vulkan" family sits on, and it is also what runs the game's **own** Vulkan renderer.

| Property | Value |
|---|---|
| Translates | Vulkan → Metal |
| Ships in | CrossOver at `lib64/libMoltenVK.dylib`; FineWine's runtime bundles it |
| Version in CrossOver 26.3 | **1.2.10** (stock) |
| Recommended | **1.4.2** or this repo's patched build |
| DLSS | Via the NGX patches (super resolution and frame generation) |
| Ray tracing | Via this repo's patches (see §7) |

**Version history that matters:**

| Build | Behaviour |
|---|---|
| CrossOver's stock **1.2.10** | Renders, but once the game recreates its swapchain (changing FPS or V-Sync does) the window stays black and the game must be force-closed ([MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| Stock **1.4.2** | Fixes the black screen. Remaining reports: a GPU hang teleporting to Snowy Forest, TAAU/FSR3 artifacts near Recycling Stations, stutter until the pipeline cache is built |
| **This repo's patched build** (`patches/x64/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) | Addresses those three. Shipped by the FineWine Patcher from 1.1.0 on |

> [!IMPORTANT]
> **After swapping MoltenVK, delete the game's pipeline cache.** `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` was compiled by the previous module build. Reusing it draws some meshes with wrong shader/