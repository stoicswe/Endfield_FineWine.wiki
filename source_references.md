# Source References

> **Consolidated reference index for the Endfield_FineWine project.**  
> All primary sources, upstream projects, issue trackers, and technical documentation consulted during research and development. Confidence levels and access notes are included where relevant.

---

## Table of Contents

- [Core Anti-Cheat & Game References](#core-anti-cheat--game-references)
- [dw-proton / Dawn Winery / Wine Patches](#dw-proton--dawn-winery--wine-patches)
- [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
- [Swapping Wine into CrossOver / Code Signing](#swapping-wine-into-crossover--code-signing)
- [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics-gptk--d3dmetal--dxmt--dxvk)
- [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
- [Mod Injection Research (XXMI / EFMI)](#mod-injection-research-xxmi--efmi)
- [Original Research Notes](#original-research-notes)
- [Access Notes & Blocked Sources](#access-notes--blocked-sources)

---

## Core Anti-Cheat & Game References

| Source | Description | Link | Confidence |
|--------|-------------|------|------------|
| **Endfield_FineWine Issue #43** | Oct 2026 `ACE-CORE` regression report with two independent investigations | [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | ✅ High |
| **mary-ext/crossover-wine-endfield** | Downstream fork with the ACE-CORE fix (DriverInit return-address + lsass.exe) | [GitHub](https://github.com/mary-ext/crossover-wine-endfield) | ✅ High |
| **dwproton `_dw` commit `09a9cb034e`** | `DriverInit` return-address kernel bits fix for ACE-CORE bugcheck | [Patch](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | ✅ High |
| **GE-Proton Issue #433** | Fix identification: "4 misc patches imported from upstream wine" | [#433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | ✅ High |
| **dw-proton Fix Commit `b816be489`** | Original fix commit with int3 hack, em-backports, NtDelayExecution QPC | [Patch](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | ✅ High |
| **PCGamingWiki: Anti-Cheat Expert** | ACE overview, kernel driver + user-mode architecture | [Wiki](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ✅ High |
| **PCGamingWiki: Arknights: Endfield** | Game-specific compatibility notes | [Wiki](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | ✅ High |
| **Wikipedia: Anti-Cheat Expert** | General ACE background | [Wikipedia](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | ✅ High |
| **CVE-2024-22830** | ACE-BASE.sys local privilege escalation (confirms kernel driver model) | [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) · [Advisory](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) · [loldrivers](https://www.loldrivers.io/) | ✅ High |
| **AreWeAntiCheatYet #1905** | Endfield status tracking on Linux/Proton | [Issue](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | ✅ High |
| **rhea.dev: Endfield on Linux** | Endfield setup guide using dw-proton | [Article](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | ✅ High |
| **WineHQ Bug 59411** | "Endfield crashes on unimplemented function ntoskrnl.exe" (body behind Anubis) | [Bug](https://bugs.winehq.org/show_bug.cgi?id=59411) | ⚠️ Medium |

---

## dw-proton / Dawn Winery / Wine Patches

| Source | Description | Link | Confidence |
|--------|-------------|------|------------|
| **dw-proton Repo (Gitea)** | Main Dawn Winery repository (Anubis-walled) | [dawn.wine](https://dawn.wine/dawn-winery/dwproton) | ⚠️ High |
| **dw-proton Wine Fork** | Where patches now live (branch `base`), submodule of dwproton | [dawn.wine](https://dawn.wine/dawn-winery/wine-dwproton) | ⚠️ High |
| **dw-proton GitHub Mirror** | Readable mirror for browsing | [GitHub](https://github.com/dawn-winery/dwproton-mirror) | ✅ High |
| **Wine-Fork Proxy Mirror** | Used to read current sources (NelloKudo) | [GitHub](https://github.com/NelloKudo/wine-dwproton) | ✅ High |
| **Historical `patches/wine/` Tree** | Pre-submodule layout (TomerGamerTV mirror) | [GitHub](https://github.com/TomerGamerTV/dwproton) | ✅ High |
| **Etaash-mathamsetty/wine-ntoskrnl** | Reference ntoskrnl implementations for anti-cheat drivers | [GitHub](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | ✅ High |
| **Valve Proton Issue #9331** | ACE `KeTryToAcquireGuardedMutex` family — cherry-picks "not enough" | [#9331](https://github.com/ValveSoftware/Proton/issues/9331) | ✅ High |
| **Wine MR 2044** | Guarded mutex implementations (merged upstream) | [MR](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | ✅ High |
| **Wine Bug 49224** | Denuvo `KeGenericCallDpc`/`KeSignalCallDpc*` family | [Bug](https://bugs.winehq.org/show_bug.cgi?id=49224) | ✅ High |
| **dw-proton Issue #30** | Endfield `PsGetProcessExitStatus` (Anubis-walled) | [Issue](https://dawn.wine/dawn-winery/dwproton/issues/30) | ⚠️ Medium |
| **xia0ji233: "某FPS游戏反作弊分析"** | RE of "Neac"-generation ACE kernel driver (DriverEntry, MmGetVirtualForPhysical sig-scan, SSDT, IDT, IPI scans) | [Blog](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | ✅ High |
| **LaggyTMD/nte-driver-analysis** | Tencent ACE driver roles documentation | [GitHub](https://github.com/LaggyTMD/nte-driver-analysis) | ✅ High |
| **crystalidea/qt6windows7** | Documents Chromium `0xE0000008` = shared-memory OOM, "first paint kills renderer" | [GitHub](https://github.com/crystalidea/qt6windows7) | ✅ High |
| **wine-staging `ntdll-Hide_Wine_Exports`** | Export hiding patch | [Patch](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | ✅ High |
| **wine-staging ntoskrnl Stubs** | Additional ntoskrnl stubs | [Tree](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | ✅ High |
| **Wine `dlls/ntdll/version.c`** | OS version spoofing implementation | [Source](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | ✅ High |
| **Proton Version-Spoof Commit** | Death Stranding build spoof example | [Commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | ✅ High |

---

## CrossOver Wine Architecture & Building

| Source | Description | Link | Confidence |
|--------|-------------|------|------------|
| **CrossOver Source Page** | Official source downloads (403 to automated fetchers) | [CodeWeavers](https://www.codeweavers.com/crossover/source) | ✅ High |
| **CrossOver Source Tarball Dir** | `crossover-sources-<VERSION>.tar.gz` (403 to automated) | [Media](https://media.codeweavers.com/pub/crossover/source/) | ⚠️ High |
| **Git Mirror: tbodt/crossover-wine** | LGPL-2.1 mirror | [GitHub](https://github.com/tbodt/crossover-wine) | ✅ High |
| **Gcenx/winecx** | Active community build fork (branch `crossover-wine`) | [GitHub](https://github.com/Gcenx/winecx) | ✅ High |
| **Gcenx/wine-on-mac** | macOS Wine build documentation | [GitHub](https://github.com/Gcenx/wine-on-mac) | ✅ High |
| **Gcenx/macOS_Wine_builds** | Prebuilt Wine binaries for macOS | [GitHub](https://github.com/Gcenx/macOS_Wine_builds) | ✅ High |
| **sarimarton Compile Gist** | Community build recipe + comments | [Gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | ✅ High |
| **Alex4386 Compile Gist** | Alternative build notes | [Gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | ✅ High |
| **GabLeRoux Cloud Builder** | GitHub Actions build (issue #51: cx-llvm unavailable) | [GitHub](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | ✅ High |
| **MacPorts wine-crossover** | Packaged build recipe | [MacPorts](https://ports.macports.org/port/wine-crossover/) | ✅ High |
| **carette.xyz CrossOver Deep-Dive** | Architecture analysis | [Blog](https://carette.xyz/posts/deep_dive_into_crossover/) | ✅ High |
| **CrossOver 27 "What's In/Out"** | 27.0 changes: drops win32on64, Intel Macs, requires macOS 14+ | [Blog](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | ✅ High |
| **CrossOver 25 / Wine 10 (Phoronix)** | Release announcement | [Article](https://www.phoronix.com/news/CrossOver-25.0-Released) | ✅ High |
| **Wikipedia: CrossOver** | General background | [Wikipedia](https://en.wikipedia.org/wiki/CrossOver_(software)) | ✅ High |
| **AppleGamingWiki: CrossOver** | macOS gaming context | [Wiki](https://www.applegamingwiki.com/wiki/CrossOver) | ✅ High |
| **CodeWeavers ARM64 Preview** | Native arm64 direction (Nov 2025) | [Blog](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | ✅ High |

---

## Swapping Wine into CrossOver / Code Signing

| Source | Description | Link | Confidence |
|--------|-------------|------|------------|
| **italomandara/CXPatcher** | Drag-and-drop CrossOver patcher (SwiftUI) — graphics payloads | [GitHub](https://github.com/italomandara/CXPatcher) | ✅ High |
| **CXPatcher Discussion #239** | "Can't inject ntsync" — confirms no low-level component injection path | [Discussion](https://github.com/italomandara/CXPatcher/discussions/239) | ✅ High |
| **Gcenx/CrossOver-fixes** | Community binary swap fixes (e.g., wine64-preloader) | [GitHub](https://github.com/Gcenx/CrossOver-fixes) | ✅ High |
| **CodeWeavers: Change Bottle Directory** | Bottle path configuration | [Support](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | ✅ High |
| **CodeWeavers: Advanced Config** | `CrossOver.conf`, environment variables | [Support](https://support.codeweavers.com/advanced-crossover-mac-configuration) | ✅ High |
| **Wikipedia: System Integrity Protection** | SIP overview | [Wikipedia](https://en.wikipedia.org/wiki/System_Integrity_Protection) | ✅ High |
| **Apple: About SIP** | Official documentation | [Support](https://support.apple.com/en-us/102149) | ✅ High |
| **HackTricks: Dangerous Entitlements** | macOS entitlement reference | [Book](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | ✅ High |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | Description | Link | Confidence |
|--------|-------------|------|------------|
| **Apple Game Porting Toolkit** | Official GPTK page | [Apple](https://developer.apple.com/games/game-porting-toolkit/) | ✅ High |
| **AppleGamingWiki: GPTK** | Community documentation | [Wiki](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | ✅ High |
| **GPTK4 Coverage (AppleInsider)** | GPTK4 feature overview (June 2026) | [Article](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) | ✅ High |
| **GPTK4 Coverage (Korben)** | French coverage with details | [Article](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html) | ✅ High |
| **CrossOver 26 Advanced Settings** | Backend selection UI documentation | [Support](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) | ✅ High |
| **CrossOver Changelog** | Version history | [CodeWeavers](https://www.codeweavers.com/crossover/changelog) | ✅ High |
| **3Shain/dxmt** | DXMT repository (D3D11→Metal) | [GitHub](https://github.com/3Shain/dxmt) |