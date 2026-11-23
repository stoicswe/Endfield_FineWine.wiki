# Risks & Roadmap — Project History

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon
> **Status:** ✅ Working (game launches, passes ACE, reaches login screen)
> **Last updated:** 2026-11-23
>
> This page consolidates the project's risk register, open questions, and roadmap into a single authoritative reference. It spans the research phase, the working solution, and the forward path.

---

## Table of Contents

1. [Current Status](#current-status)
2. [Risk Register](#risk-register)
3. [Open Questions](#open-questions)
4. [Completed Milestones](#completed-milestones)
5. [The Roadmap](#the-roadmap)
6. [Decision Framework](#decision-framework)
7. [Related Documentation](#related-documentation)

---

## Current Status

**What works today:** Arknights: Endfield launches on Apple Silicon macOS under a custom-patched CrossOver Wine build. The game passes the VMProtect/TenProtect protector, the ACE anti-cheat, and renders through Apple's D3DMetal to the login screen.

| Component | State | Notes |
|---|---|---|
| VMProtect/TenProtect protector | ✅ Passed | Fixed by the `0F 1F` NOP-skip in `signal_x86_64.c` |
| ACE anti-cheat (user-mode) | ✅ Passed | `ACE-Base64.dll`, `ACE-Service64.exe` load correctly |
| ACE kernel driver (`ACE-BASE.sys`) | ✅ Loads | Registers `\Device\ACE-BASE`; the `mov cr3` privileged-instruction fix handles the anti-VM probe |
| Unity engine | ✅ Loads | `unityplayer.dll`, `GameAssembly.dll` initialize |
| Graphics (D3DMetal) | ✅ Renders | Login screen visible; DX11 via D3DMetal is the tested path |
| ACE-CORE driver regression | ⚠️ Partial | `KeBugCheckEx 0x65636154` ("Tace") fires from a background watchdog; gameplay is unaffected because the user-mode ACE path runs in its own process |
| Gryphline launcher (QtWebEngine) | ⚠️ Workaround exists | The GUI Start path crashes; use the direct `wine --cx-app` launch path instead |
| Gameplay beyond login | ❌ Untested | The game reaches the login screen but has not been played in a verified session |

**Reference machine:** Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3.0 with FineWine-patched modules.

---

## Risk Register

Risks are ranked by likelihood of impacting the project, from most to least critical.

### R1 — ACE runs a macOS check no user-space Wine patch can satisfy

**Severity:** Existential (downgraded from critical)
**Status:** ⚠️ Monitored

The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not** tolerate it.

**Evidence:**
- Milestone 1 captured the actual macOS failure: it was **not** a categorical force-quit and **not** a missing-function abort. It was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loaded. That is a **user-space-fixable class**, on the dw-proton path.
- The existential risk is not eliminated (the faithful launcher path + later ACE stages are untested), but the first decisive observation points to "fixable protector-compat" rather than "kernel wall."

**Mitigation:** Continue testing; the `0F 1F` NOP-skip and privileged-instruction fixes have already cleared the protector and the ACE driver check.

---

### R2 — The Linux fixes don't port to CrossOver's Wine

**Severity:** High
**Status:** ✅ Resolved for the current build

The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork.

**Resolution:** The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. The patches have been successfully rebased onto CrossOver 26.3 / Wine 11.0 and verified to apply cleanly.

**Future risk:** CrossOver is moving toward **native arm64** (dropping Rosetta ahead of ~macOS 28). A native arm64 build would not contain the int3 spoof. This is a long-term concern, not an immediate blocker.

---

### R3 — Build-toolchain unavailability

**Severity:** High
**Status:** ✅ Resolved

`win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle is reported unavailable, and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1.

**Resolution:** Arknights: Endfield is **64-bit only**. A 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler required. This sidesteps the `cx-llvm` blocker entirely.

---

### R4 — Rosetta 2 timing / sync mismatch

**Severity:** Medium
**Status:** ⚠️ Monitored

ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present.

**Observations:** The game reaches the login screen, which suggests timing is adequate for the ACE init path. However, longer play sessions have not been verified.

---

### R5 — macOS code-signing / hardened runtime / library validation

**Severity:** Medium
**Status:** ✅ Resolved

Swapped or re-signed Wine binaries could be blocked by library validation on current macOS.

**Resolution:** The swap script (`swap-into-crossover.sh`) re-seals the outer bundle with an ad-hoc signature after swapping modules. The `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`. Verified on macOS 27.0 with CrossOver 26.3.0.

---

### R6 — Graphics (lowest priority)

**Severity:** Low
**Status:** ✅ Operational

Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable — but this does **not** threaten the stated goal of making it *launch*.

**Current state:** DX11 via D3DMetal renders to the login screen. DXMT is available as an alternative backend with better memory characteristics (~50% RAM reduction).

---

### R7 — The Gryphline launcher's QtWebEngine renderer crash

**Severity:** Medium (blocking the "supported" launcher path)
**Status:** ⚠️ Unresolved, workaround exists

The launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes with `0xe0000008` (OOM) under Wine. Instrumented Wine syscalls show **no failing call** — so there is no targeted Wine patch to write.

**Workaround:** Start `Launcher.exe` through the direct `wine --cx-app` path instead of the GUI's Start button. This is documented in [installation.md §5](installation.md#5-run-the-game).

---

### R8 — ACE-CORE driver regression ("Tace" bug check)

**Severity:** Low (cosmetic for gameplay)
**Status:** ⚠️ Partially understood

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that raises `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread ~1 s after init. The Service Control Manager reports both services `STOPPED` (exit 1067 = `ERROR_PROCESS_ABORTED`).

**Why gameplay is unaffected:** Wine's `KeBugCheckEx` does not halt anything — it logs and `ExitProcess()`es the host. The two CORE drivers live in `winedevice.exe` service hosts. The game (`Endfield.exe`) and the user-mode ACE path run in their **own** processes and have already connected.

**Investigation status:** Every Wine-deliverable kernel callback family has been exhausted (process/thread create notify, Ob callbacks in-process and cross-process, device IRP, load-image notify). None signals the watchdog events. The trigger is an internal, VMProtect-virtualized timing/consistency watchdog that cannot be satisfied by delivering kernel events to it.

---

## Open Questions

These are questions that must be answered (or are actively being investigated) to further the project.

### Q1 — Does ACE need its drivers on ARM at all?

**Context:** On CrossOver ARM (native arm64, no Rosetta), `ACE-Service64` runs for ~60 ms and never creates the `ACE-CORE` services. The game still logged in and played in testing with no ACE message, but longer sessions are untested.

**Status:** Open. Whether the servers notice the absence of the kernel component over a longer session is unknown.

---

### Q2 — Can the Gryphline launcher be made to work without the direct-launch workaround?

**Context:** The launcher's QtWebEngine renderer crashes with `0xe0000008` (Chromium's OOM code). Instrumentation shows no Wine syscall failures, so there is no targeted patch to write.

**Hypotheses to test:**
- Whether Chromium's OOM is genuinely a failed allocation or a **limit/accounting** read from Wine (e.g. `NtQuerySystemInformation` classes, `GetProcessMitigationPolicy`)
- Whether a **working GPU path** for Chromium under Wine (so it does not software-raster tiles) would hide the bug
- Whether this is specific to the **x86_64-under-Rosetta** build (a native arm64 Wine might behave differently)

---

### Q3 — What does the "Tace" watchdog actually wait for?

**Context:** The `ACE-CORE*.sys` drivers create two auto-reset events (`BBD0`/`BC10`) in `DriverEntry` and a worker thread waits on them with a 1 s timeout. No `KeSetEvent` is ever issued for them.

**Exhausted mechanisms:**
| Mechanism | Delivered? | Signals `BBD0`/`BC10`? |
|---|---|---|
| Process/thread create notify | ✅ | ❌ |
| `ObRegisterCallbacks` in-process | ✅ | ❌ |
| `ObRegisterCallbacks` cross-process | ✅ (~18k) | ❌ |
| Control device IRP (CREATE + IOCTLs) | ✅ | ❌ |
| User-mode load-image notify + replay | ✅ (~2,960) | ❌ |
| `KeSetTimer`/DPC, `ExNotifyCallback` | ACE never calls them | ❌ |

**Remaining candidate:** A cross-process Ob notification that needs wineserver-level routing (analogous to the `get_kernel_obj_list` work). This is a **negative-leaning** lead.

---

### Q4 — Which ACE checks are actually read on macOS?

**Context:** No primary RE confirms whether `VirtualApple` / AVX-512 / `Z:` / `HKCU\Software\Wine` / `wine_get_*` are read by Endfield's ACE. All Wine-hiding is inferred from Linux.

**Status:** Unresolved. The dw-proton project does **not** hide Wine exports for Endfield — on Linux, ACE tolerates Wine's telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try*, not a known requirement.

---

### Q5 — What is the minimal load-bearing patch set?

**Context:** The dw-proton fix commit `b816be489` was described as "4 misc patches imported from upstream wine." The actual count is:
1. The int3-stub `KiUser*Dispatcher` spoof
2. The int3 gate (`needs_int3_hack()`)
3. The `NtDelayExecution` QPC patch
4. The wintrust signature-check bypass (since **removed** from the tree, and macOS-irrelevant)

**Status:** The minimal set for macOS has been determined empirically — the current working build applies the int3 spoof, the QPC patch, and the em-backports. The wintrust bypass is not needed.

---

## Completed Milestones

### Milestone 0 — Environment Inventory ✅

Established exactly what was being worked with before touching anything.

**Artifacts:**
- CrossOver version: 26.3.0 (release) and 27.0 Preview
- Wine arch: **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**
- macOS: 26.5.2 (arm64) on Apple M3; later tested on M4 Pro / macOS 27.0
- Confirmed the config where the dw-proton `#ifdef __x86_64__` int3 hack compiles

---

### Milestone 1 — Capture the Real Failure Signature ✅

**Result:** The blocker is a **protector (anti-tamper) exception-handling loop**, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function. This is a **user-space-fixable class** of problem.

**What actually happens:**
1. `Endfield.exe` and `EndfieldBase.dll` load fine. No ACE module ever loads — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") runs heavy anti-debug probing via `NtQueryInformationProcess`.
3. Execution jumps to an invalid address `0x6CD268` and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute/DEP fault).
4. The protector's SEH handler re-enters itself repeatedly — `unwind_exception_handler detected collided unwind` ×273.
5. This loops until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process relaunches (anti-tamper watchdog / re-exec behavior).

**Key finding:** This is the **same family** as the Linux one, and **user-space-addressable**. Risk #1 (categorical ACE force-quit) is **downgraded**.

---

### Milestone 1b — Launcher Path Confirmed ✅

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — and retried 4 times. The launcher itself runs fine; only the game child crashes. Still no ACE module and no `ntoskrnl` unimplemented-function abort.

---

### Milestone 2 — The Working Solution ✅

**Two novel Rosetta 2 bug fixes discovered:**

1. **Rosetta faults on a plain NOP.** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them. Fixed by adding a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length and advances `RIP` past it.

2. **Rosetta mis-classifies a privileged instruction.** ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects; under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13. Fixed by calling `is_privileged_instr()` on the Rosetta path and delivering `EXCEPTION_PRIV_INSTRUCTION`.

**Complete patch set (8 files, ~394 lines):**
| File | Origin | Purpose |
|---|---|---|
| `