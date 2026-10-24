# Source References

> **Consolidated reference list for the Endfield_FineWine project.** All primary sources, documentation, and external resources consulted during research and development. Sources marked with ⚠️ have access restrictions (Anubis proof-of-work, HTTP 403, or authentication walls).

---

## Table of Contents

- [ACE Anti-Cheat & Endfield](#ace-anti-cheat--endfield)
- [dw-proton / GE-Proton / Wine ntoskrnl Patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)
- [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
- [Swapping into CrossOver / Code-Signing / SIP](#swapping-into-crossover--code-signing--sip)
- [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics-gptk--d3dmetal--dxmt--dxvk)
- [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
- [Original Research Notes](#original-research-notes)

---

## ACE Anti-Cheat & Endfield

| Source | Description | Access |
|--------|-------------|--------|
| [Endfield_FineWine issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | Oct-2026 `ACE-CORE` regression report with controlled CORE-vs-BASE comparison | ✅ Public |
| [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield) | Downstream fork with ACE-CORE fix (dwproton/0004 + macos/0007) | ✅ Public |
| [dwproton `_dw` commit 09a9cb034e](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | `DriverInit` return-address kernel bits fix for ACE-CORE bugcheck | ⚠️ Anubis |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Fix identification: "4 misc patches imported from upstream wine" | ✅ Public |
| [dw-proton fix commit b816be489](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | Original 4-patch commit (int3 hack, gate, NtDelayExecution QPC, wintrust bypass) | ⚠️ Anubis |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ACE overview, user-mode variant on Wine Staging 10.5+ | ✅ Public |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | Game-specific compatibility notes | ✅ Public |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | General ACE background | ✅ Public |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | ACE-BASE.sys local privilege escalation (CWE-284) | ✅ Public |
| [CVE-2024-22830 Advisory](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) | GitHub security advisory for ACE-BASE.sys | ✅ Public |
| [loldrivers.io entry](https://www.loldrivers.io/) | Driver database entry for ACE-BASE.sys | ✅ Public |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status tracking | ✅ Public |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Linux installation guide using dw-proton | ✅ Public |
| [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | "Endfield crashes on unimplemented function ntoskrnl.exe" | ⚠️ Anubis |

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

| Source | Description | Access |
|--------|-------------|--------|
| [dw-proton repo (Gitea)](https://dawn.wine/dawn-winery/dwproton) | Main dw-proton repository | ⚠️ Anubis |
| [dw-proton Wine fork](https://dawn.wine/dawn-winery/wine-dwproton) | Wine submodule fork (branch `base`) where patches live | ⚠️ Anubis |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | GitHub mirror for easier access | ✅ Public |
| [Wine-fork proxy mirror](https://github.com/NelloKudo/wine-dwproton) | Proxy mirror used to read current sources | ✅ Public |
| [Historical patches/wine tree](https://github.com/TomerGamerTV/dwproton) | Mirror of the old `patches/wine/` layout (pre-11.0-2) | ✅ Public |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Scratch fork implementing extra ntoskrnl exports for anti-cheat | ✅ Public |
| [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) | ACE `KeTryToAcquireGuardedMutex` family — cherry-picks "not enough" | ✅ Public |
| [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Upstream guarded-mutex implementations | ⚠️ GitLab |
| [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc`/`KeSignalCallDpc*` family | ⚠️ Anubis |
| [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus` stub | ⚠️ Anubis |
| [xia0ji233: "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | RE of "Neac"-generation ACE kernel driver (DriverEntry order, API list, signature checks) | ✅ Public |
| [LaggyTMD/nte-driver-analysis](https://github.com/LaggyTMD/nte-driver-analysis) | Tencent ACE driver roles documentation | ✅ Public |
| [crystalidea/qt6windows7](https://github.com/crystalidea/qt6windows7) | Documents Chromium `0xE0000008` = shared-memory OOM | ✅ Public |
| [wine-staging ntdll-Hide_Wine_Exports](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | Wine export hiding patch | ✅ Public |
| [wine-staging ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | ntoskrnl stub implementations | ✅ Public |
| [Wine dlls/ntdll/version.c](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | OS version spoofing implementation | ✅ Public |
| [Proton version-spoof commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | Death Stranding build spoof reference | ✅ Public |

---

## CrossOver Wine Architecture & Building

| Source | Description | Access |
|--------|-------------|--------|
| [CrossOver source page](https://www.codeweavers.com/crossover/source) | Official source code downloads | ⚠️ 403 to bots |
| [CrossOver source tarball directory](https://media.codeweavers.com/pub/crossover/source/) | Tarball listing (403 to automated fetchers) | ⚠️ 403 |
| [tbodt/crossover-wine](https://github.com/tbodt/crossover-wine) | Git mirror (LGPL-2.1) | ✅ Public |
| [Gcenx/winecx](https://github.com/Gcenx/winecx) | Active community build fork (`crossover-wine` branch) | ✅ Public |
| [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac) | macOS Wine build documentation | ✅ Public |
| [Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) | Prebuilt Wine binaries for macOS | ✅ Public |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | CrossOver Wine build recipe (+ comments) | ✅ Public |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Alternative build notes | ✅ Public |
| [GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | GitHub Actions cloud builder (issue #51: cx-llvm unavailable) | ✅ Public |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | MacPorts formula | ✅ Public |
| [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Technical architecture analysis | ✅ Public |
| [CrossOver 27 "what's in/out"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | CrossOver 27 changes (drops 32-bit, Intel Macs) | ✅ Public |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) | Release announcement | ✅ Public |
| [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) | General CrossOver information | ✅ Public |
| [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | macOS gaming compatibility notes | ✅ Public |
| [CodeWeavers ARM64 preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | Native ARM64 CrossOver preview | ⚠️ 403 |

---

## Swapping into CrossOver / Code-Signing / SIP

| Source | Description | Access |
|--------|-------------|--------|
| [italomandara/CXPatcher](https://github.com/italomandara/CXPatcher) | Drag-and-drop CrossOver patcher (README, Utils.swift, Config.swift) | ✅ Public |
| [CXPatcher Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239) | "Can't inject ntsync" — low-level component limitations | ✅ Public |
| [Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes) | Community fixes (wine64-preloader swap for Sonoma 14) | ✅ Public |
| [CodeWeavers: change bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | Bottle path configuration | ✅ Public |
| [CodeWeavers: advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | Advanced CrossOver configuration | ✅ Public |
| [Wikipedia: System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection) | SIP overview | ✅ Public |
| [Apple: About SIP](https://support.apple.com/en-us/102149) | Official SIP documentation | ✅ Public |
| [HackTricks: dangerous entitlements](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | macOS entitlements reference | ✅ Public |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | Description | Access |
|--------|-------------|--------|
| [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) | Official GPTK page | ✅ Public |
| [AppleGamingWiki: Game Porting Toolkit](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | Community GPTK documentation | ✅ Public |
| [GPTK4 coverage (AppleInsider)](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) | GPTK4 feature overview | ✅ Public |
| [GPTK4 coverage (Korben)](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html) | French coverage with details | ✅ Public |
| [CrossOver 26 Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) | Backend selection UI documentation | ✅ Public |
| [CrossOver changelog](https://www.codeweavers.com/crossover/changelog) | Version history | ✅ Public |
| [3Shain/dxmt](https://github.com/3Shain/dxmt) | DXMT repository (README, wiki, releases) | ✅ Public |
| [Endfield: force DX11](https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/) | Community guide for forcing DX11 | ✅ Public |
| [CrossOver compatibility: Endfield](https://www.codeweavers.com/compatibility/crossover/arknights-endfield) | Official compatibility entry | ✅ Public |
| [Whisky](https://frankea.github.io/Whisky/) | Alternative Wine wrapper for macOS | ✅ Public |

---

## Rosetta 2 & Wine Detection

| Source | Description | Access |
|--------|-------------|--------|
| [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) | Official Rosetta 2 documentation | ✅ Public |
| [hexacorn: detecting Wine via internal/legacy APIs](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/) | Wine fingerprinting techniques | ✅ Public |
| [Rosetta AVX SIGILL (Medium)](https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware