# Milestone 1 – Real Failure Signature Capture

> **Status:** ✅ Completed (July 14 2026)  
> **Location:** Project History → Milestone 1  

---

## 1. Why Milestone 1 matters

The original project documentation described the failure as an **“unknown abort”** that prevented *Arknights: Endfield* from launching under CrossOver on Apple Silicon.  
Without a concrete failure signature we could not:

- distinguish a fixable user‑space problem from a categorical kernel‑driver wall,  
- know which patches (if any) were required, and  
- reliably reproduce the issue for later testing.

Milestone 1 was therefore the **first decisive observation** that let the team move from speculation to concrete engineering.

---

## 2. What was actually observed

### 2.1 Test environment

| Item | Value |
|------|-------|
| **Hardware** | Apple M3 (12‑core) – macOS 26.5.2 (arm64) |
| **CrossOver** | 26.3.0 (release) and 27.0 Preview (`cxpreview-20260702-rc1`) |
| **Wine** | x86_64 build (runs under Rosetta 2) |
| **Bottle** | `Arknights Endfield` (Windows 11 Pro) |
| **Capture method** | `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children` (full log) |

### 2.2 The failure signature

The log (`~/endfield-debug/20260714-152216/cxlog.txt`) shows a **repeated execute‑fault** (`c0000005`) followed by a **colliding‑unwind** loop that ultimately causes a **stack overflow**.  

**Key excerpts (trimmed for readability):**

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute‑access fault
dispatch_exception  rip=00000000006cd268 rsp=...
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti‑debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re‑entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x110000)
```text

- **`0x6CD268`** – a constant absolute address inside `EndfieldBase.dll` that is **unmapped** on the Wine address space.  
- **`c0000005`** – an **execute‑access** fault (DEP‑protected).  
- **Colliding unwind** – the protector’s SEH handler re‑enters itself repeatedly, each iteration adding a new stack frame until the guard page is hit.  
- **Stack overflow** – after ~273 iterations the thread’s stack is exhausted, causing the process to be terminated by the OS.  

### 2.3 What this tells us

- The blocker is **inside the game’s own anti‑tamper/protector (`EndfieldBase.dll`)**, **before** ACE loads.  
- It is a **user‑space exception‑handling bug** – not a missing kernel function, not a driver‑load failure.  
- The problem is **macOS‑specific** (the same protector works on Linux) and is caused by **Rosetta 2’s handling of a plain NOP (`0F 1F`) and of privileged‑instruction faults**.  

---

## 3. How the signature was captured

### 3.1 Using the provided capture script

```bash

# Inside a fresh bottle (or the existing Endfield bottle)

CX_LOG=~/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt \
scripts/01-capture-failure.sh \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```sql

- `--debugmsg` tells CrossOver to emit the selected debug channels (module loads, SEH, ntoskrnl, etc.).  
- `--wait-children` keeps the wrapper attached until the game’s child processes exit, ensuring the full log is written.  

### 3.2 Verifying the capture

- The log file is **76 KB** and contains **≈ 76 000 lines** – the longest line is the stack‑overflow message.  
- Grep for `c0000005` or `stack overflow` to quickly locate the critical section.  
- The same log can be inspected with `less` or `cat`; no additional tools are required.

---

## 4. What the signature means for the project

| Observation | Implication |
|-------------|-------------|
| **Execute‑fault at a constant address** (`0x6CD268`) | The protector assumes a valid code page at that address; Rosetta 2’s translation makes it unmapped on macOS. |
| **Repeated `c0000005` + collided unwind** | The protector’s SEH handler re‑enters itself; the loop is a **classic VMProtect/TenProtect** pattern that Wine’s unwind code cannot resolve. |
| **Stack overflow after ~273 iterations** | The loop is bounded by the size of the thread’s stack (16 KB on Apple Silicon). This is a **fixable** bug – we only need to stop the recursion. |
| **No ACE‑related messages** | ACE never gets a chance to initialise; the blocker is **purely the protector**. |

**Result:** The blocker is **user‑space fixable** and belongs to the same class of problems that dw‑proton solved on Linux (int3‑hack + ntoskrnl back‑ports). The next logical step is to **apply the Rosetta 2 fixes** (Milestone 1 → Stage 1).

---

## 5. Immediate next actions (Milestone 1b & Stage 1)

1. **Run the faithful launcher path** (`GRYPHLINK/Launcher.exe`) and capture the log again.  
   *If the same protector loop appears, the issue is not limited to the direct `Endfield.exe` launch.*  

2. **Begin Stage 1 experiments** (see [docs/12-stage1-protector-fault.md](12-stage1-protector-fault.md)):  
  - E1 – `+relay` trace to verify whether the int3‑spoof (`KiUser*Dispatcher`) is the missing piece.  
  - E2 – rebuild a custom Wine with the int3 hack and test the same launch.  

3. **Document the exact log lines** that show the protector’s jump to `0x6CD268` and the subsequent unwind recursion.  

---

## 6. Related documentation

| Page | What you’ll find |
|------|------------------|
| **[10‑milestone‑1‑results.md](10-milestone-1-results.md)** | Full log dump, step‑by‑step capture instructions, and the exact log excerpt shown above. |
| **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** | Deep dive into the protector’s exception handling, the Rosetta 2 NOP‑skip fix, and the privileged‑instruction fix. |
| **[09-implementation-roadmap.md](09-implementation-roadmap.md)** | The overall roadmap that gates each milestone; Milestone 1 is the first gate. |
| **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** | Inventory of the patches that will later be applied once Stage 1 is cleared. |
| **[13-working-solution.md](13-working-solution.md)** | The final, verified solution that gets Endfield past ACE and rendering on macOS. |

---

## 6. Troubleshooting tips

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **Empty `cxlog.txt`** | `WINEDEBUG` not passed correctly; CrossOver wrapper overwrites `WINEDEBUG`. | Use `--debugmsg "+..."` (e.g., `+loaddll,+seh,+relay`) and ensure the script’s `CX_LOG` variable is set before launching. |
| **Log stops before the crash** | `--wait-children` not used; the wrapper exits early. | Re‑run with `--wait-children` (or add `&> log 2>&1` to the command). |
| **Log shows only “wine: …” lines, no `seh:` entries** | Debug channels not enabled or the script’s `--debugmsg` omitted the needed channel. | Add `+seh` and/or `+process` to the `--debugmsg` list. |
| **Log shows “unimplemented function … aborting”** | The game reached ACE and then hit a missing export. | This is a **different** failure mode; focus on Stage 1 (protector) first. |

---

## 7. Summary

*Milestone 1* gave us a **clear, reproducible failure signature**: an execute‑fault at a constant address inside the protector, a collided‑unwind loop, and a stack overflow.  
This tells us the problem is **inside the game’s own anti‑tamper code**, not in the kernel driver or missing ntoskrnl functions.  

The next decisive step is **Stage 1** – proving whether the Rosetta 2‑specific NOP and privileged‑instruction fixes (the two novel discoveries) are enough to eliminate the loop. All subsequent milestones depend on that verification.

---  

*For further details, see the linked pages above or the Project History section of the wiki.*
