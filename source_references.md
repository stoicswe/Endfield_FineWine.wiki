# Source References — Endfield_FineWine Wiki

> **Section:** References  
> **Page:** `source_references`  
> **Project:** [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)  
> **Status:** Consolidated reference index for all external sources, upstream projects, code references, and documentation used throughout the Endfield_FineWine research and implementation.

---

## 1. Overview

This page is the central bibliography and cross-reference index for the Endfield_FineWine project. It consolidates:

- **Project repositories** — the main repo, forks, mirrors, and related tooling.
- **Upstream dependencies** — Wine, CrossOver, Apple GPTK, DXMT, MoltenVK, 3DMigoto/XXMI/EFMI, and others.
- **Documentation index** — every user guide and engineering write-up in the wiki, organized by audience.
- **External sources** — bug trackers, security advisories, articles, and community discussions cited across the project.
- **Code & patch references** — patch inventories, key commit identifiers, and instructions for applying patches.

Use this page when you need to trace a claim back to its source, locate a specific document, or find the upstream project behind a bundled component.

---

## 2. Project Repositories

| Repository | Purpose | License | Link |
|---|---|---|---|
| **Endfield_FineWine** | Main project: patched CrossOver Wine build, scripts, docs, and patcher app for Arknights: Endfield on Apple Silicon | MIT (scripts/docs), LGPL-2.1-or-later (patches) | <https://github.com/stoicswe/Endfield_FineWine> |
| **mary-ext/crossover-wine-endfield** | Downstream fork containing the ACE-CORE fix (`dwproton/0004`, `macos/0007`, MDL implementations, etc.) | — | <https://github.com/mary-ext/crossover-wine-endfield> |
| **dawn-winery/dwproton** | Linux Proton fork whose ACE patches (int3 spoof, ntoskrnl em-backports, QPC timing) are ported here | — | <https://dawn.wine/dawn-winery/dwproton> |
| **dawn-winery/wine-dwproton** | Wine submodule fork where dw-proton patches now live (branch `base`) | — | <https://dawn.wine/dawn-winery/wine-dwproton> |
| **italomandara/CXPatcher** | CrossOver patcher for graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK, DXMT) | — | <https://github.com/italomandara/CXPatcher> |
| **italomandara/Procyon** | CXPatcher successor with GPTK4 pre-release support | — | <https://github.com/italomandara/Procyon> |
| **3Shain/dxmt** | DXMT — D3D11→Metal translation layer used by CrossOver | — | <https://github.com/3Shain/dxmt> |
| **SpectrumQT/XXMI-Launcher** | XXMI Launcher — modding platform and injector for EFMI | — | <https://github.com/SpectrumQT/XXMI-Launcher> |
| **SpectrumQT/EFMI-Package** | EFMI — Arknights: Endfield 3DMigoto package for XXMI | — | <https://github.com/SpectrumQT/EFMI-Package> |
| **SpectrumQT/XXMI-Libs-Package** | XXMI DLL fork of 3DMigoto — source to verify `proxy_d3d11` handling | — | <https://github.com/SpectrumQT/XXMI-Libs-Package> |
| **Etaash-mathamsetty/wine-ntoskrnl** | Reference ntoskrnl implementations for anti-cheat drivers | — | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |
| **Gcenx/winecx** | Community CrossOver Wine build fork (branch `crossover-wine`) | LGPL-2.1 | <https://github.com/Gcenx/winecx> |
| **Gcenx/wine-on-mac** | Wine on macOS research and win32on64 documentation | — | <https://github.com/Gcenx/wine-on-mac> |

---

## 3. Upstream Dependencies

Endfield_FineWine does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must obtain licensed copies of each from their own sources.

### 3.1 CrossOver & Wine

| Component | Version Used | Role | Source |
|---|---|---|---|
| **CrossOver** | 26.3 (licensed) | Base Wine distribution; patched modules are swapped into a copy | <https://www.codeweavers.com/crossover> |
| **Wine** | 11.0 (CrossOver fork) | Compatibility layer; patched with Rosetta fixes and dw-proton backports | <https://www.winehq.org/> |
| **CrossOver source** | 26.3.0 | Source tarball for building patched Wine | <https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz> |

> **Note:** CrossOver 26 bundles **D3DMetal 3.0**, not GPTK4. GPTK4 (D3DMetal 4) is a manual, optional upgrade.

### 3.2 Graphics Stack

| Component | Version | Role | License | Source |
|---|---|---|---|---|
| **D3DMetal / GPTK** | 3.0 (bundled), 4.0b2 (optional) | DirectX→Metal translation | Apple (evaluation-only) | <https://developer.apple.com/games/game-porting-toolkit/> |
| **DXMT** | 0.80 (bundled in CX 26.3) | D3D11→Metal; recommended backend with `-force-d3d11` | — | <https://github.com/3Shain/dxmt> |
| **MoltenVK** | 1.4.2 (patched default) | Vulkan→Metal for experimental Vulkan renderer | Apache-2.0 | <https://github.com/KhronosGroup/MoltenVK> |
| **vkd3d** | 1.18 | D3D12→Vulkan (not recommended for Endfield) | — | Bundled in CrossOver 26 |

### 3.3 Modding Stack (Research Only)

| Component | Role | Status | Source |
|---|---|---|---|
| **3DMigoto** | DX11 modding framework (drop-in `d3d11.dll`) | Research only; not integrated | <https://github.com/bo3b/3Dmigoto> |
| **XXMI Launcher** | Mod manager and injector | Research only | <https://github.com/SpectrumQT/XXMI-Launcher> |
| **EFMI** | Endfield-specific 3DMigoto package | Research only | <https://github.com/SpectrumQT/EFMI-Package> |

See the [mod-injection research package](../mod-injection/README.md) for details.

---

## 4. Documentation Index

All documentation lives in the `docs/` directory of the repository and is mirrored in this wiki.

### 4.1 User Guides

| Document | Audience | What It Covers |
|---|---|---|
| [installation.md](installation.md) | Everyone | Requirements, building patched Wine, deploying into CrossOver, creating the bottle, installing the game, running it, debug logging. |
| [graphics-performance.md](graphics-performance.md) | Everyone | DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade, DLSS under DXMT. |
| [troubleshooting.md](troubleshooting.md) | Everyone | Common failures: damaged bundle, white screen, error 1114, ACE driver errors, launcher crashes, Vulkan issues. |
| [performance.md](performance.md) | Everyone | Hardware specs, real-world FPS targets, thermal behavior, MacBook Air warning, performance tips. |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | 16 GB Mac users | Measured memory/CPU/GPU behavior, memory-pressure freeze, settings that play well on 16 GB. |

### 4.2 Engineering Write-Ups (Solution)

| Document | What It Covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ Start here. The two Rosetta fixes, full patch set, deployment, graphics/rpath lessons. |
| [14-ace-core-regression.md](14-ace-core-regression.md) | Root cause of the Oct 2026 `ACE-CORE*.sys` regression (`0x65636157`), prior art, downstream fix to port. |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | ⚠️ Unresolved. Gryphline launcher Chromium renderer crash (`0xe0000008`) and workaround. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (stage-1 protector loop). |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison; why dw-proton patches were necessary-but-not-sufficient. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ Solved. |

### 4.3 Subsystem Research (Reference)

| Document | What It Covers |
|---|---|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, what makes it launch under Wine. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, arm64 transition, bundle layout. |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source. |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting custom Wine into `CrossOver.app`: CXPatcher mechanism, swapping, code-signing, SIP, quarantine. |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and every Wine-hiding / OS-spoofing lever. |

### 4.4 Project History (Research-Phase Archive)

| Document | What It Covers |
|---|---|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | Pre-work summary. ⚠️ Superseded by [13](13-working-solution.md) (e.g. it says Unreal Engine 5; the engine is **Unity IL2CPP**). |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Ranked risk register and contradictions between sources. |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Ordered de-risking milestone plan (milestones 0–1 done; forked into stage 1 / stage 2). |

### 4.5 Mod Injection Research

| Document | What It Covers |
|---|---|
| [mod-injection/README.md](../mod-injection/README.md) | Overview: does dwproton have XXMI/EFMI patches? (No.) How does the mod manager load mods? |
| [mod-injection/01-xxmi-efmi-mod-loading.md](mod-injection/01-xxmi-efmi-mod-loading.md) | How XXMI Launcher and EFMI actually get mods into the game. |
| [mod-injection/02-wine-dll-loading-and-mod-dlls.md](mod-injection/02-wine-dll-loading-and-mod-dlls.md) | Builtin vs native load order, WineHQ bug 43727, Wine 11.6 fix. |
| [mod-injection/03-crossover-backend-landscape.md](mod-injection/03-crossover-backend-landscape.md) | CrossOver's four D3D11 backends; why D3DMetal is the odd one out. |
| [mod-injection/04-dwproton-and-related-patches.md](mod-injection/04-dwproton-and-related-patches.md) | dwproton has no EFMI patches; OptiScaler redirect hack; Wine 11.6 heuristic. |
| [mod-injection/05-known-issues-and-references.md](mod-injection/05-known-issues-and-references.md) | Every issue/forum thread/commit found, with what each proves. |
| [mod-injection/06-experiment-plan.md](mod-injection/06-experiment-plan.md) | Ordered, cheapest-first experiment ladder (no code changes). |
| [mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md) | Layering answer: `[System] proxy_d3d11` forces "mod first, CrossOver mapping second". |
| [mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md) | Plan → implemented (2026-0