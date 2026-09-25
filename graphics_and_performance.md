# Graphics & Performance

> **The anti-cheat fixes get Endfield past ACE; this page is about making it *render well*.** The research background (backends, Endfield's engine, the `cxbottle.conf` keys) is in [06-graphics-and-gptk.md](06-graphics-and-gptk.md). Measured numbers for memory-constrained Macs are in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## Table of Contents

1. [The Golden Rule: Run in DirectX 11](#the-golden-rule-run-in-directx-11)
2. [Understanding the Graphics Backends](#understanding-the-graphics-backends)
3. [Selecting a Backend in CrossOver](#selecting-a-backend-in-crossover)
4. [The Vulkan Renderer (Experimental)](#the-vulkan-renderer-experimental)
5. [Installing GPTK4 (Optional Upgrade)](#installing-gptk4-optional-upgrade)
6. [Performance by Hardware Tier](#performance-by-hardware-tier)
7. [Performance Tuning Tips](#performance-tuning-tips)
8. [Graphics Troubleshooting](#graphics-troubleshooting)

---

## The Golden Rule: Run in DirectX 11

**For Endfield specifically: set the game's own renderer to DirectX 11.** This is the single most important graphics setting.

Endfield defaults to Vulkan or DirectX 12, and **neither works well under CrossOver 26.3**:

| Renderer | What happens | Why |
|---|---|---|
| **DirectX 12** | White/blank screen | `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` |
| **Vulkan** | Renders, but crashes after swapchain changes | CrossOver's bundled MoltenVK doesn't survive the game recreating its swapchain (FPS/V-Sync changes) |
| **DirectX 11** | ✅ Works correctly | Uses the mature D3DMetal/DXMT path with zero intermediate hops |

> ⚠️ **Setting the CrossOver *backend* to D3DMetal is NOT enough.** It does not reroute the game's DX12 off `vkd3d`. The game itself must run in DirectX 11 mode.

### How to enable DirectX 11

**Recommended — from the Gryphline launcher:**

1. Open **`CrossOver_Endfield_Patch`** (not the stock CrossOver app)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK** to open the launcher
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

That item passes `-force-d3d11` to Unity. The plain **Start** button uses the game's default renderer (Vulkan), which will fail.

**Or launch directly with the flag:**

```bash

# Using the convenience script (adds -force-d3d11 automatically):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> ⚠️ **A game update can reset the renderer back to Vulkan/DX12**, causing the white screen to return. If this happens, re-select DirectX 11 in the launcher or in-game settings. The setting persists in the game's prefs at `HKCU\Software\Gryphline\Endfield`.

---

## Understanding the Graphics Backends

Endfield runs on **Unity 2021.3.34f5 (IL2CPP)** with a heavily customized renderer. It offers three renderers: Vulkan (default), DirectX 12, and DirectX 11. On macOS, these map through different translation layers:

```text
Endfield (DirectX 11)
       │
       ▼
CrossOver D3DMetal (Apple GPTK)  ← DirectX → Metal, zero hops
       │
       ▼
Apple Silicon GPU (Metal 3 / 4)
```text

### The three macOS graphics families

| Family | Path | Where it lives | Notes |
|---|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal | Apple GPTK / CrossOver bundled | Fastest path; the only one with DLSS-via-MetalFX |
| **DXMT** | DirectX 11 → Metal | `3Shain/dxmt` (open source) | Good for DX11 titles; supports DLSS/MetalFX |
| **DXVK + MoltenVK** | DirectX/Vulkan → Vulkan → Metal | Open source | Extra hop; no D3D12; no DLSS |

### Why D3DMetal is the recommended backend

- **Direct translation** from DirectX to Metal — no intermediate Vulkan step
- **DLSS support** via MetalFX (CrossOver presents the GPU as an NVIDIA adapter)
- **MSync** support for tear-free rendering via Mach semaphores
- **CrossOver 26 bundles D3DMetal 3.0** — no extra install needed
- **GPTK4** upgrades this to D3DMetal 4 (DirectX 12 → Metal 4) for the newest/fastest path

> **Important distinction:** GPTK/D3DMetal does **not** provide Vulkan. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal), which is a separate layer entirely. These are two different graphics families:
> - **DirectX → Metal directly** (D3DMetal / DXMT — where GPTK lives)
> - **DirectX/Vulkan → Vulkan → Metal** (DXVK / vkd3d + MoltenVK)
>
> The direct D3DMetal path is the faster one.

---

## Selecting a Backend in CrossOver

CrossOver 26's **Advanced Settings** expose per-bottle graphics backends:

1. Open **CrossOver_Endfield_Patch** → select the **Arknights Endfield** bottle
2. Click **Advanced Settings → Graphics**
3. Choose your backend from the dropdown: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`

### Backend recommendations

| Backend | Best for | Notes |
|---|---|---|
| **D3DMetal** *(recommended)* | DirectX 11/12 → Metal | With GPTK4, DX12 → Metal 4 is fastest; only path with DLSS-via-MetalFX frame generation |
| **DXMT** | DirectX 11 titles | Also supports the DLSS/MetalFX toggle |
| **DXVK** | Fallback | DirectX 10/11 → Vulkan → MoltenVK; extra hop, no DLSS |
| **Wine (wined3d)** | Fallback | Software-ish; not recommended for Endfield |

### Additional toggles

| Setting | Key | Notes |
|---|---|---|
| **DLSS (MetalFX)** | `D3DM_ENABLE_METALFX` / `DXMT_ENABLE_NVEXT` | Only available with D3DMetal or DXMT backend |
| **MSync** | `WINEMSYNC` | Mach-semaphore sync; reduces tearing |
| **High Resolution Mode** | — | 192 DPI, disables pixel doubling; **leave OFF** — causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

> 💡 **Easiest path:** let `scripts/create-bottle.sh` set everything up. It configures the bottle with D3DMetal, DLSS, and MSync automatically. The `cxbottle.conf` keys are documented in [06-graphics-and-gptk.md → Selecting a backend](06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26).

---

## The Vulkan Renderer (Experimental)

Endfield's **default** renderer is Vulkan, but it runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting. The MoltenVK version in the patched app's `lib64/` determines how well it works:

### Current state

| MoltenVK version | Behavior |
|---|---|
| **CrossOver's bundled (1.2.10)** | Renders, but window goes **black** after changing FPS or V-Sync (swapchain recreation bug) |
| **Stock MoltenVK 1.4.2** | Fixes the black screen; three remaining issues: GPU hang in Snowy Forest, TAAU/FSR3 artifacts, initial shader compile stutter |
| **This repo's patched MoltenVK** (`patches/moltenvk`) | Intended to fix all three remaining issues |

### How to try Vulkan

```bash

# Launch with Vulkan (requires patched MoltenVK 1.4.2+):

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

**Measured on a 16 GB M4 (CrossOver 26.2, stock MoltenVK 1.4.2):**
- Frame pacing felt smoother than DX11
- GPU used about half the memory of DX11
- No DLSS under Vulkan (the game offers TAAU and AMD FSR3 instead)
- FSR Frame Generation made it slower — disable it

> ⚠️ **Vulkan is still experimental.** The patched MoltenVK hasn't been fully measured yet. For the most stable experience, stick with **DirectX 11**.

See [14-performance-on-16gb-macs.md → Vulkan renderer](14-performance-on-16gb-macs.md#vulkan-renderer-experimental) for detailed measurements and settings.

---

## Installing GPTK4 (Optional Upgrade)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### What GPTK4 gives you

- **D3DMetal 4** translator: converts DirectX 12 → Metal 4 (Apple's newest graphics API)
- DX11 titles fall back to Metal 3
- **MetalFX frame generation** and HDR support
- The fastest possible graphics path on Apple Silicon

### 1. Download from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Find the Downloads list (search "Game Porting Toolkit")
3. Sign in with an Apple ID (a free Apple Developer account has historically been enough)
4. Download **"Evaluation environment for Windows games 4.x"** — its DMG holds the D3DMetal redistributable in `redist/lib/external/`
5. Mount the `.dmg` and note its volume name

### 2. Apply to your patched CrossOver

**Scripted (recommended):**

```bash

# Point the swap script at the DMG's redist/lib/external folder:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed. Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` so later rebuilds pick it up without the DMG.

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

> ⚠️ **Only copy `redist/lib/external/`** — ignore the DMG's Homebrew/Wine path (for standalone GPTK) and don't copy `redist/lib/wine/` DLLs. CrossOver has its own D3DMetal glue in `apple_gptk/wine/`.

### Using CXPatcher or Procyon (easier)

- **[CXPatcher](https://github.com/italomandara/CXPatcher)** drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically (drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point at your GPTK dmg)
- Its successor **[Procyon](https://github.com/italomandara/Procyon)** has GPTK4 support — use Procyon's pre-release for GPTK4
- These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat. Apply **both** to the same CrossOver copy.

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26, stay on the bundled D3DMetal 3.0**
- GPTK4 in CrossOver 26.3: D3DMetal **4.0b2** runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23)
- Keep the `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0)
- CrossOver 27 / Procyon may be the smoother route for GPTK4

---

## Performance by Hardware Tier

> **Tested Machine:** Apple **M4 Pro** (12-core: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.3. Also tested on M3 / macOS 26.5 and base M4 with 16 GB.

| Mac Tier | Recommended Settings | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100% render scale | ~60 FPS |
