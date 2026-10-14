# Source References

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Section:** References  
> **Purpose:** A consolidated, deduplicated index of every source consulted during the research and implementation of this project. Each entry links to the primary material and points to the in-repo document where it is analyzed in depth.

---

## Overview

This page is the **master bibliography** for the Endfield_FineWine project. It gathers, in one place, every source that informed the engineering work — from the Wine loader internals that the anti-cheat patches depend on, to the CrossOver bundle layout that the swap scripts manipulate, to the graphics backends that the performance tuning targets.

Each entry is tagged with:

- **Confidence** — how certain the research team is that the source is accurate and relevant (`high`, `medium`, `low`).
- **Where it's used** — a pointer to the in-repo document that analyzes or cites this source.

> ⚠️ **Note on access:** Several sources (WineHQ bug tracker, dawn.wine, some GitHub issues) are behind Anubis proof-of-work walls or return HTTP 403 to automated fetches. Where possible, a mirror or cached version is linked. If a link fails, try a browser session or the Wayback Machine.

---

## 1. ACE Anti-Cheat & Endfield

These sources establish what ACE is, how Endfield ships it, and what makes it launch under Wine on Linux (the baseline this project ports).

| Source | Confidence | Where it's used |
|---|---|---|
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) — the fix identification | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md), [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [dw-proton fix commit `b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| [CVE-2024-22830 (ACE-BASE.sys)](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | high | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) |
| ⚠️ [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | medium | [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) |

---

## 2. dw-proton / GE-Proton / Wine ntoskrnl Patches

The dw-proton project is the foundation this repository ports. These sources document its patch set, structure, and provenance.

| Source | Confidence | Where it's used |
|---|---|---|
| ⚠️ [dw-proton repo (Gitea)](https://dawn.wine/dawn-winery/dwproton) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| ⚠️ [dw-proton Wine fork (where patches now live)](https://dawn.wine/dawn-winery/wine-dwproton) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [Wine-fork proxy mirror (NelloKudo)](https://github.com/NelloKudo/wine-dwproton) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [Historical `patches/wine/` tree (TomerGamerTV)](https://github.com/TomerGamerTV/dwproton) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md), [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| [wine-staging `Hide_Wine_Exports`](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | high | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| [wine-staging ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | high | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | high | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| [Proton version-spoof commit (Death Stranding)](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | high | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |

---

## 3. CrossOver Wine Architecture & Building

These sources document CrossOver's Wine fork, the `win32on64` mechanism, the bundle layout, and how to build from source.

| Source | Confidence | Where it's used |
|---|---|---|
| [CrossOver source](https://www.codeweavers.com/crossover/source) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md), [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| ⚠️ [CrossOver source tarball dir](https://media.codeweavers.com/pub/crossover/source/) | medium | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [tbodt/crossover-wine (Git mirror)](https://github.com/tbodt/crossover-wine) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [Gcenx/winecx (build fork)](https://github.com/Gcenx/winecx) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md), [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md), [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) | high | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | high | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | high | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | high | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | high | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| [carettexyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [CodeWeavers "What's in and out for CrossOver 27"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [CodeWeavers ARM64 preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |
| [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | high | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) |

---

## 4. Swapping Into CrossOver / Code-Signing / SIP

These sources document how to modify the CrossOver bundle, strip/re-sign it, and deal with macOS security features.

| Source | Confidence | Where it's used |
|---|---|---|
| [italomandara/CXPatcher](https://github.com/italomandara/CXPatcher) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [CXPatcher Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [CodeWeavers: change bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [CodeWeavers: advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [Apple: About SIP](https://support.apple.com/en-us/102149) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [Wikipedia: System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| [HackTricks: dangerous entitlements](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | high | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |

---

## 5. Graphics: GPTK / D3DMetal / DXMT / DXVK

These sources document the graphics translation layers and Endfield's rendering requirements.

| Source | Confidence | Where it's used |
|---|---|---|
| [Apple GPTK](https://developer.apple.com/games/game-porting-toolkit/) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md), [graphics-performance.md](graphics-performance.md) |
| [AppleGamingWiki: GPTK](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [GPTK4 coverage (AppleInsider)](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [GPTK4 coverage (Korben.info)](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [CrossOver 26 Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [CrossOver changelog](https://www.codeweavers.com/crossover/changelog) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [3Shain/dxmt](https://github.com/3Shain/dxmt) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md), [technical.md](technical.md) |
| [Endfield: force DX11](https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md), [technical.md](technical.md) |
| [CrossOver compatibility: Endfield](https://www.codeweavers.com/compatibility/crossover/arknights-endfield) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| [Whisky](https://frankea.github.io/Whisky/) | high | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |

---

## 6. Rosetta 2 & Wine Detection

These sources document Rosetta 2's behavior, detection surfaces, and how Wine can be hidden from anti-cheat.

| Source | Confidence | Where it's used |
|---|---|---|
| [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) | high | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| [hexacorn: detecting Wine](https://www.hexacorn.com/blog/201