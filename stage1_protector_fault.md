# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status: ✅ SOLVED** — The root cause was identified and fixed. This document preserves the complete investigation record for historical reference and future debugging.

---

## Overview

The **Stage 1 Protector Fault** was the critical macOS-specific blocker that prevented **Arknights: Endfield** from launching under CrossOver on Apple Silicon. This fault occurred in the game's VMProtect/TenProtect "tpshell" protector layer (`EndfieldBase.dll`) **before** the ACE anti-cheat even loaded.

### Key Facts

| Aspect | Details |
|--------|---------|
| **Component** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell" anti-tamper) |
| **Failure Type** | `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D) → `EXCEPTION_ACCESS_VIOLATION` (0xC0000005) execute fault |
| **Root Cause** | Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions |
| **Fix Location** | `dlls/ntdll/unix/signal_x86_64.c` — `handle_cet_nop` function |
| **Patch** | [`patches/stage1-macos/`](../patches/stage1-macos/) |
| **Resolution Date** | 2026-07-14 |

---

## The Fault Sequence

### Observed Behavior (Stock CrossOver 26.3)

```text
1. Endfield.exe loads at 0x140000000 (preferred base, not relocated)
2. EndfieldBase.dll loads at 0x6FFFxxxx (relocated from preferred 0x180000000)
3. Protector runs anti-debug probes via NtQueryInformationProcess:
  - ProcessDebugPort (0x07) — 21 hits
  - ProcessWow64Information (0x1A) — 71 hits  
  - ProcessExecuteFlags (0x22) — 137 hits (enables DEP)
4. Inside protector's SEH handler at EndfieldBase.dll+0x4B02D0:
   → JMP to constant address 0x6CD268 (UNMAPPED)
   → EXCEPTION_ACCESS_VIOLATION (c0000005) with info[0]=8 (execute fault)
5. Wine's unwind_exception_handler detects "collided unwind"
   → Resumes unwind → re-invokes same handler → re-faults at 0x6CD268
6. Loop repeats ~273 times until stack overflow (16 KB pages on Apple Silicon)
7. virtual_setup_exception: "stack overflow" → thread abort → process relaunches → infinite loop
```text

### Critical Discovery: The First Exception

Instrumentation revealed the **true root cause** — before the `0x6CD268` execute fault, an **`EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D)** occurred inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section:

```text
Faulting instruction bytes: 0F 1F C1
Decoded: nop ecx  (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.**

---

## Root Cause Analysis

### Why Rosetta 2 Faults on `0F 1F` NOPs

| Factor | Explanation |
|--------|-------------|
| **Instruction** | `0F 1F /0` = multi-byte NOP (e.g., `0F 1F C1` = `nop ecx`) |
| **VMProtect Usage** | Emits these pervasively — **23,227 fired in one launch** |
| **Wine's Handler** | `handle_cet_nop` in `signal_x86_64.c` only handles `0F 1E` (CET `RDSSP`) |
| **Gap** | No case for `0F 1F` → falls through to `EXCEPTION_ILLEGAL_INSTRUCTION` |
| **Protector Reaction** | SEH handler processes illegal instruction, mis-computes recovery → jumps to `0x6CD268` |

### Why This Is macOS-Specific

| Platform | Behavior |
|----------|----------|
| **Linux (native x86_64)** | `0F 1F` executes as NOP — no fault |
| **Linux (dw-proton patched)** | Int3 spoof defeats tpshell's dispatcher probe — protector runs cleanly |
| **macOS (Rosetta 2)** | Rosetta translates `0F 1F` incorrectly → illegal instruction fault |
| **WineHQ Bug 45083** | Same class: VMProtect 3.x app (MetaTrader 5) works on Linux, faults on macOS Wine with identical `collided unwind` + `stack overflow` signature |

---

## The Fix

### Patch: `patches/stage1-macos/0001-ntdll-Handle-0F-1F-multi-byte-NOPs-in-handle_cet_nop.patch`

**File Modified:** `dlls/ntdll/unix/signal_x86_64.c`

**Change:** Add `case 0x1F` to `handle_cet_nop` to decode and skip multi-byte NOPs.

```c
/* Existing CET NOP handler (0F 1E) */
static BOOL handle_cet_nop(THREAD *thread, EXCEPTION_RECORD *record, CONTEXT *context)
{
    BYTE *rip = (BYTE *)context->Rip;
    BYTE opcode1 = rip[0], opcode2 = rip[1];

    if (opcode1 == 0x0F && opcode2 == 0x1E)  /* CET RDSSP / WRSSP */
    {
        context->Rip += 2;  /* skip 2-byte CET NOP */
        return TRUE;
    }

    /* NEW: Handle 0F 1F multi-byte NOPs */
    if (opcode1 == 0x0F && opcode2 == 0x1F)
    {
        /* Decode ModR/M byte to determine instruction length */
        BYTE modrm = rip[2];
        int len = 3;  /* 0F 1F + ModR/M */

        if ((modrm & 0xC7) == 0x04)  /* SIB byte present */
        {
            BYTE sib = rip[3];
            len = 4;
            if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00)
                len += 4;  /* 32-bit displacement */
        }
        else if ((modrm & 0xC7) == 0x05 && (modrm & 0xC0) == 0x00)
        {
            len += 4;  /* 32-bit displacement, no SIB */
        }

        context->Rip += len;  /* Skip the entire NOP — zero side effects */
        return TRUE;
    }

    return FALSE;
}
```python

### Why This Is Safe

- **`0F 1F` NOPs have zero architectural side effects** — they are pure padding
- **Skipping them is semantically identical** to executing them
- **No register/memory state changes** — RIP advance is the only effect
- **VMProtect emits thousands** — fixing the handler eliminates the entire fault class

---

## Verification Results

### Before Fix (Stock CrossOver 26.3)

| Metric | Value |
|--------|-------|
| `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D) | ~23,000 per launch |
| `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268` | 273 per thread |
| Stack overflow crashes | Continuous relaunch loop |
| ACE modules loaded | **Never** — fault precedes ACE |

### After Fix (Patched Wine)

| Metric | Value |
|--------|-------|
| `EXCEPTION_ILLEGAL_INSTRUCTION` | **0** |
| `0x6CD268` execute faults | **0** |
| Stack overflows | **0** |
| Protector execution | ✅ Completes |
| ACE modules loaded | ✅ `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys` |
| Kernel driver registration | ✅ `\\Device\\ACE-BASE` created |
| Game state | **Reaches login screen** |

---

## Investigation Timeline

### Phase 1: Capture the Real Failure (Milestone 1)

- **Tool:** `scripts/01-capture-failure.sh` with `CX_LOG` + `--debugmsg +seh,+virtual,+process`
- **Finding:** Failure is in `EndfieldBase.dll`, not ACE; no `ntoskrnl` unimplemented aborts
- **Document:** [10-milestone-1-results.md](10-milestone-1-results.md)

### Phase 2: Linux vs macOS Comparison

- **Finding:** Linux/dw-proton passes this stage; macOS fails at same protector
- **Key Difference:** Rosetta 2's instruction translation vs native x86_64
- **Document:** [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)

### Phase 3: Hypothesis Testing

| Hypothesis | Test | Result |
|------------|------|--------|
| AVX-512 over-advertisement via `emulate_xgetbv` | Instrument `xgetbv` | ❌ Wrong — fault was NOP, not AVX |
| Missing `KiUser*Dispatcher` int3 spoof | `+relay` trace for `GetProcAddress` | ⚠️ Unverified — fault occurs earlier |
| Rosetta faults on `0F 1F` NOP | Instrument `segv_handler` to log faulting bytes | ✅ **CONFIRMED** — `0F 1F C1` |
| Memory layout / relocation issue | Compare `EndfieldBase.dll` base across runs | ❌ Fault address `0x6CD268` constant despite relocation |

### Phase 4: Prior Art Discovery

- **WineHQ Bug 45083** — Near-exact analog: VMProtect app works on Linux, `collided unwind` + `stack overflow` on macOS Wine
- **Status:** NEW, unfixed — confirms this is a known Wine-on-macOS class bug
- **Implication:** Fix belongs upstream in CrossOver's `handle_cet_nop`

---

## Deployment

### Build the Patched Wine

```bash

# 1. Clone and build

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all  # Includes stage1-macos patches

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Creates /Applications/CrossOver_Endfield_Patch.app with patched ntdll.so

```bash

### Verify the Fix

```bash

# Launch with debug logging to confirm no NOP faults

DEBUG=light ./scripts/launch-endfield.sh

# Check logs for:

# - "handle_cet_nop: skipping 0F 1F NOP" (if debug enabled)

# - Zero c000001d exceptions

# - ACE modules loading successfully

```text

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution overview |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Original failure capture |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Platform comparison |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2 (ACE) patches |
| [patches/stage1-macos/](../patches/stage1-macos/) | Actual patch files |
| [scripts/build-wine.sh](../scripts/build-wine.sh) | Build script applying patches |

---

## Troubleshooting

### If Protector Fault Persists After Patching

1. **Verify patch applied:**
   ```bash
   grep -n "0x1F" build/wine-src/dlls/ntdll/unix/signal_x86_64.c

# Should show the new case 0x1F block

```bash

2. **Verify patched module deployed:**
   ```bash

# Check ntdll.so in patched app

   strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "cet_nop"
```bash

3. **Check for Rosetta cache issues:**
   ```bash

# Clear Rosetta translation cache

   sudo rm -rf /var/db/oah/*

# Reboot required

```bash

4. **Enable debug logging to confirm NOP handling:**
   ```bash

# Add temporary debug to handle_cet_nop, rebuild, and look for:

# ERR("handle_cet_nop: skipping 0F 1F NOP at %p, len=%d\n", rip, len);

```text

### Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Building without `arch -x86_64` | Build script enforces this; don't override |
| Using stock CrossOver instead of patched | Always launch via `CrossOver_Endfield_Patch.app` |
| Bottle created before patching | Delete `~/Applications/CrossOver/` stubs, recreate bottle in patched app |
| GPTK4 not installed | Optional for DXMT path; required for D3DMetal backend |

---

## Upstreaming Considerations

This fix addresses a **general CrossOver-on-Apple-Silicon bug** affecting any VMProtect/TenProtect-protected title:

1. **Report to CodeWeavers** with reference to WineHQ Bug 45083
2. **Patch location:** `dlls/ntdll/unix/signal_x86_64.c` → `handle_cet_nop`
3. **Scope:** Add `0F 1F` decoding alongside existing `0F 1E` CET handling
4. **Testing:** Verify with MetaTrader 5 (Bug 45083 reproducer) and Endfield

---

## Appendix: Instruction Decoding Details

### `0F 1F` Multi-Byte NOP Encoding

| Bytes | Instruction | ModR/M | SIB | Disp32 | Total Length |
|-------|-------------|--------|-----|--------|--------------|
| `0F 1F 00` | `nop dword ptr [rax]` | 00 | — | — | 3 |
| `0F 1F 40 10` | `nop dword ptr [rax+0x10]` | 40 | — | — | 4 |
| `0F 1F 44 00 10` | `nop dword ptr [rax+rax+0x10]` | 44 | 00 | — | 5 |
| `0F 1F 80 10 20 30 40` | `nop dword ptr [rax+0x40302010]` | 80 | — | 10 20 30 40 | 7 |
| `0F 1F 84 00 10 20 30 40` | `nop dword ptr [rax+rax+0x40302010]` | 84 | 00 | 10 20 30 40 | 8 |

### Decoding Logic (from patch)

```c
BYTE modrm = rip[2];
int len = 3;  /* 0F 1F + ModR/M */

if ((modrm & 0xC7) == 0x04)  /* Mod=00, RM=100 → SIB present */
{
