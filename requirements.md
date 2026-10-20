# Requirements

## Hardware Specifications

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel-based Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer recommended. Tested on **macOS 27.0** and **macOS 26.5**. |
| **Memory** | 16 GB minimum, **24 GB+ recommended** for optimal performance (120 FPS on Max settings). |
| **Storage** | ~5 GB free disk space for the build tree, patched CrossOver installation, and bottle. |
| **GPU** | Apple Silicon GPU (Metal 3 / 4). Active cooling required — **MacBook Air is OFF-LIMITS** (no active cooling; expect ~90 °C thermals under sustained load). |

> ⚠️ **MacBook Air** — **Not recommended**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

## Software Requirements

| Requirement | Details |
|---|---|
| **Rosetta 2** | **Required**. Install via: `softwareupdate --install-rosetta --agree-to-license` The patched Wine is x86_64, running under Rosetta 2 translation. |
| **CrossOver** | **Version 26.3 specifically** (licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match CrossOver's Wine 11.0 ABI. A licensed install is required. |
| **Xcode Command Line Tools** | Required. Install via: `xcode-select --install` Provides `clang`, `make`, `bison`, and other build tools. |
| **Homebrew** | Recommended. Install from [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`). Used for build dependencies. |

## Build Dependencies

| Component | Package | Installation Notes |
|---|---|---|
| **bison** | `brew install bison` | Must be **≥ 3.0**; Homebrew's system bison is 2.3. Put it first on PATH or configure dies with "Your bison version is too old." |
| **flex** | `brew install flex` | Required for build |
| **mingw-w64** | `brew install mingw-w64` | Cross-compiler for Windows DLLs (32-on-64 support) |
| **meson** | `brew install meson` | Build system used by CrossOver source |
| **pkg-config** | `brew install pkg-config` | Library detection |
| **clang** | Included with Xcode CLT | CrossOver build uses Apple clang; no custom `cx-llvm` needed for 64-only Wine |
| **freetype** | `brew install freetype` | Font rendering library |
| **gnutls** | `brew install gnutls` | TLS library |
| **molten-vk** | `brew install molten-vk` | Vulkan-on-Metal layer |
| **sdl2** | `brew install sdl2` | SDL2 support |

> ⚠️ **Build environment** — Run build scripts under `arch -x86_64 bash` (Rosetta 2 host) for 64-bit-only Wine build. The DIY FOSS build produces x86_64 binaries that run under Rosetta 2 — it is **not** a native arm64 Wine.

## Installation Requirements

| Component | Details |
|---|---|
| **The game** | A **licensed** copy of Arknights: Endfield, installed via the Gryphline launcher (`endfield.gryphline.com`). |
| **CrossOver bottle** | `"Arknights Endfield"` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync). Created via `./scripts/create-bottle.sh`. |
| **Graphics backend** | Recommended: `CX_GRAPHICS_BACKEND=dxmt` with `-force-d3d11` launch flag. TAAU or FSR3 upscaling on stock DXMT 0.80. |
| **GPTK4** *(optional but highly recommended)* | Apple's Game Porting Toolkit 4 for best performance (120 FPS, ~50% less RAM). Upgrades bundled D3DMetal 3.0 → 4.0. Mount the *"Evaluation environment for Windows games …"* DMG and install via `GPTK_DIR="./scripts/swap-into-crossover.sh"` or the FineWine Patcher.app. |
| **Launch flag** | `-force-d3d11` required. Endfield defaults to Vulkan/DX12; both fail under CrossOver 26.3 → white/blank screen. DX11 uses the mature D3DMetal/DXMT path. |

> ⚠️ **GPTK4 note** — GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour. On macOS 26, stay on the bundled D3DMetal 3.0.

## Known Constraints

| Constraint | Details |
|---|---|
| **DXMT DLSS** | CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DLSS upscaling works through MetalFX when DXMT includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). |
| **Game update resets renderer** | A game update can reset the renderer back to Vulkan/DX12, causing a white screen. Re-select **DirectX 11** (launcher dropdown or `-force-d3d11`). |
| **Do not overwrite graphics DLLs** | Do **not** try to fix the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). |
| **Launcher vs. direct launch** | The Gryphline launcher's Chromium renderer crashes when started from CrossOver's bottle **Start** button. Use the **direct `wine --cx-app` path** (double-click the generated `Arknights Endfield.app`) or `scripts/launch-endfield.sh`. |
| **High Resolution Mode** | Leaves off — causes white screen ([issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). |
| **Memory-pressure freeze** | On 16 GB Macs