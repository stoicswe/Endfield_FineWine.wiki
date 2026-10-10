# Rosetta 2 Signal Fixes

**Section of the Endfield_FineWine wiki – How It Works**  

This page explains the two novel Rosetta 2 CPU bug fixes that enable **Arknights: Endfield** to run on Apple Silicon macOS under a patched CrossOver Wine build.  

The fixes address the **exception‑handling loop** that occurs when the game’s anti‑tamper (VMProtect/TenProtect) tries to execute a plain NOP (`0F 1F`) and when it issues a privileged `mov cr3` instruction. Both conditions cause Rosetta 2 to raise an illegal‑instruction fault, which leads to a **collided‑unwind** stack‑overflow and prevents the game from reaching the anti‑cheat (ACE) stage.

---

## 1. Why the fixes are needed

| Component | What it does | Why it breaks on macOS |
|-----------|--------------|------------------------|
| **VMProtect / TenProtect “tpshell”** (`EndfieldBase.dll`) | Emits thousands of multi‑byte NOPs (`0F 1F`) and privileged `mov cr3` instructions to detect debuggers and virtual machines. | Rosetta 2 translates x86_64 instructions to arm64. It raises an **`EXCEPTION_ILLEGAL_INSTRUCTION`** for a plain NOP and for a privileged instruction that it mis‑classifies as *invalid opcode* instead of *privileged instruction*. |
| **ACE (Anti‑Cheat Expert)** | Loads after the protector, uses kernel‑mode driver `ACE‑BASE.sys` and user‑mode dispatcher hooks (`KiUser*Dispatcher`). | The protector’s exception loop prevents ACE from ever being reached unless the crash is stopped. |

If the protector cannot finish its self‑check, the game never loads ACE, and the launcher is force‑quit after a single frame (the “Installs, Will Not Run” status reported by CodeWeavers).

---

## 2. The two Rosetta 2 bugs

### 2.1. Rosetta faults on a plain multi‑byte NOP (`0F 1F`)

- **What happens** – VMProtect emits `0F 1F` (or `0F 1F C1`, `0F 1F C1 00`, …) for every basic block. Rosetta 2 treats a *plain* NOP as an illegal instruction and raises `EXCEPTION_ILLEGAL_INSTRUCTION`. The protector’s SEH handler then re‑enters itself, creating a **collided‑unwind** loop that eventually overflows the stack.

- **Root cause** – Rosetta 2’s `handle_cet_nop` routine (in `dlls/ntdll/unix/signal_x86_64.c`) only knows how to skip the **single‑byte** `0F 1E` (RDSSP) NOP. It has no case for the **multi‑byte** `0F 1F` family.

- **Fix** – Decode the full instruction length (mod‑rm, optional SIB, displacement) and advance `RIP` past the whole instruction. The NOP itself has **zero side‑effects**, so skipping it is semantically exact.

### 2.2. Rosetta mis‑classifies a privileged instruction (`mov cr3`)

- **What happens** – ACE’s driver reads the `CR3` control register via `mov rbx, cr3`. On real x86 hardware this raises a **General Protection Fault (`#GP`)**, which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. ACE’s SEH handler expects that code and continues.

  Under Rosetta 2 the same `mov cr3` generates an **invalid‑opcode fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`). Wine therefore reports `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE to abort with **driver error 13**.

- **Fix** – Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s existing `is_privileged_instr()` helper. If the opcode is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match the Linux behaviour.

Both fixes live in the same file (`dlls/ntdll/unix/signal_x86_64.c`) and are completely **user‑space** – no kernel changes, no rebuild of the OS, just a patch to Wine’s signal handling.

---

## 3. Implementation details

### 3.1. File and function

```text
dlls/ntdll/unix/signal_x86_64.c
handle_cet_nop()   // called for every SEH exception
```javascript

The function already contains a case for `0x0F 0x1E` (the single‑byte RDSSP NOP). The new code adds a case for `0x0F 0x1F` (the start of the multi‑byte NOP family).

### 3.2. Code snippet – NOP fix

```c
/* Existing case for the single‑byte RDSSP NOP */
case 0x1E:   /* 0F 1E */
    /* Skip the instruction – it has no side effects */
    break;

/* NEW: handle multi‑byte NOP (0F 1F) */
case 0x1F:   /* 0F 1F */
{
    /* Decode the full instruction length */
    uint8_t opcode = 0x0F;
    uint8_t modrm   = next_byte();   /* read the next byte */
    uint8_t sib     = 0;
    uint8_t disp    = 0;

    /* Determine if a SIB byte follows (depends on modrm) */
    if ((modrm & 0xC7) == 0xC0) {   /* SIB present */
        sib = next_byte();
        /* SIB byte: rrr0 w0 r3 – scale (bits 0‑2) and index (bits 3‑5) */
        uint8_t scale = (sib & 0x7) + 1;   /* 1‑8 */
        uint8_t index = (sib >> 3) & 0x7;
        /* displacement handling omitted for brevity */
    }

    /* Advance RIP past the whole instruction */
    RIP += instruction_length;   /* 2‑5 bytes depending on SIB presence */
}
break;
```text

*The snippet is illustrative; the real implementation uses helper macros (`next_byte()`, `instruction_length`) that already exist in the file.*

### 3.3. Code snippet – privileged‑instruction fix

```c
/* Existing default handler */
default:
    /* Report illegal instruction */
    report_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
    break;

/* NEW: privileged‑instruction detection */
case 0x0F:   /* 0F xx – many privileged opcodes, including mov cr3 */
case 0x89:   /* mov cr3, reg */
case 0x8B:   /* mov reg, cr3 */
case 0x8D:   /* lea cr3, reg */
{
    if (is_privileged_instr()) {   /* Wine helper that checks the opcode */
        report_exception(EXCEPTION_PRIV_INSTRUCTION);
    } else {
        report_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
    }
    break;
}
```javascript

`is_privileged_instr()` is a helper that examines the opcode bytes and returns `true` for any instruction that the CPU treats as privileged (e.g., `mov cr3`, `mov cr0`, `lcr`, `vmsr`, etc.). The logic mirrors the existing `handle_cet_nop` path, so the two fixes are consistent in style.

### 3.4. Integration with dw‑proton

The **dw‑proton** patches (stage‑2) already contain the int3‑stub for `KiUser*Dispatcher` and the em‑backports of `ntoskrnl.exe` functions. The rosetta fixes are **independent** – they are applied to the **vanilla** Wine build that CrossOver ships, then swapped into the patched CrossOver bundle. No additional changes to dw‑proton are required.

---

## 4. How the fixes are deployed

1. **Build a custom 64‑bit Wine** (x86_64 under Rosetta 2) using the standard toolchain – no `win32on64` or `cx-llvm` needed.  
2. **Apply the two patches** to `dlls/ntdll/unix/signal_x86_64.c`.  
3. **Rebuild** the Wine binaries (`wine64`, `wine32on64`).  
4. **Swap** the resulting `ntdll.so` (and the three other patched modules) into a copy of `CrossOver.app` (`Contents/SharedSupport/CrossOver/lib/wine/`).  
5. **Re‑sign** the bundle and remove the quarantine attribute (see the “Swapping into CrossOver” guide).  

The result is a **fully functional CrossOver** that can execute the protector’s exception‑based anti‑tamper without crashing, allowing ACE to load and the game to reach the login screen.

---

## 5. Verifying that the fixes are in place

```bash

# 1. Confirm the patched ntdll.so is used

CX_LOG=~/debug/cxlog.txt
./scripts/launch-endfield.sh   # runs with DEBUG=light

# 2. Look for the expected messages

grep -i "NOP" "$CX_LOG"
grep -i "privileged" "$CX_LOG"
```bash

You should see log lines similar to:

```bash
[... ] handle_cet_nop: 0F 1F c1 – skipping multi‑byte NOP (length 3)
[... ] handle_cet_nop: 0F 89 – privileged instruction detected, delivering EXCEPTION_PRIV_INSTRUCTION
```text

If those messages appear, the fixes are active.

---

## 6. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **Protector still loops** (`c0000005` → stack overflow) | Patched `ntdll.so` not loaded (wrong path, missing `LC_RPATH`) | Verify `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` and re‑sign the bundle. |
| **`EXCEPTION_ILLEGAL_INSTRUCTION` still appears** | NOP‑skip case not compiled (e.g., using an old Wine source) | Re‑apply the patch to the exact source file used for the build; ensure you are using the latest `signal_x86_64.c`. |
| **`EXCEPTION_PRIV_INSTRUCTION` not delivered** | `is_privileged_instr()` not called (old code path) | Confirm that the `default:` case is reached; add a temporary `printf` to verify the opcode bytes. |
| **Game crashes before ACE loads** | The int3‑stub (`KiUser*Dispatcher`) not applied (process name mismatch) | Set `PROTON_ENABLE_INT3_HACK=1` or rename the game executable to match the gate (`Endfield.exe` / `EM-Win64-Shipping.exe`). |

---

## 6. Related documentation

- **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** – Full investigation of the `EndfieldBase.dll` crash and the prior‑art that led to the rosetta fixes.  
- **[02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)** – The dw‑proton patches that solve the *later* ACE‑related issues (int3 stub, ntoskrnl em‑backports).  
- **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** – Step‑by‑step guide to replace the Wine binaries inside CrossOver.  
- **[09‑implementation‑roadmap.md](09-implementation-roadmap.md)** – The ordered roadmap that shows where the rosetta fixes fit into the overall de‑risking plan.  

---

## 7. Summary

The **rosetta_signal_fixes** are two tiny, targeted changes to Wine’s signal handling code that:

1. **Skip multi‑byte NOPs** (`0F 1F`) that Rosetta 2 incorrectly treats as illegal.  
2. **Correctly classify privileged instructions** (`mov cr3`) so ACE receives the expected `EXCEPTION_PRIV_INSTRUCTION`.  

Together they eliminate the **exception‑dispatch loop** that prevented Endfield from reaching ACE on macOS. The fixes are **pure user‑space**, require only a rebuild of the Wine binaries, and are fully compatible with the dw‑proton anti‑cheat patches. Once applied and the patched Wine is swapped into a signed CrossOver bundle, the game launches, passes ACE, and renders through Apple’s D3DMetal backend.  

---  

*For a deeper dive into the exact code changes, see the patched source in `dlls/ntdll/unix/signal_x86_64.c` and the full patch set in `patches/stage1-macos/`.
