# Source References — FineWine Wiki

This page is the central reference for all external sources, upstream projects, dependencies, and attribution used by **FineWine**. It is intended for contributors, auditors, and anyone who wants to verify where the code in FineWine comes from, how it is licensed, and how to obtain the original sources.

> [!TIP]
> If you are looking for the step-by-step installation guide, see [installation.md](../installation.md). If you want the engineering write-ups, see the [project-information index](../project-information/README.md).

---

## Contents

- [About FineWine](#about-finewine)
- [Upstream Projects & Dependencies](#upstream-projects--dependencies)
- [Source Code Repositories](#source-code-repositories)
- [Patches & Ports](#patches--ports)
- [Licensing & Attribution](#licensing--attribution)
- [Verifying Sources](#verifying-sources)
- [How to Contribute Sources](#how-to-contribute-sources)
- [Related Documentation](#related-documentation)
- [Troubleshooting Source Issues](#troubleshooting-source-issues)

---

## About FineWine

FineWine is a compatibility project for running Windows games on Apple Silicon (ARM) Macs. It consists of two independent projects that share the goal of running **Arknights: Endfield** and other Windows games without CrossOver or Rosetta 2 where possible:

| Project | What it is | Games | Needs CrossOver | macOS |
|---|---|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (Wine 12 + FEX + DXMT) | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox) | No | 26 or newer |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 so Endfield's ACE anti-cheat runs | Arknights: Endfield only | Yes, 26.3 (licensed) | 15 or newer |

Project website: **[endfield-finewine.web.app](https://endfield-finewine.web.app)**  
Source repository: **[github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)**

> [!WARNING]
> FineWine is provided as-is. It does not bypass anti-cheat; it changes the Wine environment so the game's own anti-cheat services run uninterrupted. Using it is your choice and the risk is yours. FineWine is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Upstream Projects & Dependencies

FineWine builds on or integrates with the following upstream projects. This table lists the project, what FineWine uses it for, where to find the source, and the license.

| Project | Used for | Source | License |
|---|---|---|---|
| **Wine** | Windows compatibility layer (64-bit x86_64 under Rosetta 2, and ARM64EC) | [winehq.org](https://www.winehq.org/) / [gitlab.winehq.org](https://gitlab.winehq.org/wine/wine) | LGPL-2.1 |
| **CrossOver** | Base for the FineWine Patcher path (Wine modules, D3DMetal/GPTK payload) | [codeweavers.com](https://www.codeweavers.com/crossover) | Proprietary (Wine portions LGPL-2.1) |
| **FEX-Emu** | x86_64 and x86 emulation on Apple Silicon (no Rosetta 2) | [github.com/FEX-Emu/FEX](https://github.com/FEX-Emu/FEX) | BSD-3-Clause / GPL |
| **DXMT** | Direct3D 10/11 → Metal translation layer | [github.com/3Shain/dxmt](https://github.com/3Shain/dxmt) | MIT |
| **MoltenVK** | Vulkan → Metal implementation | [github.com/KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK) | Apache-2.0 |
| **KosmicKrisp** | Vulkan driver on Metal (second Vulkan driver option) | [lunarg.com/products/kosmickrisp](https://www.lunarg.com/products/kosmickrisp/) | MIT |
| **vkd3d / vkd3d-proton** | Direct3D 12 → Vulkan translation | [github.com/HansKristian-Work/vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) | LGPL-2.1 |
| **dw-proton** | Anti-cheat (ACE) patches ported from Linux | [dawn.wine](https://dawn.wine/) (Anubis-walled); mirrors on GitHub | Various |
| **GPTK4 / D3DMetal** | Optional DirectX 12 → Metal 4 upgrade (Apple) | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) | Apple evaluation license |
| **CXPatcher** | Reference for bundle editing and graphics payload swaps | [github.com/italomandara/CXPatcher](https://github.com/italomandara/CXPatcher) | MIT |
| **SDL2** | Controller support in the FineWine runtime | [libsdl.org](https://libsdl.org/) | zlib |
| **GStreamer + FFmpeg** | Media playback (Media Foundation, DirectShow) | [gstreamer.freedesktop.org](https://gstreamer.freedesktop.org/) / [ffmpeg.org](https://ffmpeg.org/) | LGPL / various |
| **GLDirect** | OpenGL 1.x on Direct3D 9 (32-bit programs) | [github.com/MrRendroc/gldirect](https://github.com/MrRendroc/gldirect) | MIT |
| **mtld3d** | Direct3D 9 straight to Metal | [github.com/athei/mtld3d](https://github.com/athei/mtld3d) | Zlib |

> [!NOTE]
> FineWine does **not** bundle CrossOver, Apple's GPTK, or any game. You must obtain those yourself under their respective licenses.

---

## Source Code Repositories

### FineWine Repositories

| Repository | Purpose | Link |
|---|---|---|
| **Endfield_FineWine** | Main repository (FineWine app, Patcher, build scripts, patches, docs) | <https://github.com/stoicswe/Endfield_FineWine> |
| **FineWine Patcher** | GUI application that patches CrossOver | Inside the main repo, `patcher-app/` |
| **FineWine App** | Standalone menu bar application | Inside the main repo, `finewine-app/` |

### Upstream Mirrors (for dw-proton / Wine forks)

Because the primary dw-proton Gitea instance is behind an Anubis proof-of-work wall, the following GitHub mirrors are used to read current sources:

| Mirror | Purpose | Link |
|---|---|---|
| **dawn-winery/dwproton-mirror** | dw-proton release mirror | <https://github.com/dawn-winery/dwproton-mirror> |
| **NelloKudo/wine-dwproton** | Wine fork proxy (read current sources) | <https://github.com/NelloKudo/wine-dwproton> |
| **TomerGamerTV/dwproton** | Historical `patches/wine/` tree mirror | <https://github.com/TomerGamerTV/dwproton> |
| **Etaash-mathamsetty/wine-ntoskrnl** | Reference ntoskrnl implementations | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |

> [!NOTE]
> The primary source `dawn.wine/dawn-winery/dwproton` and `dawn.wine/dawn-winery/wine-dwproton` are behind an Anubis proof-of-work wall. Use a browser or the GitHub mirrors above.

### Patch Sources Within the FineWine Repo

All patches applied by FineWine live in the `patches/` directory:

| Directory | Contents |
|---|---|
| `patches/x64/stage1-macos/` | Rosetta 2 signal fixes (NOP skip, privileged instructions) |
| `patches/x64/stage2-dwproton/` | dw-proton ACE patches (em-backports, int3 spoof, QPC timing) |
| `patches/x64/stage2-dwproton/ace-core/` | ACE-CORE driver support patches |
| `patches/ARM/` | CrossOver ARM port patches |
| `patches/runtime/` | FineWine runtime patches (UI, memory, input, etc.) |
| `patches/fex/` | FEX emulator patches for macOS |
| `patches/dxmt/` | DXMT patches (DLSS, MetalFX, HDR) |
| `patches/moltenvk/` | MoltenVK patches (ray tracing, HDR, MetalFX) |
| `patches/kosmickrisp/` | KosmicKrisp patches (Vulkan driver features) |
| `patches/vkd3d-proton/` | vkd3d-proton patches (RE Engine, reserved resources) |
| `patches/dxvk/` | DXVK patches (Direct3D 9 on Vulkan) |
| `patches/mtld3d/` | mtld3d patches (32-bit memory window) |
| `patches/gldirect/` | GLDirect patches |

See [`patches/README.md`](../patches/README.md) for a complete inventory of every patch and what it does.

---

## Patches & Ports

FineWine ports several patch sets from other projects. The most important are:

### dw-proton ACE Patches

The Linux dw-proton project (Dawn Winery) made Arknights: Endfield launchable on Linux. FineWine ports these patches to CrossOver 26.3's Wine:

1. **`ntoskrnl.exe` em-backports** — Implementations/stubs for kernel functions ACE calls (guarded mutexes, process/session metadata, token/security, bug-check callbacks, memory/thread tracking).
2. **`KiUser*Dispatcher` int3 spoof** — Defeats the tpshell/VMProtect dispatcher probe by returning an `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`.
3. **`NtDelayExecution` via QPC** — Timing-sensitive relative waits computed from `NtQueryPerformanceCounter`.
4. **ACE-CORE support** — Patches for the late-2026 `ACE-CORE*.sys` driver, including `lsass.exe` stub, kernel object support, and MDL/section-view fixes.

Source: [`patches/x64/stage2-dwproton/`](../patches/x64/stage2-dwproton/)  
Reference: [`project-information/02-dwproton-ace-patches.md`](../project-information/02-dwproton-ace-patches.md)

### Rosetta 2 Signal Fixes

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c` that work around Rosetta 2 faults:

1. **Multi-byte NOP (`0F 1F`) skip** — VMProtect emits these pervasively; Rosetta faults on them. The fix decodes the instruction length and advances `RIP` past it.
2. **Privileged instruction reclassification** — `mov reg, cr3` raises an invalid-opcode fault under Rosetta instead of `#GP`. The fix delivers `EXCEPTION_PRIV_INSTRUCTION` as on Linux.

Source: [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/)  
Reference: [`project-information/12-stage1-protector-fault.md`](../project-information/12-stage1-protector-fault.md)

---

## Licensing & Attribution

FineWine itself is released under the licenses found in the repository root (`LICENSE`, `LICENSES/`, etc.). Because FineWine integrates many upstream projects, each component retains its own license:

- **Wine portions**: LGPL-2.1 (source must be made available)
- **FEX**: BSD-3-Clause / GPL
- **DXMT**: MIT
- **MoltenVK**: Apache-2.0
- **KosmicKrisp**: MIT
- **vkd3d-proton**: LGPL-2.1
- **SDL2**: zlib
- **GStreamer/FFmpeg**: LGPL / various
- **GLDirect**: MIT
- **mtld3d**: Zlib

> [!IMPORTANT]
> CrossOver and Apple's GPTK are **proprietary**. FineWine does not redistribute them. You must obtain CrossOver 26.3 (licensed) and GPTK4 (Apple Developer account) yourself.

### Attribution Requirements

When redistributing FineWine or its runtime:

1. Include the FineWine license file.
2. Include upstream license files for each bundled component (found in `<runtime>/share/finewine/licenses`).
3. Include `SOURCES.txt` naming each source archive, its address, and checksum.
4. Do not claim affiliation with CodeWeavers, Apple, Gryphline, or Tencent.

---

## Verifying Sources

FineWine's build scripts verify the integrity of downloaded sources. Here is how you can verify them yourself.

### Verifying the CrossOver Source Tarball

```bash

# Download the CrossOver 26.3.0 source tarball

curl -LO https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

# Verify SHA-256 (check the value against the build script or release notes)

shasum -a 256 crossover-sources-26.3.0.tar.gz
```bash

The build script `scripts/build-wine.sh fetch` performs this check automatically and fails if the checksum does not match.

### Verifying Wine Source

```bash
git clone https://gitlab.winehq.org/wine/wine.git wine-src
cd wine-src
git checkout wine-12.0-rc1   # or the version pinned in finewine-sources.lock
```bash

### Verifying Patch Application

```bash

# From the FineWine repository root

./scripts/build-wine.sh apply
```bash

This applies all patches under `patches/x64/` in order. Each
