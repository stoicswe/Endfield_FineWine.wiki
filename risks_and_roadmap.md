# Risks and Roadmap

> **Project History section** — documents the risk assessment, open questions, and implementation roadmap that guided the Endfield_FineWine project from research through delivery. This is the record of how the project was de-risked and the decisions that shaped it.

---

## Risk Ranking

The following risks were identified during the research phase, ranked by their potential to halt or derail the project. Each is tagged with its current status.

### 1. ACE Runs a macOS Check No User-Space Patch Can Satisfy ✅ **DOWNGRADED**

**The existential risk.** The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

- ✅ **Milestone 1 evidence ([10-milestone-1-results.md](project-information/10-milestone-1-results.md)) downgrades this.** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads. That is a **user-space-fixable class**, on the dw-proton path. The existential risk isn't eliminated (the faithful launcher path + later ACE stages are untested — milestone 1b), but the first, decisive observation points to "fixable protector-compat" rather than "kernel wall."

### 2. The Linux Fixes Don't Port to CrossOver's Wine

The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver.

- ✅ **Mitigant:** the DIY FOSS build ([04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. So on today's x86_64 CrossOver base the arch guard is satisfied. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton).

### 3. Build-Toolchain Unavailability

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1 (⚠️ this specific claim is **UNVERIFIABLE** but plausible). If you cannot compile a modified CrossOver Wine at all, nothing ships.

- ✅ **Resolved by roadmap milestone 4.**

### 4. Rosetta 2 Timing / Sync Mismatch

ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

### 5. macOS Code-Signing / Hardened Runtime / Library Validation

Blocks the swapped or re-signed Wine binaries from loading on current macOS. Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver.

- ✅ **Resolved by roadmap milestone 4.**

### 6. Graphics (Lowest — Downstream of "Launch")

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.

---

## Contradictions Between Sources

Several contradictions were identified between sources and resolved during research. These are documented to prevent future implementers from chasing dead ends.

### 1. How (or Whether) dw-proton Hides Wine from ACE ✅ **RESOLVED**

The current-tree pass ([02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)) settled it: dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland` from ACE), which was **real historically but has been removed**, and is **macOS-irrelevant** anyway (it targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding.

- **Conclusion:** on Linux, ACE tolerates Wine's telltale exports, so dw-proton doesn't bother hiding them. Whether macOS/CrossOver needs the separate `Hide_Wine_Exports` lever ([07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md)) is an empirical question for milestone 2 — dw-proton is not evidence that it's required.

### 2. Is `ntoskrnl.exe` Actually the Endfield Blocker?

The `ace-internals` research frames the em-backports set as the fix; the `rosetta-spoofing` verifier notes the only documented Endfield abort (#433) is `msimg32.dll.AlphaBlend`, no ntoskrnl name. **The two areas disagree on what aborts first.**

- ✅ **Milestone 1 observation decides this.** The actual failure was the `EndfieldBase.dll` protector loop, not an ntoskrnl abort — confirming the blocker is earlier than the em-backports address.

### 3. "D3DMetal is the Only D3D12 Path" ✅ **REFUTED**

`vkd3d 1.18` also does D3D12→Vulkan→MoltenVK→Metal. D3DMetal is only the backend that does D3D12 **directly** to Metal.

### 4. "ACE Tolerates Wine via a Steam Deck Hardware Allowlist"

The allowlist claim is **UNVERIFIABLE** — no primary source supports it; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build a strategy around ACE tolerating Wine by design.**

### 5. Architectural Direction Conflict

The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now.

### 6. Patch Layout Drift

dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes (`0002-misc/0008-0011`, `0003-em-backports`, `c4dec62a…`) are all stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`.

- ✅ **Use [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)'s current-tree inventory.**

---

## Open Questions

These questions must be answered before or during implementation:

- **The `dwproton-patches` area is the most implementation-critical** and is (re)captured in [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) — verbatim diffs, current-tree paths, and the Wine base version of the 4 patches in `b816be489`.
- **Wine base version: dw-proton vs. CrossOver `winecx`.** Without both, you can't tell whether the patches apply cleanly, need rebasing, or collide with the `win32on64` patchset.
- **The exact Endfield failure signature on macOS/CrossOver** — never captured. (Milestone 1.)
- **Execution model:** does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won't compile)? The int3 gate matches both `Endfield.exe` and the 64-bit `EM-Win64-Shipping.exe`. (Milestone 2.)
- **Is CrossOver's patched clang/LLVM still obtainable** for current versions? (Milestone 4 / risk 3.)
- **Which environment checks ACE actually runs on macOS** — no primary RE confirms which checks fire.
- **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested. (Milestone 4.)
- **QPC busy-wait × MSync × Rosetta timing** interaction — unknown. (Milestone 7.)
- **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained, dated 2026-02-26 (after the late-Jan patch work, so possibly a newer build).

---

## The Honest Bottom Line

This is **theoretically possible but not yet proven viable.** Milestones 1–3 are cheap and decisive; do not compile anything until they've said "the blocker is a fixable missing-function abort, and the minimal patch set is X." If milestone 1 shows a categorical ACE force-quit, stop.

---

## Related Documentation

- [00-EXECUTIVE-SUMMARY.md](project-information/00-EXECUTIVE-SUMMARY.md) — The pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go framework. ⚠️ Superseded — e.g. it says Unreal Engine 5; the engine is **Unity IL2CPP**.
- [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) — The ordered, de-risking milestone plan with concrete commands (milestones 0–1 done; see 10/13 for the rest).
- [10-milestone-1-results.md](project-information/10-milestone-1-results.md) — The real failure signature captured on stock CrossOver (the stage-1 protector loop) — the observation everything else was gated on.
- [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) — The Linux-vs-macOS log comparison: why the dw-proton patches were necessary-but-not-sufficient, and the macOS-specific stage-1 fault.
- [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) — The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ solved.
- [13-working-solution.md](project-information/13-working-solution.md) — ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked.
- [14-ace-core-regression.md](project-information/14-ace-core-regression.md) — **Root cause found (Oct 2026).** The new `ACE-CORE*.sys` driver bugchecked (`0x65636157`) on the `DriverInit` return address not being a kernel address, and required a running `lsass.exe`. Analysis, prior art, and the **downstream fix to port** (mary-ext's `dwproton/0004` + `macos/0007`).
- [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) — ⚠️ **UNRESOLVED.** The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine (`0xe0000008`). Instrumented Wine syscalls show **no failing call** → not a targeted patch. Workaround: `scripts/launch-endfield.sh`.

---

## Navigation

- **← Previous:** [15 — The Gryphline launcher crash (QtWebEngine renderer) — investigated, unresolved](project-information/15-launcher-qtwebengine-crash.md)
- **Next →:** [references.md](project-information/references.md) — Consolidated, deduplicated source list.
- **↑ Up:** [Project History section index](project-information/README.md)

---

*Last updated: 2026-10-15*