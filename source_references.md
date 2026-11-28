# Source References

This page consolidates every primary source, upstream project, bug tracker, and reference consulted in the research, implementation, and ongoing maintenance of **Endfield_FineWine**. It is the canonical bibliography for the project — the per-subsystem engineering docs cite these sources inline, and this page collects them in one place, grouped by topic, with notes on what each source establishes and how to reach it.

> [!NOTE]
> **About this page.** Sources marked with ⚠️ sit behind an automated-fetch barrier (Anubis proof-of-work wall or HTTP 403). Use a normal browser to open them. Confidence levels and detailed caveats live in the per-subsystem docs linked throughout.

## Table of Contents

1. [How to Use This Page](#how-to-use-this-page)
2. [ACE Anti-Cheat & Arknights: Endfield](#ace-anti-cheat--arknights-endfield)
3. [dw-proton / GE-Proton / Wine ntoskrnl Patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)
4. [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)
5. [Swapping into CrossOver, Code-Signing & SIP](#swapping-into-crossover-code-signing--sip)
6. [Graphics: GPTK / D3DMetal / DXMT / DXVK / MoltenVK](#graphics-gptk--d3dmetal--dxmt--dxvk--moltenvk)
7. [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)
8. [Mod Injection (XXMI / EFMI)](#mod-injection-xxmi--efmi)
9. [Compatibility-Layer Research (ARM64, FEX, KosmicKrisp)](#compatibility-layer-research-arm64-fex-kosmickrisp)
10. [Related Documentation](#related-documentation)
11. [Contributing Sources](#contributing-sources)

---

## How to Use This Page

- **Looking for the origin of a claim?** Find the subsystem doc first (linked in [Related Documentation](#related-documentation)); it cites the exact source inline with a confidence tag.
- **Blocked by an Anubis wall?** ⚠️ sources need a browser. Where a mirror exists (e.g. the GitHub Wine mirror for Wine commits), it is listed alongside.
- **Citing the project itself?** Use the repository and issue links in [ACE Anti-Cheat & Arknights: Endfield](#ace-anti-cheat--arknights-endfield).

---

## ACE Anti-Cheat & Arknights: Endfield

Primary evidence for what ACE (Anti-Cheat Expert, a rebrand of TenProtect) is, how *Endfield* ships it, and what makes the game launch under Wine.

| Source | What it establishes |
|---|---|
| [Endfield_FineWine issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | The Oct-2026 `ACE-CORE` regression report — two independent investigations (controlled CORE-vs-BASE comparison; WoA `ACE-CORE.sysa` observation). |
| ⭐ [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield) | Downstream fork that solved the `ACE-CORE` bugcheck; source of the ported `dwproton/0004` + `macos/0007` fixes. |
| [dwproton `_dw` commit `09a9cb034e`](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | Sets bits 48–63 of the `DriverInit` return address so ACE's kernel-address check passes (fixes `KeBugCheckEx 0x65636157`). Follow-ups: `593daa15ba`, `4acd1acf8a`, `84407729bf`, `dac7007ad0`. |
| [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | The maintainer's identification of the fix as dwproton commit `b816be489…` ("4 misc patches imported from upstream wine"). |
| [dw-proton fix commit `b816be489…`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | The original Linux fix: int3 dispatcher spoof, gate, `NtDelayExecution` QPC, wintrust (later removed). |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ACE user-mode-only variants run on Wine Staging 10.5+; documents the no-driver mode. |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | Game-specific compatibility notes. |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | Background and lineage (TenProtect rebrand). |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) · [advisory](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) · [loldrivers](https://www.loldrivers.io/) | Establishes `ACE-BASE.sys` as a real kernel driver (local privilege escalation), confirming the kernel-driver + user-mode model. |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield status ("launches with latest Proton-DW"). |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Canonical Linux baseline (dwproton) writeup. |
| ⚠️ [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | "Endfield crashes on unimplemented function ntoskrnl.exe" (body behind Anubis wall). |

---

## dw-proton / GE-Proton / Wine ntoskrnl Patches

The patch-level provenance for the anti-cheat launch fix, plus the Wine internals it depends on.

### dw-proton and its mirrors

| Source | Notes |
|---|---|
| ⚠️ [dw-proton repo (Gitea)](https://dawn.wine/dawn-winery/dwproton) | Anubis-walled; use a browser. |
| ⚠️ [dw-proton Wine fork](https://dawn.wine/dawn-winery/wine-dwproton) | Where the Wine patches now live (branch `base`) — the `patches/wine/` folder was deleted between `11.0-1` and `11.0-2`. |
| [dw-proton GitHub mirror](https://github.com/dawn-winery/dwproton-mirror) | Accessible mirror. |
| [Wine-fork proxy mirror](https://github.com/NelloKudo/wine-dwproton) | Used to read current `wine-dwproton` sources. |
| [Historical `patches/wine/` tree mirror](https://github.com/TomerGamerTV/dwproton) | The last snapshot that still had the file-based layout. |

### Wine ntoskrnl and detection patches

| Source | What it establishes |
|---|---|
| [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Reference implementations (`KeGetProcessorNumberFromIndex`, `KeIpiGenericCall`, instruction/flag emulation). Basis for dwproton's em-backports. |
| [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) | ACE `KeTryToAcquireGuardedMutex` family; maintainer notes cherry-picks were "not enough". |
| [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) | Guarded-mutex implementations (merged upstream). |
| [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) | Denuvo `KeGenericCallDpc` family — analogous executive-primitive gap. |
| ⚠️ [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) | Endfield `PsGetProcessExitStatus` abort (Anubis-walled). |
| [xia0ji233: "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | Reverse-engineering of a "Neac"-generation ACE kernel driver: `DriverEntry` order, `MmGetVirtualForPhysical` signature check, SSDT/IDT reads, IPI scans. |
| [`LaggyTMD/nte-driver-analysis`](https://github.com/LaggyTMD/nte-driver-analysis) | Tencent ACE driver roles. |
| [`crystalidea/qt6windows7`](https://github.com/crystalidea/qt6windows7) | Documents Chromium's `0xE0000008` (shared-memory OOM) — "the first paint kills the renderer" without a working GPU. Relevant to the launcher crash. |
| [wine-staging `ntdll-Hide_Wine_Exports`](https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch) | The `HideWineExports` mechanism (a *try-it* lever, not a known requirement). |
| [wine-staging ntoskrnl stubs](https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs) | Stub inventory. |
| [Wine `dlls/ntdll/version.c`](https://github.com/wine-mirror/wine/blob/master/dlls/ntdll/version.c) | OS-version spoofing surface (`RtlGetVersion` / `RtlGetNtVersionNumbers`). |
| [Proton version-spoof commit](https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615) | Proton's build-number spoof (Death Stranding). |

---

## CrossOver Wine Architecture & Building

How CrossOver's Wine differs from Proton's, and how to build it from source on Apple Silicon.

| Source | Notes |
|---|---|
| [CrossOver source](https://www.codeweavers.com/crossover/source) · ⚠️ [tarball dir](https://media.codeweavers.com/pub/crossover/source/) | Official source (directory listing 403s to automated fetches). |
| [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) | Git mirror (LGPL-2.1). |
| [`Gcenx/winecx`](https://github.com/Gcenx/winecx) | Community build fork (`crossover-wine` branch). |
| [`Gcenx/wine-on-mac`](https://github.com/Gcenx/wine-on-mac) | `win32on64` / LDT entitlement details. |
| [`Gcenx/macOS_Wine_builds`](https://github.com/Gcenx/macOS_Wine_builds) | Prebuilt builds. |
| [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647) | Two-stage `wine64` → `wine32on64` recipe (+ comments). |
| [Alex4386 compile gist](https://gist.github.com/Alex4386/4cce275760367e9f5e90e2553d655309) | Alternative recipe. |
| [`GabLeRoux/macos-crossover-wine-cloud-builder`](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) | Cloud builder; issue #51 documents `cx-llvm` unavailability. |
| [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/) | Packaging reference. |
| [carette.xyz CrossOver deep-dive](https://carette.xyz/posts/deep_dive_into_crossover/) | Architecture overview. |
| [CrossOver 27 "what's in/out"](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27) | 32-bit/Intel retirement; Rosetta 2 phase-out timeline. |
| ⚠️ [CodeWeavers ARM64 preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) | Native arm64 direction. |
| [CrossOver 25 / Wine 10 (Phoronix)](https://www.phoronix.com/news/CrossOver-25.0-Released) | Release context. |
| [Wikipedia: CrossOver](https://en.wikipedia.org/wiki/CrossOver_(software)) · [AppleGamingWiki: CrossOver](https://www.applegamingwiki.com/wiki/CrossOver) | Background. |

---