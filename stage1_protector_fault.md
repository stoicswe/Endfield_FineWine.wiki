# stage1_protector_fault

> **Status:** Solved (2026-07-14) – the fault is caused by Rosetta 2 mis‑interpreting VMProtect/TenProtect NOP instructions and is fixed by decoding multi‑byte NOPs and handling privileged instructions. The full solution is documented in [13-working-solution.md](13-working-solution.md).

---

## Overview

### What is the stage 1 protector fault?

- **Definition:** The *stage 1* protector is the **VMProtect/TenProtect “tpshell”** anti‑tamper layer (`EndfieldBase.dll`).  
- **Symptom:** The game crashes with a repeated **execute‑fault** (`c0000005`) at a constant address (`0x6CD268`) before the **ACE (Anti‑Cheat Expert)** anti‑cheat can load. The game never reaches the login screen.  
- **Why it matters:** Without fixing this, Endfield is completely unplayable on macOS under CrossOver, even though the ACE anti‑cheat itself is fully functional on Linux/Proton.

### Why it matters for Endfield

- ACE anti‑cheat is **user‑mode only**; it cannot load the real Windows kernel driver (`ACE-BASE.sys`).  
- The stage 1 protector runs **before** ACE, so if it fails the game never reaches the point where ACE can be loaded.  
- The fix is **user‑space only** – no kernel driver changes are required, making it a perfect candidate for the Endfield‑FineWine compatibility layer.

---

## Root Cause

### The Rosetta 2 translation bug

1. **VMProtect/TenProtect** emits **multi‑byte NOP instructions** (`0F 1F` followed by a mod‑rm/SIB byte and optional displacement).  
2. **Rosetta 2** raises an **`EXCEPTION_ILLEGAL_INSTRUCTION`** (`c000001d`) on a *plain* NOP (`0F 1F`) because its exception handler only knows about the single‑byte `0F 1E` NOP (`nop ecx`).  
3. The exception handler (`segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`) re‑enters itself, creating a **collided unwind loop** that eventually causes a **stack overflow** and aborts the process.  

The fault occurs **inside `EndfieldBase.dll`** (the tpshell protector) at address `0x6CD268`, after a series of anti‑debug `NtQueryInformationProcess` probes.

### How the fault manifests

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatched_exception info[0]=0000000000000008   # execute‑access fault
... (collided unwind) ...
seh:unwind_exception_handler detected collided unwind
... (re‑enters handler) ...
err:virtual:virtual_setup_exception stack overflow 1984 bytes
```text

The game repeatedly crashes, the process is killed, and a new instance is launched – a loop that never reaches ACE.

---

## The Fix

### Two Rosetta 2 bug fixes (the “novel discoveries”)

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** (patches/x64/stage1-macos/):

| Fix | What it does | Why it matters |
|-----|--------------|----------------|
| **1. NOP‑skip** | Decodes the length of a multi‑byte NOP (`0F 1F /0`, `0F 1F /1`, …) and advances `RIP` past the whole instruction. | The NOP has **zero side‑effects**; skipping it removes the illegal‑instruction fault. |
| **2. Privileged‑instruction detection** | Calls Wine’s `is_privileged_instr()` on the faulting instruction; if it is `mov rbx, cr3` (or any privileged opcode) it delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. | ACE expects `EXCEPTION_PRIV_INSTRUCTION` for `mov rbx, cr3`; the wrong code caused ACE to abort with “driver error 13”. |

Both fixes are **general** – they apply to any VMProtect/TenProtect‑protected title under CrossOver on Apple Silicon.

### Stage 2 (dw‑proton) complement

The stage 2 patches (int3‑stub `KiUser*Dispatcher` spoof) are applied **after** stage 1 and are required for ACE to load. They are documented in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md).

---

## How to Apply the Fix

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **CrossOver version** | 26.3 or newer (Wine 11.0). |
| **Patched Wine build** | Must be **x86_64** (Rosetta 2) – the int3 hack only compiles for `__x86_64__`. |
| **Homebrew / Xcode CLT** | `brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig` and `xcode-select --install`. |
| **Git** | Clone the Endfield_FineWine repository. |

### Step‑by‑step guide

1. **Install dependencies**  

   ```bash

# Homebrew (Apple Silicon)

   brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Xcode command‑line tools

   xcode-select --install
```bash

2. **Clone the repository**  

   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```bash

3. **Build the patched Wine**  

   ```bash
   ./scripts/build-wine.sh all
```bash

   *This builds a minimal 64‑bit Wine under Rosetta 2, matching the CrossOver ABI.*

4. **Apply the stage 1 patches**  

   ```bash
   git apply patches/x64/stage1-macos/
```bash

   The patch adds the two Rosetta 2 bug fixes to `dlls/ntdll/unix/signal_x86_64.c`.

5. **Swap the patched modules into CrossOver**  

   ```bash
   ./scripts/swap-into-crossover.sh
```bash

   This copies the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the patched CrossOver bundle and re‑signs the app.

6. **Re‑sign and de‑quarantine**  

   ```bash
   xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
   codesign --force --sign - CrossOver_Endfield_Patch.app
```bash

7. **Launch the game**  

  - Open the **Gryphline launcher** (the Gryphline app inside the patched CrossOver bottle).  
  - Choose **Launch with DirectX 11** from the dropdown next to the **Start** button.  
  - The game should now reach the login screen and be playable.

### Verification checklist

| Check | How to verify |
|-------|---------------|
| **No `c0000005` loop** | `CX_LOG` (`cxlog.txt`) should contain **0** occurrences of `collided unwind` or `stack overflow`. |
| **ACE loads** | `ACE-Service64.exe` appears in the process list (`ps -A | grep ACE`). |
| **Login screen renders** | The game reaches the terms notice and login panel without crashing. |
| **Graphics backend** | `CX_GRAPHICS_BACKEND` in the bottle is `d3dmetal` (or `dxmt` if you prefer). |
| **Debug logging** | Run with `CX_DEBUGMSG=+loaddll,+seh,+relay` and verify that `d3d11.dll` loads without “missing entry point” errors. |

---

## Known Issues & Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `c0000005` still present after patching | NOP‑skip patch not applied or applied to wrong `ntdll.so` | Re‑run `git apply patches/x64/stage1-macos/` and verify the patched `ntdll.so` is used (check its hash). |
| ACE fails to load (`driver error 13`) | Stage 2 (dw‑proton) patches missing or int3 hack not applied | Apply the full dw‑proton patch set (`patches/x64/stage2-dwproton/`) and ensure `PROTON_ENABLE_INT3_HACK=1` is set if needed. |
| Game crashes after login | Wrong graphics backend (DX12) or missing `-force-d3d11` flag | Set `CX_GRAPHICS_BACKEND=dxmt` or `d3dmetal` and add `-force-d3d11` to launch arguments. |
| `CX_LOG` shows no output | CrossOver wrapper overwrites `WINEDEBUG`; use `--debugmsg` instead of `WINEDEBUG` env var. | Use `./scripts/01-capture-failure.sh` with `--debugmsg +loaddll,+seh,+relay`. |
| Bundle fails to launch (damaged) | Signature seal missing or `com.apple.provenance` xattr present | Re‑run the **swap‑into‑crossover.sh** script; it re‑signs and removes the quarantine flag. |

### Common error messages

- **`c0000005` still present** → Verify the NOP‑skip patch is applied to the **exact** `ntdll.so` used by the patched CrossOver (the one in `build/wine-build64/x86_64-unix/ntdll.so`). |
- **`unimplemented function ntoskrnl.exe.<name>, aborting`** → Stage 2 patches missing; ensure dw‑proton patches are applied and the bottle backend matches the Wine version. |
| **`ACE-Service64.exe` never appears** → ACE cannot find the required `ntoskrnl.exe` exports → verify that the `ntoskrnl.exe` module is present in `lib/wine/x86_64-windows/`. |

---

## Related Documentation

| Page | What you’ll find |
|------|----------------|
| **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** | Detailed investigation, prior art, and the exact exception sequence. |
| **[13-working-solution.md](13-working-solution.md)** | Full end‑to‑end solution, post‑mortem, and lessons learned. |
| **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** | Full inventory of dw‑proton ACE patches (stage 2). |
| **[04-building-crossover-wine.md](04-building-crossover-wine.md)** | How to build patched Wine from source (step 4). |
| **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** | Detailed steps for swapping modules into CrossOver. |
| **[10-milestone-1-results.md](10-milestone-
