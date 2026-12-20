# Source References

This page lists the upstream projects, source code locations, build dependencies, and reference documentation used by FineWine. It is the single place to look up where each component comes from, what license it carries, and where its version is pinned.

> [!NOTE]
> This page is part of the **References** section of the FineWine wiki. For step-by-step build and install instructions, see [installation.md](installation.md). For the engineering history behind each component, see the [engineering write-ups index](../project-information/README.md).

---

## Contents

- [Purpose](#purpose)
- [Upstream Components](#upstream-components)
  - [Wine](#wine)
  - [FEX (x86/x64 emulation)](#fex-x86x64-emulation)
  - [DXMT (Direct3D 10/11 on Metal)](#dxmt-direct3d-1011-on-metal)
  - [MoltenVK (Vulkan on Metal)](#moltenvk-vulkan-on-metal)
  - [KosmicKrisp (Vulkan on Metal)](#kosmickrisp-vulkan-on-metal)
  - [vkd3d-proton (Direct3D 12 on Vulkan)](#vkd3d-proton-direct3d-12-on-vulkan)
  - [DXVK (Direct3D 9/10/11 on Vulkan)](#dxvk-direct3d-91011-on-vulkan)
  - [mtld3d (Direct3D 9 on Metal)](#mtld3d-direct3d-9-on-metal)
  - [GLDirect (OpenGL 1.x on Direct3D 9)](#gldirect-opengl-1x-on-direct3d-9)
  - [Steam bridge / lsteamclient](#steam-bridge-lsteamclient)
  - [Media libraries (GStreamer, FFmpeg, Xiph)](#media-libraries-gstreamer-ffmpeg-xiph)
- [Build Dependencies](#build-dependencies)
- [Version Pins (`finewine-sources.lock`)](#version-pins-finewine-sourceslock)
- [License Summary](#license-summary)
- [Reference Documentation](#reference-documentation)
- [How to Update a Source Reference](#how-to-update-a-source-reference)
- [Related Documentation](#related-documentation)

---

## Purpose

FineWine is built from many upstream projects. Some are patched and rebuilt (Wine, FEX, DXMT, KosmicKrisp, vkd3d-proton, MoltenVK, DXVK, mtld3d, GLDirect, GStreamer, FFmpeg, Xiph libraries); others are used as-is from the FineWine build or from CrossOver's own archives.

This page exists so that:

- Anyone can find the exact source a component was built from.
- License obligations are visible in one place.
- Version bumps are traceable to `finewine-sources.lock` and the build scripts.
- New contributors know which projects are safe to fork, which must not be redistributed, and which are Apple-proprietary.

> [!WARNING]
> **Apple's Game Porting Toolkit (GPTK / D3DMetal) is evaluation-only software.** It may not be redistributed. FineWine does not bundle it, and the build scripts do not download it. If you want GPTK4, you must download the DMG from Apple yourself and point the patcher at it. See [graphics-performance.md](graphics-performance.md#installing-gptk4-optional).

---

## Upstream Components

### Wine

| Item | Detail |
|------|--------|
| **Role** | The Windows compatibility layer. FineWine's standalone runtime is built from upstream Wine; the patched CrossOver path uses CrossOver 26.3's Wine 11.0 fork plus FineWine patches. |
| **Upstream** | <https://gitlab.winehq.org/wine/wine> |
| **Mirror** | <https://github.com/wine-mirror/wine> |
| **License** | LGPL-2.1 (Wine portions); see `COPYING.LIB` |
| **Version pin** | `WINE_TAG` in `finewine-sources.lock` |
| **Build script** | `scripts/build-finewine-runtime.sh` |
| **Patches** | `patches/runtime/` |

FineWine's runtime has moved from Wine 11.21 to Wine 12.0-rc1 ([doc 54](project-information/54-wine-12-rebase.md)). The patched CrossOver path remains on Wine 11.0 because the swapped modules must match CrossOver 26.3's ABI.

### FEX (x86/x64 emulation)

| Item | Detail |
|------|--------|
| **Role** | Translates x86_64 and 32-bit Windows code to ARM64 inside FineWine's ARM64 Wine process. Used by FineWine standalone; not by the patched CrossOver path (which uses Rosetta 2). |
| **Upstream** | <https://github.com/FEX-Emu/FEX> |
| **License** | BSD-2-Clause (FEX); see the FEX repository |
| **Version pin** | `FEX_COMMIT` in `finewine-sources.lock` |
| **Build script** | `scripts/build-fex.sh` |
| **Patches** | `patches/fex/` |

Current pin: **FEX-2612** ([doc 53](project-information/53-fex-2612-update.md)). FEX upstream is Linux-only; FineWine carries local macOS patches (x18/TEB handling, writable/executable pages, 16K page support) that are not accepted upstream because FEX does not take AI-written code.

### DXMT (Direct3D 10/11 on Metal)

| Item | Detail |
|------|--------|
| **Role** | Direct3D 10/11 → Metal translation layer. Default graphics backend for FineWine prefixes. |
| **Upstream** | <https://github.com/3Shain/dxmt> |
| **License** | MIT (DXMT); NVAPI/NVNGX subcomponents have their own notices |
| **Version pin** | `DXMT_COMMIT` (or equivalent) in `finewine-sources.lock` |
| **Build script** | `scripts/build-dxmt.sh` |
| **Patches** | `patches/dxmt/` |

Latest tracked release: **v0.80** (2026-04-23). DXMT has no shipping D3D12. FineWine patches add MetalFX upscaling, DLSS-as-MetalFX, and shader-compilation overlay support.

### MoltenVK (Vulkan on Metal)

| Item | Detail |
|------|--------|
| **Role** | Vulkan → Metal translation. Used for Vulkan games, Direct3D 12 via vkd3d, and DXVK. |
| **Upstream** | <https://github.com/KhronosGroup/MoltenVK> |
| **License** | Apache-2.0 |
| **Version pin** | `MVK_VER` (default 1.4.2) |
| **Build script** | `scripts/build-moltenvk.sh` |
| **Patches** | `patches/moltenvk/` |

CrossOver bundles MoltenVK 1.2.10, which has a swapchain-recreation bug. FineWine installs stock 1.4.2 by default, and ships its own patched 1.4.2 with ray query and ray tracing pipeline support ([doc 21](project-information/21-metal4-and-ray-tracing.md)).

### KosmicKrisp (Vulkan on Metal)

| Item | Detail |
|------|--------|
| **Role** | Mesa-based, Vulkan 1.4 conformant Vulkan driver on Metal. Second Vulkan driver beside MoltenVK; default for new prefixes on macOS 26+. |
| **Upstream** | <https://www.lunarg.com/products/kosmickrisp/> (Mesa, LunarG) |
| **License** | MIT |
| **Version pin** | `MESA_COMMIT` in `finewine-sources.lock` |
| **Build script** | `scripts/build-kosmickrisp.sh` |
| **Patches** | `patches/kosmickrisp/` |

Current pin: Mesa main `71b1ea6` (2026-12-07) ([doc 51](project-information/51-kosmickrisp-mesa-update-2026-12.md)). Requires macOS 26+. FineWine patches add transform feedback, single-texel alignment, denorm controls, min/max reductions, custom border colors, compute derivatives, 64-bit atomics, wireframe, MetalFX as a command, and GPU failure logging.

### vkd3d-proton (Direct3D 12 on Vulkan)

| Item | Detail |
|------|--------|
| **Role** | Direct3D 12 → Vulkan → Metal. Second Direct3D 12 backend, used with KosmicKrisp for Shader Model 6.5+ and binding tier 3. |
| **Upstream** | <https://github.com/HansKristian-Work/vkd3d-proton> |
| **License** | LGPL-2.1 |
| **Version pin** | `VKD3D_PROTON_*` in `finewine-sources.lock` |
| **Build script** | `scripts/build-vkd3d-proton.sh` |
| **Patches** | `patches/vkd3d-proton/` |

Built as ARM64X using upstream's `build-arm64x.txt`. FineWine patches add RE Engine transient-buffer handling, reserved-resource fallback, and preprocessor pool changes.

### DXVK (Direct3D 9/10/11 on Vulkan)

| Item | Detail |
|------|--------|
| **Role** | Direct3D 9/10/11 → Vulkan → MoltenVK. Fallback backend for Direct3D 9 and older. |
| **Upstream** | <https://github.com/doitsujin/dxvk> |
| **License** | zlib/libpng |
| **Version pin** | DXVK 1.10.3 (from CrossOver's source archive) |
| **Build script** | `scripts/build-dxvk.sh` |
| **Patches** | `patches/dxvk/` |

FineWine patches fix sampler binding and push-constant issues for Portal 2 ([doc 31](project-information/31-direct3d-9-on-vulkan.md)).

### mtld3d (Direct3D 9 on Metal)

| Item | Detail |
|------|--------|
| **Role** | Direct3D 9 straight to Metal, no OpenGL or Vulkan in between. Third choice for "Direct3D 9 and older". |
| **Upstream** | <https://github.com/athei/mtld3d> |
| **License** | Zlib |
| **Version pin** | `MTLD3D_VERSION` in `finewine-sources.lock` |
| **Build script** | `scripts/build-mtld3d.sh` |
| **Patches** | `patches/mtld3d/` |

Current release: **v0.18.0**. The Windows side comes from release v0.15.5 (built with MSVC runtime); the Mac side is built by FineWine with a 32-bit address-window fix.

### GLDirect (OpenGL 1.x on Direct3D 9)

| Item | Detail |
|------|--------|
| **Role** | OpenGL 1.x → Direct3D 9 for 32-bit programs. Per-program choice, not a bottle-wide backend. |
| **Upstream** | <https://github.com/MrRendroc/gldirect> |
| **License** | MIT (GLDirect), Mesa 6.0, Siliconium changes |
| **Version pin** | `GLDIRECT_COMMIT` in `finewine-sources.lock` |
| **Build script** | `scripts/build-gldirect.sh` |
| **Patches** | `patches/gldirect/0001` |

Siliconium's patch ports GLDirect to mingw and adds S3TC textures, effect caching, and shader work. Offered per program only when both `gldirect` and `dxvk-d3d9` are present in the runtime ([docs/finewine-runtime-format.md](docs/finewine-runtime-format.md#opengl-on-direct3d-9-gldirect)).

### Steam bridge / lsteamclient

| Item | Detail |
|------|--------|
| **Role** | Steam client integration for FineWine's Steam tool. Provides `lsteamclient.dll` (overlay, achievements) and `steam.exe` stand-in. |
| **Source** | `runtime-extras/steam-bridge/` (FineWine's fork of Valve's lsteamclient) |
| **Upstream** | ValveSoftware/Proton (`experimental_11.0`, commit `9b2d233c`) |
| **License** | Valve's Steam SDK terms; see the bridge source |
| **Build script** | `scripts/build-steam-bridge.sh` |

FineWine merges Valve's lsteamclient changes three-way with its own override files. See [doc 52](project-information/52-proton-11.0-3-update.md) and [doc 48](project-information/48-proton-update-2026-12.md).

### Media libraries (GStreamer, FFmpeg, Xiph)

| Item | Detail |
|------|--------|
| **Role** | Media Foundation and DirectShow decoding for WMV, WMA, VP8, VP9, Opus, Ogg, Theora, and older codecs. |
| **GStreamer** | 1.24.4 (from CrossOver's archive), LGPL |
| **FFmpeg** | 6.1.6, shared, decoders only, LGPL 2.1 |
| **GLib** | 2.78, from CrossOver's archive |
| **libogg / libvorbis / libtheora** | 1.3.6 / 1.3.7 / 1.2.0, from Xiph.org release archives, BSD-style |
| **Build script** | `build-finewine-deps.sh` |
| **Patches** | `patches/runtime/0060` (GStreamer wiring) |

macOS provides H.264, HEVC, and AAC through VideoToolbox/AudioToolbox; FFmpeg does not decode those. See [doc 34](project-information/34-proton-features.md#media-playback-gstreamer-runtime-patch-0060) and [doc 36](project-information/36-fixes-from-siliconium-and-macgamefix.md#windows-media-and-vp9-video-ffmpeg).

---

## Build Dependencies

These are tools needed to build FineWine's runtime and apps. They are **not** shipped in releases.

| Dependency | Purpose | How to install |
|------------|---------|----------------|
| Xcode Command Line Tools | clang, headers, build tools | `xcode-select --install` |
| Homebrew | Package manager for macOS | <https://brew.sh> |
| bison (≥3.0) | Parser generator for Wine