# Risks & Roadmap

> **Project History** — This document consolidates the risk register, implementation roadmap, and decision framework for the Endfield_FineWine project. It captures the "go/no-go" gates that governed the project from research through to the working solution.

---

## Executive Summary

| Aspect | Status |
|--------|--------|
| **Project Goal** | Run Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine |
| **Current State** | ✅ **Working** — Game reaches login screen, ACE anti-cheat passes, graphics render via D3DMetal |
| **Primary Blocker (Resolved)** | VMProtect/TenProtect protector exception loop (`EndfieldBase.dll` → `0x6CD268`) — fixed by two Rosetta 2 signal-handling patches |
| **Secondary Blocker (Resolved)** | ACE kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys` — fixed by porting dw-proton `ntoskrnl.exe` backports, int3 dispatcher spoof, and QPC timing fix |
| **Architecture** | x86_64 Wine under Rosetta 2 (not native arm64) — required for `#ifdef __x86_64__` int3 hack |
| **CrossOver Version** | 26.3 (Wine 11.0 base) — pinned for ABI stability |

> **Key Insight:** The macOS failure was **not** a categorical kernel-mode anti-cheat wall. It was a user-space protector compatibility issue (Rosetta 2 mis-handling VMProtect NOPs and privileged instructions) followed by missing `ntoskrnl.exe` exports — both fixable in Wine user space.

---

## Risk Register

The following risks were identified during the research phase (July 2026) and tracked through implementation. Risks are ranked by likelihood of killing the project.

### 🔴 Risk 1: ACE Runs a macOS Check No User-Space Patch Can Satisfy
**Status: DOWNGRADED → RESOLVED**

| Detail | Assessment |
|--------|------------|
| **Original Concern** | ACE might hard-require kernel-driver telemetry or fingerprint Rosetta 2 (`VirtualApple` CPUID, missing AVX-512, timing) and force-quit categorically |
| **Milestone 1 Evidence** | Actual failure was a **protector (VMProtect/TenProtect) exception-dispatch loop** in `EndfieldBase.dll` — repeated `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268` → collided unwind → stack overflow. **ACE never loaded.** |
| **Resolution** | Two Rosetta 2 signal-handling fixes in `ntdll.so` cleared the protector. ACE then loaded fully and passed its driver check. |
| **Reference** | [10-milestone-1-results.md](project-information/10-milestone-1-results.md), [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) |

---

### 🟠 Risk 2: Linux Fixes Don't Port to CrossOver's Wine
**Status: MITIGATED**

| Detail | Assessment |
|--------|------------|
| **Concern** | dw-proton patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, arm64 transition, or CrossOver 27's 64-bit-only direction could break the fix. |
| **Mitigant** | The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` int3 hack compiles. The arch guard is satisfied on today's CrossOver base. |
| **Future Risk** | CrossOver is moving to native arm64 (dropping Rosetta ahead of ~macOS 28). The int3 hack **will not compile** in a native arm64 build. Long-term strategy needed. |
| **Reference** | [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md#risk-ranking), [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md#the-arm64-transition) |

---

### 🟠 Risk 3: Build Toolchain Unavailability
**Status: RESOLVED**

| Detail | Assessment |
|--------|------------|
| **Concern** | `win32on64` requires CodeWeavers' patched clang/LLVM (`cx-llvm`). Homebrew bottle `gcenx/wine/cx-llvm` reported unavailable (GabLeRoux issue #51, May 2025). |
| **Resolution** | **Endfield is 64-bit only** — no `win32on64` needed. A 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler entirely. |
| **Reference** | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md#build-viability-findings) |

---

### 🟡 Risk 4: Rosetta 2 Timing / Sync Mismatch
**Status: MONITORED**

| Detail | Assessment |
|--------|------------|
| **Concern** | ACE is explicitly timing-sensitive. The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with kernel functions present. |
| **Current State** | Game launches and plays. No timing-related ACE failures observed in testing on M3/M4 hardware. |
| **Monitoring** | Watch for intermittent ACE disconnects or "driver error 13" returns during extended play sessions. |
| **Reference** | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md#patch-c--ntdelayexecution-via-qpc-verbatim), [22-performance.md](project-information/22-performance.md) |

---

### 🟡 Risk 5: macOS Code-Signing / Hardened Runtime Blocks Swapped Binaries
**Status: RESOLVED**

| Detail | Assessment |
|--------|------------|
| **Concern** | Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load. |
| **Resolution** | Verified recipe: **re-seal only the outer bundle** with ad-hoc signature, preserving nested CodeWeavers signatures and entitlements. `ntdll.so` gets `LC_RPATH` patched and ad-hoc signed individually. |
| **Verified On** | CrossOver 26.3.0 / macOS 27.0 / M4 (2026-09) |
| **Reference** | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) |

---

### 🟢 Risk 6: Graphics Translation (Downstream of Launch)
**Status: MANAGED**

| Detail | Assessment |
|--------|------------|
| **Concern** | Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable. |
| **Reality** | This does **not** threaten the stated goal of making it *launch*. DXMT + `-force-d3d11` delivers 120 FPS on M4 Pro. Vulkan via patched MoltenVK 1.4.2 also works. |
| **Reference** | [graphics-performance.md](graphics-performance.md), [technical.md](technical.md#graphics-translation-pipeline) |

---

## Contradictions Between Sources (Resolved)

| # | Contradiction | Resolution |
|---|---------------|------------|
| 1 | **How dw-proton hides Wine from ACE** | dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland`), which was **removed** and is **macOS-irrelevant** (CrossOver uses `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. Export-hiding is a *try-it* lever, not a known requirement. |
| 2 | **Is `ntoskrnl.exe` actually the Endfield blocker?** | The only documented Endfield abort on stock Proton was `msimg32.dll.AlphaBlend`, not ntoskrnl. Milestone 1 observation decided this: the macOS blocker was the protector loop, not missing ntoskrnl exports. |
| 3 | **"D3DMetal is the only D3D12 path"** | **REFUTED** — `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. Endfield defaults to Vulkan anyway. |
| 4 | **"ACE tolerates Wine via Steam Deck hardware allowlist"** | **UNVERIFIABLE** — no primary source supports it. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1. |
| 5 | **Architectural direction conflict** | Working fix needs **x86_64 Wine** (int3 `#ifdef __x86_64__`), yet CrossOver moves to **native arm64**. Pin to x86_64 CrossOver base for now. |
| 6 | **Patch layout drift** | dw-proton **deleted `patches/wine/`** entirely (between `11.0-1` and `11.0-2`) and moved patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Must diff the fork, not look for `patches/wine/`. |

> **Full details:** [08-risks-unknowns-open-questions.md](project-information/08-risks-unknowns-open-questions.md#contradictions-between-sources)

---

## Implementation Roadmap (Completed)

The project followed a gated, de-risking milestone plan. Each milestone was a **gate** producing evidence for the next.

```mermaid
flowchart TD
    M0[M0: Environment Inventory] --> M1[M1: Capture Real Failure ⭐]
    M1 -->|Kill gate: categorical force-quit| STOP[STOP]
    M1 -->|Fixable protector loop| M2[M2: Free User-Space Spoofs]
    M2 --> M3[M3: Linux Baseline + Patch Bisect]
    M3 --> M4[M4: Toolchain + Swap + Sign Pipeline Proof]
    M4 --> M6[M6: Port Minimal Patch Subset ⭐]
    M6 --> M7[M7: Graphics + Timing Tuning]
```

### Milestone Status

| Milestone | Description | Status | Key Artifact |
|-----------|-------------|--------|--------------|
| **M0** | Environment inventory (hardware, CrossOver version, Wine arch, macOS) | ✅ Done | [10-milestone-1-results.md#setup](project-information/10-milestone-1-results.md#setup) |
| **M1** | **Capture REAL failure signature** on stock CrossOver | ✅ Done | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| **M1b** | Verify launcher path (not direct `Endfield.exe`) | ✅ Done | Same log shows identical protector loop |
| **M2** | Free spoofs (winecfg → Windows 11, `HideWineExports`) | ✅ Done | Bottle already on Windows 11; spoofs tested |
| **M3** | Linux dw-proton baseline + patch bisect | ✅ Done | Confirmed minimal load-bearing set: int3 hack + 17 em-backports + QPC fix |
| **M4** | Build unmodified 64-bit CrossOver Wine, swap, re-sign, launch trivial app | ✅ Done | Verified recipe documented in [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) |
| **M5** | (Deferred) Graphics payload integration | ⏭️ Deferred | GPTK4 optional; DXMT works without it |
| **M6** | **Port minimal patch subset** → rebuild → swap → retest Endfield | ✅ Done | [13-working-solution.md](project-information/13-working-solution.md) |
| **M7** | Graphics backend tuning + timing stability | ✅ Done | DXMT + `-force-d3d11` = 120 FPS on M4 Pro |

> **Original roadmap document:** [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md)

---

## Decision Framework (Go/No-Go Gates)

From the executive summary, the following kill criteria were established **before any build effort**:

| Gate | Condition | Action |
|------|-----------|--------|
| **M1** | ACE force-quits categorically with **no fixable abort** (matches CodeWeavers' 1-frame observation) | **STOP** — Risk #1 confirmed fatal |
| **M1** | Failure shows `unimplemented function ntoskrnl.exe.<X>, aborting` | **PROCEED** — `<X>` names load-bearing patch family |
| **M1** | Failure shows `unimplemented function msimg32.dll.AlphaBlend` | **NOTE** — may be co-occurring; proceed but track separately |
| **M3** | Fix depends on `#ifdef __x86_64__` int3 hack **AND** only viable CrossOver base is native-arm64 | **STOP** — architectural dead end |
| **M4** | Build/swap/sign pipeline fails on trivial app (notepad/winecfg) | **RESOLVE** risks #3/#5 before any patching |
| **M6** | Patched Wine still force-quits at 1-frame crash | **REVISIT** Risk #1/#4 — timing or environment detection |

> **Result:** All gates passed. The project proceeded through M6 and achieved a working solution.

---

## Current Status & Open Items

### ✅ Completed
- [x] Two Rosetta 2 signal-handling fixes (NOP skip + privileged instruction classification)
- [x] dw-proton patch set ported: int3 `KiUser*Dispatcher` spoof, 17 `ntoskrnl.exe` em-backports, `NtDelayExecution` QPC timing
- [x] Surgical module swap into CrossOver 26.3 (3 modules + `LC_RPATH` fix)
- [x] Bundle identifier separation (`com.codeweavers.CrossOvEF`) + launcher template patching
- [x] Graphics: DXMT + `-force-d3d11` working at 120 FPS (M4 Pro), Vulkan via patched MoltenVK 1.4.2
- [x] ACE-CORE regression (Oct 2026) fixed via downstream patches (`DriverInit` return address + `lsass.exe` stub)
- [x] Performance baseline established across M1–M4 chips, 16 GB and 24 GB configs

### 🔄 In Progress / Monitoring
- [ ] **Native arm64 CrossOver transition** — int3 hack won't compile; need ARM64EC equivalent or alternative protector fix
- [ ] **ACE-CORE "Tace" watchdog** (`KeBugCheckEx 0x65636154`) — cosmetic (gameplay unaffected), but kernel component not running
- [ ] **Launcher QtWebEngine crash** — unresolved; workaround: launch via `wine --cx-app` instead of GUI Start button
- [