# Source References

This page consolidates all primary sources, external references, and linked documentation used throughout the Endfield_FineWine wiki. Each entry is tagged with a confidence level `[confidence: high/medium/low]` where relevant, and marked with `⚠️` where automated fetching was blocked (Anubis proof-of-work wall or HTTP 403). Use a browser to access Anubis-walled links.

## ACE Anti-Cheat & Endfield

| Reference | Description | Confidence |
|-----------|-------------|------------|
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | The fix identification commit `b816be489` — "4 misc patches imported from upstream wine." | high |
| [dw-proton fix commit `b816be489...`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | The commit that makes Endfield launch on Linux with dw-proton. | high |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | Overview of ACE, its kernel driver, and user-mode variant on Wine. | medium |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | Status, anti-cheat details, and launch notes. | medium |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | General article on ACE. | low |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) | ACE-BASE.sys local privilege escalation. | high |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status and community discussion. | medium |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Full write-up of getting Endfield running on Linux with dw-proton. | high |
| ⚠️ [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | Title only (Anubis-walled); body behind proof-of-work wall. | medium |
| ⚠️ [dwproton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield CN discussion; may contain relevant details. | medium |

## dw-proton / GE-Proton / Wine ntoskrnl Patches

| Reference | Description | Confidence |
|-----------|-------------|------------|
| ⚠️ [dw-proton repo (Gitea, Anubis-walled)](https://dawn.wine/dawn-winery/dwproton) | The main dw-proton repository. | medium |
| ⚠️ [dw-proton Wine fork (branch `base`)](https://dawn.wine/dawn-winery/wine-dwproton) | Where the Wine patches now live. | medium |
| ⚠️ [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | Public mirror of the dw-proton fork. | medium |
| ⚠️ [Wine-fork proxy mirror](https://github.com/NelloKudo/wine-dwproton) | Used to read current sources. | medium |
| ⚠️ [Historical `patches/wine/` tree mirror](https://github.com/TomerGamerTV/dwproton) | Older patch layout (deleted between releases `11.0-1` and `11.0-2`). | low |
| [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Implements kernel exports and CPU-flag/instruction emulation for anti-cheats. | high |
| [wine-staging `ntdll-Hide_Wine_Exports`](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | Patch that hides Wine telltale exports. | medium |
| [wine-staging ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | Stub patches for ntoskrnl functions. | medium |
| [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | Wine version-string implementation. | high |
| [Proton version-spoof commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | Death Stranding build version-spoofing. | low |

## CrossOver Wine Architecture & Building

| Reference | Description | Confidence |
|-----------|-------------|------------|
| [CrossOver source](https://www.codeweavers.com/crossover/source) | Official source tarballs (directory listing returns HTTP 403 to automated fetches). | medium |
| [Git mirror `tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) | LGPL-2.1 mirrored source. | high |
| [Gcenx/winecx (`crossover-wine` branch)](https://github.com/Gcenx/winecx) | Community build fork. | high |
| [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac) | macOS build scripts and notes. | high |
| [Gcenx/macOS_Wine_builds](https://github.com/Gcenx/macOS_Wine_builds) | macOS Wine build artifacts. | medium |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | Historical compile notes (pre-2023). | medium |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Additional compile notes. | medium |
| ⚠️ [GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | Cloud builder (issue #51: `cx-llvm` unavailable). | medium |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | Port variant. | low |
| [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Architecture deep-dive. | medium |
| [CodeWeavers "What's in and out for CrossOver 27"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | Release changelog. | high |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) | Release announcement. | medium |

## Swapping into CrossOver / Code-Signing / SIP

| Reference | Description | Confidence |
|-----------|-------------|------------|
| [italomandara/CXPatcher](https://github.com/italomandara/CXPatcher) | GUI tool for upgrading CrossOver with graphics dependencies. | high |
| [CXPatcher Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239) | ntsync injection limitation discussion. | high |
| [Gcenx/CrossOver-fixes](https://github.com/Gcenx/CrossOver-fixes) | Community fixes and swap patterns. | medium |
| [CodeWeavers: change bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) | Bottle management. | high |
| [CodeWeavers: advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | Advanced settings. | high |
| [Wikipedia: System Integrity Protection](https://en.wikipedia.org/wiki/System_Integrity_Protection) | SIP overview. | medium |
| [Apple: About SIP](https://support.apple.com/en-us/102149) | Apple's documentation. | high |
| [HackTricks: dangerous entitlements](https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html) | Entitlement reference. | medium |

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Reference | Description | Confidence |
|-----------|-------------|------------|
| [Apple GPTK](https://developer.apple.com/games/game-porting-toolkit/) | Official Game Porting Toolkit page. | high |
| [AppleGamingWiki: Game Porting Toolkit](https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit) | Community wiki. | high |
| [GPTK4 coverage (AppleInsider)](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders) | GPTK4 review. | medium |
| [korben.info: Game Porting Toolkit 4](https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html) | Tutorial-style coverage. | medium |
| [CrossOver 26 Advanced Settings](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26) | GUI backend selection. | high |
| [CrossOver changelog](https://www.codeweavers.com/crossover/changelog) | Release notes. | high |
| [3Shain/dxmt](https://github.com/3Shain/dxmt) | DXMT open-source D3D11 translation layer. | high |
| [Endfield: force DX11](https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/) | Guide to forcing DirectX 11. | high |
| [CrossOver compatibility: Endfield](https://www.codeweavers.com/compatibility/crossover/arknights-endfield) | Official compatibility page. | high |
| [Whisky](https://frankea.github.io/Whisky/) | Alternative CrossOver frontend. | low |

## Rosetta 2 & Wine Detection

| Reference | Description | Confidence |
|-----------|-------------|------------|
| [Apple: Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment) | Apple's official documentation. | high |
| [hexacorn: detecting Wine via internal/legacy APIs](https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/) | Wine fingerprinting techniques. | high |
| [Rosetta AVX SIGILL](https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware-instruction-a3b48fae02e) | AVX/SIGILL limitations. | medium |
| [Rosetta internals (Linux VM context)](https://blog.inoki.cc/2026/02/28/Apple-Rosetta-Linux-VM-Secret-en/) | Deep internals. | low |
| [Kernel-level anti-cheat overview](https://research.meekolab.com/understanding-kernel-level-anticheats-in-online-games) | Anti-cheat research. | medium |

## The User's Original Research Notes

| Reference | Description |
|-----------|-------------|
| `Arknights Endfield on macOS Crossover.md` (in `~/Downloads`) | The preliminary conversation that seeded this project. |

## Project History — Research-Phase Archive

| Reference | Description |
|-----------|-------------|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | Pre-work summary (superseded by [13](13-working-solution.md)). |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register (several risks since resolved). |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Ordered milestone plan. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Captured failure signature. |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs. macOS log comparison. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage-1 protector fault investigation. |
| [13-working-solution.md](13-working-solution.md) | ✅ The working solution. |

## Reference ( consolidated)

- [references.md](references.md) — consolidated, deduplicated source list.
- The other components (not in `docs/`, each with its own README):
  - **[patches/](../patches/README.md)** — the Wine patch inventory + licensing (LGPL, dw-proton provenance)
  - **[scripts/](../scripts/README.md)** — the build/swap/bottle/launch/capture scripts
  - **[patcher-app/](../patcher-app/README.md)** — the FineWine Patcher.app GUI (SwiftPM)
  - **[.github/workflows/](../.github)** — Wine CI builds, nightly, and the wiki generator

## Conventions Used in These Docs

- **Confidence** is tagged inline as `[confidence: high/medium/low]` on the claims where it matters.
- **⚠️ VERIFIER CAUTION** marks a place where the adversarial fact-check downgraded, corrected, or refuted the original research finding. Do not skip these — several are load-bearing.
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence is from **Linux/Proton**, and Linux→macOS portability was the central risk of the project.

---

*This page was generated from the Endfield_FineWine wiki documentation source. Last updated 2026-09-23.*