# Endfield_FineWine Wiki — Source References

## Overview

This page provides a consolidated, organized reference of all primary sources, documentation, and research materials used in the Endfield_FineWine project. It serves as the authoritative bibliography for the project, complementing the user guides and engineering documentation in the main docs section.

> **Note:** Many primary sources (dw-proton repo, Wine bug tracker, GitHub mirrors) are behind Anubis proof-of-work walls or HTTP 403 restrictions for automated fetching. Use a browser to access these directly.

---

## ACE Anti-Cheat & Endfield

| Source | Description | Access |
|--------|-------------|--------|
| [Endfield_FineWine issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | Oct-2026 ACE-CORE regression report; two independent investigations into the new `ACE-CORE*.sys` driver | Public GitHub |
| [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield) | Downstream fork that ported the ACE-CORE fix (patches `0001`-`0017`); includes `lsass.exe` stub and `wineboot` integration | Public GitHub |
| [dw-proton fix commit `b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | "4 misc patches imported from upstream wine"; the commit that identified the fix for GE-Proton issue #433 | Dawn.Wine (Anubis-walled) |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | The fix identification; confirmed the `msimg32.dll.AlphaBlend` abort and the `ntoskrnl.exe` missing-function pattern | Public GitHub |
| [dw-proton mirror (GitHub)](https://github.com/dawn-winery/dwproton-mirror) | Community mirror of the dw-proton repo; useful for reading patch history | GitHub |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Reference implementations of kernel exports and CPU-flag/instruction emulation for anti-cheat needs | Public GitHub |
| [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | Linux failure log showing `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Behind Anubis wall; title/summary obtainable via Kagi |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status tracking; reports "launches with latest Proton-DW" | Public GitHub |
| [rhea.dev — Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Canonical Linux baseline write-up; author explicitly moved off GE-Proton for this game | Public website |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | ACE-BASE.sys local privilege escalation vulnerability; establishes the kernel-driver + user-mode orchestrator model | Public NVD |

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

| Source | Description | Access |
|--------|-------------|--------|
| [dw-proton repo (Gitea, Anubis-walled)](https://dawn.wine/dawn-winery/dwproton) | The primary dw-proton repository; current patches live in the `wine-dwproton` submodule fork | Gitea (requires browser) |
| [dw-proton Wine fork (branch `base`)](https://dawn.wine/dawn-winery/wine-dwproton) | Where the Wine patches now live; pinned at commit `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6` for release `11.0-7` | Gitea (requires browser) |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | Community mirror for reading patch history | GitHub |
| [wine-dwproton proxy mirror](https://github.com/NelloKudo/wine-dwproton) | Used to read current sources; fork of the dw-proton Wine submodule | GitHub |
| [Historical `patches/wine/` tree mirror](https://github.com/TomerGamerTV/dwproton) | Older tree layout (pre-`11.0-2`); contains stale hashes and folder structures | GitHub |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Implements kernel exports and CPU-flag/instruction emulation; basis for dw-proton's ntoskrnl work | Public GitHub |
| [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) | Cherry-picked `KeTryToAcquireGuardedMutex`/`KeAcquireGuardedMutex`/`KeReleaseGuardedMutex` (Wine MR 2044); "not enough" for some games | Public GitHub |
| [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Guarded-mutex implementations merged upstream | GitLab (Wine mirror) |
| [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc`/`KeSignalCallDpc*` family; landed in upstream Wine | Behind Anubis wall |
| [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus`; maintainer noted the abort "isn't really related" | Behind Anubis wall |
| [xia0ji233: "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | Reverse-engineering of a "Neac"-generation ACE kernel driver; documents `DriverEntry` order, `MmGetVirtualForPhysical` signature check, API list | Chinese-language blog |
| [LaggyTMD/nte-driver-analysis](https://github.com/LaggyTMD/nte-driver-analysis) | Analysis of Tencent ACE driver roles; documents user-mode injection and `.sys` behavior | Public GitHub |
| [WineHQ bug 43727](https://bugs.winehq.org/show_bug.cgi?id=43727) | *"native dlls exists in the same exe directory wont first load before builtin same name dlls"* — underlying loader bug | Behind Anubis wall |
| [Wine 11.6 release notes](https://www.winehq.org/news/2026040301) / [GamingOnLinux write-up](https://www.gamingonlinux.com/2026/04/wine-11-6-is-an-exciting-release-to-make-modding-windows-games-on-linux-simpler/) | *"DLL load order heuristics to better support game mods"* — `prefer_native_heuristics` based on PE `CompanyName` | Public website |
| [Upstream Wine commit `a31ec8da`](https://gitlab.winehq.org/wine/wine/-/commit/a31ec8da9572672e04ae46792a398da942649875) | The heuristic patch (fetched via GitHub Wine mirror) | GitHub mirror |
| [CodeWeavers forum — d3d11.dll wrapper mods do not work](https://www.codeweavers.com/support/forums/general/?t=27;forumcurPos=800;msg=288337) | Generic: d3d11 wrapper mods work under CrossOver with DXVK but not without it | Public forum |

---

## CrossOver Wine Architecture & Building

| Source | Description | Access |
|--------|-------------|--------|
| [CrossOver source](https://www.codeweavers.com/crossover/source) | ⚠️ Tarball directory returns HTTP 403 to automated fetchers; use a browser | CodeWeavers website |
| [Git mirror `tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) | LGPL-2.1 mirror of CrossOver's Wine fork | GitHub |
| [Gcenx/winecx (`crossover-wine` branch)](https://github.com/Gcenx/winecx) | Active build fork used by the community | GitHub |
| [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac) | README and build notes for macOS Wine compilation | GitHub |
| [Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) | Historical build artifacts and version matrix | GitHub |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | Community build recipe (historical; unmaintained since Jan 2023) | Gist |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Alternative build notes | Gist |
| [GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | GitHub Actions-based builder; issue #51: `cx-llvm` unavailable since May 2025 | GitHub |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | Port variant for macOS | MacPorts |
| [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Deep-dive article on CrossOver architecture | Public website |
| [CodeWeavers "What's in and out for CrossOver 27"]](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | Feature matrix for CrossOver 27 release | CodeWeavers blog |
| [CodeWeavers ARM64 preview blog](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | Native arm64 CrossOver preview; intended to drop Rosetta before ~macOS 28 | CodeWeavers blog |
| [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) | General project overview | Wikipedia |
| [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | macOS gaming compatibility data | AppleGamingWiki |

---

## Swapping into CrossOver / Code-Signing / SIP

| Source | Description | Access |
|--------|-------------|--------|
| [`italomandara/CXPatcher`](https://github.com/italomandara/CXPatcher) | SwiftUI drag-and-drop app that upgrades a CrossOver copy with graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK, DXMT) | GitHub |
| [CXPatcher Discussion #239 (ntsync / can't inject low-level components)](https://github.com/italomandara/CXPatcher/discussions/239) | Maintainer confirmed no supported path for injecting low-level components like ntsync | GitHub Discussion |
| [Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes) | Community demonstrations of swapping individual preloaders as bugfixes | GitHub |
| [CodeWeavers: change the bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | Official support article for bottle directory management | CodeWeavers support |
| [CodeWeavers: advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | Advanced bottle configuration options | CodeWeavers support |
| [Wikipedia: System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection) | SIP overview; confirms SIP does not protect user-installed apps like CrossOver | Wikipedia |
| [Apple: About SIP](https://support.apple.com/en-us/102149) | Official Apple documentation on System Integrity Protection | Apple support |
| [HackTricks: dangerous entitlements](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | Lists dangerous entitlements relevant to code-signing workflows | HackTricks |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | Description | Access |
|--------|-------------|--------|
| [Apple GPTK](https://developer.apple.com/games/game-porting-toolkit/) | Game Porting Toolkit download page; "Evaluation environment for Windows games 4.x" DMG holds D3DMetal redistributable | Apple Developer |
| [AppleGamingWiki: Game Porting Toolkit](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | Coverage, GPTK4 overview, and integration guides | AppleGamingWiki |
| [GPTK4 coverage — AppleInsider](https://appleins