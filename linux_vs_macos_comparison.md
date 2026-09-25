# Linux vs macOS Comparison — Endfield_FineWine

> **Project History — Research Phase Documentation**
>
> This page documents the critical differences between the Linux (dw-proton/Proton) and macOS (CrossOver/Rosetta 2) execution environments that determined the project's technical approach. Understanding why the same game fails differently on each platform is essential to appreciating why the solution requires macOS-specific patches rather than simply porting the Linux fixes.

---

## Executive Summary

The dw-proton patches that make Arknights: Endfield launch on Linux are **necessary but not sufficient** for macOS. Our macOS failure occurs at an **earlier stage** — inside the VMProtect/TenProtect protector (`EndfieldBase.dll`) — before ACE anti-cheat even loads. This is a **CrossOver/macOS-x86_64-specific** fault with no public Linux analog.

| Platform | Failure Stage | Failure Type | Fix Status |
|---|---|---|---|
| **Linux (dw-proton)** | Stage 2 (ACE init) | Clean "unimplemented function" abort | ✅ Fixed by dw-proton |
| **macOS (CrossOver)** | Stage 1 (Protector) | Exception-dispatch loop → stack overflow | 🔧 Requires new Rosetta 2 fixes |

---

## The Linux Baseline (What dw-proton Solves)

On Linux, the game reaches ACE initialization before failing. The documented failure signatures are:

### WineHQ Bug 59411 (2026-02-14, Ubuntu 25.04, wine-11.2-staging)

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**Key observations:**
- ACE's kernel driver (`ACE-BASE.sys`) **loads successfully** (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`)
- DXVK/Vulkan initializes on the GPU
- Failure is a **clean, single-thread abort** with winedbg
- The missing export is `PsGetProcessImageFileName` — exactly what dw-proton's em-backports provide

### dw-proton Issue #30 (Endfield CN)

```javascript
wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting
```javascript

**Key observations:**
- Same late-stage failure pattern
- Different missing export (`PsGetProcessExitStatus`)
- Confirms the ntoskrnl surface is the Linux blocker

### GE-Proton Issue #433

```javascript
wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting
```javascript
Plus ACE dialog: **"driver error code (13-131104-257)"**

**Key observations:**
- Occurs during ACE init
- `msimg32.dll.AlphaBlend` is the documented abort
- May be co-occurring with ntoskrnl issues (ambiguity noted in [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md))

---

## The macOS Failure (Our Discovery)

On macOS with CrossOver 26/27, the game **never reaches ACE**. It dies inside the protector:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

**Critical differences from Linux:**

| Aspect | Linux | macOS |
|---|---|---|
| **Where it dies** | After protector runs, after ACE loads | **Before** ACE loads — inside `EndfieldBase.dll` |
| **Failure type** | Clean "unimplemented function" abort | **Execute-fault** at constant `0x6CD268` → collided unwind → stack overflow |
| **KiUser*Dispatcher** | Reached (int3 hack intercepts) | **Not observed** (needs `+relay`; may happen but not logged) |
| **unimplemented function** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop.

---

## The Two-Stage Model

Understanding the fix requires recognizing that dw-proton's patches actually span **two distinct stages**:

```bash
STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.
STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

### Stage 1: The Protector (macOS-specific)

The VMProtect/TenProtect "tpshell" in `EndfieldBase.dll` performs heavy anti-debug probing via `NtQueryInformationProcess` (350+ calls per launch), then jumps to a constant absolute address `0x6CD268` that is **unmapped on macOS**. This triggers an execute-fault that the protector's SEH handler catches, but Wine's exception dispatch causes it to **re-enter itself repeatedly** (collided unwind), eventually overflowing the stack.

**Root cause (discovered 2026-07-14):** Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP (`0F 1F C1` = `nop ecx`) that VMProtect emits pervasively (23,227+ times per launch). Wine's `handle_cet_nop` only skips CET-space `0F 1E` NOPs, not `0F 1F`. Each rejected NOP triggers the fault chain.

### Stage 2: ACE Anti-Cheat (Linux-fixed, macOS-blocked)

Once the protector passes, ACE initializes:
1. **KiUser*Dispatcher spoof** — intercepts `GetProcAddress` for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`, returns `int3` stub to defeat environment probes
2. **ntoskrnl.exe em-backports** — implements 17+ kernel functions ACE calls (`PsGetProcessImageFileName`, `KeAcquireGuardedMutex`, etc.)
3. **NtDelayExecution QPC** — replaces relative waits with high-resolution timing loops

**On macOS, we never reach this stage** because Stage 1 kills the process first.

---

## Why Does Stage 1 Pass on Linux but Fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### Hypothesis 1: Rosetta 2 Translation of Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of:
- Self-modifying code
- DEP/execute faults  
- Exception delivery

...may produce the bad `0x6CD268` target where native x86_64 Linux does not.

**Evidence:** The actual faulting instruction is `0F 1F C1` (a NOP), not AVX-512 as initially hypothesized. Rosetta 2 incorrectly flags this benign instruction as illegal.

### Hypothesis 2: Wine Exception Delivery (Mach vs Signals)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

**Evidence:** The `virtual_setup_exception stack overflow` occurs after ~273 nested faults (Apple Silicon uses 16 KB host pages vs Linux 4 KB, affecting nesting depth).

### Hypothesis 3: Address Layout Contention

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't.

**Counter-evidence:** Linux also relocates the protector, and the constant `0x6CD268` is not `EndfieldBase_base + offset` (it's absolute).

---

## Practical Implications

### For the Build Process

1. **You must build a custom x86_64 Wine** — the dw-proton int3 hack is `#ifdef __x86_64__` guarded, so it only compiles into an x86_64 build. On macOS, this means building under Rosetta 2 (`arch -x86_64`).

2. **The build pipeline is different from Linux:**
   ```bash

# Linux (dw-proton): prebuilt Proton, patches apply directly

# macOS (CrossOver): must build from source, swap modules, re-sign
   
   ./scripts/build-wine.sh all          # Build patched Wine
   ./scripts/swap-into-crossover.sh     # Deploy to CrossOver copy
   ./scripts/create-bottle.sh           # Create game bottle
```text

3. **Graphics are a separate concern:** Once ACE is satisfied, the game defaults to Vulkan/DX12, both of which fail under CrossOver 26.3. You must force DirectX 11.

### For Troubleshooting

If you encounter the **protector fault** (identical to our Stage 1):
- **Symptom:** Repeated `c0000005` faults, `collided unwind` messages, stack overflow, process relaunches in a loop
- **Diagnosis:** `EndfieldBase.dll` is hitting the Rosetta NOP fault
- **Fix:** Apply the `0F 1F` NOP-skip patch (included in `patches/stage1-macos/`)

If you encounter the **ACE driver error 13** (identical to Linux):
- **Symptom:** `ACE-BASE.sys` fails to load, "driver error 13"
- **Diagnosis:** Missing ntoskrnl exports or KiUser dispatcher detection
- **Fix:** Apply dw-proton patches (stage 2)

### For Future Native arm64 CrossOver

The dw-proton int3 hack **will not compile** into a native arm64 Wine (`#ifdef __x86_64__`). If CrossOver drops Rosetta 2 (planned for ~macOS 28), this project's approach becomes invalid unless:
1. CodeWeavers upstreams the Rosetta 2 NOP fix (with Bug 45083 as reference)
2. An ARM64 equivalent of the int3 spoof is written (using `brk #0` instead of `int3`)
3. The project switches to a native arm64 Wine build (no existing recipe)

---

## Verification Checklist

To confirm which failure you're hitting:

```bash

# Capture the failure signature

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | tee endfield.log

# Check for Stage 1 (protector) symptoms

grep -E "c0000005|collided unwind|stack overflow|0x6CD268" endfield.log

# Check for Stage 2 (ACE) symptoms

grep -E "unimplemented function ntoskrnl|driver error 13|KiUser" endfield.log

# Check for graphics issues (post-ACE)

grep -E "vkd3d|DXIL|Cannot load|white screen" endfield.log
```javascript

| If you see... | You're hitting... | Next step |
|---|---|---|
| `c0000005` + `collided unwind` + `0x6CD268` | Stage 1 protector fault | Apply stage1-macos patches |
| `unimplemented function ntoskrnl.exe.*` | Stage 2 ACE missing exports | Apply dw-proton em-backports |
| `driver error 13` | ACE kernel driver check | Verify ntoskrnl.exe swap |
| `Cannot load DXIL conversion library` | Graphics (DX12) | Force DirectX 11 |
| Black screen after FPS change | MoltenVK swapchain bug | Upgrade to MoltenVK 1.4.2+ |

---

## Related Documentation

- **[13-working-solution.md](13-working-solution.md)** — The complete working solution (Stage 1 + Stage 2 fixes applied)
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** — Detailed Stage 1 investigation and root cause analysis
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** — The dw-proton patch inventory for Stage 2
- **[01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md)** — ACE anti-cheat architecture and Endfield specifics
- **[10-milestone-1-results.md](10-milestone-1-results.md)** — The actual failure signature captured on hardware
- **[installation.md](installation.md)** — Step-by-step setup guide
- **[troubleshooting.md](t
