# Source References — Endfield_FineWine Wiki

This page consolidates all primary sources, links, and references used throughout the Endfield_FineWine project. Each entry is tagged with confidence levels where relevant, and verified sources are prioritized. Sites marked ⚠️ have automated fetching restrictions (Anubis proof-of-work walls, HTTP 403s) — use a browser for direct access.

## ACE Anti-Cheat & Endfield

- **GE-Proton issue #433** (the fix identification) — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
  - The commit that identified the 4-patch fix for Endfield on Linux.
- **dw-proton fix commit `b816be489…`** — <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
  - The exact patch set that makes Endfield launch on Linux dw-proton.
- **PCGamingWiki: Anti-Cheat Expert** — <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert>
  - Full model of ACE architecture, kernel driver, and user-mode components.
- **PCGamingWiki: Arknights: Endfield** — <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield>
  - Game-specific ACE behavior and launch notes.
- **Wikipedia: Anti-Cheat Expert** — <https://en.wikipedia.org/wiki/Anti-Cheat_Expert>
  - High-level overview of ACE/TenProtect lineage.
- **CVE-2024-22830** — <https://nvd.nist.gov/vuln/detail/CVE-2024-22830>
  - ACE-BASE.sys local privilege escalation; establishes kernel-driver model.
- **AreWeAntiCheatYet #1905 (Endfield status)** — <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905>
  - Community status tracking for Endfield anti-cheat viability.
- **rhea.dev: Endfield on Linux** — <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield>
  - Canonical Linux baseline; author moved off GE-Proton for this game.
- **WineHQ bug 59411** — <https://bugs.winehq.org/show_bug.cgi?id=59411>
  - Title-only entry (behind Anubis wall); body recovered via agent workaround.
- **TenProtect detection rules** — <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md>
  - Rule-set descriptions for TenProtect/ACE detection heuristics.

## dw-proton / GE-Proton / Wine ntoskrnl Patches

- **dw-proton repo (Gitea, Anubis-walled)** — <https://dawn.wine/dawn-winery/dwproton>
  - Primary source for all dw-proton patches; behind proof-of-work wall.
- **dw-proton Wine fork** (where patches now live, branch `base`) — <https://dawn.wine/dawn-winery/wine-dwproton>
  - Submodule fork containing the actual Wine patches; all current commits live here.
- **dw-proton GitHub mirror** — <https://github.com/dawn-winery/dwproton-mirror>
  - Used to search all refs and verify patch inventory.
- **Wine-fork proxy mirror** (used to read current sources) — <https://github.com/NelloKudo/wine-dwproton>
  - GitHub mirror of the dwproton Wine fork; accessible without Anubis wall.
- **Historical `patches/wine/` tree mirror** — <https://github.com/TomerGamerTV/dwproton>
  - Older tree that still had `patches/wine/`; all hashes stale after `11.0-2`.
- **`Etaash-mathamsetty/wine-ntoskrnl`** — <https://github.com/Etaash-mathamsetty/wine-ntoskrnl>
  - Basis for dw-proton's ntoskrnl em-backports; implements additional kernel functions.
- **wine-staging `ntdll-Hide_Wine_Exports`** — <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch>
  - Patch that hides Wine telltale exports from anti-cheat environment probes.
- **Wine `dlls/ntdll/version.c`** — <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c>
  - Source for `RtlGetVersion` / `RtlGetNtVersionNumbers` and wine version spoofing.
- **Wine `dlls/ntdll/version.c` heuristic patch** (Wine 11.6) — <https://gitlab.winehq.org/wine/wine/-/commit/a31ec8da9572672e04ae46792a398da942649875>
  - The upstream `prefer_native_heuristics` fix for DLL load order.
- **Proton version-spoof commit (Death Stranding build)** — <https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615>
  - Example of `RtlGetVersion` table spoofing for anti-cheat compatibility.

## CrossOver Wine Architecture & Building

- **CrossOver source** — <https://www.codeweavers.com/crossover/source>
  - ⚠️ Directory listing returns HTTP 403 to automated fetches; exact newest filename unverified.
- **Git mirror `tbodt/crossover-wine`** — <https://github.com/tbodt/crossover-wine>
  - LGPL-2.1 mirror of CrossOver's Wine fork.
- **`Gcenx/winecx` (`crossover-wine` branch)** — <https://github.com/Gcenx/winecx>
  - Community build fork used by many macOS CrossOver builders.
- **`Gcenx/wine-on-mac`** — <https://github.com/Gcenx/wine-on-mac>
  - Build scripts and dependency notes for CrossOver on Apple Silicon.
- **`Gcenx/macOS_Wine_builds`** — <https://github.com/Gcenx/macOS_Wine_builds>
  - Cloud-builder repository; issue #51 documents `cx-llvm` unavailability.
- **sarimarton compile gist** — <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647>
  - Historical compile recipe (pre-2023); still referenced for dependency ordering.
- **Alex4386 compile gist** — <https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309>
  - Alternative build recipe with different flag selections.
- **GabLeRoux `macos-crossover-wine-cloud-builder`** — <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder>
  - CI-based builder; issue #51 (`cx-llvm` unavailable) is the primary blocker.
- **MacPorts wine-crossover** — <https://ports.macports.org/port/wine-crossover/>
  - Port-maintained CrossOver Wine builds.
- **carette.xyz CrossOver deep-dive** — <https://carette.xyz/posts/deep_dive_into_crossover/>
  - Architectural overview of CrossOver's Wine on macOS.
- **CodeWeavers "What's in and out for CrossOver 27"** — <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27>
  - Release notes for CrossOver 27; Intel Mac retirement, arm64 preview.
- **CrossOver source** — <https://www.codeweavers.com/crossover/source>
  - ⚠️ Tarball directory at <https://media.codeweavers.com/pub/crossover/source/>; 403 to bots.
- **Wikipedia: CrossOver** — <https://en.wikipedia.org/wiki/CrossOver_(software)>
  - High-level software overview.
- **AppleGamingWiki: CrossOver** — <https://www.applegamingwiki.com/wiki/CrossOver>
  - macOS gaming compatibility notes.

## Swapping into CrossOver / Code-Signing / SIP

- **`italomandara/CXPatcher`** — <https://github.com/italomandara/CXPatcher>
  - SwiftUI drag-and-drop app for upgrading CrossOver with graphics dependencies.
- **CXPatcher Discussion #239 (can't inject ntsync)** — <https://github.com/italomandara/CXPatcher/discussions/239>
  - Maintainer confirmation: no supported path for low-level component injection.
- **Gcenx/CrossOver-fixes** — <https://github.com/Gcenx/CrossOver-fixes>
  - Documents single-file swaps (e.g., preloader replacement) on Sonoma 14.
- **CodeWeavers: change bottle directory** — <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac>
  - GUI and CLI methods for bottle path repointing.
- **CodeWeavers: advanced config** — <https://support.codeweavers.com/advanced-crossover-mac-configuration>
  - `cxbottle.conf` keys, environment variables, and per-bottle spoofs.
- **Wikipedia: System Integrity Protection** — <https://en.wikipedia.org/wiki/System_Integrity_Protection>
  - SIP overview; relevant to code-signing and bundle modification.
- **Apple: About SIP** — <https://support.apple.com/en-us/102149>
  - Official Apple documentation on System Integrity Protection.
- **HackTricks: dangerous entitlements** — <https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html>
  - Entitlement cheat sheet for macOS app modification.

## Graphics: GPTK / D3DMetal / DXMT / DXVK

- **Apple GPTK** — <https://developer.apple.com/games/game-porting-toolkit/>
  - Official Game Porting Toolkit page; download section for GPTK4 and D3DMetal.
- **AppleGamingWiki: Game Porting Toolkit** — <https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit>
  - Comprehensive GPTK coverage, GPTK4 features, and integration notes.
- **GPTK4 coverage** — <https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders>
  - Journalistic overview of GPTK4 improvements.
- **CrossOver 26 Advanced Settings** — <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26>
  - Per-bottle backend selection, DLSS/MetalFX toggles, MSync, High Resolution Mode.
- **CrossOver changelog** — <https://www.codeweavers.com/crossover/changelog>
  - Version-by-version feature and backend changes.
- **`3Shain/dxmt`** — <https://github.com/3Shain/dxmt>
  - DXMT source, README, releases, and wiki; the full D3D11→Metal translation layer.
- **Endfield: force DX11** — <https://nerdschalk.com/arknights-endfield-disable-vulcan-force-directx-11/>
  - Community guide for forcing DirectX 11 in Endfield.
- **CrossOver compatibility: Endfield** — <https://www.codeweavers.com/compatibility/crossover/arknights-endfield>
  - CodeWeavers' official compatibility page and ratings.
- **Whisky** — <https://frankea.github.io/Whisky/>
  - Open-source CrossOver alternative for macOS; relevant for bottle management.
- **DXMT wiki** — <https://github.com/3Shain/dxmt/wiki>
  - DXMT feature matrix, known issues, and performance notes.

## Rosetta 2 & Wine Detection

- **Apple: Rosetta translation environment** — <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>
  - Official Apple documentation on Rosetta 2 behavior and detection surface.
- **hexacorn: detecting Wine via internal/legacy APIs** — <https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/>
  - Classic write-up on Wine fingerprinting via exported symbols.
- **Rosetta AVX SIGILL** — <https://medium.com/macoclock/m1-rosetta-2-limitation-illegal-hardware-instruction-a3b48fae02e>
  - AVX/AVX-512 unsupported under Rosetta 2 before macOS 15; SIGILL behavior.
- **Rosetta internals (Linux VM context)** — <https://blog.inoki.cc/2026/02/28/Apple-Rosetta-Linux-VM-Secret-en/>
  - Deep dive on Rosetta's translation environment from a Linux VM perspective.
- **Kernel-level anti-cheat overview** — <https://research.meekolab.com/understanding-kernel-level-anticheats-in-online-games>
  - High-level ACE/TenProtect/kernel-anti-cheat mechanics.

## The User's Original Research Notes

- `Arknights Endfield on macOS Crossover.md` (in `~/Downloads`) — the preliminary conversation that seeded this project.

## Consolidated Reference Index

| Topic | Primary Sources | Key Artifacts |
|-------|----------------|---------------|
| **ACE / TenProtect model** | PCGamingWiki, CVE-2024-22830, AreWeAntiCheatYet #1905 | Kernel driver `ACE-BASE.sys`, user-mode orchestrator, `ACE-Service64.exe` |
| **dw-proton fix set** | GE-Proton #433, dw-proton