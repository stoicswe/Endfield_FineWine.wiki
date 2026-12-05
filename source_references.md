# Source References

This page consolidates the primary sources, upstream projects, patches, and citations that underpin **Endfield_FineWine** — a project that runs *Arknights: Endfield* and other Windows games on Apple Silicon macOS through a custom-patched CrossOver Wine.

It is the wiki companion to [`docs/project-information/references.md`](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/references.md) and the per-subsystem bibliographies in the engineering write-ups. Every claim in the documentation traces back to one or more entries here.

> [!NOTE]
> **Confidence and caveats** are tagged inline throughout the docs as `[confidence: high/medium/low]`. Sources marked ⚠️ blocked automated fetching (Anubis proof-of-work wall or HTTP 403) — open them in a browser.

---

## Table of Contents

1. [How to Use This Page](#how-to-use-this-page)
2. [ACE Anti-Cheat & Endfield](#ace-anti-cheat--endfield)
3. [dw-proton / GE-Proton / Wine ntoskrnl Patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)
4. [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
5. [Swapping into CrossOver, Code-Signing & SIP](#swapping-into-crossover-code-signing--sip)
6. [Graphics: GPTK / D3DMetal / DXMT / DXVK / MoltenVK / KosmicKrisp](#graphics-gptk--d3dmetal--dxmt--dxvk--moltenvk--kosmickrisp)
7. [Rosetta 2, FEX & Windows Detection](#rosetta-2-fex--windows-detection)
8. [Performance & Hardware](#performance--hardware)
9. [Mod Injection (XXMI / EFMI)](#mod-injection-xxmi--efmi)
10. [Proton Features & Fixes](#proton-features--fixes)
11. [macOS Platform Integration](#macos-platform-integration)
12. [Upstream Projects & Licenses](#upstream-projects--licenses)
13. [Blocked & Inaccessible Sources](#blocked--inaccessible-sources)
14. [Legal, Scope & Ethics](#legal-scope--ethics)
15. [Related Documentation](#related-documentation)

---

## How to Use This Page

- **Starting from a claim in the docs?** Find the topic section below, then the specific source. Each entry says what it *proves*, not just that it exists.
- **Looking for something to build against?** See [Upstream Projects & Licenses](#upstream-projects--licenses) for the components bundled into the runtime and their licenses.
- **Hitting a wall fetching a link?** Check [Blocked & Inaccessible Sources](#blocked--inaccessible-sources) for the workaround (GitHub mirrors, blob-less clones).
- **Following the history of the work?** The engineering write-ups in `docs/project-information/` are numbered in the order the work was done; each ends with its own source list.

---

## ACE Anti-Cheat & Endfield

The game's blocker is **ACE (Anti-Cheat Expert)**, a rebrand of TenProtect ("TP" / "tpshell"). These are the primary sources on ACE internals, the Endfield-specific failure signatures, and the fixes.

| Source | What it establishes |
|---|---|
| [Endfield_FineWine issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | The Oct-2026 `ACE-CORE` regression report + two independent investigations (CORE-vs-BASE comparison; WoA `ACE-CORE.sysa` observation). |
| [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield) | ⭐ Downstream fork with the working ACE-CORE fix (`dwproton/0004` + `macos/0007`). |
| [dwproton `_dw` commit `09a9cb034e`](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | `DriverInit` return-address kernel-bit fix (defeats the `0x65636157` "Wace" bugcheck). |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Identifies dw-proton commit `b816be489…` as the fix; the only documented stock-Proton Endfield abort is `msimg32.dll.AlphaBlend`. |
| [dw-proton fix commit `b816be489…`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | The "4 misc patches" (int3 dispatcher spoof, gate, `NtDelayExecution` QPC, wintrust rename). |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) · [Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | ACE user-mode-only variants on Wine; no-driver mode by design. |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | ACE = rebranded TenProtect, 2021. |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) · [GHSA-q4jw-jxm3-52jh](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) · [loldrivers](https://www.loldrivers.io/) | `ACE-BASE.sys` kernel driver identity (signer "High Morale Developments Limited"). |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield "launches with latest Proton-DW" status. |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | The canonical Linux baseline (dwproton) this project compares against. |
| ⚠️ [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | "Endfield crashes on unimplemented function ntoskrnl.exe" (body behind Anubis wall). |
| [xia0ji233: 某FPS游戏反作弊分析](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | RE of a "Neac"-generation ACE kernel driver: `DriverEntry` order, `MmGetVirtualForPhysical` signature check, `KeServiceDescriptorTableShadow`, IDT `KiPageFault`, IPI scans. |
| [`LaggyTMD/nte-driver-analysis`](https://github.com/LaggyTMD/nte-driver-analysis) | Tencent ACE driver roles. |
| [`crystalidea/qt6windows7`](https://github.com/crystalidea/qt6windows7) | Documents Chromium's `0xE0000008` = shared-memory OOM ("the first paint kills the renderer" without a working GPU) — the launcher crash. |

**Related docs:** [01 — ACE Anti-Cheat & Endfield](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/01-ace-anticheat-and-endfield.md) · [10 — Milestone 1 results](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/10-milestone-1-results.md) · [14 — The ACE-CORE regression](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/14-ace-core-regression.md)

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

The Linux fixes that were ported. The load-bearing patches implement missing `ntoskrnl.exe` exports, spoof the `KiUser*Dispatcher` probe, and reimplement `NtDelayExecution` via QPC.

| Source | What it establishes |
|---|---|
| ⚠️ [dw-proton repo (Gitea, Anubis-walled)](https://dawn.wine/dawn-winery/dwproton) · [Wine fork `base`](https://dawn.wine/dawn-winery/wine-dwproton) | The patches now live in the Wine fork, not `patches/wine/` (deleted between `11.0-1` and `11.0-2`). |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) · [Wine-fork proxy mirror](https://github.com/NelloKudo/wine-dwproton) · [Historical `patches/wine/` tree](https://github.com/TomerGamerTV/dwproton) | Accessible mirrors used to read current sources (dawn.wine is Anubis-walled). |
| [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Reference em-backport implementations (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation). Marked dead/being upstreamed. |
| [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) | ACE `KeTryToAcquireGuardedMutex` family; "cherry-picks are not enough." |
| [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Guarded-mutex implementations (merged upstream). |
| [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc` family (analogous executive-primitive gap). |
| ⚠️ [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus` abort (Anubis-walled). |
| [wine-staging `ntdll-Hide_Wine_Exports`](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) · [ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | The `HideWineExports` lever and ntoskrnl stubs. |
| [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) · [Proton version-spoof commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | OS-version spoofing surface (`RtlGetVersion`, `CurrentVersion` keys). |

**Related docs:** [02 — dw-proton ACE patches inventory](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/02-dwproton-ace-patches.md) · [07 — Rosetta 2 & Windows spoofing](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/07-rosetta-and-windows-spoofing.md)

---

## CrossOver Wine Architecture & Building

CrossOver is a commercial Wine distribution (LGPL-2.1 for the Wine portions). On Apple Silicon its Wine is an **x86_64 build translated by Rosetta 2**, using `win32on64` for 32-bit guest code.

| Source | What it establishes |
|---|---|
| [CrossOver source](https://www.codeweavers.com/crossover/source) · ⚠️ [tarball dir](https://media.codeweavers.com/pub/crossover/source/) | Source tarballs (directory listing 403s automated fetches). |
| [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) · [`Gcenx/winecx`](https://github.com/Gcenx/winecx) · [`Gcenx/wine-on-mac`](https://github.com/Gcenx/wine-on-mac) · [`Gcenx/macOS_Wine_builds`](https://github.com/Gcenx/macOS_Wine_builds) | Git mirrors and the community build fork. |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) · [Alex4386 gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Canonical DIY build recipes. |
| [`GabLeRoux/macos-crossover-wine-cloud-builder`](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | Cloud builder (issue #51: `cx-llvm` bottle unavailable). |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) · [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Packaging and architecture background. |
| [CrossOver 27 "what's in/out"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) · ⚠️ [ARM64 preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | The arm64 transition; Rosetta 2 phase-out; 32-bit/Intel retirement. |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) · [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) · [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | Release history and background. |

**Related docs:** [03 — CrossOver Wine architecture](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/03-crossover-wine-architecture.md) · [04 — Building CrossOver Wine from source](https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/project-information/04-building-crossover-wine.md)

---

## Swapping into CrossOver, Code-Signing & SIP

**SIP does not protect `CrossOver.app`** — user-installed apps in `/Applications` are freely modifiable. The real barriers are code-signing integrity and Gatekeeper/quarantine.

| Source | What it establishes |
|---|---|
| [`italomandara/CXPatcher`](https://github.com/italomandara/CXPatcher) · [Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239) | CXPatcher's mechanism (strips signature, swaps graphics payloads) and its inability to inject low-level components. |
| [`Gcenx/CrossOver-fixes`](https://github.com/Gcenx/CrossOver-fixes) | Community single-file swap precedent (e.g. `wine64-preloader`). |
| [CodeWeavers: change bottle directory](https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac) · [advanced config](https://support.codeweavers.com/advanced-crossover-mac-configuration) | `CX_BOTTLE