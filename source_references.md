# Source References

This page is the consolidated reference library for the **Endfield_FineWine** project. It catalogues every external source—repositories, bug reports, documentation, and research articles—that was consulted during the research, engineering, and verification phases. Use it as a jumping‑off point for deeper investigation or to audit the provenance of a particular claim.

> **How this page is organised**  
> Sources are grouped by topic. Each entry includes the full URL, a short description, and—where relevant—a confidence rating or caveat. Sites marked **⚠️** are known to block automated fetching (e.g. Anubis proof‑of‑work walls, HTTP 403); open them in a browser.

---

## Table of Contents

1. [ACE Anti‑Cheat & Arknights: Endfield](#ace-anti-cheat--arknights-endfield)
2. [dw‑proton / GE‑Proton / Wine ntoskrnl patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)
3. [CrossOver Wine architecture & building](#crossover-wine-architecture--building)
4. [Swapping into CrossOver / code‑signing / SIP](#swapping-into-crossover--code-signing--sip)
5. [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics--gptk--d3dmetal--dxmt--dxvk)
6. [Rosetta 2 & Wine detection](#rosetta-2--wine-detection)
7. [Project‑specific artifacts & notes](#project-specific-artifacts--notes)
8. [Wiki generation & automation](#wiki-generation--automation)

---

## ACE Anti‑Cheat & Arknights: Endfield

| Source | URL | Description | Caveat |
|---|---|---|---|
| GE‑Proton issue #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> | The fix identification: dw‑proton commit `b816be489` makes Endfield launch on Linux. Contains the `msimg32.dll.AlphaBlend` abort and ACE “driver error 13” evidence. | Primary source for the ACE blocker. |
| dw‑proton fix commit (patch) | <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch> | Verbatim diff of the four “misc patches” that resolve the ACE launch failure. | ⚠️ dawn.wine is Anubis‑walled; use a browser. |
| PCGamingWiki: Anti‑Cheat Expert | <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert> | Overview of ACE (TenProtect rebrand), kernel‑driver model, and Wine‑compatibility status. | High‑level; good for context. |
| PCGamingWiki: Arknights: Endfield | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> | Game‑specific ACE notes and community workarounds. | Confirmed that Endfield uses a user‑mode‑capable ACE variant. |
| Wikipedia: Anti‑Cheat Expert | <https://en.wikipedia.org/wiki/Anti-Cheat_Expert> | General background on ACE history and operation. | Secondary source. |
| CVE‑2024‑22830 (ACE‑BASE.sys) | <https://nvd.nist.gov/vuln/detail/CVE-2024-22830> | Confirms the kernel‑driver + user‑mode orchestrator architecture and a local privilege escalation. | Establishes that ACE ships a real Windows driver. |
| AreWeAntiCheatYet #1905 | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905> | Tracks Endfield’s status on Proton/dw‑proton. | Shows “launches with latest Proton‑DW”. |
| rhea.dev: Endfield on Linux | <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield> | Community write‑up of getting Endfield running on Linux. | Useful for understanding the Linux baseline. |
| ⚠️ WineHQ bug 59411 | <https://bugs.winehq.org/show_bug.cgi?id=59411> | “Endfield crashes on unimplemented function ntoskrnl.exe”. Body behind Anubis wall. | Title only recovered; full text requires solving anti‑bot. |

---

## dw‑proton / GE‑Proton / Wine ntoskrnl patches

| Source | URL | Description | Caveat |
|---|---|---|---|
| dw‑proton repo (Gitea) | <https://dawn.wine/dawn-winery/dwproton> | Main dw‑proton repository. | ⚠️ Anubis‑walled. |
| dw‑proton **Wine fork** (where patches now live) | <https://dawn.wine/dawn-winery/wine-dwproton> | The submodule fork (`branch: base`) that contains all ACE‑related Wine patches since release `11.0‑2`. | ⚠️ Anubis‑walled. Diff this branch against upstream Wine to obtain the patches. |
| dw‑proton GitHub mirror | <https://github.com/dawn-winery/dwproton-mirror> | Public mirror of the dw‑proton repo. | May lag behind the Gitea source. |
| Wine‑fork proxy mirror | <https://github.com/NelloKudo/wine-dwproton> | Mirror of the `wine-dwproton` fork; used to verify current‑tree patch contents. | Most accessible source for the int3 hack and em‑backports. |
| Historical `patches/wine/` tree mirror | <https://github.com/TomerGamerTV/dwproton> | Snapshot of dw‑proton before the `patches/wine/` folder was deleted (up to `10.0‑26`). | Useful for understanding patch evolution; paths are stale. |
| `Etaash‑mathamsetty/wine‑ntoskrnl` | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> | Companion project implementing additional kernel exports and CPU‑flag emulation. | Marked dead/upstreaming; still a source for extra ntoskrnl stubs. |
| wine‑staging `ntdll‑Hide_Wine_Exports` | <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch> | Patch that filters Wine‑specific exports from `LdrGetProcedureAddress`. | Not carried by dw‑proton; a cheap‑to‑try lever for macOS. |
| wine‑staging ntoskrnl stubs | <https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs> | Additional ntoskrnl stub implementations. | Supplementary to dw‑proton’s em‑backports. |
| Wine `dlls/ntdll/version.c` | <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c> | Source of `RtlGetVersion` / `RtlGetNtVersionNumbers` behaviour; confirms OS‑version spoofing mechanism. | Used to verify the Windows‑version spoofing lever. |
| Proton version‑spoof commit (Death Stranding build) | <https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615> | Example of a Proton‑side version‑spoof patch. | Illustrates the pattern; not directly used. |

---

## CrossOver Wine architecture & building

| Source | URL | Description | Caveat |
|---|---|---|---|
| CrossOver source page | <https://www.codeweavers.com/crossover/source> | Landing page for downloading CrossOver source tarballs. | ⚠️ Returns 403 to automated fetchers; use a browser. |
| CrossOver source tarball directory | <https://media.codeweavers.com/pub/crossover/source/> | Direct directory of tarballs (e.g. `crossover-sources-26.3.0.tar.gz`). | ⚠️ Directory listing is 403; you must know the exact filename. |
| Git mirror `tbodt/crossover-wine` | <https://github.com/tbodt/crossover-wine> | Public mirror of CrossOver’s Wine fork (LGPL‑2.1). | Good for browsing code without downloading the tarball. |
| `Gcenx/winecx` (`crossover-wine` branch) | <https://github.com/Gcenx/winecx> | Community‑maintained build fork; contains `configure.ac` and build scripts. | The active build fork used by the community. |
| `Gcenx/wine-on-mac` | <https://github.com/Gcenx/wine-on-mac> | Explains `win32on64`, the LDT mechanism, and the custom‑clang requirement. | Definitive source for CrossOver’s macOS architecture. |
| `Gcenx/macOS_Wine_builds` | <https://github.com/Gcenx/macOS_Wine_builds> | Prebuilt Wine binaries for various CrossOver versions. | Useful for testing without a full build. |
| sarimarton compile gist | <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647> | Minimal build recipe for `win32on64` Wine (Intel, historical). | Last validated on a 2017 Intel MBP; outdated. |
| Alex4386 compile gist | <https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309> | Alternative build recipe. | Similar age caveats. |
| `GabLeRoux/macos-crossover-wine-cloud-builder` | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> | GitHub Actions‑based cloud builder; includes `build_local.sh` and the `configure_wine` action. | ⚠️ Issue #51: `cx-llvm` bottle no longer available; matrix tops out at 22.0.1 (2022). |
| MacPorts `wine-crossover` | <https://ports.macports.org/port/wine-crossover/> | MacPorts package for CrossOver Wine. | Alternative build path; not actively maintained for current versions. |
| carette.xyz CrossOver deep‑dive | <https://carette.xyz/posts/deep_dive_into_crossover/> | Detailed explanation of CrossOver’s internal structure. | Excellent for understanding the bundle layout. |
| CrossOver 27 “what’s in/out” | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> | Official announcement of the arm64 transition and dropping `win32on64`. | Critical for understanding the platform’s future direction. |
| ⚠️ CodeWeavers ARM64 preview blog | <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview> | Details the native arm64 build (FEX + ARM64EC + LLVM 21). | Confirms that the int3 hack will not exist in native arm64 builds. |
| CrossOver 25 / Wine 10 (Phoronix) | <https://www.phoronix.com/news/CrossOver-25.0-Released> | News coverage of CrossOver 25.0. | Provides version‑timeline context. |
| Wikipedia: CrossOver | <https://en.wikipedia.org/wiki/CrossOver_(software)> | General overview. | Secondary source. |
| AppleGamingWiki: CrossOver | <https://www.applegamingwiki.com/wiki/CrossOver> | Community‑maintained compatibility notes. | Good for quick status checks. |

---

## Swapping into CrossOver / code‑signing / SIP

| Source | URL | Description | Caveat |
|---|---|---|---|
| `italomandara/CXPatcher` | <https://github.com/italomandara/CXPatcher> | SwiftUI drag‑and‑drop tool for upgrading CrossOver’s graphics dependencies. | Does **not** replace Wine binaries; graphics only. |
| CXPatcher Discussion #239 | <https://github.com/italomandara/CXPatcher/discussions/239> | Maintainer confirms no supported path for injecting low‑level components like ntsync. | Explains why CXPatcher alone is insufficient for the ACE fixes. |
| `Gcenx/CrossOver-fixes` | <https://github.com/Gcenx/CrossOver-fixes> | Documents swapping a rebuilt `wine64-preloader` into CrossOver. | Demonstrates the single‑file swap pattern. |
| CodeWeavers: change bottle directory | <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac> | Official support article on bottle paths. | Useful for understanding bottle structure. |
| CodeWeavers: advanced config | <https://support.codeweavers.com/advanced-crossover-mac-configuration> | Official support article on `cxbottle.conf` and environment variables. | Reference for backend keys. |
| Wikipedia: System Integrity Protection | <https://en.wikipedia.org/wiki/System_Integrity_Protection> | Overview of SIP and which paths are protected. | Clarifies why `/Applications` is not SIP‑protected. |
| Apple: About SIP | <https://support.apple.com/en-us/102149> | Apple’s official SIP documentation. | Primary source for SIP behaviour. |
| HackTricks: dangerous entitlements | <https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements> | List of entitlements that affect code‑signing and library validation. | Helpful for understanding re‑signing requirements. |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | URL | Description | Caveat