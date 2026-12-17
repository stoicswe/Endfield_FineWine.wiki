# source_references

## Overview

This page consolidates all primary source references, links, and documentation relevant to the FineWine project. It serves as a comprehensive reference for developers, contributors, and users seeking to understand the project's foundations, dependencies, and related work.

## Project Information & Repositories

### Primary Repositories

| Repository | Description | Link |
|------------|-------------|------|
| `Endfield_FineWine` | Main FineWine repository containing both FineWine (standalone) and FineWine Patcher | [GitHub](https://github.com/stoicswe/Endfield_FineWine) |
| `crossover-wine` | CrossOver Wine source fork | [GitHub](https://github.com/tbodt/crossover-wine) |
| `wine-dwproton` | Dawn Winery Wine fork with ACE anti-cheat patches | [GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) |
| `dawn-winery` | dwproton source at dawn.wine | [Gitea](https://dawn.wine/dawn-winery/dwproton) |

### CodeWeavers & CrossOver

| Resource | Description | Link |
|----------|-------------|------|
| CodeWeavers Crossover source | Official Crossover source tarballs | [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) |
| CrossOver 27 "what's in/out" | Feature matrix for CrossOver 27 | [codeweavers.com/blog](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) |
| CodeWeavers forums | Support and discussion forums | [codeweavers.com/support/forums](https://www.codeweavers.com/support/forums) |

## Anti-Cheat & ACE References

### ACE Anti-Cheat Expert

| Resource | Description | Link |
|----------|-------------|------|
| Anti-Cheat Expert (Wikipedia) | General information about ACE | [Wikipedia](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) |
| PCGamingWiki: Anti-Cheat Expert | Documentation and status | [pcgamingwiki.com/wiki/Anti-Cheat_Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) |
| CVE-2024-22830 | ACE-BASE.sys vulnerability | [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) |
| AreWeAntiCheatYet #1905 | Endfield ACE status | [GitHub](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) |
| rhea.dev: Endfield on Linux | Linux compatibility writeup | [rhea.dev](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) |

### dw-proton & GE-Proton

| Resource | Description | Link |
|----------|-------------|------|
| dw-proton fix commit `b816be489` | The 4-patch set that made Endfield launch on Linux | [dawn.wine commit](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) |
| GE-Proton issue #433 | The fix identification | [GitHub](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) |
| dw-proton issue #30 | Endfield `PsGetProcessExitStatus` | [dawn.wine issues](https://dawn.wine/dawn-winery/dwproton/issues/30) |
| Valve Proton issue #9331 | `KeTryToAcquireGuardedMutex` family | [GitHub](https://github.com/ValveSoftware/Proton/issues/9331) |
| Wine MR 2044 | Guarded-mutex implementations | [GitLab](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) |

## Graphics & Rendering References

### DXMT

| Resource | Description | Link |
|----------|-------------|------|
| `3Shain/dxmt` | DXMT Direct3D 10/11 on Metal | [GitHub](https://github.com/3Shain/dxmt) |
| DXMT README & wiki | Documentation and releases | [GitHub README](https://github.com/3Shain/dxmt) |
| Endfield: force DX11 | Nerdschalk guide | [nerdschalk.com](https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/) |
| CodeWeavers compatibility: Endfield | Official compatibility page | [codeweavers.com](https://www.codeweavers.com/compatibility/crossover/arknights-endfield) |

### MoltenVK & KosmicKrisp

| Resource | Description | Link |
|----------|-------------|------|
| MoltenVK | Vulkan on Metal implementation | [KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK) |
| KosmicKrisp | Mesa-based Vulkan driver on Metal | [LunarG KosmicKrisp](https://www.lunarg.com/products/kosmickrisp/) |
| Vulkan 1.4 conformance | LunarG conformance writeup | [lunarg.com](https://www.lunarg.com/kosmickrisp-achieves-vulkan-1-4-conformance-on-apple-silicon/) |
| Metal 4 and ray tracing | Assessment document | [project-information/21-metal4-and-ray-tracing.md](project-information/21-metal4-and-ray-tracing.md) |

### GPTK / D3DMetal

| Resource | Description | Link |
|----------|-------------|------|
| Apple Game Porting Toolkit | Official GPTK page | [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |
| GPTK4 coverage | AppleInsider article | [appleinsider.com](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) |
| CrossOver 26 Advanced Settings | D3DMetal configuration | [codeweavers.com](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) |

## Rosetta 2 & Apple Silicon References

### Rosetta 2 Detection

| Resource | Description | Link |
|----------|-------------|------|
| Apple Rosetta documentation | Apple's Rosetta translation environment | [developer.apple.com](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) |
| hexacorn: detecting Wine | Wine detection via internal APIs | [hexacorn.com](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/) |
| Rosetta AVX SIGILL | M1 Rosetta 2 limitations | [medium.com](https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware-instruction-a3b48fae02e) |
| Rosetta internals (Linux VM context) | Linux VM context analysis | [blog.inoki.cc](https://blog.inoki.cc/2026/02/28/Apple-Rosetta-Linux-VM-Secret-en/) |

### CodeWeavers ARM64 Preview

| Resource | Description | Link |
|----------|-------------|------|
| CodeWeavers ARM64 preview blog | ARM64 CrossOver preview | [codeweavers.com](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) |
| CrossOver 27 "what's in/out" | Feature matrix | [codeweavers.com](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) |

## Documentation & Engineering Notes

### Project Documentation Index

| Section | Description | Link |
|---------|-------------|------|
| Documentation index | Main entry point for all documentation | [README.md](../README.md) |
| Engineering write-ups | Numbered notes (00-60) | [project-information/README.md](project-information/README.md) |
| Research phase (00-09) | Pre-implementation research | [00-EXECUTIVE-SUMMARY.md](project-information/00-EXECUTIVE-SUMMARY.md) |
| The patched CrossOver (10-19) | CrossOver-specific fixes | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| FineWine runtime (20-39) | Runtime-specific documentation | [20-finewine-runtime-spike.md](project-information/20-finewine-runtime-spike.md) |
| FineWine app integration (40-57) | App-specific features | [41-mac-look-for-wine-windows.md](project-information/41-mac-look-for-wine-windows.md) |

### Key Engineering Documents

| Document | Topic | Link |
|----------|-------|------|
| `01-ace-anticheat-and-endfield.md` | ACE anti-cheat and Endfield specifics | [project-information/01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| `02-dwproton-ace-patches.md` | dw-proton ACE patches inventory | [project-information/02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| `03-crossover-wine-architecture.md` | CrossOver Wine architecture | [project-information/03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| `04-building-crossover-wine.md` | Building CrossOver Wine from source | [project-information/04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| `05-swapping-into-crossover.md` | Getting custom Wine into CrossOver | [project-information/05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| `06-graphics-and-gptk.md` | Graphics and GPTK overview | [project-information/06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| `07-rosetta-and-windows-spoofing.md` | Rosetta 2 detection surface | [project-information/07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| `08-risks-unknowns-open-questions.md` | Risk register and open questions | [project-information/08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md) |
| `09-implementation-roadmap.md` | Implementation roadmap | [project-information/09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) |
| `10-milestone-1-results.md` | Milestone 1 results | [project-information/10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| `11-linux-vs-macos-comparison.md` | Linux vs macOS comparison | [project-information/11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) |
| `12-stage1-protector-fault.md` | Stage 1 protector fault | [project-information/12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) |
| `13-working-solution.md` | The working solution | [project-information/13-working-solution.md](project-information/13-working-solution.md) |
| `14-ace-core-regression.md` | ACE-CORE regression | [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md) |
| `15-launcher-qtwebengine-crash.md` | Launcher QtWebEngine crash | [project-information/15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) |
| `16-launcher-black-margin.md` | Launcher black margin fix | [project-information/16-launcher-black-margin.md](project-information/16-launcher-black-margin.md) |
| `17-arm-logo-freeze.md` | ARM logo freeze fix | [project-information/17-arm-logo-freeze.md](project-information/17-arm-logo-freeze.md) |
| `18-d3dmetal-glue-mismatch.md` | D3DMetal glue mismatch | [project-information/18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md) |
| `19-arm-wine-11.21.md` | CrossOver ARM on Wine 11.21 | [project-information/19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md) |
| `20-finewine-runtime-spike.md` | Wine on stock macOS ARM64 | [project-information/20-finewine-runtime-spike.md](project-information/20-finewine-runtime-spike.md) |
| `21-metal4-and-ray-tracing.md` | Metal 4 and ray tracing assessment | [project-information/21-metal4-and-ray-tracing.md](project-information/21-metal4-and-ray-tracing.md) |
| `22-performance.md` | Performance measurements | [project-information/22-performance.md](project-information/22-performance.md) |
| `23-behaving-like-a-mac-game.md` | Behaving like a Mac game | [project-information/23-behaving-like-a-mac-game.md](project-information/23-behaving-like-a-mac-game.md) |
| `24-steam-stand-in-for-hoyoverse.md` | Steam stand-in for HoYoverse games | [project-information/24-steam-stand-in-for-hoyoverse.md](project-information/24-steam-stand-in-for-hoyoverse.md) |
| `25-32-bit-programs-and-installers.md` | 32-bit programs and installers | [project-information/25-32-bit-programs-and-installers.md](project-information/25-32-bit-programs-and-installers.md) |
| `26-chinese-japanese-and-korean-text.md` | CJK text support | [project-information/26-chinese-japanese-and-korean-text.md](project-information/26-chinese-japanese-and-korean-text.md) |
| `27-prefixes-on-external-drives.md` | Prefixes on external drives | [project-information/27-prefixes-on-external-drives.md](project-information/