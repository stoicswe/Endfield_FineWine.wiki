# Source References

Comprehensive listing of all source repositories, external dependencies, third-party tools, and research materials referenced by the Endfield_FineWine project. This page serves as the authoritative reference index for the entire documentation suite.

---

## Table of Contents

1. [Project Components](#project-components)
2. [External Dependencies](#external-dependencies)
3. [Upstream Projects](#upstream-projects)
4. [Third-Party Libraries](#third-party-libraries)
5. [Research Sources](#research-sources)
6. [Licensing Summary](#licensing-summary)

---

## Project Components

The Endfield_FineWine project is organized into several distinct components, each with its own documentation and purpose.

### Core Repository

| Component | Path | Description | License |
|-----------|------|-------------|---------|
| **Main Repository** | `https://github.com/stoicswe/Endfield_FineWine` | Primary project repository containing all source code, patches, scripts, and documentation | MIT (scripts/docs), LGPL-2.1 (patches) |
| **README** | `README.md` | Quick-start guide and project overview | MIT |
| **Wiki Documentation** | `docs/` | Full engineering write-up and user guides | MIT |

### Sub-Components

| Component | Path | Purpose | Documentation |
|-----------|------|---------|---------------|
| **Patches** | `patches/` | Wine patch inventory with dw-proton provenance | [patches/README.md](../patches/README.md) |
| **Scripts** | `scripts/` | Build, deploy, bottle, launch, and capture scripts | [scripts/README.md](../scripts/README.md) |
| **Patcher App** | `patcher-app/` | FineWine Patcher.app GUI (SwiftPM) | [patcher-app/README.md](../patcher-app/README.md) |
| **Mod Injection Research** | `mod-injection/` | XXMI/EFMI mod-loading research | [mod-injection/README.md](../mod-injection/README.md) |
| **CI Workflows** | `.github/workflows/` | Wine CI builds, nightly releases, wiki generator | GitHub Actions |

### Documentation Structure

The wiki documentation is organized into user guides and engineering reference:

**User Guides:**
- [installation.md](installation.md) — Full requirements, build, deploy, bottle setup, and launch
- [graphics-performance.md](graphics-performance.md) — DirectX-11 rule, backend selection, GPTK4
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Measured memory/CPU/GPU behavior

**Engineering Reference:**
- [13-working-solution.md](13-working-solution.md) — The two Rosetta fixes, full patch set, deploy
- [14-ace-core-regression.md](14-ace-core-regression.md) — ACE-CORE regression analysis and fix
- [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) — Chromium renderer crash investigation
- [10-milestone-1-results.md](10-milestone-1-results.md) — Real failure signature capture
- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) — ACE internals
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — Patch-level inventory
- [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) — CrossOver Wine architecture
- [04-building-crossover-wine.md](04-building-crossover-wine.md) — Building from source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — Module swap and code-signing
- [06-graphics-and-gptk.md](06-graphics-and-gptk.md) — Graphics backends
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) — Rosetta 2 detection surface

---

## External Dependencies

### Required Software

| Dependency | Version | Purpose | Source |
|------------|---------|---------|--------|
| **CrossOver** | 26.3 | Licensed Wine distribution; the base application patched by this project | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **macOS** | 15 (Sequoia) or newer | Target operating system; tested on 27.0 and 26.5 | Apple |
| **Rosetta 2** | Built-in | Translates x86_64 Wine to ARM64; required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | Latest | Build toolchain | `xcode-select --install` |
| **Homebrew** | Latest | Package manager for build dependencies | [brew.sh](https://brew.sh) |
| **Arknights: Endfield** | Licensed | The game being run; installed via Gryphline launcher | [endfield.gryphline.com](https://endfield.gryphline.com) |

### Build Dependencies (Homebrew)

```bash

# Toolchain

brew install bison flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Graphics

brew install meson glslang
```text

---

## Upstream Projects

The Endfield_FineWine project builds directly upon several upstream efforts. Without these, the project would not exist.

### dw-proton (Dawn Winery)

| Attribute | Details |
|-----------|---------|
| **Repository** | [dawn.wine/dawn-winery/dwproton](https://dawn.wine/dawn-winery/dwproton) |
| **GitHub Mirror** | [github.com/dawn-winery/dwproton-mirror](https://github.com/dawn-winery/dwproton-mirror) |
| **Wine Fork** | [dawn.wine/dawn-winery/wine-dwproton](https://dawn.wine/dawn-winery/wine-dwproton) |
| **Purpose** | Linux ACE/Endfield patches that serve as the basis for the stage-2 port |
| **Key Contribution** | 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing loops |
| **Fix Commit** | `b816be489049a10453b470c6a12dcf552ea41773` |

**Patches ported from dw-proton:**
- `dlls/kernel32/module.c` — int3-stub `KiUser*Dispatcher` spoof
- `dlls/ntdll/unix/sync.c` — `NtDelayExecution` via QPC timing
- `dlls/ntoskrnl.exe/` — 17 em-backported NT kernel functions
- `dlls/win32u/vulkan.c` — `SONAME_LIBVULKAN` fallback build fix

### CodeWeavers CrossOver

| Attribute | Details |
|-----------|---------|
| **Website** | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Source** | [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) |
| **Git Mirror** | [github.com/tbodt/crossover-wine](https://github.com/tbodt/crossover-wine) |
| **Community Fork** | [github.com/Gcenx/winecx](https://github.com/Gcenx/winecx) (branch: `crossover-wine`) |
| **Purpose** | The commercial Wine distribution that this project patches |
| **Wine Version** | 11.0 (CrossOver 26.3) |

### Apple Game Porting Toolkit (GPTK)

| Attribute | Details |
|-----------|---------|
| **Website** | [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |
| **Purpose** | D3DMetal framework for DirectX-to-Metal translation |
| **Version** | GPTK4 (D3DMetal 4); CrossOver 26.3 bundles D3DMetal 3.0 |
| **License** | Evaluation-only; must be downloaded separately |

### Apple Rosetta 2

| Attribute | Details |
|-----------|---------|
| **Documentation** | [developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) |
| **Purpose** | Translates x86_64 Wine binaries to ARM64 |
| **Key Fixes** | Two novel Rosetta 2 bug fixes discovered by this project (see below) |

---

## Third-Party Libraries

### Graphics Translation

| Library | Repository | Version | License | Purpose |
|---------|------------|---------|---------|---------|
| **DXMT** | [github.com/3Shain/dxmt](https://github.com/3Shain/dxmt) | 0.80 (bundled in CrossOver 26.3) | Open source | D3D11→Metal translation layer |
| **DXVK** | [github.com/KhronosGroup/DXVK](https://github.com/KhronosGroup/DXVK) | Bundled with CrossOver | MIT | DirectX 10/11→Vulkan |
| **vkd3d** | [github.com/HansKristoffer/vkd3d](https://github.com/HansKristoffer/vkd3d) | 1.18 (bundled) | MIT | D3D12→Vulkan |
| **MoltenVK** | [github.com/KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK) | 1.4.2 (patched) | Apache-2.0 | Vulkan→Metal |

**Patched MoltenVK:** The project ships a patched MoltenVK from `patches/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield), to fix GPU hangs and swapchain issues.

### Anti-Cheat Reference Projects

| Project | Repository | Purpose |
|---------|------------|---------|
| **wine-ntoskrnl** | [github.com/Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Reference ntoskrnl implementations for anti-cheat drivers |
| **mary-ext/crossover-wine-endfield** | [github.com/mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield) | Downstream fork with ACE-CORE fix |

### Modding Tools (Research)

| Tool | Repository | Purpose |
|------|------------|---------|
| **XXMI Launcher** | [github.com/SpectrumQT/XXMI-Launcher](https://github.com/SpectrumQT/XXMI-Launcher) | Modding platform for Arknights: Endfield |
| **EFMI Package** | [github.com/SpectrumQT/EFMI-Package](https://github.com/SpectrumQT/EFMI-Package) | Endfield-specific 3DMigoto build |
| **3DMigoto** | [github.com/bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto) | Original DX11 modding framework (GPLv3) |
| **3dmigoto-arknights-endfield** | [github.com/wakka810/3dmigoto-arknights-endfield](https://github.com/wakka810/3dmigoto-arknights-endfield) | Standalone 3DMigoto loader for Endfield |

---

## Research Sources

### Anti-Cheat Analysis

| Source | Reference | Key Finding |
|--------|-----------|-------------|
| **GE-Proton Issue #433** | [github.com/GloriousEggroll/proton-ge-custom/issues/433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Identified the dw-proton fix commit; documents the `msimg32.dll.AlphaBlend` abort |
| **WineHQ Bug 59411** | [bugs.winehq.org/show_bug.cgi?id=59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` — the Linux failure that prompted the fix |
| **dw-proton Issue #30** | [dawn.wine/dawn-winery/dwproton/issues/30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus` abort |
| **Valve Proton #9331** | [github.com/ValveSoftware/Proton/issues/9331](https://github.com/ValveSoftware/Proton/issues/9331) | `KeTryToAcquireGuardedMutex` — cherry-picks "not enough" |
| **WineHQ Bug 45083** | [bugs.winehq.org/show_bug.cgi?id=45083](https://bugs.winehq.org/show_bug.cgi?id=45083) | Near-exact analog of the stage-1 VMProtect fault on macOS |
| **WineHQ Bug 49224** | [bugs.winehq.org/show_bug.cgi?id=49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc` family — analogous executive primitive gap |
| **WineHQ Bug 43727** | [bugs.winehq.org/show_bug.cgi?id=43727](https://bugs.winehq.org/show_bug.cgi?id=43727) | Native DLLs in exe directory not preferred over builtin |
| **AreWeAntiCheatYet #1905** | [github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status tracking |
| **CVE-2024-22830** | [nvd.nist.gov/vuln/detail/CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | ACE-BASE.sys local privilege escalation |

### Reverse Engineering

| Source | Reference | Key Finding |
|--------|-----------|-------------|
| **xia0ji233 — "某FPS游戏反作弊分析"** | [xia0ji233.github.io/2026/03/05/Game7/index.html](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | RE of a "Neac"-generation ACE kernel driver; documents `DriverEntry` order, signature scans, and API list |

### Wine Upstream

| Resource | Reference | Purpose |
|----------|-----------|---------|
| **Wine 11.6 Release Notes** | [winehq.org/news/2026040301](https://www.winehq.org/news/2026040301) | DLL load order heuristics for modding |
| **Wine 11.6 Commit** | [gitlab.winehq.org/wine/wine/-/commit/a31ec8da](https://gitlab.winehq.org/wine/wine/-/commit/a31ec8da9572672e04ae46792a398da942649875) | `prefer_native_heuristics` — prefer native DLL based on version resource |
| **Wine Mirror** | [github.com/wine-mirror/wine](https://github.com/wine-mirror/wine) | Accessible mirror for Wine commits (GitLab is Anubis-walled) |
| **Wine MR 2044** | [gitlab.winehq.org/wine/wine/-/merge_requests/2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Guarded mutex implementations |

### Community Reports

| Source | Reference | Key Finding |
|--------|-----------|-------------|
| **r/macgaming — ReShade on Crossover** | [reddit.com/r/macgaming/comments/1kmbi88/](https://www.reddit.com/r/macgaming/comments/1kmbi88/reshade_works_on_crossover_
