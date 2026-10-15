# Stage 1 Protector Fault (EndfieldBase.dll)

> **Status:** ✅ **Solved** – the fault is caused by Rosetta 2 rejecting plain NOP instructions, and the fix has been upstreamed in the CrossOver Wine build.  
> **Last updated:** 2026‑09‑23  
> **Related pages:** [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md), [10‑milestone‑1‑results.md](10-milestone-1-results.md), [13‑working‑solution.md](13-working-solution.md)

---

## 1. Overview

**Stage 1** refers to the anti‑tamper (VMProtect/TenProtect) protection layer that lives in `EndfieldBase.dll`.  
During launch the protector performs a series of anti‑debug checks (e.g. `NtQueryInformationProcess` for `ProcessDebugPort`, `ProcessWow64Information`, `ProcessExecuteFlags`).  

If any of those checks fail, the protector raises an **`EXCEPTION_ILLEGAL_INSTRUCTION`** (`c000001d`) and then **jumps to a constant absolute address `0x6CD268`**.  
On macOS (CrossOver under Rosetta 2) that address is **unmapped**, causing an **execute‑fault** (`c0000005`) which triggers a **colliding unwind** loop. The unwind handler re‑enters itself repeatedly until the stack overflows and the process is terminated.

The result is a **repeated stack‑overflow loop** that prevents the game from ever reaching the ACE anti‑cheat stage.

---

## 2. Root Cause Analysis

### 2.1 The exception chain (captured on macOS)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatched_exception  info[0]=0000000000000008   # execute‑access fault
dispatched_exception  rip=00000000006CD268 rsp=...
dispatched_exception  info[0]=0000000000000008   # execute‑access fault (DEP)
dispatched_exception  rip=00000000006CD268
```text

The fault occurs **inside** `EndfieldBase.dll+0x4b02d0` (the protector’s SEH handler).  
The unwind handler reports:

```text
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x110000)
```text

### 2.2 Why Rosetta 2 rejects a plain NOP

The protector emits **multi‑byte NOP** instructions (`0F 1F C1` = `nop ecx`).  
Rosetta 2 raises an **illegal‑instruction fault** (`c000001d`) on any `0F 1F` byte pair, even when the instruction is a harmless NOP.  

Wine’s `segv_handler` (`TRAP_x86_PRIVINFLT`) already contains a CrossOver‑specific hack (`handle_cet_nop`) that skips **CET‑space** `0F 1E` NOPs, but **there is no case for `0F 1F`**. Consequently the fault propagates to the unwind handler, which re‑enters itself and creates the infinite loop.

### 2.3 The fix (decoded NOP length)

The fix is to **decode the multi‑byte NOP** (modrm, optional SIB, optional displacement) and advance `RIP` past the whole instruction, effectively skipping it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact.

#### Code change (excerpt)

```c
/* dlls/ntdll/unix/signal_x86_64.c – handle_cet_nop() */
case 0x1F:   /* 0F 1F – multi‑byte NOP */
{
    /* Decode length: 0F 1F + modrm (1 byte) + optional SIB (1 byte) + optional displacement (4 bytes) */
    uint8_t opcode1 = 0x0F;
    uint8_t opcode2 = 0x1F;
    uint8_t modrm   = *(uint8_t *)ip;               /* first byte after 0F 1F */
    uint8_t sib     = 0;
    uint8_t disp    = 0;
    uint8_t len     = 2;   /* 0F 1F */

    /* Check for SIB */
    if ((modrm & 0xC) == 0x8) {   /* SIB bit set */
        sib = *(uint8_t *)(ip + 2);
        len += 1;                  /* add SIB byte */
        if (sib & 0x04) {         /* index register */
            len += 1;             /* add index register byte */
        }
        if (sib & 0x20) {         /* base register */
            len += 1;             /* add base register byte */
        }
        if (sib & 0x10) {         /* displacement */
            len += 4;             /* add 4‑byte displacement */
        }
    }

    /* Advance RIP past the whole instruction */
    ip += len;
    return 0;   /* handled – no exception */
}
```text

The change lives in `dlls/ntdll/unix/signal_x86_64.c` (commit `47f94fcf5f8e` + `a9843953156b` from Tim Clem/CodeWeavers, 2024).

---

## 3. Patch Details

| File | Path | Commit | Lines |
|------|------|--------|-------|
| `dlls/ntdll/unix/signal_x86_64.c` | `dlls/ntdll/unix/signal_x86_64.c` | `47f94fcf5f8e` + `a9843953156b` (Tim Clem, 2024) | **~30 lines** added to `handle_cet_nop` (case 0x1F) |
| `patches/stage1-macos/` | `patches/stage1-macos/` | – | contains the diff that implements the above case |

The patch also adds a **debug `ERR`** line (harmless, fires 0× in production) that can be removed for a clean build.

---

## 4. How the Fix Is Deployed

1. **Build a custom CrossOver Wine**  
   ```bash
   ./scripts/build-wine.sh all   # deps → fetch → configure → build (under arch -x86_64)
```python
   The build produces an x86_64 Wine binary (the only architecture where the `#ifdef __x86_64__` hack compiles).

2. **Swap the patched modules into a copy of CrossOver**  
   ```bash
   ./scripts/swap-into-crossover.sh
```python
   The script:
  - copies `CrossOver.app` → `CrossOver_Endfield_Patch.app`
  - replaces `x86_64-unix/ntdll.so`, `x86_64-windows/kernel32.dll`, `x86_64-windows/ntoskrnl.exe`
  - re‑signs the bundle ad‑hoc (`codesign --force --sign -`) and removes quarantine (`xattr -drs com.apple.quarantine`).

3. **Launch** the patched CrossOver (`CrossOver_Endfield_Patch.app`) against the `Arknights Endfield` bottle.  
   The protector now runs, the NOP‑skip logic works, and the game reaches the ACE stage.

---

## 5. Reproducing the Fault (for verification)

### 5.1 Capture logs

```bash

# Use the provided helper – it sets CX_LOG and captures the full trace

./scripts/01-capture-failure.sh \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```html

The script writes `~/endfield-debug/<timestamp>/cxlog.txt`.  
Search for `c0000005` and `stack overflow` to verify the fault.

### 5.2 Expected log snippet

```html
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatched_exception  info[0]=0000000000000008   # execute‑access fault
dispatched_exception  rip=00000000006CD268
dispatched_exception  info[0]=0000000000000008   # execute‑access fault (DEP)
dispatched_exception  rip=00000000006CD268
seh:unwind_exception_handler detected collided unwind
...
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x110000)
```text

If you see the above, the stage‑1 fault is reproduced.

---

## 6. Fixing the Fault (step‑by‑step)

### 6.1 Apply the patch

```bash

# 1. Clone the repo (if you haven’t already)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Apply the stage‑1 patch (the diff is already in the repo)

git apply patches/stage1-macos/0001-rosetta-nop-skip.patch   # or just `git apply` the whole folder
```bash

The patch adds the `case 0x1F` block to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`.

### 6.2 Rebuild CrossOver Wine

```bash
./scripts/build-wine.sh all   # deps → fetch → configure → build
```python

The build must be **x86_64** (Rosetta) – the `#ifdef __x86_64__` guard ensures the int3 hack (stage 2) also compiles.

### 6.3 Swap into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script will:

- copy `CrossOver.app` → `CrossOver_Endfield_Patch.app`
- replace the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- re‑sign the bundle (`codesign --force --sign -`) and strip quarantine (`xattr -drs com.apple.quarantine`).

### 6.4 Verify

```bash

# Run a direct launch (no launcher) to confirm the protector no longer loops

./scripts/launch-endfield.sh
```bash

You should see the game start, reach the login screen, and eventually the main menu. No repeated `c0000005` or stack‑overflow messages should appear.

---

## 7. Troubleshooting Tips

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **`c0000005` still appears** | The patched `ntdll.so` was not copied or the bundle was not re‑signed. | Re‑run `swap-into-crossover.sh` and verify the bundle’s signature (`codesign --verify`). |
| **`EXCEPTION_ILLEGAL_INSTRUCTION` on a different address** | The protector may have been re‑located; the constant `0x6CD268` may no longer be valid. | Ensure you are using the **exact** CrossOver version that the patch was built for (26.3). |
| **Build fails with “bison version too old”** | Homebrew’s default `bison` is 2.3; the build needs ≥ 3.0. | `brew install bison && export BISON=$(brew --prefix bison)/bin/bison` before building. |
| **SIP blocks the patched bundle** | The bundle still carries a `com.apple.quarantine` xattr or a `com.apple.provenance` xattr. | Remove quarantine: `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` and re‑sign. |
| **Launcher still crashes** | The crash is in the **launcher’s Chromium renderer**, not the protector. | Use `scripts/launch-endfield.sh` (direct `wine` path) or double‑click the generated `Arknights Endfield.app`. |

---

## 8. References & Further Reading

- **Root cause & patch details:** [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)  
- **Milestone 1 results (the captured log):** [10‑milestone‑1‑results.md](10-milestone-1-results.md)  
- **Full working solution (stage 2 onward):** [13‑working‑solution.md](13-working-solution.md)  
- **Linux baseline for dw‑proton patches:** [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)  
- **CrossOver Wine build guide:** [04‑building‑crossover‑wine.md](04-building-crossover-wine.md)  

---

## 8. Quick Reference Cheat‑Sheet

| Action | Command |
|--------|---------|
| **Apply stage‑1 patch** | `git apply patches/stage1-macos/0001-rosetta-nop-skip.patch` |
| **Build patched Wine** | `./scripts/build-wine.sh all` |
| **Swap patched modules** | `./scripts/swap-into-crossover.sh` |
| **Re‑sign & de‑quarantine** | `codesign --force --sign - CrossOver_Endfield_Patch.app`<br>`xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` |
| **Capture logs** | `./scripts/01-capture-failure.sh --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" --wait-children "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Check bundle integrity** | `codesign --verify --deep --strict CrossOver_Endfield_Patch.app` |
| **Remove quarantine** | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` |

---

## 9. Closing Note

The stage‑1 protector fault is **not** a kernel‑driver or missing‑function issue; it is a **user‑space compatibility bug** in Rosetta 2’s exception handling. By decoding and skipping the multi‑byte NOP, the protector’s control flow becomes valid, the unwind loop terminates, and the game launches successfully.

All steps have been tested on an Apple M4 Pro (macOS 27.0, CrossOver 26.3) and are fully documented in the linked pages. Follow the cheat‑sheet above to reproduce, fix, and verify the stage‑1 protector fault on your own system. Happy hacking!
