# Risks and Roadmap — Endfield_FineWine Wiki

## Page: Project History > Risks and Roadmap

*This page documents the risk analysis, implementation roadmap, and current status of the Endfield_FineWine project. It serves as the central reference for understanding the project's de-risking journey, from initial problem identification through to the working solution.*

---

## 📋 Document Conventions

- **Confidence levels** are tagged inline as `[confidence: high/medium/low]` on claims where they matter.
- **⚠️ VERIFIER CAUTION** marks places where adversarial fact-checking downgraded, corrected, or refuted original findings.
- **macOS-specific unknowns** are called out explicitly, as nearly all primary evidence is from Linux/Proton.
- Docs numbered `00`–`09` were written during the research/planning phase; `10`–`14` track implementation results.

---

## 🛡️ Risk Analysis

### Primary Risks (Ranked by Likelihood to Block Progress)

| # | Risk | Status | Notes |
|---|------|--------|-------|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** | ⬇️ **Downgraded** | Milestone 1 evidence shows the actual failure is a protector exception-dispatch loop *before* ACE loads, not a categorical ACE force-quit. However, the faithful launcher path (1b) remains untested. |
| **2** | **Linux fixes don't port to CrossOver's Wine** | ⬇️ **Mitigated** | The DIY FOSS build produces an x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` int3 hack compiles. Risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton). |
| **3** | **Build-toolchain unavailability** | ✅ **Resolved** | Roadmap milestone 4 validated the build/swap/sign pipeline with an unmodified Wine. |
| **4** | **Rosetta 2 timing/sync mismatch** | ⚠️ **Ongoing** | ACE is timing-sensitive; QPC busy-wait + MSync validated only on Linux x86_64. Under Rosetta 2 translation, timing may diverge. |
| **5** | **macOS code-signing/hardened runtime blocks swapped Wine** | ✅ **Resolved** | Verified recipe: ad-hoc re-sign of outer bundle + `xattr -drs com.apple.quarantine` works for CrossOver 26.3/macOS 27.0/M4. |
| **6** | **Graphics (lowest — downstream of "launch")** | ⬇️ **Not a launch blocker** | Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Does not threaten the stated goal of making it *launch*. |

### Contradictions Between Sources (Resolve Before Relying on Either Side)

1. **How (or whether) dw-proton hides Wine from ACE** — **RESOLVED**: dw-proton's only detection-evasion patch was a wintrust signature-check bypass (hiding `winex11`/`winewayland` from ACE), which was **real historically but has been removed**, and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. Conclusion: on Linux, ACE tolerates Wine's fingerprints; export/OS spoofing is a *try-it* lever for macOS (milestone 2), **not a known requirement**.

2. **Is `ntoskrnl.exe` actually the Endfield blocker?** — **RESOLVED BY MILESTONE 1**: The actual failure captured on M3/CrossOver 26/27 is **not** a missing `ntoskrnl` function and **not** a categorical force-quit — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads.

3. **"D3DMetal is the only D3D12 path"** — **REFUTED**: `vkd3d 1.18` also does D3D12→Vulkan→MoltenVK. And Endfield defaults to Vulkan anyway, so forcing DX11/DX12 may be unnecessary.

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** — **UNVERIFIABLE**: do not rely on it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

5. **Architectural direction conflict** — **CONFIRMED TREND**: The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. Pin to an x86_64 CrossOver base for now.

6. **Patch layout drift — bigger than numbering** — **RESOLVED**: dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are stale. Use [02](02-dwproton-ace-patches.md)'s current-tree inventory.

### Open Questions (Must Be Answered Before/During Implementation)

- **The `dwproton-patches` area** is the most implementation-critical and is captured in [02](02-dwproton-ace-patches.md) — verbatim diffs, current-tree paths, and the Wine base version of the 4 patches in `b816be489`.
- **Wine base version: dw-proton vs. CrossOver `winecx`**. Without both, you can't tell whether the patches apply cleanly, need rebasing, or collide with the `win32on64` patchset.
- **The exact Endfield failure signature on macOS/CrossOver** — never captured (milestone 1).
- **Execution model**: does the ACE-relevant game process run as x86_64 (under Rosetta, int3 hack compiles) or would a native arm64 build be used (hack won't compile)?
- **Is CrossOver's patched clang/LLVM still obtainable** for current versions? (milestone 4 / risk 3)
- **Which environment checks ACE actually runs on macOS** — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\\Software\\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux.
- **End-to-end code-signing** on Sequoia/Tahoe for a swapped-Wine CrossOver — untested (milestone 4).
- **QPC busy-wait × MSync × Rosetta timing** interaction — unknown (milestone 7).
- **WineHQ bug 59411** full text/call stack — unrecovered (Anubis anti-bot wall); only the title was obtained, dated 2026-02-26.

---

## 🛤️ Implementation Roadmap

### Current Status (2026-09-23): ✅ **Working**

Verified on an Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), on M3 / macOS 26.5, and on a base M4 with 16 GB (playable, memory-limited — see [14](14-performance-on-16gb-macs.md)).

### Milestone Structure (for reference; milestones 0–1 and 1b are done)

```mermaid
graph TD
    M0[Milestone 0 — Environment inventory] --> M1[Milestone 1 — Capture real failure ⭐]
    M1 --> M2[Milestone 2 — Free user-space spoofs]
    M1 --> M3[Milestone 3 — Linux baseline + patch bisect]
    M3 --> M4[Milestone 4 — Toolchain + swap + sign pipeline proof]
    M4 --> M6[Milestone 6 — Port minimal patch subset ⭐]
    M6 --> M7[Milestone 7 — Graphics + timing tuning]
```

### Milestone Summaries

| Milestone | Goal | Status | Key Output |
|-----------|------|--------|------------|
| **0** | Environment inventory (30 min, no risk) | ✅ DONE | CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version |
| **1** | Capture the REAL failure signature ⭐ | ✅ DONE | Failure is a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll` (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads |
| **1b** | Run the faithful launcher path | ⚠️ Pending | Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? |
| **2** | Free user-space spoofs (no rebuild) | ⚠️ Pending | Isolate "environment detection" from "kernel-API surface" for free |
| **3** | Linux baseline + patch bisect | ⚠️ Pending | Prove the fix on the platform where it's known to work; find the minimal load-bearing patch subset to port |
| **4** | Toolchain + swap + sign pipeline proof | ⚠️ Pending | Validate the entire build → swap → sign → load pipeline with an unmodified Wine |
| **6** | Port minimal patch subset ⭐ | ⚠️ Pending | Apply the minimal load-bearing subset from milestone 3 onto the CrossOver Wine tree |
| **7** | Graphics + timing tuning | ⚠️ Pending | Try backends in order of likely fit: DXMT → D3DMetal → DXVK → MoltenVK/Vulkan |

### Dependency Graph

```mermaid
graph LR
    M0[inventory] --> M1[real failure ⭐]
    M1 -->|kill gate: categorical force-quit→STOP| M2[free spoofs]
    M1 -->|narrow: env-detection vs kernel-API| M3[latin bisect]
    M3 --> M4[pipeline proof]
    M4 --> M6[port patches ⭐]
    M6 --> M7[graphics/timing]
```

### What to Hand the Next Session

- This roadmap + [02](02-dwproton-ace-patches.md) (the patches) + [08](08-risks-unknowns-open-questions.md) (the risks).
- The **milestone-0 inventory** and **milestone-1 failure log** — without those two artifacts, the next session is guessing.

---

## 📚 Related Documentation

### Core Project Docs (Project History Section)

| Doc | Section | Covers |
|-----|---------|--------|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | Pre-work summary | The blocker, the Linux fix, the macOS obstacles, the go/no-go framework ⚠️ Superseded |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risks | Risk ranking, contradictions between sources, open questions |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Roadmap | Ordered, de-risking milestone plan with concrete commands |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Results | The actual failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Comparison | Linux failure vs. macOS failure: log-sample comparison |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 | The `EndfieldBase.dll` `0x6CD268` protector fault (solved) |
| [13-working-solution.md](13-working-solution.md) | Working solution | ✅ Start here. The two Rosetta fixes, the full patch set, the deploy, and lessons learned |

### User Guides (Quick Start Section)

| Doc | What It Covers |
|-----|----------------|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying it into CrossOver, creating the bottle, running it, debug logging |
| [graphics-performance.md](graphics-performance.md) | DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well |

### Subsystem Research

| Doc | What It Covers |
|-----|----------------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, the arm64 transition, bundle layout |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |

### Reference

- [references.md](references.md) — consolidated, deduplicated source list
- [patches/](../patches/README.md) — the Wine patch inventory + licensing (LGPL, dw-proton provenance)
- [scripts/](../scripts/README.md) — the build/swap/bottle/launch/capture scripts
- [patcher-app/](../patcher-app