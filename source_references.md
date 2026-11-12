# Source References

This page is the consolidated bibliography for **Endfield_FineWine**. It lists every primary and secondary source used to design, build, and debug the patched CrossOver Wine that runs *Arknights: Endfield* on Apple Silicon, and — more importantly — **what each source actually establishes**.

It is the wiki rendering of [`docs/project-information/references.md`](../project-information/references.md), expanded with access notes, verification recipes, and provenance/licensing details. Per-subsystem caveats live in the numbered engineering docs; this page is the index to them.

> **Scope:** this is a *reference* page, not a guide. For setup, start at [Installation & setup](installation.md). For the engineering narrative, start at [13 — The working solution](../project-information/13-working-solution.md).

---

## How to use this page

### Reliability tiers

Every claim in this project is tagged with a confidence level. The same tiers apply to the sources below:

| Tier | Meaning | Typical source type |
|---|---|---|
| **Primary / confirmed** | Read directly from source code, a captured log, or a vendor statement | Wine/CrossOver source, `cxlog.txt` captures, CodeWeavers blog, Apple docs |
| **Secondary / corroborated** | Reported by a credible third party and consistent with primary evidence | Issue trackers, reverse-engineering write-ups, distro release notes |
| **Inferred** | Reasonable extrapolation from Linux/Proton evidence to macOS | Most pre-implementation macOS reasoning |
| **Unverified** | Single forum report, or a claim that could not be reproduced | Reddit threads, unconfirmed issue comments |

### Source markers

| Marker | Meaning |
|---|---|
| ⚠️ | The site blocks automated fetching (Anubis proof-of-work wall, or HTTP 403). Use a browser, or the mirror listed in [Access notes](#access-notes-and-workarounds). |
| ⭐ | Load-bearing source — the project's conclusions depend on it. |
| 🔁 | Superseded or corrected; kept for the historical record. |

### Source ID scheme

IDs are stable and can be cited in issues and PRs (e.g. *"see ACE-04"*).

| Prefix | Topic |
|---|---|
| `PRJ` | This project (issues, PRs, releases, workflows) |
| `ACE` | ACE anti-cheat and Endfield internals |
| `DWP` | dw-proton / GE-Proton / Wine `ntoskrnl` patches |
| `CXW` | CrossOver Wine architecture and building |
| `SWP` | Swapping modules into CrossOver, code-signing, SIP |
| `GFX` | Graphics: GPTK / D3DMetal / DXMT / DXVK / MoltenVK |
| `ROS` | Rosetta 2 and Wine/OS detection |
| `MOD` | Mod injection (XXMI / EFMI / 3DMigoto) |
| `UPG` | Upstream Wine and platform direction (ARM64, FEX, KosmicKrisp) |

---

## 1. Project-internal references (`PRJ`)

The first place to look when something breaks: the project's own issue tracker and release artifacts.

| ID | Source | What it establishes |
|---|---|---|
| PRJ-01 ⭐ | [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases) | The supported distribution channel. Always use the **latest** release patcher. |
| PRJ-02 ⭐ | [Issue #43 — Oct-2026 `ACE-CORE` regression](https://github.com/stoicswe/Endfield_FineWine/issues/43) | The `KeBugCheckEx 0x65636157` ("Wace") failure, the seven new `ntoskrnl.exe` imports, and the controlled CORE-vs-BASE comparison that proved the missing exports were *not* the trigger. |
| PRJ-03 | [Issue #48 — DXMT / DLSS discussion](https://github.com/stoicswe/Endfield_FineWine/issues/48) | The NGX resource-parameter bug and the A/B gameplay test behind [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). |
| PRJ-04 | [Issue #22 — Vulkan Snowy Forest hang](https://github.com/stoicswe/Endfield_FineWine/issues/22) | Three residual MoltenVK problems: GPU hang on teleport, TAAU/FSR3 artifacts, pipeline-cache stutter. |
| PRJ-05 | [Issue #87 — custom install path](https://github.com/stoicswe/Endfield_FineWine/issues/87) | Why the launcher-alpha patch keys off `DwmEnableBlurBehindWindow` rather than an image path. |
| PRJ-06 | [Issue #2 — High Resolution Mode](https://github.com/stoicswe/Endfield_FineWine/issues/2) | White screen with High Resolution Mode on; the registry-reset workaround for black screens on later launches. |
| PRJ-07 | [`.github/workflows/build.yml`](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) | CI build of the patched Wine. |
| PRJ-08 | [`.github/workflows/nightly.yml`](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) | Nightly builds, including the patched MoltenVK payload. |
| PRJ-09 | [`.github/workflows/update-wiki.yml`](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) | Generates this wiki from `docs/` via `.github/scripts/generate-wiki.py`. |
| PRJ-10 | [`.github/scripts/generate-wiki.py`](https://github.com/stoicswe/Endfield_FineWine/blob/main/.github/scripts/generate-wiki.py) | The generator that maps `docs/**` to wiki pages — the reason doc filenames and heading levels matter. |

### Related in-repo components

| Component | README | Notes |
|---|---|---|
| `patches/` | [`patches/README.md`](../patches/README.md) | Patch inventory and LGPL provenance. |
| `scripts/` | [`scripts/README.md`](../scripts/README.md) | Build, swap, bottle, launch, capture. |
| `patcher-app/` | [`patcher-app/README.md`](../patcher-app/README.md) | GUI patcher (SwiftPM) and corresponding-source offer. |
| `mod-injection/` | [`mod-injection/README.md`](../mod-injection/README.md) | Research-only mod-loading sub-package. |

---

## 2. ACE anti-cheat and Endfield internals (`ACE`)

| ID | Source | What it establishes |
|---|---|---|
| ACE-01 ⭐ | [GE-Proton issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Identifies dw-proton commit `b816be489…` as the Endfield fix; documents the only stock-Proton abort actually seen (`msimg32.dll.AlphaBlend`), which is **not** an `ntoskrnl` function. |
| ACE-02 ⭐ | [dw-proton fix commit `b816be489…`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) ⚠️ | The "4 misc patches": int3 spoof, int3 gate, `NtDelayExecution` QPC, and the (since-removed) wintrust bypass. |
| ACE-03 | [PCGamingWiki — Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ACE = rebranded TenProtect; some ACE titles ship a user-mode-only variant that runs on Wine Staging 10.5+. |
| ACE-04 ⭐ | [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) · [GHSA-q4jw-jxm3-52jh](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) | Independently confirms the `ACE-BASE.sys` kernel-driver + user-mode-orchestrator model (v1.0.2202.6217, signer "High Morale Developments Limited"). |
| ACE-05 | [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Community status: Endfield "launches with latest Proton-DW". Does **not** support the (unverifiable) Steam Deck allowlist claim. |
| ACE-06 | [rhea.dev — Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | The canonical Linux baseline this project compares against. |
| ACE-07 ⚠️ | [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` — the late-stage Linux abort the em-backports fix. Body is behind an Anubis wall. |
| ACE-08 | [dw-proton issue #30](https://dawn.wine/dawn-winery/dwproton/issues/30) ⚠️ | Endfield abort on `PsGetProcessExitStatus`; maintainer notes it is "not really related" to the blocker. |
| ACE-09 ⭐ | [xia0ji233 — "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | Reverse-engineering of a "Neac"-generation ACE kernel driver: `DriverEntry` order, `MmGetVirtualForPhysical` signature scan, `KeServiceDescriptorTableShadow`, IDT `KiPageFault`, `KeIpiGenericCall` IPI scans. |
| ACE-10 | [LaggyTMD/nte-driver-analysis](https://github.com/LaggyTMD/nte-driver-analysis) | Roles of the individual Tencent ACE drivers. |
| ACE-11 ⭐ | [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield) | The downstream fork that first fixed ACE-CORE: `dwproton/0004` (`DriverInit` return-address kernel bits) and `macos/0007` (`lsass.exe` stub). |
| ACE-12 | [dw-proton `_dw` commit `09a9cb034e`](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) ⚠️ | The upstream form of the `DriverInit` return-address fix. Follow-ups: `593daa15ba`, `4acd1acf8a`, `84407729bf`, `dac7007ad0`. |
| ACE-13 | [Valve Proton issue #9331](https://github.com/ValveSoftware/Proton/issues/9331) · [Wine MR 2044](https://gitlab.winehq.org/wine/wine/-/merge_requests/2044) ⚠️ | Guarded-mutex exports landed upstream, yet the affected ACE games still failed — "missing exports are necessary but not sufficient". |
| ACE-14 | [Wine bug 49224](https://bugs.winehq.org/show_bug.cgi?id=49224) ⚠️ | Denuvo `KeGenericCallDpc` / `KeSignalCallDpc*` — the same class of executive-primitive gap. |
| ACE-15 | [Etaash-mathamsetty/wine-ntoskrnl](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) | Reference implementations for extra `ntoskrnl` exports and x86 flag/`INT` emulation. Never merged; last touched 2022. |
| ACE-16 | [crystalidea/qt6windows7](https://github.com/crystalidea/qt6windows7) | Documents Chromium's `0x