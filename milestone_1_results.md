# Endfield_FineWine Wiki — Project History: Milestone 1 Results

## Page Summary

**Milestone 1** represents the critical observation point where the actual failure signature of Arknights: Endfield on stock CrossOver was captured and analyzed. This page documents the findings from 2026-07-14 that redirected the project's approach and established the two-stage model driving all subsequent work.

> **Status:** ✅ Complete (2026-07-14)  
> **Hardware:** Apple M3, macOS 26.5.2, CrossOver 26.3.0/27.0 Preview  
> **Wine Architecture:** x86_64 under Rosetta 2  
> **Bottle:** `Arknights Endfield` with Windows 11 Pro product name spoof

---

## 1. Overview & Key Findings

The blocker identified at milestone 1 is **not** a kernel-driver wall or missing `ntoskrnl` function — it is a **user-space-fixable exception-dispatch loop** in the game's VMProtect/TenProtect protector (`EndfieldBase.dll`).

### The Actual Failure Signature

| Component | Behavior |
|----------|----------|
| **Failure point** | `EndfieldBase.dll` (tpshell/VMProtect anti-tamper) |
| **Exception type** | `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute-fault) |
| **Faulting address** | Constant `0x6CD268` (unmapped on Wine) |
| **Loop mechanism** | SEH handler re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **Process outcome** | Thread dies from stack exhaustion → process relaunches (anti-tamper watchdog) |
| **ACE involvement** | **Never reached** — failure occurs before ACE loads |

> **Critical realization:** The dw-proton patches (int3 `KiUser*Dispatcher` spoof, ntoskrnl em-backports) target stages 2+, but milestone 1 showed the game **never reaches ACE initialization** on macOS/CrossOver. The protector loop is the decisive blocker.

### Two-Stage Model Established

```mermaid
flowchart TD
    STAGE1["STAGE 1 — Protector (tpshell / EndfieldBase.dll)"]
    STAGE2["STAGE 2 — ACE init (ace-base.sys + KiUser* dispatcher + timing)"]
    
    STAGE1 -->|Linux: PASSES| ACE["ACE loads normally"]
    STAGE1 -->|macOS: FAILS| STUCK["STUCK — exception loop"]
    STUCK -->|Never reached| STAGE2
```json

> **Milestone 1 conclusion:** The blocker is a **protector-compat issue** (user-space fixable), not a kernel-API surface. Risk #1 (categorical ACE force-quit) is downgraded; the project now focuses on stage-1 resolution before stage-2 patching.

---

## 2. Capture Methodology

### Working Log Capture on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that intercepts `WINEDEBUG` — a plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing. The working approach uses `CX_LOG` or `--debugmsg`:

```bash

# Method 1: Full log with CrossOver's default channels + requested channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "$TARGET" \
  > "$OUTDIR/wine.log" 2>&1

# Method 2: Lightweight stderr redirect (with CX_LOG set)

"$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "err+all" --wait-children --cx-app "$TARGET" \
  > wine.log 2>&1
```bash

> **Why this works:** With `CX_LOG` set, CrossOver enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels. `--wait-children` keeps the wrapper attached until the game's children exit.

### Captured Artifacts (2026-07-14 Direct `Endfield.exe` Launch)

```html
~/endfield-debug/20260714-152216/
├── cxlog.txt          # 76,837 lines — the real trace
├── inventory.txt
└── macos-log.txt
```html

### Launcher Path Capture (CONFIRMED, run `20260714-152928`)

Ran through `GRYPHLINK/Launcher.exe` → **identical failure**: same execute-fault at `0x6CD268` → collided unwind → stack overflow → 4 retries (4 stack overflows, 1092 `c0000005`, 261k log lines). The launcher itself runs fine; only the game child crashes.

> **Decision point:** Does the faithful launcher path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? This determines whether the direct-launch fault is an artifact.

---

## 3. Failure Analysis — What Was Ruled Out

| Hypothesis | Result |
|-----------|--------|
| **Missing `ntoskrnl` function** (e.g. `PsGetProcessImageFileName`) | ❌ Never emitted — we die before any ntoskrnl call |
| **`KiUser*Dispatcher` GetProcAddress** | ⚠️ Not observed (needs `+relay`; may well happen — see E1 in [12](12-stage1-protector-fault.md)) |
| **`msimg32.dll.AlphaBlend` abort** (GE-Proton #433) | ❌ Not the blocker on our macOS config |
| **ACE force-quit with no unimplemented-function abort** | ⚠️ Matches CodeWeavers' 1-frame observation — **kill signal** (risk #1) but our capture shows protector loop first |
| **Rosetta 2 AVX-512 hypothesis** | ❌ Wrong — actual instruction was `0f 1f c1` (multi-byte NOP), not AVX-512 |

### What the Log Actually Shows (excerpt)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```bash

> **Root cause:** VMProtect/TenProtect "tpshell" deliberately triggers execute-faults and drives control through SEH/VEH handlers. Wine's exception dispatch doesn't match Windows semantics → handler collides and loops → stack overflow after ~273 iterations.

---

## 4. Related Documentation

| Doc | What it covers | Link |
|-----|---------------|------|
| **Milestone 1 Results** | The actual failure signature captured on stock CrossOver | `project-information/10-milestone-1-results.md` |
| **Stage 1 Protector Fault** | Hypotheses, experiments, root cause (Rosetta rejects a plain NOP) | `project-information/12-stage1-protector-fault.md` |
| **Linux vs macOS Comparison** | Why dw-proton patches are necessary-but-not-sufficient | `project-information/11-linux-vs-macos-comparison.md` |
| **Working Solution** | The two Rosetta fixes, full patch set, deploy, and lessons learned | `project-information/13-working-solution.md` |
| **ACE Anti-Cheat & Endfield specifics** | What ACE is, how Endfield ships it, and what makes it launch under Wine | `project-information/01-ace-anticheat-and-endfield.md` |
| **dw-proton ACE Patches** | Patch-level inventory of the dw-proton fix: exact files, functions, code shape | `project-information/02-dwproton-ace-patches.md` |
| **Graphics & GPTK** | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers | `project-information/06-graphics-and-gptk.md` |
| **Rosetta & Windows spoofing** | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever | `project-information/07-rosetta-and-windows-spoofing.md` |
| **Implementation Roadmap** | The ordered, de-risking milestone plan with concrete commands | `project-information/09-implementation-roadmap.md` |
| **Risks & Unknowns** | The ranked risk register and contradictions between sources | `project-information/08-risks-unknowns-open-questions.md` |

> **Navigation note:** All subsystem research documents live under `project-information/` and are cross-referenced from the wiki root `README.md`.

---

## 5. Next Steps & Milestone Gates

### Immediate Priorities (from the restructured roadmap)

| Milestone | Gate | Action |
|-----------|------|--------|
| **M4 — Toolchain + swap + sign pipeline proof** | Build/swap/sign works with **unmodified** Wine | Build `wine64` + `wine32on64` from CrossOver `winecx` source, swap into `CrossOver.app`, re-sign ad-hoc, launch a trivial app (notepad/winecfg) |
| **M1b — Launcher path confirmation** | Faithful path still stack-overflows or reaches ACE | Run through `GRYPHLINK/Launcher.exe`, capture with `CX_LOG`, compare to direct-`Endfield.exe` results |
| **M3 — Linux baseline + patch bisect** | Minimal patch set to port | On x86_64 Linux, install Endfield under prebuilt dw-proton; bisect the 4 patches in `b816be489` to identify load-bearing subset |
| **M6 — Port minimal patch subset** | Launches past 1-frame crash | Apply int3 hack + em-backports + QPC patch to CrossOver Wine tree from M4; rebuild → swap → re-sign → retest Endfield |

> **Do not compile anything** until M1/M1b evidence says "the blocker is a fixable missing-function abort, and the minimal patch set is X." If M1 shows a categorical ACE force-quit, stop.

### Experiment E1 (Milestone 1b) — Validate Fix Hypothesis

```bash

# Run through the faithful launcher path

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$OUTDIR/launcher.log" 2>&1

# Compare: does the faithful path still stack-overflow in EndfieldBase.dll,

# or reach the ACE/KiUser*Dispatcher stage? This decides whether the

# direct-launch fault is an artifact.

```html

> **Expected outcomes:**
> - **If it still loops** in `EndfieldBase.dll` → protector issue, proceed to exception-delivery/Rosetta instrumentation
> - **If it reaches ACE** → the fault was a launch-method artifact; ACE patches become relevant

---

## 6. Troubleshooting Checklist

### If You Cannot Capture Any Log

| Symptom | Fix |
|--------|-----|
| `WINEDEBUG=… wine … > log` captures almost nothing | **Use `CX_LOG` or `--debugmsg`** — CrossOver's `bin/wine` wrapper overwrites exported `WINEDEBUG`; the wrapper's own log + your channels are appended only when `CX_LOG` is set |
| Plain redirect shows only Perl wrapper output | **Add `--wait-children`** — keeps wrapper attached until game children exit; without it, the wrapper detaches immediately |
| Log shows `err:winediag:wined3d_adapter_create Using the Vulkan renderer` | This is a **graphics fallback**, not the protector loop — ensure you're launching `Endfield.exe` or `Launcher.exe`, not a Vulkan/DX12 path |

### If the Protector Loop Persists After Patching

| Symptom | Likely Cause | Next Step |
|---------|-------------|-----------|
| Still `c0000005` at `0x6CD268` after int3 spoof | Exception-delivery path or Rosetta interaction difference | Instrument `KiUserExceptionDispatcher` and `RtlUnwindEx` behavior; compare to Linux dw-proton run |
| Stack overflow count differs from 273 | Different Wine version or Rosetta 2 state | Verify Wine build matches milestone 0 inventory (CrossOver 26.3/27, x86_64 under Rosetta) |
| Launcher path behaves differently than direct `Endfield.exe` | GUI vs. CLI launch artifacts | Capture both paths; the two-stage model assumes protector loop is launch-method-independent |

---

## 7. Skill-Level Accessibility

### For New Contributors

- **Start here:** Read `10-milestone-1-results.md` → understand the actual failure
- **Then:** Read `12-stage1-protector-fault.md` → the root cause and experiment plan
- **Key insight:** The blocker is a **protector exception loop**, not a kernel wall — this changes the entire approach

### For Experienced Implementers

- **M0 inventory:** Establish CrossOver version, Wine base version, wine binary arch
- **M4 pipeline:** Build unmodified Wine, swap, sign, load — prove parity before patching
- **M3 bisect:** On Linux dw-proton, toggle each patch to find the minimal set
- **M6 port:** Apply int3 hack + em-backports + QPC patch with rebase conflict resolution
