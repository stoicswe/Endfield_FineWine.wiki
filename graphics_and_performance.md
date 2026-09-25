```markdown

# Graphics & Performance

> **Endfield_FineWine** — getting Arknights: Endfield to *render well* on Apple Silicon macOS. The anti-cheat fixes get the game past ACE; this guide covers everything after that: choosing a graphics backend, installing GPTK4, tuning performance, and dealing with the quirks of running a Unity IL2CPP game through translated graphics pipelines.

**Tested configuration:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3.0 — ~60 FPS on Medium at 100% render scale using D3DMetal 3.0 with DirectX 11. Also verified on M3 / macOS 26.5 and a base M4 with 16 GB (memory-limited — see the section below).

---

## Table of Contents

- [The Short Version](#the-short-version)
- [Understanding the Graphics Stack](#understanding-the-graphics-stack)
- [Choosing a Graphics Backend](#choosing-a-graphics-backend)
- [The DirectX 11 Rule](#the-directx-11-rule)
- [Installing GPTK4 (Optional)](#installing-gptk4-optional)
- [Performance by Hardware Tier](#performance-by-hardware-tier)
- [Performance on 16 GB Macs](#performance-on-16gb-macs)
- [Vulkan Renderer (Experimental)](#vulkan-renderer-experimental)
- [Thermal & CPU Behaviour](#thermal--cpu-behaviour)
- [Performance Tuning Tips](#performance-tuning-tips)
- [Graphics Troubleshooting](#graphics-troubleshooting)
- [Checking Your Own Machine](#checking-your-own-machine)

---

## The Short Version

1. **Run Endfield in DirectX 11.** Use the Gryphline launcher's **"Launch with DirectX 11"** option (dropdown next to Start), or pass `-force-d3d11` when launching. This is the single most important setting.
2. **Set the CrossOver backend to D3DMetal** for the best experience. D3DMetal translates DirectX straight to Metal with zero intermediate hops.
3. **Enable MSync** and **DLSS (MetalFX)** in the bottle's Advanced Settings.
4. **You probably don't need GPTK4.** CrossOver 26.3 bundles D3DMetal 3.0, which is sufficient. GPTK4 upgrades to D3DMetal 4 (Metal 4, frame generation) but is macOS 27-era software and optional.
5. **On 16 GB Macs, memory is the bottleneck**, not the GPU. Quit background apps and lower texture quality first.

---

## Understanding the Graphics Stack

Arknights: Endfield uses **Unity 2021.3.34f5 with IL2CPP** (not Unreal Engine). The engine defaults to **Vulkan** as its renderer, but Unity's Vulkan path on macOS goes through MoltenVK (Vulkan → Metal), which has historically been problematic under CrossOver.

The practical graphics options on macOS are:

```text
Endfield Engine (Unity IL2CPP)
       │
       ├─ DirectX 11 mode ──→ D3DMetal / DXMT ──→ Metal ──→ Apple Silicon GPU
       │                                              (recommended path)
       │
       ├─ DirectX 12 mode ──→ vkd3d → Vulkan → MoltenVK → Metal
       │                     (broken: DXIL shaders fail to compile)
       │
       └─ Vulkan mode ──→ MoltenVK ──→ Metal
                          (experimental; needs MoltenVK 1.4.2+)
```text

### Why DirectX 11 is the sweet spot

| Renderer | Path | Status |
|---|---|---|
| **DirectX 11** | DX11 → D3DMetal → Metal | ✅ **Works perfectly.** Mature, stable, full feature support. |
| DirectX 12 | DX12 → vkd3d → Vulkan → MoltenVK → Metal | ❌ **White screen.** `vkd3d` can't compile the game's DXIL/SM6 shaders (`Cannot load DXIL conversion library`). |
| Vulkan | Vulkan → MoltenVK → Metal | ⚠️ **Experimental.** Works with MoltenVK 1.4.2+, but has swapchain recreation bugs and GPU hang issues in some areas. |

> **Important:** Setting the CrossOver *backend* to D3DMetal does **not** reroute the game's DX12 off `vkd3d`. The game itself must be set to DirectX 11 mode. This is a common point of confusion — the backend setting and the game's renderer setting are independent.

---

## Choosing a Graphics Backend

Open CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**.

### Available backends

| Backend | Description | Best For |
|---|---|---|
| **D3DMetal** *(recommended)* | DirectX 11/12 → Metal directly. With GPTK4, DX12 → Metal 4 is fastest. | Primary choice. Best performance and feature support. |
| **DXMT** | Metal-based D3D11/D3D10 translation. Good for DX11 titles. | Solid alternative; supports DLSS/MetalFX toggle. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK. Extra hop, no DLSS. | Fallback option. |
| **Wine (wined3d)** | Wine's built-in software renderer. | Last resort only. |

### Additional toggles

| Setting | Key | Notes |
|---|---|---|
| **DLSS (MetalFX)** | `D3DM_ENABLE_METALFX` / `DXMT_ENABLE_NVEXT` | Only available with D3DMetal or DXMT. Spoofs NVIDIA DLSS via MetalFX. |
| **MSync** | `WINEMSYNC` | Mach-semaphore sync. Reduces input lag and tearing. Already configured by `create-bottle.sh`. |
| **High Resolution Mode** | — | 192 DPI, disables pixel doubling. **Leave off** — causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). |

The GUI stores these as `cxbottle.conf` keys in the bottle's `[EnvironmentVariables]` section:

```ini

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
D3DM_ENABLE_METALFX = 1
WINEMSYNC = 1
```html

> **AVX2** needs no setting — CrossOver's `bin/wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` on macOS 15+, so Rosetta 2 advertises AVX2 support automatically.

---

## The DirectX 11 Rule

**This cannot be overstated: Endfield must run in DirectX 11 mode.**

The game defaults to Vulkan/DX12. Under CrossOver 26.3, both fail:

- **DX12** → `vkd3d` errors `Cannot load DXIL conversion library` (the game's Shader Model 6 shaders never compile) → **white/blank screen**.
- **Vulkan** → CrossOver's bundled MoltenVK 1.2.10 can't survive the game recreating its swapchain → **black screen** after FPS/V-Sync changes.

**How to force DirectX 11:**

1. **Via the Gryphline launcher (recommended):** Open `CrossOver_Endfield_Patch.app` → select the **Arknights Endfield** bottle → double-click **GRYPHLINK** → use the **dropdown next to the Start button → "Launch with DirectX 11"**. This passes `-force-d3d11` to Unity.

2. **Via command line:**
   ```bash

# Using the provided launcher script:

   ./scripts/launch-endfield.sh

# Or directly with wine:

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

3. **In-game settings:** Once the game is running in DX11 mode, the in-game graphics settings will persist across sessions. Set your preferred quality level and resolution here.

> **⚠️ A game update can reset the renderer back to Vulkan/DX12**, causing the white screen to return. If this happens, re-select DirectX 11 in the launcher. This is the most common cause of "it worked before, now it's broken" reports.

> **⚠️ Do NOT overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies.** Those DLLs are only meant to load through CrossOver's own D3DMetal backend mechanism. Dropping them in as defaults breaks `unityplayer.dll` initialization (**Windows error 1114**).

---

## Installing GPTK4 (Optional)

Apple's **Game Porting Toolkit 4** (GPTK4) upgrades the bundled D3DMetal **3.0 → 4**, enabling DirectX 12 → **Metal 4** translation with MetalFX frame generation and HDR. It is macOS 27-era software and **optional** — CrossOver 26.3's D3DMetal 3.0 works well for Endfield.

### Do you need it?

| Scenario | Recommendation |
|---|---|
| CrossOver 26.3, macOS 26 | **Not needed.** D3DMetal 3.0 is the matched version. |
| CrossOver 26.3, macOS 27 | **Optional upgrade.** GPTK4 gives DX12 → Metal 4 and frame generation. |
| CrossOver 27 / Procyon | Likely bundled or easier to integrate. |

### Installation

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.**

1. **Download** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list. Sign in with an Apple ID. Get the **"Evaluation environment for Windows games 4.x"** DMG. Its `redist/lib/external/` folder contains the D3DMetal redistributable.

2. **Apply to your patched CrossOver copy** (so you keep both the anti-cheat fixes and GPTK4):

   **Scripted (recommended):**
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
   The script rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed.

   **Manual:**
   ```bash
   GPTK_VOL="/Volumes/<mounted GPTK volume>"
   APP="/Applications/CrossOver_Endfield_Patch.app"
   cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
   mv D3DMetal.framework D3DMetal.framework-old
   mv libd3dshared.dylib  libd3dshared.dylib-old
   ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
   cd - >/dev/null
   xattr -rd com.apple.FinderInfo "$APP"
   codesign --force --sign - --preserve-metadata=entitlements "$APP"
   codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

3. **Using CXPatcher / Procyon (easiest):** [Procyon](https://github.com/italomandara/Procyon) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically. Use Procyon's pre-release for GPTK4 support. Note: these tools patch **graphics only** — you still need this project's Wine-module swap for the anti-cheat.

### Caveats

- **GPTK4 wants macOS 27 (beta) + Metal 4.** On macOS 26, stay on the bundled D3DMetal 3.0.
- Keep the `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0).
- GPTK4 in CrossOver 26.3: D3DMetal **4.0b2** runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified).
- Apple Silicon only; Rosetta 2 required.

---

## Performance by Hardware Tier

| Mac Tier | Recommended Settings | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100% render scale | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Low / Very Low | 30–45 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — |

> **MacBook Air is OFF-LIMITS.** No active cooling fans means sustained Rosetta translation causes severe thermal throttling, heavy stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Performance on 16 GB Macs

Endfield runs on a 16 GB Mac, but **memory is the limit, not the GPU**. Unified memory means the game's 5–6 GB of GPU allocations come out of the same pool as everything else — a PC with 16 GB RAM *plus* an 8 GB graphics card has effectively half again as much.

### What was measured (M4, 16 GB, macOS 27.0)

| | D3DMetal 3.0, other apps open | GPTK 4.0b2, browsers/chat closed |
|---|---|---|
| Endfield.exe memory | 8.9 GB | 7.7 → 11 GB |
| GPU memory in use | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy |
