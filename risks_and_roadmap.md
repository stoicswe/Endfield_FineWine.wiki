# Risks & Roadmap — Project History

> **Section:** Project History · **Page:** `risks_and_roadmap`  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified on M4 Pro, M3, and base M4/16 GB)  
> **Related:** [installation.md](../installation.md) · [troubleshooting.md](../troubleshooting.md) · [13-working-solution.md](13-working-solution.md) · [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) · [09-implementation-roadmap.md](09-implementation-roadmap.md)

---

## Overview

This page consolidates the **risk register** and the **implementation roadmap** for the Endfield_FineWine project. It is intended for contributors, maintainers, and anyone evaluating whether to invest effort in porting, extending, or maintaining the compatibility patches that allow **Arknights: Endfield** to run on Apple Silicon macOS under a custom-patched CrossOver Wine.

The roadmap is organized as a series of **gated milestones**: each milestone produces evidence that decides whether the next (more expensive) milestone is worth starting. The risk section ranks existential threats, documents contradictions between primary sources, and lists open questions that must be answered before committing to major implementation work.

> [!NOTE]
> This page is historical in parts. Milestones 0–1 are complete, and the two-stage plan they forked into has been completed — see [13-working-solution.md](13-working-solution.md) for the observed outcome. The risk register below reflects the state of knowledge at each phase, with updates marking which risks were downgraded or resolved.

---

## Risk Assessment

### Risk Ranking (Most Likely to Kill Project First)

| Rank | Risk | Status | Notes |
|------|------|--------|-------|
| **1** | ACE runs a macOS check no user-space Wine patch can satisfy | **Downgraded** | Milestone 1 evidence showed the blocker is a user-space protector exception loop, not a categorical force-quit. Not eliminated — later ACE stages untested. |
| **2** | Linux fixes don't port to CrossOver's Wine | **Active** | The int3 hack is `#ifdef __x86_64__`; em-backports target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts and the arm64 transition are concerns. |
| **3** | Build-toolchain unavailability | **Resolved** | `cx-llvm` is gone from Homebrew taps, but Endfield is 64-bit only, so `win32on64`/custom clang is not needed. Standard toolchain suffices. |
| **4** | Rosetta 2 timing / sync mismatch | **Active** | ACE is timing-sensitive; QPC busy-wait `NtDelayExecution` and MSync were validated only on Linux x86_64. |
| **5** | macOS code-signing / hardened runtime / library validation | **Resolved** | Ad-hoc re-sealing of the outer bundle works; nested binaries keep CodeWeavers signatures. |
| **6** | Graphics (lowest) | **Downstream** | Endfield defaults to Vulkan/DX12; DX12 white-screens under CrossOver 26.3. Does not threaten the launch goal, only playability tuning. |

#### Risk 1 — ACE macOS-specific check (existential)

The live build may hard-require kernel-driver telemetry or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and refuse to tolerate it. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame.

> [!IMPORTANT]
> **Milestone 1 evidence ([docs/10](10-milestone-1-results.md)) downgrades this risk.** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it is an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. That is a **user-space-fixable class**, on the dw-proton path.

#### Risk 2 — Linux fixes don't port to CrossOver's Wine

The int3 dispatcher spoof is guarded by `#ifdef __x86_64__`, so it only compiles into an x86_64 Wine build. The em-backports and int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork.

> [!TIP]
> **Mitigant:** The DIY FOSS build ([04-building-crossover-wine.md](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack compiles. The risk is future-facing (native arm64 CrossOver) and rebase-conflict-facing (`winecx` vs Proton).

#### Risk 3 — Build-toolchain unavailability (resolved)

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1 (unverifiable but plausible).

> [!SUCCESS]
> **Resolution:** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, `EndfieldBase.dll` and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), no custom compiler.

#### Risk 4 — Rosetta 2 timing / sync mismatch

ACE is explicitly **timing-sensitive**. The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

#### Risk 5 — macOS code-signing / hardened runtime / library validation (resolved)

Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load.

> [!SUCCESS]
> **Resolution:** Re-sealing the outer bundle ad-hoc works. The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4):
> ```bash
> xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
> xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
> codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
> codesign --verify --deep --strict CrossOver_Endfield_Patch.app
> ```

#### Risk 6 — Graphics (lowest)

Even after ACE is satisfied, the game may be unplayable due to graphics backend issues. Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. This does **not** threaten the stated goal of making it *launch*.

---

### Contradictions Between Sources

The following contradictions were identified during research and either resolved or flagged for milestone validation:

| # | Contradiction | Resolution |
|---|---------------|------------|
| 1 | **How dw-proton hides Wine from ACE** | **RESOLVED.** dw-proton's only detection-evasion patch was a wintrust signature-check bypass (hiding `winex11`/`winewayland`), which was **removed** and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does no `wine_get_version`/registry hiding. Export/OS spoofing is a *try-it* lever, not a known requirement. |
| 2 | **Is `ntoskrnl.exe` actually the Endfield blocker?** | **Unresolved until Milestone 1.** `ace-internals` frames em-backports as the fix; the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, not ntoskrnl. |
| 3 | **"D3DMetal is the only D3D12 path"** | **REFUTED.** `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. Endfield defaults to Vulkan anyway. |
| 4 | **"ACE tolerates Wine via a Steam Deck hardware allowlist"** vs. CodeWeavers observing ACE force-quitting Endfield | The allowlist claim is **UNVERIFIABLE** — do not rely on it. |
| 5 | **Architectural direction conflict** | The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28). Pin to an x86_64 CrossOver base for now. |
| 6 | **Patch layout drift** | dw-proton **deleted the `patches/wine/` folder** (between releases `11.0-1` and `11.0-2`) and moved Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are stale. Use [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)'s current-tree inventory. |

---

### Open Questions

These must be answered before or during implementation:

- **Wine base version:** dw-proton vs. CrossOver `winecx`. Without both, you can't tell whether patches apply cleanly, need rebasing, or collide with the `win32on64` patchset.
- **The exact Endfield failure signature on macOS/CrossOver** — never captured independently. (Milestone 1.)
- **Execution model:** does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won't compile)?
- **Is CrossOver's patched clang/LLVM still obtainable** for current versions? (Milestone 4 / risk 3.)
- **Which environment checks ACE actually runs on macOS** — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE.
- **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested. (Milestone 4.)
- **QPC busy-wait × MSync × Rosetta timing** interaction — unknown. (Milestone 7.)
- **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained.

> [!WARNING]
> **The honest bottom line:** This is **theoretically possible but not yet proven viable.** Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

---

## Implementation Roadmap

> [!NOTE]
> **Historical document.** This was the plan of record during the research phase; milestones 0–1 are done ([10-milestone-1-results.md](10-milestone-1-results.md)) and the two-stage plan it forked into has been **completed** — see [13-working-solution.md](13-working-solution.md). Kept as the record of how the project was de-risked.

### Current Status (2026-07-14)

Milestones 0–1 (and 1b) are **done** ([docs/10](10-milestone-1-results.md), [docs/11](11-linux-vs-macos-comparison.md)). The failure is **two stages**, and the roadmap now reflects that:

- **STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, solved).** macOS-specific; fixed by the `0F 1F` NOP-skip in `patches/x64/stage1-macos/`. Investigation + experiments: [docs/12](12-stage1-protector-fault.md).
- **STAGE 2 — the dw-proton port (completed).** Milestones 3/6 apply the staged patches ([patches/x64/stage2-dwproton/](../patches/x64/stage2-dwproton/)).

**Immediate next actions (historical):** Milestone 4 (build + swap a vanilla 64-bit CrossOver Wine, prove parity) → then the stage-1 experiments in [docs/12](12-stage1-protector-fault.md). Milestones 2 (free spoof