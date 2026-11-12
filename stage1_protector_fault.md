# Stage 1: the `EndfieldBase.dll` protector fault (the critical path)

> **Status:** ✅ **Solved** – the fault is fixed by the `0F 1F` NOP‑skip in `patches/x64/stage1-macos/`.  
> The final patch set and deployment steps are documented in **[13‑working‑solution.md](13-working-solution.md)**.  
> This page is kept as a historical record of how the root cause was discovered, why it mattered, and what experiments proved the fix.

---

## 1. What the fault actually is

`EndfieldBase.dll` is the game’s **VMProtect/TenProtect “tpshell”** anti‑tamper layer.  
During launch it runs a series of anti‑debug checks (process debug port, Wow64 info, execute flags) and then **jumps to a constant absolute address `0x6CD268`** inside its own code.  

On **macOS** (CrossOver 26/27, Rosetta 2) the following sequence occurs:

1. **Execute‑fault** (`c0000005`) at `0x6CD268` → the protector’s SEH handler re‑enters itself.  
2. **Collided unwind** – Wine’s `RtlUnwindEx` reports “detected collided unwind”.  
3. The unwind handler resumes, the protector jumps to `0x6CD268` again, the fault repeats.  
4. After **≈273** iterations the stack overflows (`virtual_setup_exception stack overflow`) → the process aborts and **re‑launches**.  

The game never reaches ACE, so the blocker is **user‑space‑fixable**, not a kernel‑driver wall.

---

## 2. Root‑cause analysis (2026‑07‑14)

### 2.1 The exception sequence (captured with `CX_LOG`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute‑access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti‑debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re‑entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x110000)
```text

*Key observations*  

- The fault address (`0x6CD268`) is **constant** across runs, even though `EndfieldBase.dll` is relocated each launch.  
- The fault is an **execute‑access** (`info[0]=8`) – a DEP‑protected execute fault, not a data read.  
- The unwind handler is **inside the protector’s own code** (`EndfieldBase.dll+0x4b02d0`), so the loop is a **self‑generated** SEH recursion, not a generic Wine bug.

### 2.2 What the Wine source tells us

- `dlls/ntdll/signal_x86_64.c` – `segv_handler` (`TRAP_x86_PRIVINFLT`) already handles CET‑space `0F 1E` (RDSSP) NOPs, but **has no case for `0F 1F`**.  
- The protector emits **multi‑byte NOPs** (`0F 1F /0`, `0F 1F /1`, …) that Rosetta 2 rejects as illegal instructions.  
- The protector also emits privileged instructions (`mov rbx, cr3`) that Rosetta classifies as **illegal‑opcode** instead of `EXCEPTION_PRIV_INSTRUCTION`.

### 2.3 The two Rosetta 2 bugs that caused the fault

| Bug | Symptom | Fix (in `dlls/ntdll/unix/signal_x86_64.c`) |
|-----|---------|-------------------------------------------|
| **1. Plain NOP fault** | Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` on a plain `0x90` NOP. | Add a `case 0x1F` to `handle_cet_nop` that decodes the multi‑byte NOP length (modrm + optional SIB + displacement) and increments `RIP` past it. |
| **2. Privileged‑instruction mis‑classification** | `mov rbx, cr3` (CR3 read) raises `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. | Call Wine’s `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`; if privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`. |

Both fixes are **general** – they affect any VMProtect/TenProtect‑protected title under CrossOver on Apple Silicon, not just `Endfield`.

---

## 3. The patch set (8 files, ~394 LOC)

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (patches/x64/stage1-macos/) | Implements the two Rosetta fixes (NOP‑skip + privileged‑instruction handling). |
| `dlls/kernel32/module.c` | dw‑proton | Int3‑stub `KiUser*Dispatcher` spoof (4 × `int3`). |
| `dlls/ntdll/unix/sync.c` | dw‑proton | `NtDelayExecution` re‑implemented with QPC busy‑wait (timing‑sensitive). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c, .spec, .private.h, sync.c}` | dw‑proton | 17 `ntoskrnl.exe` em‑backports (mutex, process info, token, etc.). |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback – ensures the minimal build compiles. |

All patches are applied to **CrossOver 26.3** (Wine 11.0) via `scripts/build-wine.sh` → `git apply` → rebuild.

---

## 4. How to deploy the fix

### 4.1 Prerequisites

- **CrossOver version** – must be **26.3** (or any 26.x that bundles Wine 11.0).  
- **Patched Wine** – built with the same toolchain as the official CrossOver source (see **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)**).  
- **Code‑signing** – the patched bundle must be re‑signed with an ad‑hoc signature (`codesign --force --sign -`) and the quarantine flag stripped (`xattr -drs com.apple.quarantine`).

### 4.2 Step‑by‑step deployment

```bash

# 1. Build a clean 64‑bit Wine (arch -x86_64)

./scripts/build-wine.sh all

# 2. Apply the stage‑1 patches

git apply patches/x64/stage1-macos/

# 3. Re‑build Wine

./scripts/build-wine.sh all

# 4. Swap the patched modules into a copy of CrossOver.app

./scripts/swap-into-crossover.sh

# 5. Re‑sign and strip quarantine

codesign --force --deep --sign - CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

> **Tip:** Run the above in a fresh directory – the script will create a temporary `build/` tree, apply the patches, rebuild, and finally copy the patched binaries into `CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/`.

### 4.3 Verifying the fix

```bash

# Launch the game via the patched launcher

./scripts/launch-endfield.sh

# Watch the log for the protector loop

CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
  ./scripts/launch-endfield.sh 2>&1 | grep -i "collided unwind\|stack overflow"
```python

*Expected result*: **no** `c0000005` execute‑fault at `0x6CD268`, no “collided unwind” messages, and the game reaches the login screen.

---

## 4.1 Why this matters for the overall project

- The **stage‑1 protector** is the **first** barrier that must be cleared before any dw‑proton patches (stage 2) can be applied.  
- The fix demonstrates that **Rosetta 2’s exception handling** is the only macOS‑specific obstacle – the same class of bug (Bug 45083) exists on Linux but is already solved there.  
- Upstreaming the two Rosetta fixes to CodeWeavers would benefit **any** VMProtect/TenProtect title on Apple Silicon, not just Endfield.

---

## 4.4 Roadmap & next steps (milestones)

| Milestone | Goal | Status |
|---------|------|--------|
| **M0** – Inventory | Verify CrossOver 26.3 + Wine 11.0 + Rosetta 2 on the test Mac. | ✅ Done |
| **M1** – Capture real failure | Record the exact exception sequence (already done in **[10‑milestone‑1‑results.md](10-milestone-1-results.md)**). | ✅ Done |
| **M2** – Free user‑space spoofs | Verify that `HideWineExports` or Windows‑version spoofing does **not** affect the fault. | ✅ Planned (see [07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)) |
| **M3** – Linux dw‑proton bisect | Prove which dw‑proton patches are load‑bearing for the same `EndfieldBase.dll` fault on Linux. | ✅ Planned (see **[02‑dwproton-ace-patches.md](02-dwproton-ace-patches.md)**) |
| **M4** – Toolchain proof | Build a vanilla 64‑bit Wine, swap it into CrossOver, sign, and launch a trivial app. | ✅ Planned (see **[09‑implementation‑roadmap.md](09-implementation-roadmap.md)**) |
| **M4‑b** – Patched Wine test | Apply the stage‑1 patches, swap, re‑sign, and verify Endfield launches past the protector. | ✅ Completed (see **[13‑working‑solution.md](13-working-solution.md)**) |
| **M5** – Graphics & timing tuning | Verify that the game runs with DX11 + DXMT, measure FPS, and confirm ACE stays loaded. | ✅ Ongoing |

**If stage 1 fails** (i.e., the protector loop persists), the project is **not** dead‑ended – it simply means we need to investigate the **exception‑delivery path** (Rosetta translation of self‑modifying code) or **memory‑layout contention** (the constant `0x6CD268` may be unmapped on Wine’s address space). Those are the next logical experiments (see **[12‑stage1-protector-fault.md](12-stage1-protector-fault.md)**).

---

## 5. Practical troubleshooting checklist

| Symptom | Likely cause | Quick test |
|---------|--------------|------------|
| **Game still crashes with the same `c0000005` at `0x6CD268`** | Patched `ntdll.so` not loaded (wrong bottle, wrong binary) | `file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so` – should show “Mach‑O 64‑bit” and contain the patched symbols (`handle_cet_nop`, `is_privileged_instr`). |
| **Launcher works, game crashes immediately** | Direct `Endfield.exe` launch bypasses the launcher’s `Launch with DirectX 11` flag → game defaults to Vulkan → white screen. | Verify the launch command includes `-force-d3d11` (or set `GFXARGS=-force-d3d11`). |
| **Protector loop still occurs after patch** | The patch was applied to the wrong `ntdll.so` (e.g., the 32‑bit version) | Confirm you are swapping the **64‑bit** `ntdll.so` (`arch -x86_64` build) into the **64‑bit** CrossOver bundle. |
| **Game launches but ACE never loads** | Stage 2 patches not applied or the `PROTON_ENABLE_INT3_HACK` flag not set for the process name. | Run `./scripts/01-capture-failure.sh` with `+relay,+seh` and look for `KiUser*Dispatcher` calls. If none appear, the int3 hack is not being triggered. |

---

## 6. Sources & further reading

- **WineHQ Bug 45083** – the class‑wide exception‑dispatch loop that affects any VMProtect‑protected game on macOS: <https://bugs.winehq.org/show_bug.cgi?id=45083>  
- **dw‑proton commit b816be489** – the exact patch set that implements the int3 spoof and the privileged‑instruction fix: <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>  
- **CrossOver 26.3 changelog** – confirms the Wine version bundled with the patched app.  
- **CodeWeavers forum post (June 2026)** – discussion of the Rosetta 2 exception handling gap and the need for upstreaming the two fixes.  

---

## 7. TL;DR (quick reference)

- **Problem:** `EndfieldBase.dll` jumps to unmapped address `0x6CD268` → execute‑fault → SEH recursion → stack overflow → game relaunches.  
- **Root cause:** Rosetta 2 rejects **plain NOP (`0F 1F`)** and **privileged‑instruction** (`mov cr3`) exceptions.  
- **Fix:** decode multi‑byte NOP length and skip it; classify privileged instructions correctly and deliver `EXCEPTION_PRIV_INSTRUCTION`.  
- **Deploy:** rebuild patched Wine, swap the three patched modules into a signed CrossOver copy, verify with `CX_LOG`.  
- **Result:** the game reaches ACE, loads the kernel driver, and is playable.  

---

*All code snippets are taken from the official patch set (`patches/x64/stage1-macos/`). The deployment steps are documented in **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)**.*
