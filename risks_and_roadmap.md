# Risks & Roadmap — Project History

> **Section:** Project History · **Status:** Active · **Last Updated:** 2026-09-23

This page consolidates the **risk register** and **implementation roadmap** that guided the Endfield_FineWine project from initial research through to a working build. It is the single source of truth for:

- What could have killed the project (and how each risk was mitigated or resolved)
- The ordered, de-risking plan of record (milestones 0–14)
- Current status of each milestone
- Open questions and future work

---

## Quick Status Summary

| Area | Status | Notes |
|---|---|---|
| **Overall Project** | ✅ **Working** | Endfield reaches the login screen and is playable on Apple Silicon |
| **Anti-Cheat (ACE)** | ✅ **Bypassed** | Via Rosetta signal fixes + dw-proton stage-2 patches |
| **Protector (Stage 1)** | ✅ **Solved** | Rosetta `0F 1F` NOP fault + privileged `mov cr3` classification |
| **Graphics** | ✅ **Working** | DirectX 11 → D3DMetal → Metal 3/4 |
| **Build Pipeline** | ✅ **Automated** | `scripts/build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh` |
| **Remaining Risks** | ⚠️ **Low / Tracked** | See [Open Risks](#open-risks) below |

---

## 1. The Risk Register

The following risks were ranked by likelihood of killing the project. Each entry shows the original assessment, the mitigation, and the current status.

### 1.1 Risk #1 — ACE runs a macOS check no user-space patch can satisfy

| | |
|---|---|
| **Original Severity** | 🔴 **Critical / Existential** |
| **Current Status** | 🟢 **Downgraded — Resolved** |
| **Evidence** | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |

**The concern:** ACE (Anti-Cheat Expert) ships a real Windows kernel driver (`ACE-BASE.sys`). Wine/CrossOver cannot load a real kernel driver, so any game that *hard-requires* the driver is a dead end. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver after a single launcher frame.

**How it was resolved:** Milestone 1 captured the **actual failure signature** on real hardware (Apple M3, CrossOver 26.3). The failure was **not** a categorical force-quit and **not** a missing-function abort — it was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), occurring *before* ACE even loads. That is a **user-space-fixable class**, squarely on the dw-proton path.

**Residual:** The faithful launcher path and later ACE stages are still being validated, but the decisive observation points to "fixable protector-compat" rather than "kernel wall."

---

### 1.2 Risk #2 — The Linux fixes don't port to CrossOver's Wine

| | |
|---|---|
| **Original Severity** | 🟠 **High** |
| **Current Status** | 🟢 **Mitigated** |
| **Evidence** | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md), [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |

**The concern:** The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the dw-proton patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable.

**How it was mitigated:** The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. The arch guard is satisfied on today's x86_64 CrossOver base.

**⚠️ Future-facing caveat:** CrossOver is moving to **native arm64** (dropping Rosetta ahead of ~macOS 28) and CrossOver 27 retires 32-bit bottles + Intel Macs. The platform trend undermines the compile path long-term. **Pin to an x86_64 CrossOver base (26.3) for now.**

---

### 1.3 Risk #3 — Build-toolchain unavailability

| | |
|---|---|
| **Original Severity** | 🟠 **High** |
| **Current Status** | 🟢 **Resolved** |
| **Evidence** | [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |

**The concern:** `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable (GabLeRoux issue #51), and LLVM/Clang sources may have been trimmed from CrossOver tarballs.

**How it was resolved:** **`win32on64` is not needed.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker entirely.

---

### 1.4 Risk #4 — Rosetta 2 timing / sync mismatch

| | |
|---|---|
| **Original Severity** | 🟡 **Medium** |
| **Current Status** | 🟡 **Tracked — No observed impact** |
| **Evidence** | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md), [13-working-solution.md](project-information/13-working-solution.md) |

**The concern:** ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

**Current state:** The game passes ACE and reaches the login screen on the reference M4 Pro build. No timing-related ACE aborts have been observed in production runs. This remains monitored as a potential regression vector with game updates.

---

### 1.5 Risk #5 — macOS code-signing / hardened runtime / library validation

| | |
|---|---|
| **Original Severity** | 🟡 **Medium** |
| **Current Status** | 🟢 **Resolved** |
| **Evidence** | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |

**The concern:** Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load.

**How it was resolved:** A **verified recipe (2026-09)** was established:

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

Key findings:
- **SIP does not protect `CrossOver.app`** — no `csrutil disable` needed.
- **Stripping the signature fails** once the copy carries a `com.apple.provenance` xattr (every binary inside gets SIGKILLed, exit 137).
- **Re-sealing only the outer bundle** (not `--deep`) preserves CodeWeavers' nested signatures and entitlements.
- Nested binaries keep CodeWeavers' Developer ID signatures; `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.

---

### 1.6 Risk #6 — Graphics (downstream of "launch")

| | |
|---|---|
| **Original Severity** | 🟢 **Low** |
| **Current Status** | 🟢 **Resolved** |
| **Evidence** | [graphics-performance.md](graphics-performance.md), [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |

**The concern:** Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable.

**How it was resolved:** DirectX 11 → D3DMetal renders correctly. Vulkan is experimental (requires MoltenVK 1.4.2+). GPTK4 is an optional advanced upgrade. This does not threaten the stated goal of making the game *launch* and render.

---

## 2. The Implementation Roadmap

The roadmap is an **ordered, de-risking plan**. Each milestone is a **gate**: it produces evidence that decides whether the next (more expensive) milestone is worth starting.

### 2.1 Milestone Status Overview

| Milestone | Name | Status | Evidence |
|---|---|---|---|
| **0** | Environment inventory | ✅ Done | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| **1** | Capture the real failure signature | ✅ Done | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| **1b** | Launcher path (faithful) | ✅ Done | [10-milestone-1-results.md](project-information/10-milestone-1-results.md) |
| **2** | Free user-space spoofs | ⏭️ Deferred | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| **3** | Linux baseline + patch bisect | ⏭️ Deferred | [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| **4** | Toolchain + swap + sign pipeline proof | ✅ Done | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| **5** | Integrate graphics payload | ✅ Done | [graphics-performance.md](graphics-performance.md) |
| **6** | Port the minimal patch subset | ✅ Done | [13-working-solution.md](project-information/13-working-solution.md) |
| **7** | Graphics + timing tuning | ✅ Done | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

---

### 2.2 Stage 1 — The Protector Fault (Critical Path)

**Status: ✅ SOLVED (2026-07-14)**

The macOS-specific blocker that had to be cracked before dw-proton (stage 2) mattered.

| Component | Finding | Resolution |
|---|---|---|
| **Root cause** | Rosetta 2 raises `EXC_BAD_INSTRUCTION` on multi-byte `0F 1F` NOPs (e.g. `nop ecx`) | Decode NOP length and skip it — zero side effects |
| **Secondary fault** | Rosetta mis-classifies privileged `mov reg, cr3` as invalid-opcode instead of `#GP` | Deliver `EXCEPTION_PRIV_INSTRUCTION` via `is_privileged_instr()` |
| **Manifestation** | `0x6CD268` execute-fault → collided unwind ×273 → stack overflow | Both fixes in `dlls/ntdll/unix/signal_x86_64.c` |
| **Result** | Protector runs, ACE fully loads | Parity with working Linux/dw-proton |

**Prior art discovered:** WineHQ Bug 45083 — a near-exact, documented-but-unfixed analog (VMProtect-3.x 64-bit app, MetaTrader 5) with the identical exception family. This confirms the fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and never solved publicly.

> **Why this matters generally:** This is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

### 2.3 Stage 2 — The dw-proton Port

**Status: ✅ DONE**

Applied to CrossOver 26.3's Wine 11.0. The complete patch set (8 files, ~394 lines):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 backported NT kernel functions |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patches:** [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton
