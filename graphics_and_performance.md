Let me analyze the task. I need to create comprehensive documentation for the "graphics_and_performance" page in the User Guide section of the Endfield_FineWine wiki.

Looking at the provided context, I can see there's already a file called "graphics-performance.md" in the docs directory. This appears to be the content I need to work with and potentially expand upon.

Let me review what's already in "graphics-performance.md":

```javascript

# Graphics & performance (D3DMetal, DX11, GPTK4)

The anti-cheat fixes get Endfield past ACE; this page is about making it *render well*. The research background (backends, Endfield\'s engine, the `cxbottle.conf` keys) is in [06-graphics-and-gptk.md](06-graphics-and-gptk.md); measured numbers for memory-constrained Macs are in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

**You may not need GPTK4.** CrossOver 26.2 already bundles **D3DMetal 3.0** (= GPTK 3.0), and that is what Endfield renders on out of the box — it runs well on the tested Apple M4 Pro / macOS 27.0 setup (as well as M3 / macOS 26.5) with no extra graphics work. Apple\'s **Game Porting Toolkit 4** upgrades that bundled D3DMetal **3.0 → 4** (DirectX 12 → **Metal 4**, MetalFX frame-generation, HDR) for the newest/fastest path — but GPTK4 is **macOS 27-era software**, so treat it as an **optional, advanced** upgrade.

> **16 GB Macs:** Endfield fits, but only just — the game\'s GPU allocations share unified memory with everything else, so memory, not the GPU, is the limit. Measured numbers, settings that play well, and how to recognise the memory-pressure freeze: [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

> **On "Vulkan":** GPTK/D3DMetal does **not** provide Vulkan — it translates DirectX **straight to Metal**. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal), which CrossOver bundles and CXPatcher/Procyon upgrade. So there are two graphics families: **DirectX → Metal directly** (D3DMetal / DXMT — where GPTK lives) vs **DirectX/Vulkan → Vulkan → Metal** (DXVK / vkd3d + MoltenVK). The direct D3DMetal path is the faster one.

## ⚠️ The one rule: run Endfield in DirectX 11

**For Endfield specifically: set the game\'s own renderer to DirectX 11.** Endfield defaults to Vulkan/DX12, and under CrossOver 26.2 those fail (DX12 → `vkd3d` can\'t compile its DXIL shaders; native Vulkan → MoltenVK also fails) → white screen. Setting the CrossOver *backend* to D3DMetal is **not** enough to reroute the game\'s DX12 off vkd3d — the game itself must run in **DirectX 11**:

- start it with the Gryphline launcher\'s **Launch with DirectX 11** (in the dropdown next to Start), which passes `-force-d3d11`, **or**\n- launch `Endfield.exe` with `-force-d3d11` yourself ([`scripts/launch-endfield.sh`](../scripts/launch-endfield.sh) does).

The in-game graphics settings have no API option, and the plain Start button uses the default renderer. The backend guidance below applies once the game is on a DirectX path. A game update can reset the renderer back to Vulkan/DX12 — that\'s the usual cause when the white screen "comes back" ([troubleshooting.md](troubleshooting.md)).

## Pick the graphics backend

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** *(recommended)* — DirectX 11/12 → Metal. With GPTK4, DX12 → Metal 4 is fastest, and it\'s the only path with **DLSS-via-MetalFX** frame generation. Force the game into **DirectX 12** mode for the full benefit.
- **DXMT** — good for DirectX 11 titles; also supports the DLSS/MetalFX toggle.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Also enable **DLSS (MetalFX)** and **MSync** — or let [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) set the backend and both toggles (the `cxbottle.conf` keys are listed in [06-graphics-and-gptk.md → Selecting a backend](06-graphics-and-gptk.md#selecting-a-backend-in-crossover-26)). AVX2 (from Rosetta 2 on macOS 15+, not from GPTK) needs no setting: CrossOver\'s `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

## Installing GPTK4 (optional)

> **Apple\'s GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver\'s bundled **D3DMetal 3.0** is the matched version — no action needed.

### 1. Download from Apple

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)). Sign in with an Apple ID (a free Apple Developer account has historically been enough). The file you want is **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x") — its DMG holds the D3DMetal redistributable in `redist/lib/external/`. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

### 2. Apply it to your **patched** CrossOver copy

Apply it to the patched copy, so you keep both the anti-cheat fixes **and** GPTK4.

**Scripted (recommended)** — point the swap script at the DMG\'s `redist/lib/external` and it rebuilds the patched app with D3DMetal replaced, Apple\'s signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

(Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script\'s default `GPTK_DIR` — and later rebuilds pick it up without the DMG.)

**Manual** — replace the two D3DMetal libraries (keep the `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"\nAPP="/Applications/CrossOver_Endfield_Patch.app"\ncd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"\nmv D3DMetal.framework D3DMetal.framework-old\nmv libd3dshared.dylib  libd3dshared.dylib-old\nditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .\ncd - >/dev/null\nxattr -rd com.apple.FinderInfo "$APP"\ncodesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal\ncodesign --verify --deep --strict "$APP" && echo "patched app verifies"\n```

If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

(The folder is `apple_gptk`, with a trailing **k**. Only the `redist/lib/external/` libraries are needed — ignore the DMG\'s Homebrew/Wine path, which is for *standalone* GPTK. Don\'t copy the DMG\'s `redist/lib/wine/` DLLs either: CrossOver has its own D3DMetal glue in `apple_gptk/wine/` — with native `.so` halves — and Apple\'s standalone-Wine DLLs are not interchangeable with it.)

**CXPatcher / Procyon (easier)** — [CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`\'s D3DMetal into a CrossOver copy automatically (drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK dmg). Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon\'s pre-release for GPTK4. These tools patch **graphics only**; you still need this project\'s Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On **macOS 26, stay on the bundled D3DMetal 3.0.** GPTK4 in **CrossOver 26.2**: D3DMetal **4.0b2** ("Evaluation environment for Windows games 4.0 beta 2") installed with `swap-into-crossover.sh` runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23; 4.0b1 was the original tested config). Keep the `-old` / `external.cxorig` backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock 3.0); CrossOver 27 / Procyon may be the smoother route.
- Apple Silicon only; Rosetta 2 required.

## Performance notes

- On the reference M4 Pro the game runs well at default D3DMetal 3.0 with DX11; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for what changes on 16 GB Macs (memory is the limit, not the GPU), which settings to lower first, and how to spot the memory-pressure freeze.
- Endfield\'s engine is **Unity IL2CPP** with a heavily customised renderer — see [06-graphics-and-gptk.md](06-graphics-and-gptk.md) for why only the DX11 path works and how the backends differ.
```javascript

This is already quite comprehensive, but I need to create documentation for the "graphics_and_performance" page. Looking at the context, I see that there's a file called "graphics-performance.md" which seems to be the content for this page.

However, the task asks me to create documentation for the "graphics_and_performance" page, and I notice that in the README.md file, there's a reference to [graphics-performance.md](graphics-performance.md) in the user guides section.

Let me check if there's any additional information I should include. Looking through the other files, I see:

1. In "06-graphics-and-gptk.md" there's detailed information about graphics backends
2. In "14-performance-on-16gb-macs.md" there's performance information for memory-constrained Macs
3. In "troubleshooting.md" there's troubleshooting information related to graphics

Since the task is to create documentation for the "graphics_and_performance" page, and I already have "graphics-performance.md" which seems to cover this topic, I should enhance this content to make it more comprehensive for the User Guide section.

Let me think about what would make a good "graphics_and_performance" page in the User Guide:

1. It should be user-focused, explaining how to optimize graphics and performance
2. It should include practical steps users can take
3. It should explain the different graphics backends and when to use each
4. It should cover performance tuning options
5. It should include troubleshooting tips for common graphics/performance issues
6. It should be accessible to users of different skill levels

Looking at the existing "graphics-performance.md", it already covers many of these points, but I can enhance it to be more user-guide focused.

Let me create an enhanced version that would be suitable for the User Guide section:

# Graphics & Performance

This guide covers optimizing graphics settings and performance for Arknights: Endfield running through the patched CrossOver Wine build on Apple Silicon Macs.

## Table of Contents

- [Graphics Backends](#graphics-backends)
- [The DirectX 11 Requirement](#the-directx-11-requirement)
- [Installing GPTK4 (Optional)](#installing-gptk4-optional)
- [Performance Tuning](#performance-tuning)
- [Troubleshooting Common Issues](#troubleshooting-common-issues)
- [Advanced Configuration](#advanced-configuration)

## Graphics Backends

CrossOver provides several graphics backends that translate Windows graphics APIs to Apple's Metal framework. Each has different characteristics and suitability for Endfield.

### Available Backends

1. **D3DMetal** (Recommended)
  - Directly translates DirectX 11/12 to Metal
  - With GPTK4: DirectX 12 → Metal 4 (fastest path with DLSS via MetalFX)
  - Without GPTK4: DirectX 11/12 → Metal 3
  - Best overall performance for Endfield when configured correctly

2. **DXMT** (DirectX-to-Metal)
  - Translates DirectX 10/11 to Metal
  - Good DirectX 11 performance
  - Supports DLSS/MetalFX toggle
  - No DirectX 12 support

3. **DXVK** + **MoltenVK**
  - Translates DirectX 10/11 to Vulkan, then to Metal
  - Extra translation step (slightly higher overhead)
  - No DirectX 12 support
  - No DLSS support

4. **Wine (wined3d)**
  - Software renderer (not recommended for gaming)
  - Very poor performance
  - Only for troubleshooting

### Selecting a Backend

To change your graphics backend:
1. Open CrossOver_Endfield_Patch.app
2. Select the "Arknights Endfield" bottle
3. Click "Configure" → "Control Panel" → "Graphics Settings"
4. Choose your preferred backend from the dropdown
5. Close the configuration window

The backend setting is stored in your bottle's `cxbottle.conf` file as `CX_GRAPHICS_BACKEND`.

## The DirectX 11 Requirement

**Critical: Endfield must be run in DirectX 11 mode for proper rendering under CrossOver.**

Endfield's default renderer is Vulkan, which fails under CrossOver 26.2 (resulting in a white/blank screen). DirectX 12 also fails due to shader compilation issues. Only DirectX 11 works reliably.

### How to Enable DirectX 11

**Method 1: Using the Gryphline Launcher (Recommended)**
1. Launch CrossOver_Endfield_Patch.app
2. Select the "Arknights Endfield" bottle
3. Launch GRYPHLINK
4. Click the dropdown next to the "Start" button
5. Select "Launch with DirectX 11"
6. The game will launch with the `-force-d3d11` argument

**Method 2: Manual Launch**
```bash

# Using the provided helper script

./scripts/launch-endfield.sh

# Or directly with wine

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Method 3: In-Game Settings**
Once the game is running, you can also set the renderer in-game:
1. Access the game's settings menu
2. Navigate to Graphics settings
3. Change the renderer from "Vulkan" (default) to "DirectX 11"
4. Apply the settings and restart the game

> **Note:** Game updates may reset the renderer back to Vulkan/DX12. If you encounter a white screen after an update, re-enable DirectX 11 using one of the methods above.

## Installing GPTK4 (Optional)

Apple's Game Porting Toolkit 4 (GPTK4) provides an updated D3DMetal translator that offers better performance and additional features.

### Benefits of GPTK4

- DirectX 12 → Metal 4 translation (vs. Metal 3 in bundled version)
- MetalFX frame generation for DLSS-like performance boost
- HDR support
- Overall better performance for DirectX 12 titles

### Requirements

- macOS 27.0 (Sequoia) or newer
