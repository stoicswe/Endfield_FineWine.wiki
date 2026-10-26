# Linux vs macOS Comparison

## Overview

This page compares the execution of **Arknights: Endfield** on Linux (via dw-proton/Proton) versus macOS (via CrossOver on Apple Silicon). Understanding these differences is essential to appreciating why the macOS port required additional novel fixes beyond the Linux work.

> **Bottom line:** Linux succeeds with dw-proton's ACE patches. macOS requires those same patches **plus** two novel Rosetta 2 signal-handling fixes that address macOS-specific exception delivery behavior.

---

## Quick Comparison

| Aspect | Linux (dw-proton) | macOS (CrossOver + FineWine) |
|---|---|---|
| **Wine base** | Proton / dw-proton (Wine 11.0) | CrossOver 26.3 (Wine 11.0 fork) |
| **CPU translation** | Native x86_64 | x86_64 under **Rosetta 2** → arm64 |
| **32-bit support** | WoW64 (multi-process) | `win32on64` (single-process, custom Clang) |
| **Graphics backend** | DXVK → Vulkan → native | D3DMetal / DXMT → Metal |
| **Synchronization** | esync / fsync (eventfd/futex) | MSync (kqueue / Mach semaphores) |
| **GUI driver** | `winex11.drv` / `winewayland.drv` | `winemac.drv` (Cocoa/Quartz/Metal) |
| **Anti-cheat status** | ✅ Working (dw-proton patches) | ✅ Working (dw-proton + Rosetta fixes) |

---

## Architecture Divergence

### 32-on-64: WoW64 vs win32on64

The most fundamental architectural difference between the two platforms:

**Linux (WoW64):**
- Classic multi-process WoW64 architecture
- 32-bit and 64-bit code run in separate processes
- Uses standard upstream Wine WoW64 machinery
- No custom compiler required

**macOS (win32on64):**
- Apple removed all 32-bit code and libraries starting with macOS 10.15 Catalina
- CrossOver's solution: `win32on64` runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on the i386 LDT (local descriptor table) kernel feature
- Requires a **custom-patched Clang/LLVM** that emits thunk code to marshal calls across the 32/64-bit boundary
- Stock upstream LLVM/Clang **cannot** build `--enable-win32on64`

```bash

# Linux: standard multi-process WoW64

# (no special compiler needed)

# macOS: custom-patched toolchain required

./configure --enable-win32on64

# Requires CodeWeavers' modified clang/LLVM

```yaml

> ⚠️ **Note:** `win32on64` is architecturally different from Microsoft/Wine WoW64. It is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

### CPU Translation Layer

| | Linux | macOS |
|---|---|---|
| **Execution** | Native x86_64 on Intel/AMD | x86_64 → **Rosetta 2** → arm64 |
| **CPUID vendor** | `GenuineIntel` (real) | `GenuineIntel` (translated) |
| **Brand string** | Real CPU brand | Contains `VirtualApple` |
| **AVX support** | Full AVX-512 | AVX/AVX2 (macOS 15+), **no AVX-512** |
| **Exception delivery** | Linux signals | Mach exceptions → BSD signals |

The Rosetta 2 translation layer is the source of the two novel bugs discovered by this project (see below).

---

## Graphics Stack Comparison

### Linux Path

```text
DirectX 11 → DXVK → Vulkan → Native Vulkan driver → GPU
DirectX 12 → vkd3d → Vulkan → Native Vulkan driver → GPU
```text

### macOS Path

```text
DirectX 11 → D3DMetal / DXMT → Metal → Apple Silicon GPU
DirectX 12 → D3DMetal → Metal 4 → Apple Silicon GPU
Vulkan → MoltenVK → Metal → Apple Silicon GPU
```text

**Key difference:** Linux translates DirectX → Vulkan → GPU natively. macOS translates DirectX → Metal directly (D3DMetal/DXMT), or Vulkan → Metal via MoltenVK. There is no native Vulkan on Apple Silicon.

### Backend Options in CrossOver 26

| Backend | Source | Best for |
|---|---|---|
| **D3DMetal** | Apple GPTK / CrossOver bundled | DX11 + DLSS via MetalFX |
| **DXMT** | 3Shain/dxmt (open source) | DX11, lower memory usage |
| **DXVK** | DXVK + MoltenVK | Fallback, extra Vulkan hop |
| **Wine (wined3d)** | Stock Wine | Last resort |

---

## Failure Mode Comparison

This is the most important difference. The failure signatures are fundamentally different between the two platforms.

### Linux Failure: Clean Missing-Function Abort

On Linux, when dw-proton's patches are not applied, the game fails with a **clean, graceful abort**:

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**Characteristics:**
- Single thread → Wine's debugger pop-up
- ACE has already loaded (`\Device\ACE-BASE` created)
- DXVK/Vulkan has initialized on the GPU
- The failure is a **missing NT kernel export** that dw-proton's em-backports provide

### macOS Failure: Protector Exception Loop

On macOS with stock CrossOver, the game fails **much earlier** with a completely different signature:

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```bash

**Characteristics:**
- Fails **before** ACE even loads
- Inside `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector)
- Execute-fault at a **constant address** `0x6CD268`
- Protector's SEH handler re-enters itself ~273 times
- Eventually dies from stack exhaustion
- Process then relaunches and loops

### Side-by-Side

| | Linux (stock Wine) | Linux (dw-proton) | macOS (stock) | macOS (FineWine) |
|---|---|---|---|---|
| **Protector (tpshell)** | ✅ Passes | ✅ Passes | ❌ Exception loop | ✅ Passes |
| **ACE loads** | ❌ Missing export | ✅ Passes | ❌ Never reached | ✅ Passes |
| **Graphics** | ✅ DXVK/Vulkan | ✅ DXVK/Vulkan | N/A | ✅ D3DMetal/DXMT |
| **Gameplay** | ❌ | ✅ | ❌ | ✅ |

---

## The Two-Stage Model

The execution can be understood as two independent stages:

```bash
STAGE 1 — Protector (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
  ├─ Linux:  PASSES on stock Wine
  └─ macOS:  FAILS on stock CrossOver ← FineWine fixes this

STAGE 2 — ACE Anti-Cheat (kernel driver + user-mode)
  ├─ Linux:  FAILS on stock Wine ← dw-proton fixes this
  └─ macOS:  FAILS on stock CrossOver ← dw-proton + FineWine fix this
```text

### Why Stage 1 Differs

On Linux, the protector's exception-based control flow (VMProtect deliberately triggers execute-faults and drives control through SEH handlers) works correctly under native x86_64 Wine.

On macOS, the same code runs under **Rosetta 2 translation**, which handles exceptions differently. This is the source of the two novel bugs:

---

## The Two Novel Rosetta 2 Fixes

These are the discoveries that make the macOS port possible. They have **no Linux equivalent** because Linux doesn't use Rosetta 2.

### Fix 1: Multi-byte NOP (`0F 1F`) Fault

**Problem:**
VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing an infinite recursive fault loop.

**Fix:**
When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In dlls/ntdll/unix/signal_x86_64.c — segv_handler
case 0x1F:  // 0F 1F multi-byte NOP
    // Decode NOP length and skip past it
    // (mod/rm byte, optional SIB, optional displacement)
    rip += decoded_length;
    break;
```text

**Why it matters:** This is a general CrossOver-on-Apple-Silicon bug affecting any VMProtect/TenProtect-protected game, not just Endfield.

### Fix 2: Privileged Instruction (`mov cr3`) Classification

**Problem:**
The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:**
In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In dlls/ntdll/unix/signal_x86_64.c — segv_handler
if (is_privileged_instr(faulting_address)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux #GP behavior)
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
} else {
    // Default: EXCEPTION_ILLEGAL_INSTRUCTION
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```text

**Why it matters:** This makes ACE's anti-VM check pass completely on macOS.

---

## dw-proton Patch Port: What Carries Over

The dw-proton patches that work on Linux also work on macOS, with one critical caveat:

### The int3 Spoof (`#ifdef __x86_64__`)

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    // Matches Endfield.exe or EM-Win64-Shipping.exe
    // Or force-enabled with PROTON_ENABLE_INT3_HACK=1
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

| Build Target | int3 Hack Compiles? |
|---|---|
| Linux x86_64 (dw-proton) | ✅ Yes |
| macOS x86_64 under Rosetta 2 (CrossOver) | ✅ Yes |
| macOS native arm64 (future CrossOver) | ❌ No |

**The critical insight:** The DIY FOSS build produces x86_64 Wine binaries that run under Rosetta 2 — this is exactly the configuration where the `#ifdef __x86_64__` hack compiles in. A future native arm64 CrossOver would not include it.

### Patches That Carry Over Directly

| Patch | macOS Status |
|---|---|
| `NtDelayExecution` QPC timing | ✅ Portable C |
| 17 `ntoskrnl.exe` em-backports | ✅ Portable C |
| `wdfldr.sys` stubs | ✅ Portable |
| `KeGetCurrentIrql` stub | ✅ Portable |

---

## Rosetta 2 Detection Surface

ACE *could* theoretically detect the Rosetta 2 environment through:

| Tell | How ACE Could Detect | Mitigation |
|---|---|---|
| `VirtualApple` brand string | CPUID leaves 0x80000002-0x80000004 | Not currently needed |
| Missing AVX-512 | CPUID leaf 0x0D | Not currently needed |
| `Z:` drive mapping | Wine prefix default | Not currently needed |
| `HKCU\Software\Wine` registry | Registry enumeration | `HideWineExports` available |
| Wine-exported symbols | `LdrGetProcedureAddress` | `HideWineExports` patch |

**Current status:** dw-proton does **not** hide Wine exports for Endfield on Linux — ACE tolerates the telltale exports. Whether macOS/CrossOver needs the `HideWineExports` lever is an empirical question, not a known requirement.

---

## Synchronization Differences

| | Linux | macOS |
|---|---|---|
| **Primitive** | esync / fsync | MSync (Mach semaphores) |
| **Kernel** | eventfd / futex | kqueue / Mach semaphores |
| ** ACE timing sensitivity** | Validated on Linux x86_64 | ⚠️ May diverge under Rosetta 2 |

The `NtDelayExecution` QPC busy-wait was validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, the busy-wait timing may diverge, which is a known risk.

---

## Graphics: Why DX11 Is Recommended on Both

| Renderer | Linux | macOS |
|---|---|---|
| **DirectX 11** | ✅ DXVK → Vulkan | ✅ D3DMetal/DXMT → Metal |
| **DirectX 12** | ⚠️ vkd3d | ❌ White screen (DXIL fail) |
| **Vulkan** | ✅ Native | ✅ MoltenVK → Metal |

On both platforms, **DirectX 11 is the most-tested renderer** for Endfield. The game defaults to Vulkan/DX12, so `-force-d3d11` is required.

---

## Build & Deployment Comparison

### Linux (dw-proton)

```bash

# Prebuilt — no compilation needed

# Install via ProtonPlus / Heroic / Lutris

# dw-proton handles everything automatically

```python

### macOS (FineWine)

```bash

# Full build pipeline required

./scripts/build-wine.sh all          # 1. Build patched Wine (~20-60 min)
./scripts/swap-into-crossover.sh     # 2. Deploy into CrossOver copy
./scripts/create-bottle.sh           # 3. Create game bottle

# Then install game via CrossOver GUI

```text

**Key difference:** Linux users use prebuilt dw-proton. macOS users must build the patched Wine from source and swap modules into a CrossOver copy.

---

## Summary: What Made macOS Harder

1. **Rosetta 2 exception delivery** — The protector's exception-based control flow doesn't survive x86_64→arm64 translation. Two
