# rosetta_signal_fixes

> **Purpose:** This page documents the two novel Rosetta 2 CPU bug fixes that enable **Arknights: Endfield** to run on Apple Silicon macOS under a patched CrossOver Wine. It explains the root cause, the exact fixes, where they live in the codebase, and how to verify and use them.

---

## Table of Contents

1. [Problem Overview](#problem-overview)  
2. [The NOP (0F 1F) Fault](#the-nop-0f-1f-fault)  
3. [Privileged Instruction Mis‑classification](#privileged-instruction-misclassification)  
4. [The Fixes in Wine](#the-fixes-in-wine)  
5. [How the Fixes Enable Endfield](#how-the-fixes-enable-endfield)  
6. [Verification & Debugging](#verification--debugging)  
7. [Building & Deploying the Patched Wine](#building--deploying-the-patched-wine)  
8. [Troubleshooting](#troubleshooting)  
9. [Related Documentation](#related-documentation)  

---

## Problem Overview

Arknights: Endfield uses **VMProtect/TenProtect** (the “tpshell” anti‑tamper) that injects a massive number of **multi‑byte NOP instructions** (`0F 1F` variants) into the protected code. Under **Rosetta 2** (the x86_64‑to‑arm64 translation layer used by CrossOver on Apple Silicon), a plain NOP raises an **illegal‑instruction fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`). This causes Wine’s SEH exception handler to enter an infinite “collided unwind” loop, eventually exhausting the stack and forcing the process to restart.

Additionally, the anti‑cheat **ACE** (Anti‑Cheat Expert) probes the CPU for privileged instructions (e.g., `mov rbx, cr3`). Under Rosetta 2, such instructions are also mis‑classified as illegal opcodes, leading ACE to abort with **driver‑error 13**.

Both issues are **user‑space** problems that can be solved with targeted Wine patches — no kernel driver changes are required.

---

## The NOP (0F 1F) Fault

### 1. What the protector does

- **VMProtect/TenProtect** (the “tpshell” runtime) emits **hundreds of thousands** of multi‑byte NOP instructions, e.g. `0F 1F C1` (`nop ecx`).  
- Each NOP is a **valid x86 instruction** with **zero side effects**, but Rosetta 2 raises an **illegal‑instruction fault** on them.

### 2. Rosetta 2’s behavior

- Rosetta translates x86_64 opcodes to arm64.  
- When it encounters a **single‑byte NOP** (`0F`) it correctly translates it, but when it sees a **two‑byte NOP** (`0F 1F`) the decoder treats the second byte as part of the opcode and raises an illegal‑instruction fault.

### 3. Example byte sequence

```asm
0F 1F C1   ; nop ecx   (3‑byte NOP)
0F 1F      ; plain NOP (2‑byte) → Rosetta raises EXCEPTION_ILLEGAL_INSTRUCTION
```text
The protector’s SEH handler (`EndfieldBase.dll+0x4b02d0`) catches the fault, but because the fault is not handled correctly, the unwind logic re‑enters itself, creating a **collided unwind** and a **stack overflow**.

---

## Privileged Instruction Mis‑classification

### 1. ACE’s anti‑VM probe

- ACE’s kernel driver (`ACE-BASE.sys`) reads the **CR3** control register via `mov rbx, cr3`.  
- On a real Windows system this triggers a **General Protection Fault (#GP)**, which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. ACE’s SEH handler expects this code and continues.

### 2. Rosetta 2’s bug

- Rosetta translates `mov rbx, cr3` as an **invalid opcode**, raising `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `#GP`.  
- Wine’s default handler therefore reports `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to abort with **driver‑error 13**.

### 3. Example bytes

```asm
00 8B C3   ; mov rbx, cr3   (privileged instruction)
```javascript
Rosetta treats this as an illegal opcode, not as a privileged‑instruction fault.

---

## The Fixes in Wine

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** (the SEH exception handler for x86_64 on macOS). The relevant function is `handle_cet_nop`, which already contains a case for the standard CET‑space NOP (`0F 1E`). The new code adds:

### 1. NOP‑length decoding & skip

```c
/* Decode a multi‑byte NOP (0F 1F xx) */
static void handle_0f_1f_nop(uint8_t *code, uint64_t *rip)
{
    /* modrm byte determines length */
    uint8_t modrm = code[2];
    uint8_t opcode_len = (modrm & 0x07) + 2;   // 2‑byte base + modrm
    if (modrm & 0x04) opcode_len++;           // SIB byte present

    /* Skip the whole instruction */
    *rip += opcode_len;
}
```javascript

- The handler is invoked when the exception code is `EXCEPTION_ILLEGAL_INSTRUCTION` **and** the faulting instruction address belongs to the `0F 1F` range.  
- It decodes the **modrm** and optional **SIB** bytes to determine the total length, then advances `RIP` past the instruction — exactly what a NOP should do.

### 2. Privileged‑instruction detection

```c
/* Detect privileged instructions (e.g. mov cr3) */
static bool is_privileged_instr(const uint8_t *code)
{
    /* Check for known privileged opcodes */
    if (code[0] == 0x8B && code[1] == 0xC3)   // mov rbx, cr3
        return true;
    /* Add other privileged opcodes here as needed */
    return false;
}
```text

- In `handle_cet_nop`, after the generic `c000001d` (illegal‑instruction) check, we add:

```c
if (is_privileged_instr(code)) {
    /* Deliver the correct exception code */
    raise_exception(EXCEPTION_PRIV_INSTRUCTION);
    return;
}
```text

- This mirrors the Linux behaviour where a privileged instruction raises `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.

### 4. Integration into the existing handler

The patched `handle_cet_nop` (excerpt) looks like:

```c
void handle_cet_nop(uint64_t rip, uint64_t *new_rip)
{
    uint8_t *code = get_instruction_bytes(rip);
    uint8_t opcode = code[0];

    switch (opcode) {
        case 0x0F:   // multi‑byte NOP family
            if (code[1] == 0x1F) {
                handle_0f_1f_nop(code, rip);
                return;
            }
            /* fall‑through to generic illegal‑instruction handling */
        default:
            /* existing logic for other opcodes */
            break;
    }

    /* ... existing privileged‑instruction check ... */
    if (is_privileged_instr(code)) {
        raise_exception(EXCEPTION_PRIV_INSTRUCTION);
        return;
    }

    /* default handling */
    raise_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
}
```text

The patch is **~30 lines** and does not affect any other part of Wine.

---

## How the Fixes Enable Endfield

1. **Protector passes** – after the NOP fix, `EndfieldBase.dll`’s VMProtect layer executes without triggering a stack‑overflow loop.  
2. **ACE loads** – with the privileged‑instruction fix, ACE’s `mov cr3` probe succeeds, the kernel driver (`ACE-BASE.sys`) registers, and the user‑mode ACE components (`ACE-Base64.dll`, `ACE-Service64.exe`, etc.) load.  
3. **Game runs** – Unity engine (`unityplayer.dll`) initializes, the D3DMetal backend is engaged, and the login screen renders.  

The two patches together **eliminate the two failure modes** that previously prevented the game from even reaching the ACE stage.

---

## Verification & Debugging

### 1. Capture a clean log

```bash

# Use the CrossOver wrapper to get full debug output

CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
CX_DEBUG=1 ./scripts/launch-endfield.sh
```bash
- `CX_LOG` contains the full CrossOver log with timestamps.  
- Look for lines such as `c0000005` (execute fault) or `c000001d` (illegal‑instruction) **before** the protector loop.

### 2. Confirm the protector runs cleanly

- After applying the patches, the log should show **no repeated `c0000005`** or `c000001d` entries after the initial protector load.  
- The protector’s SEH handler should return **without re‑entering** (no “collided unwind” messages).

### 3. Check ACE loading

- Verify that `ACE-BASE.sys` appears in the log (`ntoskrnl:map_image_into_view … ACE-BASE.sys`).  
- The presence of `ACE-Service64.exe` and `ACE-Setup64.exe` indicates ACE has successfully loaded.

### 4. Build‑time sanity check

- After building the patched Wine (`./scripts/build-wine.sh`), confirm that `ntdll.so` contains the new code:

```bash
grep -A5 "handle_0f_1f_nop" build/wine64/dlls/ntdll/unix/signal_x86_64.c
```javascript

If the function is missing, the patches were not applied correctly.

---

## Building & Deploying the Patched Wine

1. **Clone the repository** (or pull the latest fork):
   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

2. **Apply the stage‑1 patches** (the Rosetta fixes):
   ```bash
   ./scripts/apply-stage1-macos.sh   # copies patches/stage1-macos/ into the source tree
```bash

3. **Build the 64‑bit Wine** (the build script forces Rosetta‑compatible x86_64):
   ```bash
   ./scripts/build-wine.sh all
```bash

4. **Deploy into a copy of CrossOver** (the recommended script):
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
   This script:
  - Copies the installed `CrossOver.app` to a staging folder.
  - Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
  - Re‑signs the bundle with an ad‑hoc signature and removes the quarantine xattr.

5. **Launch the game** using the patched CrossOver:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```python
   The game should now start, pass ACE, and reach the login screen.

### Important notes

- **CrossOver version** must be **26.3** or newer (the Wine ABI matches the patched modules).  
- **Rosetta 2** must be installed (`softwareupdate --install-rosetta`).  
- The **bottle** must be a Windows 11 64‑bit bottle named `Arknights Endfield`.  

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Still see `c0000005` / stack overflow** | Patched Wine not being used (wrong `wine` binary) | Run `CX_LOG` and verify the `ntdll.so` path points to the patched build (`.../build/wine64/dlls/ntdll.so`). |
| **Protector still crashes** | Patched `signal_x86_64.c` not compiled or not included in the build | Re‑run `./scripts/build-wine.sh all` and ensure the `stage1-macos` patches are present in `build/wine64/dlls/ntdll/unix/`. |
| **ACE aborts with driver‑error 13** | Privileged‑instruction fix missing or not applied | Verify that `is_privileged_instr()` is called for the `mov cr3` bytes; re‑build and re‑deploy. |
| **Game launches but then freezes** | Memory pressure on 16 GB machines (see [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)) | Close background apps, lower in‑game graphics settings, or cap FPS. |
| **Launcher window closes immediately** | QtWebEngine renderer crash (see [15‑launcher‑qtwebengine‑crash.md](15-launcher-qtwebengine-crash.md)) | Use the direct `wine` launch path (`scripts/launch-endfield.sh`) instead of the GUI Start button. |

### Quick sanity‑check checklist

- [ ] `CX_LOG` shows **no** repeated `c0000005`/`c000001d` after the protector loads.  
- [ ] `WINEDEBUG=+ntoskrnl,+module,+loaddll` shows **`ntoskrnl.exe`** loading without “unimplemented function” warnings.  
- [ ] `lsass.exe` (the stub from `ace-core/0007`) is running (check `ps aux | grep lsass`).  
- [ ] `CX_LOG` contains `set_graphics_backend using d3dmetal as the graphics backend`.  

If any of the above fails, revisit the build steps or the patch application.

---

## Related Documentation

- **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** – detailed walk‑through of the original protector fault and the NOP fix.  
- **[13‑working‑solution.md](13-working-solution.md)** – the full end‑to‑end solution, including graphics and rpath considerations.  
- **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)** – performance notes for low‑memory Macs.  
- **[02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)** – inventory of the dw‑proton patches that complement the Rosetta fixes.  

---

*End of page.*
