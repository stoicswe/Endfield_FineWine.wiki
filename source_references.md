# Source References

> **Comprehensive bibliography of all primary sources, research materials, and technical references** used throughout the Endfield_FineWine project. This page consolidates and categorizes every external source cited in the documentation, with context on how each was used.

---

## Table of Contents

- [ACE Anti-Cheat & Endfield Game Sources](#ace-anti-cheat--endfield-game-sources)
- [dw-proton / Dawn Winery Patches](#dw-proton--dawn-winery-patches)
- [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
- [Graphics: GPTK / D3DMetal / DXMT / DXVK / MoltenVK](#graphics-gptk--d3dmetal--dxmt--dxvk--moltenvk)
- [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
- [Code Signing, SIP & Bundle Modification](#code-signing-sip--bundle-modification)
- [WineHQ Bugs & Upstream Wine](#winehq-bugs--upstream-wine)
- [Community Tools & Forks](#community-tools--forks)
- [Performance & Hardware References](#performance--hardware-references)
- [Project's Own Research Documents](#projects-own-research-documents)

---

## ACE Anti-Cheat & Endfield Game Sources

| Source | Type | Usage in Project | Access Notes |
|--------|------|------------------|--------------|
| **[GE-Proton Issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)** | GitHub Issue | Primary identification of the dw-proton fix commit (`b816be489`); documents the "4 misc patches" and the `msimg32.dll.AlphaBlend` abort | Public |
| **[PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert)** | Wiki Article | Confirms ACE = rebranded TenProtect; documents user-mode-only variant on Wine Staging 10.5+ | Public |
| **[PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield)** | Wiki Article | Game-specific compatibility notes, launch options, known issues | Public |
| **[Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert)** | Encyclopedia | High-level overview of ACE lineage and capabilities | Public |
| **[CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830)** | NVD Entry | Concrete identity of `ACE-BASE.sys` (v1.0.2202.6217, signer "High Morale Developments Limited"), confirms kernel driver + user-mode model | Public |
| **[GHSA-q4jw-jxm3-52jh](https://github.com/advisories/GHSA-q4jw-jxm3-52jh)** | GitHub Advisory | Alternate advisory for CVE-2024-22830 | Public |
| **[loldrivers.io](https://www.loldrivers.io/)** | Driver Database | Lists `ACE-BASE.sys` as a vulnerable driver | Public |
| **[AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905)** | GitHub Issue | Community tracking of Endfield anti-cheat status on Linux | Public |
| **[rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield)** | Blog Post | Independent write-up of Endfield running on Linux with dw-proton | Public |
| **[WineHQ Bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411)** | Bug Report | Linux failure log showing `ntoskrnl.exe.PsGetProcessImageFileName` unimplemented function abort; attachment 80378 contains full log | ⚠️ Behind Anubis wall |
| **[dwproton Issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30)** | Issue Tracker | Endfield CN failure log showing `ntoskrnl.exe.PsGetProcessExitStatus` abort | ⚠️ Behind Anubis wall |
| **[SteamDB FileDetectionRuleSets: TenProtect](https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md)** | Detection Rules | TenProtect/ACE detection signatures and behavior notes | Public |

---

## dw-proton / Dawn Winery Patches

| Source | Type | Usage in Project | Access Notes |
|--------|------|------------------|--------------|
| **[dw-proton Repository](https://dawn.wine/dawn-winery/dwproton)** | Gitea Repo | Upstream source of all ACE patches; Anubis-walled | ⚠️ Blocked to automated fetch |
| **[dw-proton Fix Commit `b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch)** | Git Commit | The exact commit GE-Proton identified as the fix; contains int3 hack, gate, QPC patch, wintrust bypass rename | ⚠️ Behind Anubis wall |
| **[dw-proton Mirror](https://github.com/dawn-winery/dwproton-mirror)** | GitHub Mirror | Accessible mirror for reading patch history | Public |
| **[wine-dwproton Fork (NelloKudo)](https://github.com/NelloKudo/wine-dwproton)** | GitHub Fork | Proxy mirror of the Wine submodule fork (`dawn-winery/wine-dwproton`, branch `base`) where patches now live as commits | Public |
| **[Historical patches/wine/ Tree](https://github.com/TomerGamerTV/dwproton)** | GitHub Repo | Snapshot of the old `patches/wine/` folder layout (deleted between releases 11.0-1 and 11.0-2) | Public |
| **[Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)** | GitHub Repo | Superset of ntoskrnl backports (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation); basis for dw-proton's em-backports | Public |
| **[wine-staging: ntdll-Hide_Wine_Exports](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch)** | Patch File | Reference implementation of `HideWineExports` registry gate | Public |
| **[wine-staging: ntoskrnl-Stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs)** | Patch Directory | Wine-staging's ntoskrnl stub implementations | Public |

---

## CrossOver Wine Architecture & Building

| Source | Type | Usage in Project | Access Notes |
|--------|------|------------------|--------------|
| **[CrossOver Source Page](https://www.codeweavers.com/crossover/source)** | Official Page | Source code availability statement (LGPL compliance) | Public |
| **[CrossOver Source Tarballs](https://media.codeweavers.com/pub/crossover/source/)** | File Index | Download location for `crossover-sources-<VERSION>.tar.gz` (e.g., 26.3.0 = ~142 MB) | ⚠️ HTTP 403 to automated fetchers |
| **[tbodt/crossover-wine](https://github.com/tbodt/crossover-wine)** | Git Mirror | LGPL-2.1 mirror of CrossOver Wine source | Public |
| **[Gcenx/winecx](https://github.com/Gcenx/winecx)** | Git Fork | Active community build fork (branch `crossover-wine`); used as reference for `configure.ac` and build flags | Public |
| **[Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac)** | Git Repo | macOS-specific Wine build documentation, `win32on64` details, SIP/entitlement history | Public |
| **[Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds)** | Git Repo | Prebuilt Wine binaries and build artifacts | Public |
| **[sarimarton Compile Gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647)** | Gist | Canonical local build recipe (Intel-era, historical); includes `bison` workaround, `cx-llvm` usage, configure flags | Public |
| **[Alex4386 Compile Gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309)** | Gist | Alternative build notes | Public |
| **[GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder)** | Git Repo | GitHub Actions cloud builder; `build_local.sh` and `.github/actions/configure_wine/action.yml` are the authoritative modern recipes | Public |
| **[GabLeRoux Issue #51](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues/51)** | GitHub Issue | Documents `cx-llvm` bottle removal from `gcenx/wine` tap (May 2025) | Public |
| **[MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/)** | Portfile | MacPorts build recipe for CrossOver Wine | Public |
| **[carette.xyz: Deep Dive into CrossOver](https://carette.xyz/posts/deep_dive_into_crossover/)** | Blog Post | Detailed architectural analysis of CrossOver bundle layout, `win32on64`, graphics stack | Public |
| **[CrossOver 27 "What's In and Out"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27)** | Blog Post | Official announcement: retires `win32on64`/32-bit bottles, drops Intel Macs, requires macOS 14+, native arm64 direction | Public |
| **[CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released)** | News Article | Release context for Wine 10 base | Public |
| **[CodeWeavers ARM64 Preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview)** | Blog Post | Native arm64 CrossOver preview (FEX + ARM64EC + LLVM 21) | Public |
| **[Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software))** | Encyclopedia | General background | Public |
| **[AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver)** | Wiki | macOS-specific CrossOver documentation | Public |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK / MoltenVK

| Source | Type | Usage in Project | Access Notes |
|--------|------|------------------|--------------|
| **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** | Official Page | GPTK overview, D3DMetal framework documentation | Public |
| **[AppleGamingWiki: Game Porting Toolkit](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit)** | Wiki | Community documentation of GPTK versions, D3DMetal internals | Public |
| **[AppleInsider: GPTK4 Coverage](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders)** | News Article | GPTK4 features: D3DMetal 4, Metal 4, MetalFX frame generation, HDR | Public |
| **[Korben: GPTK4](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html)** | News Article | French coverage of GPTK4 release | Public |
| **[CrossOver 26 Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26)** | Support Doc | Documents the 5 backend options (`Auto | DXMT | D3DMetal | DXVK | Wine`), DLSS/MetalFX, MSync, High Resolution Mode | Public |
| **[CrossOver Changelog](https://www.codeweavers.com/crossover/changelog)** | Changelog | Version-by-version graphics stack changes | Public |
| **[3Shain/dxmt](https://github.com/3Shain/dxmt)** | GitHub Repo | DXMT source, releases (v0.50 2025-04 → v0.80 2026-04), README confirms D3D11/10 only, no shipping D3D12 | Public |
| **[NerdSchalk: Endfield Force DX11](https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/)** | Guide | Community guide for forcing DirectX 11 in Endfield | Public |
| **[CrossOver Compatibility: Endfield](https://www.codeweavers.com/compatibility/crossover/arknights-endfield)** | Compatibility Page | CodeWeavers' official rating: "Installs, Will Not Run" | Public |
| **[Whisky](https://frankea.github.io/Whisky/)** | Project Site | Alternative Wine wrapper for macOS; uses similar graphics stack | Public |
| **[KhronosGroup/MoltenVK](https://github.com/KhronosGroup/MoltenVK)** | GitHub Repo | MoltenVK source, issues (e.g., [#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722) swapchain recreation fix in 1.4.2) | Public |
| **[mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield)** | GitHub Fork | Patched MoltenVK for Endfield Vulkan rendering fixes | Public |

---

## Rosetta 2 & Wine Detection

| Source | Type | Usage in Project | Access Notes |
|--------|------|------------------|--------------|
| **[Apple: Rosetta Translation Environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)** | Official Doc | Rosetta 2 architecture, x86_64→arm64 translation, limitations | Public |
| **[hexacorn: Detecting Wine via Internal/Legacy APIs](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/)** | Blog Post | Definitive list of Wine telltale exports (`wine_get_version`, `wine_server_call`, `RegisterServiceProcess`, etc.) | Public |
| **[Medium: M1 Rosetta 2 Limitation - Illegal Hardware Instruction](https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware-instruction-a3b48fae02e)** | Blog Post | Documents AVX/AVX2 SIGILL under Rosetta 2 pre-macOS 15 | Public |
| **[inoki.cc: Apple Rosetta Linux VM Secret](https://blog.inoki.cc/2026/02/28/Apple-Rosetta-Linux-VM-Secret-en/)** | Blog Post | Rosetta internals from Linux VM context; source of `VirtualApple` CPUID