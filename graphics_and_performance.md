# Graphics & Performance

This guide covers the graphics backends, performance optimization, and optional GPTK4 upgrade for running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine.

> **Important:** The anti-cheat fixes get Endfield past ACE; this page is about making it *render well*. For the full solution, see [installation.md](installation.md). For measured performance on memory-constrained Macs, see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

## The One Rule: Run Endfield in DirectX 11

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, and under CrossOver 26.3 those fail:

- **DX12** → `vkd3d` errors `Cannot load DXIL conversion library` (its DXIL/SM6 shaders never compile)
- **Native Vulkan** → MoltenVK also fails

**DX11 uses the mature D3DMetal/DXMT path and renders correctly.**

Set the renderer to **DirectX 11** in the launcher's dropdown next to the Start button (the plain Start button uses the default renderer), or launch with `-force-d3d11`:

```bash

# Using the launch script (recommended):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> ⚠️ **A game update can reset the renderer back to Vulkan/DX12** → white screen returns. Re-select DirectX 11 in the launcher. This is the usual cause when the white screen "comes back" after an update.

> ⚠️ **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (Windows error 1114). If you did this, restore the defaults from a stock `CrossOver.app`.

## Graphics Backends

CrossOver 26's Advanced Settings expose five per-bottle backends. Select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Description | Best For |
|---------|-------------|----------|
| **D3DMetal** *(recommended)* | DirectX 11/12 → Metal directly | Best performance; with GPTK4, DX12 → Metal 4 |
| **DXMT** | Metal-based D3D11/10 translation | Good for DX11 titles; supports DLSS/MetalFX |
| **DXVK** | DirectX 9/10/11 → Vulkan → MoltenVK | Fallback; extra hop, no DLSS |
| **Wine (wined3d)** | Wine's built-in software renderer | Not recommended for gaming |
| **Auto** | CrossOver chooses automatically | May not select the optimal backend |

### Backend Details

**D3DMetal** (Apple, closed source)
- Translates Direct3D 11 and 12 directly to Metal, skipping the DXVK→MoltenVK hops
- With GPTK4: D3DMetal 4 translates DX12 → Metal 4 (Apple's newest graphics API); DX11 titles fall back to Metal 3
- Trade-off: GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines

**DXMT** (`3Shain/dxmt`, open source, CodeWeavers-funded)
- Metal-based D3D11/10 translation layer targeting D3D11.1 feature level
- Shader converter `airconv` transpiles DXBC → LLVM IR / Apple AIR
- Latest v0.80 (2026-04-23); users report large gains vs. DXVK+MoltenVK for D3D11
- No shipping D3D12 (experimental `d3d12` directory exists in-tree)

**DXVK + MoltenVK** (open source)
- Classic two-hop: DirectX → Vulkan (DXVK) → Metal (MoltenVK)
- Broad D3D9/10/11 support; no D3D12 (D3D12 goes via vkd3d → Vulkan → MoltenVK)

## Configuring the Backend

The GUI stores settings in the bottle's `cxbottle.conf` (`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`):

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

You can set these manually:

```bash

# Example: force D3DMetal backend with MSync

defaults write ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf \
  CX_GRAPHICS_BACKEND -string "d3dmetal"
defaults write ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf \
  WINEMSYNC -string "1"
```bash

Or use the automated bottle creation script which sets these for you:

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle with D3DMetal + DLSS + MSync
```bash

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

### 1. Download from Apple

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Click **Downloads** and search "Game Porting Toolkit"
3. Sign in with an Apple ID (a free Apple Developer account has historically been enough)
4. Download **"Evaluation environment for Windows games 4.x"** (the DMG holds the D3DMetal redistributable in `redist/lib/external/`)
5. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name)

### 2. Apply to Your Patched CrossOver Copy

**Scripted (recommended)** — point the swap script at the DMG's `redist/lib/external`:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.

**Manual** — replace the two D3DMetal libraries:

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
```bash

> ⚠️ If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

**CXPatcher / Procyon (easier)** — [CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically. Its author has moved GPTK4 support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4. These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy.

### GPTK4 Caveats

- GPTK4 wants **macOS 27 (beta)** + Metal 4. On **macOS 26**, stay on the bundled D3DMetal 3.0
- GPTK4 in CrossOver 26.3: D3DMetal **4.0b2** runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23; 4.0b1 was the original tested config)
- Keep the `-old` / `external.cxorig` backups and be ready to revert: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock 3.0
- CrossOver 27 / Procyon may be the smoother route for GPTK4

## Performance Optimization

### On 16 GB Macs

Endfield fits on 16 GB, but only just — the game's GPU allocations share unified memory with everything else. A PC with 16 GB of RAM *plus* an 8 GB graphics card has effectively half again as much.

**Measured on MacBook Pro 14", Apple M4 (10-core CPU), 16 GB unified memory, macOS 27.0:**

| Metric | D3DMetal 3.0 (other apps open) | GPTK 4.0b2 (browsers/chat closed) |
|--------|-------------------------------|-----------------------------------|
| Endfield.exe memory | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB | 2.4 GB at launch → 4.9 GB |
| Free memory | ~23% reported, ~80 MB truly free | 70% at launch → 20–30% in play |

**Key findings:**
- **Quit other apps before playing** — browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going
- The **frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sat at 55–65% busy
- Spend spare GPU capacity on image quality, not on settings that add draw calls or memory

### Settings That Work on 16 GB

A starting point that was very playable:

- **Graphics Quality:** Very Low, then customize
- **Resolution:** 1800×1169 fullscreen
- **FPS:** 120, V-Sync off
- **Global and Teammate Skill Effects:** Low
- **Shadow Quality:** Very Low
- **Texture Quality:** Medium *(main memory lever — textures live in unified memory)*
- **Volumetric Fog:** Off
- **Volumetric Cloud:** Very Low
- **Anisotropic:** ×4
- **Ambient Occlusion:** Very Low
- **Scene / Ambient Details and Vegetation Density:** Low
- **Screen Space Reflections:** Off
- **Image Enhancement:** NVIDIA DLSS → DLAA, Sharpening 0
- **NVIDIA Reflex:** On
- **Contact Shadows:** On

### Understanding the Costs

| Setting | Cost on Mac |
|---------|-------------|
| **Texture Quality** | Main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls, i.e. work for the main thread that is already the bottleneck |
| **Resolution / anti-aliasing** | GPU work, and the GPU has headroom. DLSS works (D3DMetal presents the GPU as an NVIDIA adapter) |
| **Chromatic Aberration** | A deliberate colour-fringe blur — turning it off sharpens the image for free |
| **Frame cap** | 120 is fine if it holds; a 60 cap gives steadier pacing when it doesn't |

### Monitoring Your Mac

```bash

# Check swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization and memory

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Display Settings

- macOS **Displays → Default** size (1512×982 on a 14") — CrossOver renders at the "looks like" resolution; Default maps 2:1 onto the Retina panel, while "More Space" (1800×1169) is stretched 1.68×, which looks soft
- Default is ~30% fewer pixels than "More Space"
- Keep **High Resolution Mode off** (white screen; [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); it would also quadruple the pixel count)

## Troubleshooting Graphics Issues

### White / Blank Screen (Very Common After a Game Update)

**Cause:** The game shipped an update that reset its renderer to Vulkan or DirectX 12, and neither works well under CrossOver 26.3.

**Fix:** Run the game in DirectX 11:
1. Open the Gryphline launcher
2. Use the **dropdown next to the Start button → "Launch with DirectX 11"**
3. Or launch Unity with `-force-d3d11`

**Do not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error 1114).

### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

A DLL-init failure, usually from:
- Swapping graphics DLLs (see above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Fix:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`
2.
