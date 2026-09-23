# Source References — Endfield_FineWine

> All sources consulted during research and development, organized by topic area. This is the definitive reference page for the project — every external link, internal doc, and tool used to bring Arknights: Endfield to Apple Silicon macOS.

---

## Table of Contents

- [ACE Anti-Cheat & Arknights: Endfield](#ace-anticheat--arknights-endfield)
- [dw-proton / GE-Proton / Wine ntoskrnl Patches](#dwproton--ge-proton--wine-ntoskrnl-patches)
- [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
- [Swapping into CrossOver / Code-Signing / SIP](#swapping-into-crossover--code-signing--sip)
- [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics-gptk--d3dmetal--dxmt--dxvk)
- [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
- [Project Documentation (Internal)](#project-documentation-internal)
- [Patches](#patches)
- [Scripts](#scripts)
- [Patcher App](#patcher-app)
- [CI / Automation](#ci--automation)
- [The User's Original Research Notes](#the-users-original-research-notes)
- [Confidence & Verification Conventions](#confidence--verification-conventions)

---

## ACE Anti-Cheat & Arknights: Endfield

These sources establish what ACE is, how Endfield ships it, and what makes it launch (or not) under Wine/CrossOver.

| Source | Description | Link |
|---|---|---|
| **GE-Proton issue #433** | The issue where the fix was identified; contains the original failure reports and the dw-proton commit reference | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| **dw-proton fix commit `b816be489…`** | The exact commit that makes Endfield launch on Linux — "4 misc patches imported from upstream wine" | <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch> |
| **PCGamingWiki: Anti-Cheat Expert** | Overview of ACE, its architecture, and Wine compatibility status | <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert> |
| **PCGamingWiki: Arknights: Endfield** | Game-specific page including anti-cheat details and system requirements | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> |
| **Wikipedia: Anti-Cheat Expert** | General encyclopedia entry on ACE | <https://en.wikipedia.org/wiki/Anti-Cheat_Expert> |
| **CVE-2024-22830** | The ACE-BASE.sys kernel driver vulnerability (CWE-284, local privilege escalation) — confirms the kernel-driver + user-mode orchestrator model | <https://nvd.nist.gov/vuln/detail/CVE-2024-22830> |
| **GHSA-q4jw-jxm3-52jh** | GitHub advisory for CVE-2024-22830 | <https://github.com/advisories/GHSA-q4jw-jxm3-52jh> |
| **loldrivers.io** | Community database of kernel drivers including ACE-BASE.sys | <https://www.loldrivers.io/> |
| **AreWeAntiCheatYet #1905** | Endfield anti-cheat status on Proton/DW | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905> |
| **rhea.dev: Endfield on Linux** | Community write-up of Endfield running on Linux via dw-proton | <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield> |
| **WineHQ bug 59411** | "Endfield crashes on unimplemented function ntoskrnl.exe" — the Linux failure signature (body behind Anubis wall) | <https://bugs.winehq.org/show_bug.cgi?id=59411> |
| **WineHQ bug 45083** | VMProtect-3.x 64-bit app faults on macOS Wine but runs on Linux — the prior-art analog to our stage-1 protector fault | <https://bugs.winehq.org/show_bug.cgi?id=45083> |
| **WineHQ bug 34254** | Same terminal signature (`collided unwind` / stack overflow), different root cause | <https://bugs.winehq.org/show_bug.cgi?id=34254> |
| **Wine-Bug 56401** | Additional VMProtect-related Wine bug | <https://bugs.winehq.org/show_bug.cgi?id=56401> |

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

The patch-level inventory — exact files, functions, code shape, and the Wine fork where the patches now live.

| Source | Description | Link |
|---|---|---|
| **dw-proton repo** | The main dw-proton repository (⚠️ Gitee, Anubis proof-of-work wall — use a browser) | <https://dawn.wine/dawn-winery/dwproton> |
| **dw-proton Wine fork** | The submodule fork where Wine patches now live (branch `base`) | <https://dawn.wine/dawn-winery/wine-dwproton> |
| **dw-proton GitHub mirror** | Mirror accessible via GitHub | <https://github.com/dawn-winery/dwproton-mirror> |
| **Wine-fork proxy mirror** | Used to read current source files (NelloKudo) | <https://github.com/NelloKudo/wine-dwproton> |
| **Historical `patches/wine/` tree** | The last snapshot that still had the file-based patch layout (TomerGamerTV) | <https://github.com/TomerGamerTV/dwproton> |
| **`Etaash-mathamsetty/wine-ntoskrnl`** | Companion project implementing additional kernel exports and CPU-flag/instruction emulation anti-cheats | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |
| **wine-staging `ntdll-Hide_Wine_Exports`** | The patch that filters Wine's telltale exports from `LdrGetProcedureAddress` | <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch> |
| **wine-staging ntoskrnl stubs** | Additional ntoskrnl stubs from wine-staging | <https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs> |
| **Wine `dlls/ntdll/version.c`** | Source confirming `RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\Software\Microsoft\Windows NT\CurrentVersion` | <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c> |
| **Proton version-spoof commit** | Valve's commit for Death Stranding build spoofing | <https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615> |

### Key Identifiers (for grepping / porting)

```html
Fix commit:   b816be489049a10453b470c6a12dcf552ea41773  (NelloKudo, 2026-01-26)
Wine fork:    dawn.wine/dawn-winery/wine-dwproton.git   branch: base
Release pin:  11.0-7 → wine submodule e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
Env override: PROTON_ENABLE_INT3_HACK=1
Files:        dlls/kernel32/module.c        (int3 hack)
              dlls/ntdll/unix/sync.c        (NtDelayExecution QPC)
              dlls/ntoskrnl.exe/ntoskrnl.c  (create_process_object fix + em-backports)
              dlls/ntoskrnl.exe/ntoskrnl.exe.spec  (exports)
              dlls/wintrust/wintrust_main.c (historical wintrust bypass — now removed)
Contributors: Etaash Mathamsetty (em-backports, NtDelayExecution QPC);
              Ziia Shi / mkrsym1 (int3 spoof); NelloKudo (gating, wintrust, reorg);
              "Lily" (wintrust idea)
```text

---

## CrossOver Wine Architecture & Building

Sources covering CrossOver's Wine fork, the `win32on64` architecture, building from source, and the arm64 transition.

| Source | Description | Link |
|---|---|---|
| **CrossOver source page** | Official source download page (⚠️ 403s to automated fetchers) | <https://www.codeweavers.com/crossover/source> |
| **CrossOver source tarballs** | `https://media.codeweavers.com/pub/crossover/source/` (directory listing returns HTTP 403) | <https://media.codeweavers.com/pub/crossover/source/> |
| **Git mirror `tbodt/crossover-wine`** | LGPL-2.1 Git mirror of CrossOver's Wine fork | <https://github.com/tbodt/crossover-wine> |
| **`Gcenx/winecx`** | The active community build fork (branch `crossover-wine`) | <https://github.com/Gcenx/winecx> |
| **`Gcenx/wine-on-mac`** | macOS-specific Wine build tooling | <https://github.com/Gcenx/wine-on-mac> |
| **`Gcenx/macOS_Wine_builds`** | Prebuilt macOS Wine builds | <https://github.com/Gcenx/macOS_Wine_builds> |
| **sarimarton compile gist** | Historical compile instructions (+ comments) | <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647> |
| **Alex4386 compile gist** | Alternative compile instructions | <https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309> |
| **`GabLeRoux/macos-crossover-wine-cloud-builder`** | GitHub Actions cloud builder (⚠️ issue #51: `cx-llvm` no longer available) | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> |
| **MacPorts wine-crossover** | MacPorts package for CrossOver Wine | <https://ports.macports.org/port/wine-crossover/> |
| **carette.xyz CrossOver deep-dive** | Detailed technical deep-dive into CrossOver's internals | <https://carette.xyz/posts/deep_dive_into_crossover/> |
| **CrossOver 27 "what's in/out"** | Details on CrossOver 27 retiring `win32on64` and Intel Mac support | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> |
| **CodeWeavers ARM64 preview** | Announcement of native arm64 CrossOver (FEX + ARM64EC + LLVM 21) | <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview> |
| **CrossOver 25 / Wine 10 (Phoronix)** | Release announcement for CrossOver 25 | <https://www.phoronix.com/news/CrossOver-25.0-Released> |
| **Wikipedia: CrossOver** | General encyclopedia entry | <https://en.wikipedia.org/wiki/CrossOver_(software)> |
| **AppleGamingWiki: CrossOver** | Apple-specific CrossOver documentation | <https://www.applegamingwiki.com/wiki/CrossOver> |

---

## Swapping into CrossOver / Code-Signing / SIP

Sources covering the technique of replacing CrossOver's Wine modules with custom-built ones, and the macOS code-signing requirements.

| Source | Description | Link |
|---|---|---|
| **`italomandara/CXPatcher`** | SwiftUI drag-and-drop app for upgrading CrossOver with newer graphics dependencies — proven pattern for bundle editing and signature stripping | <https://github.com/italomandara/CXPatcher> |
| **CXPatcher Discussion #239** | Confirmed: no supported path for injecting low-level components like ntsync via CXPatcher | <https://github.com/italomandara/CXPatcher/discussions/239> |
| **`Gcenx/CrossOver-fixes`** | Community CrossOver fixes (documents swapping `wine64-preloader`) | <https://github.com/Gcenx/CrossOver-fixes> |
| **CodeWeavers: change bottle directory** | Official guide on changing CrossOver's bottle path | <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac> |
| **CodeWeavers: advanced config** | Official guide on advanced CrossOver configuration | <https://support.codeweavers.com/advanced-crossover-mac-configuration> |
| **Wikipedia: System Integrity Protection** | Overview of macOS SIP | <https://en.wikipedia.org/wiki/System_Integrity_Protection> |
| **Apple: About SIP** | Official Apple documentation on SIP | <https://support.apple.com/en-us/102149> |
| **HackTricks: dangerous entitlements** | macOS security and privilege escalation reference | <https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html> |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

Sources covering Apple's Game Porting Toolkit, the D3DMetal translator, DXMT, DXVK, MoltenVK, and Endfield's renderer configuration.

| Source | Description | Link |
|---|---|---|
| **Apple GPTK** | Official Apple Game Porting Toolkit page | <https://developer.apple.com/games/game-porting-toolkit/> |
| **AppleGamingWiki: Game Porting Toolkit** | Community wiki entry on GPTK | <https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit> |
| **GPTK4 coverage (AppleInsider)** | Announcement and details on GPTK4 (D3DMetal 4, Metal 4, HDR) | <https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders> |
| **GPTK4 coverage (Korben)** | Additional GPTK4 coverage | <https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html> |
| **Cross
