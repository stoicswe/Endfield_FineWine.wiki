# Risks & Roadmap

> **Project History Section** — This page consolidates the project's risk register, open questions, and the implementation roadmap that guided the development of Endfield_FineWine. It serves as both a historical record of how the project was de-risked and a reference for future maintenance and upstreaming efforts.

---

## Table of Contents

- [Risk Register](#risk-register)
- [Contradictions Between Sources](#contradictions-between-sources)
- [Open Questions](#open-questions)
- [Implementation Roadmap](#implementation-roadmap)
- [Milestone Status](#milestone-status)
- [Mitigation Strategies](#mitigation-strategies)
- [Upstreaming Opportunities](#upstreaming-opportunities)
- [Related Documentation](#related-documentation)

---

## Risk Register

The following risks were identified during the research phase and ranked by their potential to block the project. Several have been **resolved** or **downgraded** based on empirical evidence gathered during implementation.

| Rank | Risk | Status | Details |
|------|------|--------|---------|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** | ✅ **Downgraded** (Milestone 1) | The live build might hard-require kernel-driver telemetry or fingerprint Rosetta (`VirtualApple` CPUID, missing AVX-512, timing) and refuse to tolerate it. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame. **Milestone 1 evidence ([10-milestone-1-results.md](../project-information/10-milestone-1-results.md)) downgraded this**: the actual failure on M3/CrossOver 26/27 is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** — a user-space-fixable class, not a kernel wall. |
| **2** | **Linux fixes don't port to CrossOver's Wine** | ⚠️ **Partially Mitigated** | The int3 hack is `#ifdef __x86_64__` (only compiles in x86_64 Wine). The em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver. **Mitigant**: the DIY FOSS build ([04-building-crossover-wine.md](../project-information/04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack compiles. Risk is future-facing (native arm64) and rebase-conflict-facing. |
| **3** | **Build toolchain unavailability** | ✅ **Resolved** (Milestone 4) | `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1. **Resolved**: 64-bit-only build uses standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping `cx-llvm` entirely. |
| **4** | **Rosetta 2 timing / sync mismatch** | 🔍 **Under Investigation** | ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with kernel functions present. |
| **5** | **macOS code-signing / hardened runtime / library validation blocks swapped binaries** | ✅ **Resolved** (Milestone 4) | Surmountable but unproven end-to-end for a custom-Wine-swapped CrossOver. **Resolved**: Verified re-sealing recipe (outer bundle ad-hoc, preserve nested signatures) works on macOS 27.0 / M4. |
| **6** | **Graphics (downstream of launch)** | 📋 **Deferred** | Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*. |

---

## Contradictions Between Sources

These contradictions were identified during research and resolved through primary-source verification. **Do not rely on outdated claims.**

| # | Contradiction | Resolution |
|---|---------------|------------|
| **1** | **How (or whether) dw-proton hides Wine from ACE** | **RESOLVED** ([02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)): dw-proton's *only* detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland` from ACE), which was **real historically but has been removed**, and is **macOS-irrelevant** (targets `winex11.drv`, not `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine's fingerprints; export/OS spoofing ([07-rosetta-and-windows-spoofing.md](../project-information/07-rosetta-and-windows-spoofing.md)) is a *try-it* lever for macOS, **not a known requirement**. |
| **2** | **Is `ntoskrnl.exe` actually the Endfield blocker?** | **RESOLVED** (Milestone 1): The only documented Endfield abort on stock Proton (GE #433) was `msimg32.dll.AlphaBlend`, not an `ntoskrnl` function. Milestone 1 capture showed **no `ntoskrnl` unimplemented-function abort at all** — the failure is a protector exception loop *before* ACE loads. |
| **3** | **"D3DMetal is the only D3D12 path"** | **REFUTED** by verifier: `vkd3d 1.18` (bundled in CrossOver 26) also does D3D12→Vulkan→MoltenVK→Metal. D3DMetal is only the backend that does D3D12 **directly** to Metal. |
| **4** | **"ACE tolerates Wine via a Steam Deck hardware allowlist"** | **UNVERIFIABLE** — no primary source supports this; AreWeAntiCheatYet #1905 only says Endfield "launches with latest Proton-DW." **Do not build strategy around this claim.** |
| **5** | **Architectural direction conflict** | **ACKNOWLEDGED**: The working fix needs an **x86_64** Wine (int3 `#ifdef __x86_64__`), yet CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term — pin to an x86_64 CrossOver base for now. |
| **6** | **Patch layout drift — bigger than numbering** | **RESOLVED**: dw-proton **deleted the `patches/wine/` folder entirely** (between releases `11.0-1` and `11.0-2`) and moved Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). Older paths/hashes are stale. The implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`. |

---

## Open Questions

These questions must be answered before or during future maintenance/upstreaming work.

### Critical (Blockers for Upstreaming)

| Question | Context | Priority |
|----------|---------|----------|
| **Wine base version: dw-proton vs. CrossOver `winecx`** | Without both, you can't tell whether patches apply cleanly, need rebasing, or collide with the `win32on64` patchset. | 🔴 High |
| **Which environment checks ACE actually runs on macOS** | No primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux. | 🔴 High |
| **End-to-end code-signing on Sequoia/Tahoe for swapped-Wine CrossOver** | Verified for current build but needs re-validation on each macOS major release. | 🟡 Medium |
| **QPC busy-wait × MSync × Rosetta timing interaction** | Unknown if timing divergence causes intermittent ACE trips during extended play. | 🟡 Medium |

### Important (Maintenance & Compatibility)

| Question | Context | Priority |
|----------|---------|----------|
| **Exact Endfield failure signature on macOS/CrossOver for each game update** | Game updates can change ACE behavior (see [14-ace-core-regression.md](../project-information/14-ace-core-regression.md)). | 🟡 Medium |
| **Does CrossOver's patched clang/LLVM remain obtainable for current versions?** | Needed if 32-bit support is ever required again. | 🟢 Low |
| **Execution model: x86_64 under Rosetta vs. native arm64** | The int3 gate matches both `Endfield.exe` and `EM-Win64-Shipping.exe`. A native arm64 build would lose the int3 spoof entirely. | 🟡 Medium |
| **WineHQ bug 59411 full text/call stack** | Unrecovered (Anubis anti-bot wall); only title obtained, dated 2026-02-26. | 🟢 Low |

### Research (Future Investigation)

| Question | Context | Priority |
|----------|---------|----------|
| **Can the Rosetta signal fixes be upstreamed to Wine/CrossOver?** | Both fixes are general CrossOver-on-Apple-Silicon bugs (affect any VMProtect/TenProtect/kernel-anti-cheat title). | 🟡 Medium |
| **Is there a native arm64 path for the int3 dispatcher spoof?** | Would require `brk #0`-style ARM equivalent written from scratch. | 🟢 Low |
| **Can DXMT's NGX resource-parameter fix be upstreamed?** | Needed for DLSS under DXMT; currently blocked on [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). | 🟡 Medium |

---

## Implementation Roadmap

> ⚠️ **Historical Document** — This was the plan of record during the research phase. Milestones 0–1 are **done** ([10-milestone-1-results.md](../project-information/10-milestone-1-results.md)) and the two-stage plan has been **completed** — see [13-working-solution.md](../project-information/13-working-solution.md). Kept as the record of how the project was de-risked.

### Dependency Graph

```mermaid
graph TD
    M0[M0: Environment Inventory] --> M1[M1: Capture Real Failure ⭐]
    M1 -->|Kill Gate: Categorical Force-Quit| STOP[STOP PROJECT]
    M1 --> M2[M2: Free User-Space Spoofs]
    M1 --> M3[M3: Linux Baseline + Patch Bisect]
    M2 --> M4[M4: Toolchain + Swap + Sign Pipeline Proof]
    M3 --> M4
    M4 -->|Gate: Build/Swap/Sign Works| M6[M6: Port Minimal Patch Subset ⭐]
    M6 -->|Gate: Launches Past 1-Frame Crash| M7[M7: Graphics + Timing Tuning]
    M7 --> PLAYABLE[Playable]
```python

### Milestone Details

#### Milestone 0 — Environment Inventory (30 min, no risk) ✅ **DONE**

Establish exactly what you're working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (decides whether int3 __x86_64__ hack is relevant)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

**Recorded**: CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version.

#### Milestone 1 — Capture the REAL Failure Signature ⭐ (Cheapest, Most Decisive) ✅ **DONE**

**Result**: See [10-milestone-1-results.md](../project-information/10-milestone-1-results.md). The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall.

**Procedure** (use `scripts/01-capture-failure.sh`):
```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# Also watch the macOS side:

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

**Decision Gates**:
- `unimplemented function ntoskrnl.exe.<X>, aborting` → **Fixable**; `<X>` names load-bearing patch family ([02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)).
- `unimplemented function msimg32.dll.AlphaBlend` → Note; may be co-occurring ([01-ace-anticheat-and-endfield.md](../project-information/01-ace-anticheat-and-endfield.md)).
- ACE **force-quits with no unimplemented-function abort** → **Likely categorical** (Risk #1 kill signal).

#### Milestone 1b — Launcher Path Validation ✅ **DONE**

Run through `GRYPHLINK/Launcher.exe`, let it start the game (needs GUI click), capture with `CX_LOG`. Confirmed: **identical `EndfieldBase.dll` loop** — same execute-fault at constant `0x6CD268` → collided unwind → stack overflow — retried 4×. Launcher itself runs fine; only game child crashes.

#### Milestone 2 — Free User-Space Spoofs (No Rebuild) 📋 **Deferred**

Isolate "environment detection" from "kernel-API surface" for free ([07-rosetta-and-windows-spoofing.md](../project-information/07-rosetta-and-windows-spoofing.md)).

```bash

# Set Windows 10/11 for the bottle

<CrossOver winecfg>
