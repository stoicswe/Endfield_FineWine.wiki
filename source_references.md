Based on the project structure and existing documentation, I'll create a comprehensive `source_references.md` page in the `docs/` directory. This will serve as the formal bibliography and citation reference for the entire Endfield_FineWine project.

```markdown

# Source References — Endfield_FineWine

> **Purpose:** This page is the formal bibliography and source reference for the Endfield_FineWine project. It catalogs every primary source, research document, external tool, and community reference consulted during the project's research and development. Use this to verify claims, trace provenance, or explore related work.
>
> **How to use this page:**
> - **Researchers:** Start here to find primary sources before building on project claims.
> - **Contributors:** Cite these sources when referencing project decisions in PRs or issues.
> - **Auditors:** Use the [Confidence Tags](#confidence-tagging-convention) to assess claim reliability.
>
> **Related pages:** [references.md](references.md) (consolidated, deduplicated source list) · [README.md](README.md) (project overview) · [installation.md](installation.md) (user-facing guide)

---

## Confidence Tagging Convention

Every entry in this document is tagged with a confidence level based on the strength of the evidence:

| Tag | Meaning |
|---|---|
| `[CONFIRMED]` | Directly observed, read from primary source, or reproduced on hardware |
| `[CONFIRMED-VERIFIED]` | Confirmed by an independent adversarial review pass |
| `[HIGH-CONFIDENCE]` | Multiple corroborating primary sources; minor uncertainties remain |
| `[MEDIUM-CONFIDENCE]` | Single primary source or strong inference; not independently verified |
| `[LOW-CONFIDENCE]` | Plausible but unverified; treat as hypothesis |
| `[UNVERIFIABLE]` | Cannot be confirmed from accessible sources |
| `[SUPERSEDED]` | Claim was later corrected or refuted by project research |

⚠️ **Adversarial verification note:** Several claims in this document were downgraded, corrected, or refuted during the project's adversarial fact-checking passes. These are explicitly marked with **⚠️ VERIFIER CAUTION** callouts. Do not skip these — several are load-bearing for understanding the project's actual architecture.

---

## 1. Project-Internal Documentation

These are the project's own research documents, organized by the subsystem they cover. Each is a primary source for the claims made in the user-facing documentation.

### 1.1 Solution & Implementation Results

| Document | Description | Status |
|---|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ **The canonical solution document.** The two Rosetta 2 signal fixes, the full patch set (8 files, ~394 lines), the surgical module swap architecture, and the graphics/rpath lessons learned. | **Current** |
| [14-ace-core-regression.md](14-ace-core-regression.md) | The Oct 2026 `ACE-CORE` regression: root cause analysis, the downstream fix port, and the exhaustive `"Tace"` watchdog investigation. | **Current** |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver (the stage-1 protector loop). The observation everything else was gated on. | **Historical** |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Log-sample comparison proving the dw-proton patches are necessary-but-not-sufficient for macOS. | **Historical** |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault investigation, including the `0F 1F` NOP-skip discovery. | **Superseded by 13** |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | The unresolved Gryphline launcher Chromium renderer crash (`0xe0000008`). | **Open** |

### 1.2 Subsystem Research

| Document | Description |
|---|---|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, and code shape. |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, the arm64 transition, bundle layout. |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, and building CrossOver's Wine from source. |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine. |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever. |

### 1.3 Project History (Research-Phase Archive)

| Document | Description |
|---|---|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | The pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go framework. ⚠️ Superseded — e.g. it says Unreal Engine 5; the engine is **Unity IL2CPP**. |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | The ranked risk register and the contradictions between sources (top risks since resolved). |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands (milestones 0–1 done). |

### 1.4 Mod Injection Research Sub-Package

Located at [`mod-injection/`](../mod-injection/README.md). Documents the XXMI Launcher / EFMI mod-loading research.

| Document | Description |
|---|---|
| [mod-injection/README.md](../mod-injection/README.md) | Mod injection research overview and document index. |
| [mod-injection/01-xxmi-efmi-mod-loading.md](../mod-injection/01-xxmi-efmi-mod-loading.md) | How XXMI Launcher and EFMI actually get mods into the game. |
| [mod-injection/02-wine-dll-loading-and-mod-dlls.md](../mod-injection/02-wine-dll-loading-and-mod-dlls.md) | Why modding fails under Wine: builtin vs native load order, WineHQ bug 43727, the Wine 11.6 fix. |
| [mod-injection/03-crossover-backend-landscape.md](../mod-injection/03-crossover-backend-landscape.md) | The four D3D11 implementations inside CrossOver 26.x. |
| [mod-injection/04-dwproton-and-related-patches.md](../mod-injection/04-dwproton-and-related-patches.md) | dwproton answer: no EFMI patches, but an OptiScaler DLL-load redirect hack. |
| [mod-injection/05-known-issues-and-references.md](../mod-injection/05-known-issues-and-references.md) | Every issue / forum thread / commit found, with what each one *proves*. |
| [mod-injection/06-experiment-plan.md](../mod-injection/06-experiment-plan.md) | The ordered, cheapest-first experiment ladder. |
| [mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md) | The layering answer: how `[System] proxy_d3d11` forces mod-first, CrossOver-mapping-second. |
| [mod-injection/08-patcher-integration-plan.md](../mod-injection/08-patcher-integration-plan.md) | How the chain fix is wired into the patcher tooling. |

---

## 2. External Code Repositories

### 2.1 Anti-Cheat & Game Patches

| Repository | URL | What it provides | Relationship to this project |
|---|---|---|---|
| **dw-proton (Dawn Winery)** | <https://dawn.wine/dawn-winery/dwproton> | The Linux ACE/Endfield patches that stage 2 ports. | ⚠️ **Anubis-walled** — use GitHub mirrors. The patches are ported into `patches/stage2-dwproton/`. |
| **dw-proton mirror** | <https://github.com/dawn-winery/dwproton-mirror> | GitHub mirror of the dwproton repo. | Accessible alternative to the Anubis-walled original. |
| **wine-dwproton (Wine fork)** | <https://dawn.wine/dawn-winery/wine-dwproton.git> | The submodule Wine fork where dwproton's patches now live (branch: `base`). | ⚠️ **Anubis-walled** — use the proxy mirror below. |
| **wine-dwproton proxy** | <https://github.com/NelloKudo/wine-dwproton> | Proxy mirror used to read current dwproton Wine sources. | Primary source for patch-level inventory in [02](02-dwproton-ace-patches.md). |
| **dwproton historical tree** | <https://github.com/TomerGamerTV/dwproton> | Mirror with the historical `patches/wine/` folder (pre-11.0-2). | Useful for older patch layouts; superseded by the current-tree inventory. |
| **mary-ext/crossover-wine-endfield** | <https://github.com/mary-ext/crossover-wine-endfield> | Downstream fork that already runs the new ACE-CORE. | **⭐ Critical source.** Has the `DriverInit` return-address fix and `lsass.exe` stub that this project ported. |
| **Etaash-mathamsetty/wine-ntoskrnl** | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> | Scratch fork for anti-cheat drivers (Vanguard, Denuvo, ACE). | Reference implementations for `KeGetProcessorNumberFromIndex`, `KeIpiGenericCall`, etc. Project is marked **dead / being upstreamed**. |
| **LaggyTMD/nte-driver-analysis** | <https://github.com/LaggyTMD/nte-driver-analysis> | RP/analysis of Tencent ACE drivers. | Background only; documents ACE driver roles. |

### 2.2 Wine & CrossOver Ecosystem

| Repository | URL | What it provides |
|---|---|---|
| **CrossOver source** | <https://www.codeweavers.com/crossover/source> | The source tarballs for building CrossOver's Wine. ⚠️ **403s to automated fetchers** — use a browser. |
| **CrossOver tarball directory** | <https://media.codeweavers.com/pub/crossover/source/> | Direct tarball URLs (e.g. `crossover-sources-26.3.0.tar.gz`). |
| **tbodt/crossover-wine** | <https://github.com/tbodt/crossover-wine> | Git mirror of CrossOver's Wine (LGPL-2.1). |
| **Gcenx/winecx** | <https://github.com/Gcenx/winecx> | The active build fork used by the community (branch: `crossover-wine`). |
| **Gcenx/wine-on-mac** | <https://github.com/Gcenx/wine-on-mac> | Documentation on building Wine on macOS, including `win32on64` details. |
| **Gcenx/macOS_Wine_builds** | <https://github.com/Gcenx/macOS_Wine_builds> | Prebuilt macOS Wine binaries. |
| **Gcenx/CrossOver-fixes** | <https://github.com/Gcenx/CrossOver-fixes> | Documents swapping a rebuilt `wine64-preloader` into CrossOver. |
| **GabLeRoux/macos-crossover-wine-cloud-builder** | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder> | CI-based recipe for building CrossOver Wine on macOS. Issue #51: `cx-llvm` unavailable. |
| **MacPorts wine-crossover** | <https://ports.macports.org/port/wine-crossover/> | MacPorts package for CrossOver Wine. |
| **WineHQ (upstream)** | <https://www.winehq.org/> | The upstream Wine project. |
| **Wine GitLab** | <https://gitlab.winehq.org/wine/wine> | ⚠️ **Anubis-walled** — use the GitHub mirror for commits. |
| **Wine GitHub mirror** | <https://github.com/wine-mirror/wine> | Accessible mirror for fetching Wine commits and patches. |
| **wine-staging** | <https://github.com/wine-staging/wine-staging> | The Wine Staging project (source of the `Hide_Wine_Exports` patch). |

### 2.3 Graphics & Translation Layers

| Repository | URL | What it provides |
|---|---|---|
| **3Shain/dxmt** | <https://github.com/3Shain/dxmt> | DXMT: D3D11→Metal translation layer. CodeWeavers-funded. |
| **KhronosGroup/MoltenVK** | <https://github.com/KhronosGroup/MoltenVK> | Vulkan→Metal translation layer (Apache-2.0). |
| **mary-ext/crossover-wine-endfield (MoltenVK)** | (see above) | Patched MoltenVK ported from mary-ext's fork; fixes the three remaining Vulkan issues. |

### 2.4 Modding Tools

| Repository | URL | What it provides |
|---|---|---|
| **SpectrumQT/XXMI-Launcher** | <https://github.com/SpectrumQT/XXMI-Launcher> | The modding platform: package manager, per-game importer configs, and the injector. |
| **SpectrumQT/EFMI-Package** | <https://github.com/SpectrumQT/EFMI-Package> | The Arknights: Endfield-specific 3DMigoto build plus its `d3dx.ini` profile. |
| **SpectrumQT/XXMI-Libs-Package** | <https://github.com/SpectrumQT/XXMI-Libs-Package> | The XXMI DLL fork's source repo ("XXMI DLL is a fork of 3dmigoto"). |
| **wakka810/3dmigoto-arknights-endfield** | (see README) | Standalone 3DMigoto loader for Endfield (external-loader based). |
| **bo3b/3Dmigoto (upstream)** | (see EFMI docs) | The original DX11 modding framework (GPLv3). |

### 2.5 Patching Tools

| Repository | URL | What it provides |
|---|---|---|
| **italomandara/CXPatcher** | <https://github.com/italomandara/CXPatcher> | Drag-and-drop app that upgrades a copy of CrossOver with newer graphics dependencies. |
| **italomandara/Procyon** | <https://github.com/italomandara/Procyon> | CXPatcher's successor; pre-release needed for GPTK4 support. |
| **jokelbaf/proton-injector** | (see mod-injection docs) | A DLL injector for Windows executables running under Proton/Wine on Linux. |
| **wowitsjack/choochoo-loader** | (see mod-injection docs) | Trainer/cheat loader for Proton with DLL injection support. |
| **Mac-
