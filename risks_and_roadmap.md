# Risks and Roadmap — Endfield_FineWine Wiki

## Page: Project History > Risks and Roadmap

*Last updated: 2026-09-23*

This page consolidates the project's risk assessment, implementation roadmap, and current status. It serves as the decision-making framework for the Endfield_FineWine project, documenting what has been resolved, what remains open, and the criteria for proceeding at each stage.

---

## 1. Executive Summary

**Project Goal:** Enable Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine, past the VMProtect/TenProtect protector and ACE anti-cheat, rendering through Apple's D3DMetal to the login screen.

**Current Status (2026-09-23):** ✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

**Two-Stage Reality:** The project operates in two distinct stages:

- **Stage 1 — Protector Fault:** The `EndfieldBase.dll` VMProtect/TenProtect exception-dispatch loop (execute-fault at `0x6CD268` → collided unwind → stack overflow). This is the **current blocker** on macOS, occurring *before* ACE loads.
- **Stage 2 — ACE Init:** The `ntoskrnl.exe` kernel em-backports, int3 `KiUser*Dispatcher` spoof, and `NtDelayExecution` QPC reimplementation that dw-proton provides for Linux. These are **unreached** on macOS until Stage 1 clears.

**Key Insight:** The dw-proton patch set spans *both* stages — the int3 spoof targets tpshell (Stage 1), while the ntoskrnl em-backports target the ACE kernel shim (Stage 2). On macOS, we are stuck at Stage 1.

---

## 2. Risk Assessment

### 2.1 Risk Ranking (Most Likely to Kill the Project First)

| Rank | Risk | Status | Notes |
|------|------|--------|-------|
| **1** | ACE runs a macOS check no user-space Wine patch can satisfy | ⬇️ **DOWNGRADED** | Milestone 1 evidence shows the actual failure is a protector exception loop, not a categorical ACE force-quit. However, the faithful launcher path (1b) remains untested. |
| **2** | Linux fixes don't port to CrossOver's Wine | ⬇️ **DOWNGRADED** | The DIY FOSS build produces an x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` int3 hack compiles. Risk is future-facing (native arm64) and rebase-conflict-facing. |
| **3** | Build-toolchain unavailability | ✅ **RESOLVED** | Roadmap milestone 4 validated the build/swap/sign pipeline with an unmodified Wine. |
| **4** | Rosetta 2 timing / sync mismatch | ⚠️ **ONGOING** | ACE is timing-sensitive; QPC busy-wait + MSync were validated only on Linux x86_64. |
| **5** | macOS code-signing / hardened runtime blocks swapped Wine | ✅ **RESOLVED** | Verified recipe: strip quarantine, ad-hoc re-sign with `--preserve-metadata=entitlements` works on CrossOver 26.3 / macOS 27.0. |
| **6** | Graphics (lowest — downstream of "launch") | ℹ️ **INFO** | Endgame after launch; does not threaten the stated goal. |

### 2.2 Contradictions Between Sources (Resolve Before Relying)

| Contradiction | Resolution |
|--------------|------------|
| **How (or whether) dw-proton hides Wine from ACE** | ✅ **RESOLVED:** dw-proton's *only* detection-evasion patch was a wintrust signature-check bypass (removed). dw-proton does **no** `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine fingerprints; macOS spoofing ([07](07-rosetta-and-windows-spoofing.md)) is a *try-it* lever, **not a known requirement**. |
| **Is `ntoskrnl.exe` actually the Endfield blocker?** | ✅ **RESOLVED by Milestone 1:** The blocker is `EndfieldBase.dll` protector loop, *not* an `unimplemented function ntoskrnl.exe, aborting` error. The only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, not ntoskrnl. |
| **"D3DMetal is the only D3D12 path"** | ✅ **REFUTED:** `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK→Metal. Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary. |
| **"ACE tolerates Wine via a Steam Deck hardware allowlist"** | ⚠️ **UNVERIFIABLE:** Do not rely on. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame. |
| **Architectural direction conflict** | ⚠️ **ONGOING:** Working fix needs x86_64 Wine (int3 `#ifdef __x86_64__`), yet CrossOver moves to native arm64 (dropping Rosetta ahead of ~macOS 28). Pin to x86_64 CrossOver base for now. |
| **Patch layout drift** | ✅ **RESOLVED:** dw-proton deleted `patches/wine/` (between 11.0-1 and 11.0-2), moved patches to submodule fork `dawn-winery/wine-dwproton` branch `base`. Use current-tree inventory ([02](02-dwproton-ace-patches.md)). |

---

## 3. Roadmap / Milestones

### 3.1 Milestone Status Overview

| Milestone | Description | Status | Last Updated |
|-----------|-------------|--------|--------------|
| **M0** | Environment inventory (30 min, no risk) | ✅ **DONE** | Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta |
| **M1** | Capture the REAL failure signature ⭐ | ✅ **DONE** | See [10-milestone-1-results.md](10-milestone-1-results.md). Failure: protector exception loop in `EndfieldBase.dll` (execute-fault at `0x6CD268` → collided unwind → stack overflow), *before* ACE loads. |
| **M1b** | Launcher path (faithful `GRYPHLINK/Launcher.exe`) | ⚠️ **PENDING** | Run through Launcher, capture with `CX_LOG`. Decides whether direct-launch fault is artifact. |
| **M2** | Free user-space spoofs (no rebuild) | ⚠️ **PENDING** | `winecfg` → Windows 10/11; `HideWineExports` registry value. Isolates env-detection vs kernel-API surface. |
| **M3** | Linux baseline + patch bisect (no macOS compilation) | ⚠️ **PENDING** | On x86_64 Linux, install Endfield under dw-proton; bisect the 4 patches in `b816be489` to find minimal load-bearing subset. |
| **M4** | Toolchain + swap + sign pipeline proof (first build, no patch risk) | ⚠️ **PENDING** | Build unmodified `wine64` + `wine32on64` (x86_64, under Rosetta); swap into CrossOver; re-sign; launch trivial app. |
| **M5** | Integrate graphics payload (GPTK4/D3DMetal 4) | ℹ️ **DEFERRABLE** | Usually deferrable until after launch. |
| **M6** | Port the minimal patch subset ⭐ (first real integration) | ⚠️ **PENDING** | Apply int3 hack, em-backports, QPC patch to CrossOver Wine tree; rebuild → swap → re-sign → retest Endfield. Expect rebase conflicts. |
| **M7** | Graphics + timing tuning (only after it launches) | ℹ️ **DEFERRABLE** | Try backends in order: DXMT → D3DMetal → DXVK → MoltenVK/Vulkan. |

### 3.2 Dependency Graph

```mermaid
graph TD
    M0[inventory] --> M1[real failure ⭐]
    M1 -->|kill gate: categorical force-quit → STOP| M2[free spoofs]
    M1 -->|proceed| M3[latin bisect]
    M3 -->|produces: minimal patch set| M4[pipeline proof]
    M4 -->|gate: build/swap/sign works| M6[port patches ⭐]
    M6 -->|gate: launches past 1-frame crash| M7[graphics/timing]
    style M1 fill:#ffeb84,stroke:#333,stroke-width:2px
    style M6 fill:#ffeb84,stroke:#333,stroke-width:2px
```

### 3.3 What to Hand the Next Session

- This roadmap + [02](02-dwproton-ace-patches.md) (the patches) + [08](08-risks-unknowns-open-questions.md) (the risks)
- The **milestone-0 inventory** and **milestone-1 failure log** — without these two artifacts, the next session is guessing.

---

## 4. Open Questions (Must Be Answered Before / During Implementation)

| # | Question | Relevance | Current Evidence |
|---|----------|-----------|-----------------|
| **1** | Exact `dwproton-patches` area — verbatim diffs, current-tree paths, Wine base version | 🔴 **CRITICAL** | Captured in [02](02-dwproton-ace-patches.md) |
| **2** | Wine base version: dw-proton vs. CrossOver `winecx` | 🔴 **CRITICAL** | Determines rebase difficulty; without both, can't tell if patches apply cleanly |
| **3** | Exact Endfield failure signature on macOS/CrossOver | 🔴 **CRITICAL** | Never captured (milestone 1); the Stage 1 protector loop |
| **4** | Execution model: x86_64 under Rosetta (int3 hack compiles) or native arm64 | 🟠 **HIGH** | Int3 gate matches both `Endfield.exe` and `EM-Win64-Shipping.exe`; native arm64 would lose the hack |
| **5** | Is CrossOver's patched clang/LLVM still obtainable | 🟠 **HIGH** | Risk 3 in [08]; issue #51 (cx-llvm unavailable); may need to compile bundled clang/LLVM from tarball |
| **6** | Which environment checks ACE actually runs on macOS | 🟡 **MEDIUM** | No primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\\Software\\Wine` / `wine_get_*` are read by Endfield's ACE |
| **7** | End-to-end code-signing on Sequoia/Tahoe for swapped-Wine CrossOver | 🟡 **MEDIUM** | Untested; verified recipe exists for CrossOver 26.3 / macOS 27.0 |
| **8** | QPC busy-wait × MSync × Rosetta timing interaction | 🟡 **MEDIUM** | Unknown; risk 4 in [08] |
| **9** | WineHQ bug 59411 full text/call stack | 🟡 **MEDIUM** | Only title obtained (dated 2026-02-26, after late-Jan patch work) |
| **10** | Whether a full Wine-tree swap preserves `/lib64/apple_gpt` D3DMetal integration | 🟡 **MEDIUM** | Unverified; may need to swap Wine but keep apple_gpt payload |

---

## 5. Decision Framework (Go / No-Go)

Run the cheap experiments in **order**; each is a gate:

1. **Observe the real failure** on stock CrossOver (WINEDEBUG logs). → Tells you whether the blocker is a missing function (fixable) or a categorical ACE force-quit (likely fatal).
2. **Free user-space spoofs** (winecfg → Windows 10/11; `HideWineExports`) with no rebuild. → Isolates "environment detection" from "kernel-API surface."
3. **Linux baseline + patch bisect** (prebuilt dw-proton on x86_64 Linux). → Confirms the minimal load-bearing patch set to port, with zero macOS compilation.
4. **Toolchain proof** (build *unmodified* `win32on64` Wine, swap into CrossOver, re-sign, launch a trivial app). → Validates the whole build/swap/sign/load pipeline before adding patch risk.
5. **Port the minimal patch subset**, rebuild, swap, retest Endfield. → First real integration milestone.
6. **Graphics + timing tuning** — only after it launches.

**Kill criteria:** If step 1 shows ACE force-quitting categorically with no fixable abort, or step 3 shows the fix depends on the `#ifdef __x86_64__` int3 hack *and* your only viable CrossOver base is native-arm64, the project is likely a dead end and further effort isn't warranted.

---

## 6. Honest Assessment

**Theoretically possible but not yet proven viable.** Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

**Best case:** The int3 spoof just works and Stage 1 collapses. The project then proceeds through the remaining milestones toward a fully playable Endfield on macOS.

**Worst case:** It isolates a genuine, unfixed Wine-on-macOS VMPro