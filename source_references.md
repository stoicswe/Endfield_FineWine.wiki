# Source References

Comprehensive list of external sources, tools, research materials, and references used in the development of Endfield_FineWine. This page serves as the central reference hub for the project.

---

## Table of Contents

1. [Project Repositories](#project-repositories)
2. [Anti-Cheat & ACE Research](#anti-cheat--ace-research)
3. [Wine & CrossOver Architecture](#wine--crossover-architecture)
4. [Graphics & Translation Layers](#graphics--translation-layers)
5. [Rosetta 2 & Apple Silicon](#rosetta-2--apple-silicon)
6. [Build Tools & Dependencies](#build-tools--dependencies)
7. [Modding & Community Resources](#modding--community-resources)
8. [Security & Licensing](#security--licensing)
9. [Related Projects](#related-projects)

---

## Project Repositories

### Endfield_FineWine
- **Main Repository**: [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Project Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Wiki Documentation**: Generated from `docs/` directory via [GitHub Actions workflow](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

### Downstream Forks
- **mary-ext/crossover-wine-endfield**: [github.com/mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield)
  - Contains the ACE-CORE regression fix and additional Wine patches
  - Forked from this project with ongoing maintenance

---

## Anti-Cheat & ACE Research

### Primary Sources
- **GE-Proton Issue #433**: [github.com/GloriousEggroll/proton-ge-custom/issues/433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)
  - The fix identification for ACE anti-cheat on Linux
  - Documents the `b816be489` commit as the solution

- **dw-proton Repository**: [dawn.wine/dawn-winery/dwproton](https://dawn.wine/dawn-winery/dwproton)
  - The Linux ACE/Endfield patches that stage 2 ports
  - ⚠️ Behind Anubis proof-of-work wall; use GitHub mirrors

- **dw-proton Wine Fork**: [dawn.wine/dawn-winery/wine-dwproton](https://dawn.wine/dawn-winery/wine-dwproton)
  - Contains the actual Wine patches (branch: `base`)
  - ⚠️ Behind Anubis wall; accessible via [GitHub mirror](https://github.com/NelloKudo/wine-dwproton)

- **WineHQ Bug 59411**: [bugs.winehq.org/show_bug.cgi?id=59411](https://bugs.winehq.org/show_bug.cgi?id=59411)
  - "Endfield crashes on unimplemented function ntoskrnl.exe"
  - ⚠️ Body behind Anubis wall; title obtained 2026-02-26

- **WineHQ Bug 45083**: [bugs.winehq.org/show_bug.cgi?id=45083](https://bugs.winehq.org/show_bug.cgi?id=45083)
  - VMProtect-3.x 64-bit app (MetaTrader 5) fault on macOS
  - Near-exact analog to the Endfield protector fault
  - Status: NEW, unfixed

- **Valve Proton Issue #9331**: [github.com/ValveSoftware/Proton/issues/9331](https://github.com/ValveSoftware/Proton/issues/9331)
  - ACE `KeTryToAcquireGuardedMutex` family
  - Cherry-picks "not enough" - demonstrates the pattern

- **PCGamingWiki: Anti-Cheat Expert**: [pcgamingwiki.com/wiki/Anti-Cheat_Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert)
  - Documents ACE architecture and Wine compatibility

- **PCGamingWiki: Arknights: Endfield**: [pcgamingwiki.com/wiki/Arknights:_Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield)
  - Game-specific compatibility information

- **AreWeAntiCheatYet #1905**: [github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905)
  - Endfield status tracking

- **CVE-2024-22830**: [nvd.nist.gov/vuln/detail/CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830)
  - ACE-BASE.sys local privilege escalation
  - Confirms kernel-driver + user-mode-orchestrator model

### ACE Driver Analysis
- **xia0ji233 - "某FPS游戏反作弊分析"**: [xia0ji233.github.io/2026/03/05/Game7/index.html](https://xia0ji233.github.io/2026/03/05/Game7/index.html)
  - Reverse engineering of a "Neac"-generation ACE kernel driver
  - Documents `DriverEntry` order, signature checks, and API list

- **LaggyTMD/nte-driver-analysis**: [github.com/LaggyTMD/nte-driver-analysis](https://github.com/LaggyTMD/nte-driver-analysis)
  - Tencent ACE driver roles analysis

### dw-proton Patches Inventory
- **dw-proton mirror**: [github.com/dawn-winery/dwproton-mirror](https://github.com/dawn-winery/dwproton-mirror)
- **Wine fork proxy**: [github.com/NelloKudo/wine-dwproton](https://github.com/NelloKudo/wine-dwproton)
- **Historical patches tree**: [github.com/TomerGamerTV/dwproton](https://github.com/TomerGamerTV/dwproton)
- **Etaash-mathamsetty/wine-ntoskrnl**: [github.com/Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
  - Companion project for kernel-side ACE support

### Endfield-Specific
- **rhea.dev Article**: [rhea.dev/articles/2026-01/windows-games-on-linux-endfield](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield)
  - Endfield on Linux via dwproton (canonical baseline)

- **Endfield_FineWine Issue #43**: [github.com/stoicswe/Endfield_FineWine/issues/43](https://github.com/stoicswe/Endfield_FineWine/issues/43)
  - Oct-2026 ACE-CORE regression report

---

## Wine & CrossOver Architecture

### CrossOver Source & Building
- **CrossOver Source Page**: [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source)
  - ⚠️ 403s to automated fetchers; use a browser
- **Tarball Directory**: [media.codeweavers.com/pub/crossover/source/](https://media.codeweavers.com/pub/crossover/source/)
  - ⚠️ Directory listing returns HTTP 403 to automated fetchers
- **Git Mirror**: [github.com/tbodt/crossover-wine](https://github.com/tbodt/crossover-wine)
  - LGPL-2.1 source mirror
- **Active Build Fork**: [github.com/Gcenx/winecx](https://github.com/Gcenx/winecx) (branch: `crossover-wine`)
- **Gcenx/wine-on-mac**: [github.com/Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac)
- **Gcenx/macOS_Wine_builds**: [github.com/Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds)

### Build Recipes
- **sarimarton gist**: [gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647)
  - Historical compile recipe (unmaintained since Jan 2023)
- **GabLeRoux Cloud Builder**: [github.com/GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder)
  - GitHub Actions-based build; issue #51: `cx-llvm` unavailable
- **Alex4386 compile gist**: [gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309)
- **MacPorts wine-crossover**: [ports.macports.org/port/wine-crossover/](https://ports.macports.org/port/wine-crossover/)

### CrossOver Deep Dive
- **carette.xyz**: [carette.xyz/posts/deep_dive_into_crossover/](https://carette.xyz/posts/deep_dive_into_crossover/)
  - Comprehensive CrossOver architecture deep-dive

### CrossOver Documentation
- **CrossOver 27 "What's In/Out"**: [codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27)
- **CrossOver Changelog**: [codeweavers.com/crossover/changelog](https://www.codeweavers.com/crossover/changelog)
- **Advanced Settings**: [support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26)
- **Change Bottle Directory**: [support.codeweavers.com/change-the-bottle-directory-in-crossover-mac](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac)

### Swapping & Code-Signing
- **CXPatcher**: [github.com/italomandara/CXPatcher](https://github.com/italomandara/CXPatcher)
  - Drag-and-drop CrossOver graphics dependency updater
  - Discussion #239: confirmed no path for injecting low-level components
- **CXPatcher Discussion #239**: [github.com/italomandara/CXPatcher/discussions/239](https://github.com/italomandara/CXPatcher/discussions/239)
- **Gcenx/CrossOver-fixes**: [github.com/Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes)
- **Procyon** (CXPatcher successor): [github.com/italomandara/Procyon](https://github.com/italomandara/Procyon)
  - Pre-release for GPTK4 support

### Wine Upstream
- **WineHQ**: [winehq.org](https://www.winehq.org)
- **Wine 11.6 Release Notes**: [winehq.org/news/2026040301](https://www.winehq.org/news/2026040301)
  - Includes `prefer_native_heuristics` for modding support
- **Wine GitLab**: [gitlab.winehq.org/wine/wine](https://gitlab.winehq.org/wine/wine)
  - ⚠️ Behind Anubis wall; use GitHub mirror
- **Wine GitHub Mirror**: [github.com/wine-mirror/wine](https://github.com/wine-mirror/wine)
- **Wine 5.10 Changelog**: [winehq.org/announce/5.10](https://www.winehq.org/announce/5.10)
  - Documents "collided unwind" fix

### Wine Staging
- **ntdll-Hide_Wine_Exports**: [github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch)
- **ntoskrnl Stubs**: [github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs)

### Wine MRs & Commits
- **Wine MR 2044** (guarded mutex implementations): [gitlab.winehq.org/wine/wine/-/merge_requests/2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044)
- **Wine commit a31ec8da** (prefer native heuristic): via [GitHub Wine mirror](https://github.com/wine-mirror/wine/commit/a31ec8da9572672e04ae46792a398da942649875)
- **Proton version-spoof commit**: [github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615)

---

## Graphics & Translation Layers

### Apple GPTK / D3DMetal
- **Apple Game Porting Toolkit**: [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- **AppleGamingWiki: GPTK**: [applegamingwiki.com/wiki/Game_Porting_Toolkit](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit)
- **GPTK4 Coverage**:
  - [appleinsider.com](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders)
  - [korben.info](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html)

### DXMT
- **3Shain/dxmt**: [github.com/3Shain/dxmt](https://github.com/3Shain/dxmt)
  - Open-source D3D11→Metal translation layer
  - DXMT 1.0 plan: [github.com/3Shain/dxmt/issues/151](https://github.com/3Shain/dxmt/issues/151)
- **DXMT PR #235** (NGX resource-parameter fix): [github.com/3Shain/dxmt/pull/235](https://github.com/3Shain/dxmt/pull/235)
  - Fixes DLSS black screen in Endfield
- **DXMT PR #166** (cross-process rendering): [github.com/3Shain/dxmt/pull/166](https://github.com/3Shain/dxmt/pull/166)

### DXVK & MoltenVK
- **DXVK**: [github.com/Sapta/DXVK](https://github.com/Sapta/DXVK) (DXVK project)
- **MoltenVK**: [github.com/KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK)
  - Vulkan-on-Metal layer (Apache-2.0)
- **MoltenVK Issue #2722**: [github.com/KhronosGroup/MoltenVK/issues/2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)
  - Swapchain recreation bug fix
- **mary-ext/crossover-wine-endfield MoltenVK fork**: [github.com/mary-ext/crossover-wine-endfield