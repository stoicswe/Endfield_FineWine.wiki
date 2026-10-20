# Swapping into CrossOver — Engineering Reference

*This page documents the process of deploying a patched Wine build into CrossOver for running Arknights: Endfield on Apple Silicon macOS. It covers the build-to-deploy pipeline, module swapping mechanics, code-signing requirements, and post-deployment configuration.*

[[_TOC_]]

## Overview

The **swapping_into_crossover** process involves three main phases:

1. **Build the patched Wine** — Compile a minimal 64-bit Wine with the necessary compatibility patches (Rosetta 2 signal fixes, ACE anti-cheat backports, etc.)
2. **Deploy into CrossOver** — Copy the installed CrossOver application, replace its core Wine modules with the patched versions, and re-sign the bundle
3. **Create the bottle and install the game** — Set up a Windows 11 bottle, configure graphics backend, and install the Gryphline launcher

This pipeline enables Endfield to pass the VMProtect/TenProtect protector and ACE anti-cheat, rendering through Apple's D3DMetal/DXMT pipeline.

> **⚠️ Important:** This process requires a licensed copy of CrossOver 26.3, Apple Silicon Mac, macOS 15 (Sequoia) or newer, and Rosetta 2. The patched Wine is x86_64 and runs under Rosetta 2 translation.

## Prerequisites

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **CrossOver** | **26.3** specifically (licensed from CodeWeavers) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Developer tools** | `xcode-select --install`; Homebrew (`brew.sh`) |
| **Disk space** | ~5 GB for build tree; ~5 GB for patched CrossOver copy |
| **Time** | Build ~10–60 min depending on cores; swap ~1–5 min |

### Required scripts and tools

- `./scripts/build-wine.sh` — Build patched Wine from source
- `./scripts/swap-into-crossover.sh` — Scripted deployment (recommended)
- Manual copy commands for auditability
- `codesign` for bundle re-signing
- `install_name_tool` for rpath configuration

## Phase 1: Build the Patched Wine

Build a minimal 64-bit Wine with the necessary patches. This is done once and the result is reused across deployments.

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install bison, mingw-w64, meson, pkg-config, etc.
./scripts-build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j (parallel build)
```javascript

### What the build produces

- `build/wine-build64/` — The patched 64-bit Wine tree
- Key patched modules:
  - `dlls/ntdll/ntdll.so` — Rosetta 2 signal handling fixes (NOP skip, privileged instruction fix)
  - `dlls/kernel32/kernel32.dll` — int3 dispatcher spoof for ACE tpshell
  - `dlls/ntoskrnl.exe/ntoskrnl.exe` — 17 emulated NT kernel functions for ACE
  - `dlls/ntdll/unix/sync.c` — QPC-based `NtDelayExecution` timing fix

> **⚠️ Note:** The build is intentionally minimal — it does not include graphics libraries, fonts, or TLS. Those remain in the CrossOver bundle and are not swapped.

## Phase 2: Deploy into CrossOver

### Scripted deployment (recommended)

The `swap-into-crossover.sh` script automates the entire process:

```bash
./scripts/swap-into-crossover.sh
```javascript

This script performs:

1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps the three patched modules into the copy:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 emulated kernel functions)
3. Adds the required rpath to `ntdll.so`:
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" \
     /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```javascript
4. Re-signs the bundle with ad-hoc signature:
   ```bash
   codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash
5. Creates a double-clickable `Arknights Endfield.app` launcher next to the patched app
6. Verifies the sealed bundle before first launch

### Manual deployment (auditability)

If you prefer to do it by hand:

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Expose the CrossOver root

CXR="$APP/Contents/SharedSupport/CrossOver"

# 3. Move original modules aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 4. Copy patched modules from build

cp "$PWD/build/wine-build64/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$PWD/build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$PWD/build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 5. Add rpath to ntdll.so (critical for D3DMetal/DXMT initialization)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6. Re-sign the outer bundle (preserves CodeWeavers nested signatures)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

### Module swap summary

| Patched module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

## Phase 3: Create the Bottle and Install the Game

### Create the bottle

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle (Win11 64-bit)
```bash

This creates a bottle with:
- Windows 11 64-bit prefix
- D3DMetal + DLSS + MSync enabled
- `cxbottle.conf` configured with `CX_GRAPHICS_BACKEND`, `DXMT_ENABLE_NVEXT`, `WINEMSYNC`

### Install the Gryphline launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via CLI: `wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
3. Keep default install location
4. Log in and let the launcher download the game

### Alternative: GUI bottle creation

Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set:
- Graphics → D3DMetal (or DXMT via env)
- DLSS → on (or TAAU/FSR3 on stock DXMT 0.80)
- MSync → on

Run `UPDATE=1 ./scripts/create-bottle.sh` to re-apply settings to an existing bottle.

## Running the Game

### Double-click the launcher

Double-click **`Arknights Endfield.app`** (created next to `CrossOver_Endfield_Patch.app`) to:
- Open the Gryphline launcher via the direct `wine --cx-app` path
- Install/update the game
- Launch into the game

> **Why an alias at all?** The launcher's Chromium web UI crashes when started from the CrossOver app's bottle **Start** button, but stays up when started via the direct `wine --cx-app` path this app uses.

### Direct game launch (skip launcher)

Once installed, launch directly:

```bash

# Using the launch script (handles wineserver cleanup, graphics args)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launch flags and configuration

| Flag/Setting | Effect |
|---|---|
| `-force-d3d11` | Forces DirectX 11 renderer (required; DX12/Vulkan fail under CrossOver 26.3) |
| `CX_GRAPHICS_BACKEND=dxmt` | DXMT backend (D3D11 → Metal; recommended for performance) |
| `CX_GRAPHICS_BACKEND=d3dmetal` | D3DMetal backend (GPTK4 path; optional upgrade) |
| `DXMT_ENABLE_NVEXT=1` | Enable DLSS via MetalFX (requires NGX fix; stock DXMT 0.80 black-screen) |
| `WINEMSYNC=1` | Enable Mach sync (already configured by `create-bottle.sh`) |
| `GPTK4` (optional) | Game Porting Toolkit 4 — upgrades D3DMetal 3.0 → 4.0; highly recommended for 120 FPS |

> **⚠️ Critical:** Endfield **must** run in DirectX 11 mode. It defaults to Vulkan/DX12, and neither works well under CrossOver 26.3 (DX12 → white screen from `vkd3d` shader compilation failure; Vulkan → black screen after swapchain recreation). Use the launcher's **Launch with DirectX 11** dropdown, or pass `-force-d3d11`.

### Debug logging

```bash

# Light: Wine errors only (safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full: CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+loaddll,+module" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting

### Common failures and fixes

| Symptom | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `swap-into-crossover.sh` which re-seals the bundle. If you edited files manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Verify you launched the *patched* app, not stock CrossOver. Check module swap paths. |
| **Launcher opens then immediately closes (GUI Start button)** | Use the generated `Arknights Endfield.app` alias (direct `wine --cx-app` path) or `scripts/launch-endfield.sh`. The GUI path's Chromium renderer crashes are unrelated to ACE. |
| **White/blank screen after game update** | Game update reset renderer to Vulkan/DX12. Re-select **DirectX 11** via launcher dropdown or `-force-d3d11`. Do **not** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114). |
| **Black screen with DLSS enabled** | Stock CrossOver 26.3's DXMT 0.80 has NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** instead. DLSS works only with DXMT build containing the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix. |
| **Vulkan mode: black screen after FPS/V-Sync change** | CrossOver's bundled MoltenVK doesn't survive swapchain recreation. Install MoltenVK 1.4.2 or the patched version, or play in DirectX 11. Delete `vulkan_pso_cache.bin` if changing MoltenVK versions. |
| **Bushes/grass render odd after MoltenVK update** | Delete `.../vulkan_pso_cache.bin
