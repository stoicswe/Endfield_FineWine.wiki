# Source References

This page is the consolidated, deduplicated bibliography for the **Endfield_FineWine** project. Every external source consulted during research — issue threads, upstream commits, Apple documentation, reverse-engineering write-ups, and code repositories read directly — is listed here, grouped by topic, with a note on **what each source actually establishes**.

Use it when you need to:

- verify a claim made elsewhere in the [documentation](README.md),
- find the upstream fix or issue behind a patch,
- reproduce a measurement or trace,
- or cite the project accurately in a bug report.

> **Conventions.** Confidence is tagged inline as `[confidence: high/medium/low]` on the claims where it matters. Sites marked ⚠️ block automated fetching (Anubis proof-of-work wall or HTTP 403) — open them in a browser. Sources are grouped by subsystem; the per-subsystem docs carry the full analysis, this page carries the pointers.

---

## How to use this page

| If you want to… | Start at |
|---|---|
| Understand why a specific patch exists | [§2 dw-proton & Wine kernel patches](#2-dw-proton-ge-proton--wine-kernel-patches) |
| Reproduce the ACE-CORE fix | [§1 ACE anti-cheat](#1-ace-anti-cheat--arknights-endfield) |
| Build CrossOver's Wine yourself | [§3 CrossOver architecture & building](#3-crossover-wine-architecture--building) |
| Understand the code-signing recipe | [§4 Swapping, signing & SIP](#4-swapping-into-crossover-code-signing--sip) |
| Pick a graphics backend | [§5 Graphics](#5-graphics-gptk-d3dmetal-dxmt-dxvk-moltenvk) |
| Get EFMI/XXMI mods loading | [§7 Mod injection](#7-mod-injection-xxmi--efmi--3dmigoto) |
| Track the ARM64 transition | [§8 ARM64, FEX & Windows-on-ARM](#8-arm64-fex--windows-on-arm) |
| Find the exact upstream commit | [§9 Upstream Wine commits, MRs & bugs](#9-upstream-wine-commits-mrs--bugs) |

---

## Access notes (read this before chasing a link)

Several of the most important primary sources sit behind anti-bot walls. These workarounds were used during research and are recorded so a future session does not re-fight them.

| Site | Wall | Workaround that worked |
|---|---|---|
| `dawn.wine` (dw-proton Gitea) | Anubis proof-of-work | Use the GitHub mirrors: [`dawn-winery/dwproton-mirror`](https://github.com/dawn-winery/dwproton-mirror), [`NelloKudo/wine-dwproton`](https://github.com/NelloKudo/wine-dwproton), [`TomerGamerTV/dwproton`](https://github.com/TomerGamerTV/dwproton) (historical `patches/wine/` tree) |
| `bugs.winehq.org` | Anubis | Title/summary only via search snippets; full bodies need a browser |
| `gitlab.winehq.org` | Anubis | Use the GitHub mirror: `github.com/wine-mirror/wine/commit/<sha>.patch` |
| `reddit.com` | HTTP 403 (even `old.reddit/*.json`) | Kagi search snippets were sufficient; full threads need a logged-in browser |
| `codeweavers.com/crossover/source` | HTTP 403 to fetchers | Use a browser; tarballs live under `media.codeweavers.com/pub/crossover/source/` |
| GitHub issues | — | Best fetched through `api.github.com` (works unauthenticated for public repos) |

> **Tip:** for a blob-less search of a large Wine fork's history, `git clone --filter=blob:none --no-checkout <url>` then `git log --all --grep` is far faster than a full clone.

---

## 1. ACE anti-cheat & Arknights: Endfield

| Source | What it proves |
|---|---|
| [Endfield_FineWine #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) | The Oct-2026 `ACE-CORE*.sys` regression: `KeBugCheckEx 0x65636157` at `DriverEntry`, the seven new `ntoskrnl.exe` imports, and the controlled CORE-vs-BASE comparison showing the imports are *not* the trigger |
| ⭐ [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield) | The downstream fork that **solved** ACE-CORE: `dwproton/0004` (kernel return-address bits) + `macos/0007` (`lsass.exe` stub) |
| [dwproton `_dw` commit `09a9cb034e`](https://dawn.wine/dawn-winery/wine-dwproton/commit/09a9cb034e50048e3ebeef6faf92ada4fe6c21ef.patch) | *"Call DriverInit with bits 48-64 of return address set"* — the actual `0x65636157` fix |
| [GE-Proton #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433) | Identifies the fix as dwproton `b816be489…`; documents the `msimg32.dll.AlphaBlend` abort and ACE "driver error 13" |
| [dw-proton fix commit `b816be489…`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch) | The "4 misc patches" commit: int3 spoof, int3 gate, `NtDelayExecution` QPC, wintrust rename |
| [PCGamingWiki: Anti-Cheat Expert](https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert) | ACE = rebranded TenProtect; some titles ship a user-mode-only variant that runs on Wine Staging 10.5+ |
| [PCGamingWiki: Arknights: Endfield](https://www.pcgamingwiki.com/wiki/Arknights:_Endfield) | Endfield's ACE is an obfuscated custom build |
| [Wikipedia: Anti-Cheat Expert](https://en.wikipedia.org/wiki/Anti-Cheat_Expert) | Background on the Tencent anti-cheat lineage |
| [CVE-2024-22830](https://nvd.nist.gov/vuln/detail/CVE-2024-22830) · [advisory](https://github.com/advisories/GHSA-q4jw-jxm3-52jh) · [loldrivers](https://www.loldrivers.io/) | `ACE-BASE.sys` v1.0.2202.6217 local privilege escalation — confirms the kernel-driver + user-mode-orchestrator model |
| [AreWeAntiCheatYet #1905](https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905) | Endfield "launches with latest Proton-DW" — the Linux baseline |
| [rhea.dev: Endfield on Linux](https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield) | Canonical Linux baseline; author moved off GE-Proton to dwproton for this game |
| ⚠️ [WineHQ bug 59411](https://bugs.winehq.org/show_bug.cgi?id=59411) | The Linux `unimplemented ntoskrnl.exe.PsGetProcessImageFileName` abort (body behind Anubis) |
| [xia0ji233: "某FPS游戏反作弊分析"](https://xia0ji233.github.io/2026/03/05/Game7/index.html) | RE of a "Neac"-generation ACE kernel driver: `DriverEntry` order, `MmGetVirtualForPhysical` signature check, `KeServiceDescriptorTableShadow`, IDT `KiPageFault` |
| [`LaggyTMD/nte-driver-analysis`](https://github.com/LaggyTMD/nte-driver-analysis) | Tencent ACE driver roles |
| [`crystalidea/qt6windows7`](https://github.com/crystalidea/qt6windows7) | Documents Chromium's `0xE0000008` = shared-memory OOM ("the first paint kills the renderer" without