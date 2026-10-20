# Source References

> **Consolidated reference index for the Endfield_FineWine project.** This page aggregates every primary source, research document, external project, and technical reference cited across the wiki. Confidence levels, access notes, and caveats are preserved from the originating documents.

---

## Table of Contents

- [ACE Anti-Cheat & Endfield](#ace-anti-cheat--endfield)
- [dw-proton / GE-Proton / Wine ntoskrnl Patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)
- [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
- [Swapping into CrossOver / Code-Signing / SIP](#swapping-into-crossover--code-signing--sip)
- [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics-gptk--d3dmetal--dxmt--dxvk)
- [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
- [Mod Injection Research (XXMI / EFMI)](#mod-injection-research-xxmi--efmi)
- [The User's Original Research Notes](#the-users-original-research-notes)
- [Access Notes for Blocked Sources](#access-notes-for-blocked-sources)

---

## ACE Anti-Cheat & Endfield

| Source | Description | Confidence | Access |
|--------|-------------|------------|--------|
| [Endfield_FineWine issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | Oct-2026 `ACE-CORE` regression report with two independent investigations | High | ✅ Open |
| [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield) | Downstream fork containing the ACE-CORE fix (ports `dwproton/0004` + `macos/0007`) | High | ✅ Open |
| [dwproton `_dw` commit `09a9cb034e`](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | `DriverInit` return-address kernel bits fix for ACE-CORE bugcheck | High | ⚠️ Anubis |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Fix identification: "4 misc patches imported from upstream wine" | High | ✅ Open |
| [dw-proton fix commit `b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | Original commit adding int3 spoof, gate, QPC patch, wintrust bypass | High | ⚠️ Anubis |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ACE overview, user-mode variant on Wine Staging 10.5+ | Medium | ✅ Open |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | Game-specific compatibility notes | Medium | ✅ Open |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | General ACE background | Medium | ✅ Open |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | `ACE-BASE.sys` local privilege escalation (CWE-284) | High | ✅ Open |
| [CVE-2024-22830 Advisory](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) | GitHub security advisory for the CVE | High | ✅ Open |
| [loldrivers.io entry](https://www.loldrivers.io/) | Driver database entry for `ACE-BASE.sys` | High | ✅ Open |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status on Proton-DW | Medium | ✅ Open |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Linux baseline write-up using dw-proton | High | ✅ Open |
| [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | "Endfield crashes on unimplemented function ntoskrnl.exe" (body behind Anubis) | Medium | ⚠️ Anubis |

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

| Source | Description | Confidence | Access |
|--------|-------------|------------|--------|
| [dw-proton repo (Gitea)](https://dawn.wine/dawn-winery/dwproton) | Main dw-proton repository | High | ⚠️ Anubis |
| [dw-proton Wine fork](https://dawn.wine/dawn-winery/wine-dwproton) | Where patches now live (branch `base`) — **patches/wine/ deleted after 11.0-1** | High | ⚠️ Anubis |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | Accessible mirror for browsing | High | ✅ Open |
| [Wine-fork proxy mirror](https://github.com/NelloKudo/wine-dwproton) | Used to read current sources during research | High | ✅ Open |
| [Historical `patches/wine/` tree](https://github.com/TomerGamerTV/dwproton) | Pre-11.0-2 layout for reference | Medium | ✅ Open |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Basis for dw-proton's ntoskrnl work; kernel exports + CPU flag emulation | High | ✅ Open |
| [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) | ACE `KeTryToAcquireGuardedMutex` family; cherry-picks "not enough" | High | ✅ Open |
| [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Guarded-mutex implementations merged upstream | High | ⚠️ Anubis |
| [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc`/`KeSignalCallDpc*` family | High | ⚠️ Anubis |
| [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus` abort | Medium | ⚠️ Anubis |
| [xia0ji233: "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | RE of "Neac"-generation ACE kernel driver: `DriverEntry` order, signature scans, API list | High | ✅ Open |
| [LaggyTMD/nte-driver-analysis](https://github.com/LaggyTMD/nte-driver-analysis) | Tencent ACE driver roles documentation | Medium | ✅ Open |
| [crystalidea/qt6windows7](https://github.com/crystalidea/qt6windows7) | Documents Chromium's `0xE0000008` = shared-memory OOM | High | ✅ Open |
| [wine-staging ntdll-Hide_Wine_Exports](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | Export hiding patch used by Proton | High | ✅ Open |
| [wine-staging ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | Upstream ntoskrnl stub collection | Medium | ✅ Open |
| [Wine dlls/ntdll/version.c](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | `RtlGetVersion`/`RtlGetNtVersionNumbers` implementation | High | ✅ Open |
| [Proton version-spoof commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | Death Stranding build spoof reference | Medium | ✅ Open |

---

## CrossOver Wine Architecture & Building

| Source | Description | Confidence | Access |
|--------|-------------|------------|--------|
| [CrossOver source page](https://www.codeweavers.com/crossover/source) | Official source downloads | High | ⚠️ 403 to bots |
| [CrossOver source tarball directory](https://media.codeweavers.com/pub/crossover/source/) | Tarball listings (e.g. `crossover-sources-26.3.0.tar.gz`) | High | ⚠️ 403 to bots |
| [tbodt/crossover-wine](https://github.com/tbodt/crossover-wine) | Git mirror (LGPL-2.1) | High | ✅ Open |
| [Gcenx/winecx](https://github.com/Gcenx/winecx) | Active community build fork (`crossover-wine` branch) | High | ✅ Open |
| [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac) | macOS Wine build documentation | High | ✅ Open |
| [Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) | Prebuilt Wine binaries for macOS | Medium | ✅ Open |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | Local build recipe (Intel-era, unmaintained since 2023) | Medium | ✅ Open |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Alternative build notes | Low | ✅ Open |
| [GabLeRoux cloud builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | GitHub Actions builder (tops out at 22.0.1); **issue #51: cx-llvm unavailable** | High | ✅ Open |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | MacPorts formula for CrossOver Wine | Medium | ✅ Open |
| [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Architectural analysis of CrossOver internals | High | ✅ Open |
| [CrossOver 27 "what's in/out"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | CrossOver 27 drops 32-bit, Intel Macs, requires macOS 14+ | High | ✅ Open |
| [CodeWeavers ARM64 preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | Native arm64 CrossOver direction (FEX + ARM64EC) | High | ⚠️ 403 to bots |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) | Release announcement with version mapping | High | ✅ Open |
| [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) | General CrossOver background | Medium | ✅ Open |
| [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | macOS-specific CrossOver documentation | Medium | ✅ Open |

---

## Swapping into CrossOver / Code-Signing / SIP

| Source | Description | Confidence | Access |
|--------|-------------|------------|--------|
| [italomandara/CXPatcher](https://github.com/italomandara/CXPatcher) | Drag-and-drop graphics updater (README, `Utils.swift`, `Config.swift`) | High | ✅ Open |
| [CXPatcher Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239) | Maintainer confirms no path for low-level component injection (ntsync) | High | ✅ Open |
| [Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes) | Community binary swap examples (e.g. `wine64-preloader`) | High | ✅ Open |
| [CodeWeavers: change bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | Official bottle path override docs | High | ✅ Open |
| [CodeWeavers: advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | `CrossOver.conf` keys and environment variables | High | ✅ Open |
| [Wikipedia: System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection) | SIP overview | High | ✅ Open |
| [Apple: About SIP](https://support.apple.com/en-us/102149) | Official Apple SIP documentation | High | ✅ Open |
| [HackTricks: dangerous entitlements](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | Entitlement reference for code-signing | Medium | ✅ Open |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | Description | Confidence | Access |
|--------|-------------|------------|--------|
| [Apple GPTK](https://developer.apple.com/games/game-porting-toolkit/) | Official Game Porting Toolkit page | High | ✅ Open |
| [AppleGamingWiki: GPTK](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | Community GPTK documentation | Medium | ✅ Open |
| [GPTK4 coverage (AppleInsider)](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) | GPTK4 feature overview | High | ✅ Open |
| [GPTK4 coverage (Korben)](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html) | French-language GPTK4 overview | Medium | ✅ Open |
| [CrossOver 26 Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) | Backend selection UI documentation | High | ✅ Open |
| [CrossOver changelog](https://www.codeweavers.com/crossover/changelog) | Version history | High | ✅ Open |
| [3Shain/dxmt](https://github.com/3Shain/dx