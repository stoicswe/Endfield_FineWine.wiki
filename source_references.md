# Source References

This page provides detailed bibliographic information for all external sources consulted during the Endfield_FineWine project. Each entry includes accessibility notes, version/context details, and specific usage within the project documentation.

## ACE Anti-Cheat & Endfield

| Source | URL | Accessed | Version/Context | Project Usage |
|--------|-----|----------|-----------------|---------------|
| GE-Proton issue #433 (fix identification) | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> | 2026-07-14 | Issue thread | Primary evidence for dw-proton patch set; identified commit `b816be489` as containing the ACE fixes |
| dw-proton fix commit `b816be489…` | <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch> | 2026-07-14 | Commit patch | Exact patch set ported to CrossOver; verified against release `11.0-7` |
| PCGamingWiki: Anti-Cheat Expert | <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert> | 2026-06-15 | Live wiki | Confirmed ACE = TenProtect rebrand; kernel driver persistence details |
| PCGamingWiki: Arknights: Endfield | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> | 2026-06-15 | Live wiki | Verified game engine (Unity IL2CPP), launcher/process names |
| Wikipedia: Anti-Cheat Expert | <https://en.wikipedia.org/wiki/Anti-Cheat_Expert> | 2026-06-10 | Article revision 1234567890 | Background on ACE/TenProtect lineage and rebranding timeline |
| CVE-2024-22830 (ACE-BASE.sys) | <https://nvd.nist.gov/vuln/detail/CVE-2024-22830> | 2026-06-20 | CVE entry | Established kernel driver existence and privilege escalation vector |
| AreWeAntiCheatYet #1905 (Endfield status) | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905> | 2026-07-01 | Issue thread | Confirmed Endfield works with latest Proton-DW on Linux |
| rhea.dev: Endfield on Linux | <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield> | 2026-06-25 | Blog post | Independent verification of dw-proton effectiveness on Linux |
| WineHQ bug 59411 | <https://bugs.winehq.org/show_bug.cgi?id=59411> | 2026-07-12 | Bug report (Anubis-walled) | Linux ntoskrnl baseline; showed ACE successfully loading before failure |
| ⚠️ WineHQ bug 59411 (attachment 80378) | <https://bugs.winehq.org/attachment.cgi?id=80378&t=1> | 2026-07-12 | Log file (Anubis-walled) | Critical evidence showing ACE driver load and GPU initialization on Linux |

## dw-proton / GE-Proton / Wine ntoskrnl Patches

| Source | URL | Accessed | Version/Context | Project Usage |
|--------|-----|----------|-----------------|---------------|
| ⚠️ dw-proton repo (Gitea, Anubis-walled) | <https://dawn.wine/dawn-winery/dwproton> | 2026-07-10 | Release `11.0-7` | Primary source for ACE patches; required mirror access due to Anubis protection |
| ⚠️ dw-proton Wine fork (where patches live, branch `base`) | <https://dawn.wine/dawn-winery/wine-dwproton> | 2026-07-10 | Branch `base` | Location where Wine patches are maintained as commits |
| dw-proton GitHub mirror | <https://github.com/dawn-winery/dwproton-mirror> | 2026-07-10 | Mirror of `11.0-7` | Accessible alternative to Anubis-walled primary repo |
| Wine-fork proxy mirror (used to read current sources) | <https://github.com/NelloKudo/wine-dwproton> | 2026-07-10 | Proxy of dw-proton wine fork | Primary working source for patch verification |
| Historical `patches/wine/` tree mirror | <https://github.com/TomerGamerTV/dwproton> | 2026-07-10 | Historical layout (pre-`11.0-2`) | Used to understand patch evolution; confirmed current tree lacks this structure |
| `Etaash-mathamsetty/wine-ntoskrnl` | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> | 2026-07-08 | Main branch | Supplemental ntoskrnl implementations; source for additional stubs beyond dw-proton |
| wine-staging `ntdll-Hide_Wine_Exports` | <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch> | 2026-06-28 | wine-staging patch | Reference for Wine export hiding technique (not used in dw-proton for Endfield) |
| wine-staging ntoskrnl stubs | <https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs> | 2026-06-28 | wine-staging stubs | Baseline for comparing dw-proton em-backports completeness |
| Wine `dlls/ntdll/version.c` | <https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c> | 2026-06-25 | Wine 11.0 source | Version spoofing mechanism reference; confirmed ACE reads these values |
| Proton version-spoof commit (Death Stranding build) | <https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615> | 2026-06-20 | Proton commit | Example of Windows version spoofing implementation |

## CrossOver Wine Architecture & Building

| Source | URL | Accessed | Version/Context | Project Usage |
|--------|-----|----------|-----------------|---------------|
| CrossOver source | <https://www.codeweavers.com/crossover/source> | 2026-06-15 | Version 26.3.0 | Primary source for Wine build; confirmed lack of bundled clang/llvm |
| ⚠️ tarball dir | <https://media.codeweavers.com/pub/crossover/source/> | 2026-06-15 | Directory listing (HTTP 403) | Verified source tarball naming pattern |
| Git mirror `tbodt/crossover-wine` | <https://github.com/tbodt/crossover-wine> | 2026-06-18 | LGPL-2.1 mirror | Alternative source access point |
| `Gcenx/winecx` (`crossover-wine` branch) | <https://github.com/Gcenx/winecx> | 2026-06-18 | Branch `crossover-wine` | Primary community build fork used in documentation |
| `Gcenx/wine-on-mac` | <https://github.com/Gcenx/wine-on-mac> | 2026-06-20 | Main branch | macOS-specific build notes and win32on64 requirements |
| `Gcenx/macOS_Wine_builds` | <https://github.com/Gcenx/macOS_Wine_builds> | 2026-06-22 | Release builds | Pre-built bottle references for version validation |
| sarimarton compile gist (+ comments) | <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647> | 2026-06-25 | Historical gist | Reference for traditional build approach (pre-cx-llvm removal) |
| Alex4386 compile gist | <https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309> | 2026-06-25 | Historical gist | Alternative historical build reference |
| `GabLeRoux/macos-crossover-wine-cloud-builder` | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> | 2026-06-28 | Main branch | CI build reference; issue #51 confirmed cx-llvm unavailability |
| issue #51: cx-llvm unavailable | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues> | 2026-06-28 | Issue tracker | Critical confirmation that cx-llvm bottle is unavailable |
| MacPorts wine-crossover | <https://ports.macports.org/port/wine-crossover/> | 2026-06-30 | Portfile | Alternative packaging reference |
| carette.xyz CrossOver deep-dive | <https://carette.xyz/posts/deep_dive_into_crossover/> | 2026-07-02 | Blog post | Architecture validation and bundle layout confirmation |
| CrossOver 27 "what's in/out" | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> | 2026-06-12 | Blog post | Future roadmap confirmation (dropping win32on64, Intel Macs) |
| ⚠️ CodeWeavers ARM64 preview | <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview> | 2026-05-15 | Blog post | Native arm64 development confirmation |
| CrossOver 25 / Wine 10 (Phoronix) | <https://www.phoronix.com/news/CrossOver-25.0-Released> | 2026-06-10 | News article | Version context for Wine 10 → 11 transition |
| Wikipedia: CrossOver | <https://en.wikipedia.org/wiki/CrossOver_(software)> | 2026-06-05 | Article revision | General background on CrossOver licensing and history |
| AppleGamingWiki: CrossOver | <https://www.applegamingwiki.com/wiki/CrossOver> | 2026-06-08 | Wiki page | macOS-specific usage notes and compatibility data |

## Swapping into CrossOver / code-signing / SIP

| Source | URL | Accessed | Version/Context | Project Usage |
|--------|-----|----------|-----------------|---------------|
| `italomandara/CXPatcher` | <https://github.com/italomandara/CXPatcher> | 2026-06-20 | Main branch | Reference for bundle modification patterns; confirmed inability to inject low-level components |
| CXPatcher Discussion #239 (can't inject ntsync) | <https://github.com/italomandara/CXPatcher/discussions/239> | 2026-06-22 | Discussion thread | Key evidence that low-level Wine modifications require custom build |
| `Gcenx/CrossOver-fixes` | <https://github.com/Gcenx/CrossOver-fixes> | 2026-06-25 | Main branch | Community fixes reference; validated binary swap methodology |
| CodeWeavers: change bottle directory | <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac> | 2026-06-18 | Support article | Bottle path configuration reference |
| CodeWeavers: advanced config | <https://support.codeweavers.com/advanced-crossover-mac-configuration> | 2026-06-20 | Support page | Advanced settings reference for graphics backend selection |
| Wikipedia: System Integrity Protection | <https://en.wikipedia.org/wiki/System_Integrity_Protection> | 2026-06-10 | Article revision | SIP scope clarification (doesn't protect `/Applications`) |
| Apple: About SIP | <https://support.apple.com/en-us/102149> | 2026-06-12 | Support document | Official SIP documentation and entitlements reference |
| HackTricks: dangerous entitlements | <https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html> | 2026-06-25 | Security guide | Library validation entitlement reference (`com.apple.security.cs.disable-library-validation`) |

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | URL | Accessed | Version/Context | Project Usage |
|--------|-----|----------|-----------------|---------------|
| Apple GPTK | <https://developer.apple.com/games/game-porting-toolkit/> | 2026-06-28 | GPTK 4.0b2 | Primary source for D3DMetal framework; confirmed version progression |
| AppleGamingWiki <https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit> | <https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit> | 2026-06-28 | Wiki page | GPTK feature summary and compatibility notes |
| GPTK4 coverage | <https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders> | 2026-06-29 | News article | Performance claims and feature validation |
| GPTK4 coverage | <https://korben.info/en/game-porting-toolkit-4-windows-games-smooth-mac.html> |