# Linux vs macOS Comparison

> **Context:** This page compares the behaviour of **Arknights: Endfield** under Wine on **Linux** (via Proton / dw‑proton) and on **macOS** (via CrossOver on Apple Silicon). It explains why the Linux fix works, how the macOS failure differs, and what must be ported (or re‑invented) to make the game run on Mac.  
> **Audience:** Developers and advanced users familiar with Wine, CrossOver, and Apple Silicon.  
> **Related docs:** [13 — The working solution](13-working-solution.md) · [11 — Linux vs macOS log comparison](11-linux-vs-macos-comparison.md) · [02 — dw‑proton ACE patches](02-dwproton-ace-patches.md) · [12 — Stage 1 protector fault](12-stage1-protector-fault.md) · [07 — Rosetta 2 & Windows spoofing](07-rosetta-and-windows-spoofing.md)

---

## 1. The two platforms at a glance

| | Linux (Proton / dw‑proton) | macOS (CrossOver on Apple Silicon) |
|---|---|---|
| **Wine base** | Upstream Wine + Valve/dw‑proton patches | CodeWeavers’ `winecx` fork (`win32on64`) |
| **CPU execution** | Native x86_64 (or arm64 via Wine’s ARM64EC build) | x86_64 under **Rosetta 2** → arm64 |
| **32‑bit support** | Classic WoW64 (multilib) | `win32on64` (custom Clang thunks) |
| **Graphics backend** | DXVK / VKD3D → Vulkan → native GPU | **D3DMetal** (DX→Metal directly) or DXMT / DXVK+MoltenVK |
| **Sync primitives** | esync / fsync (eventfd / futex) | **MSync** (Mach semaphores) |
| **Anti‑cheat patches** | dw‑proton set (int3 spoof, ntoskrnl backports, QPC timing) | Same patches **plus** two novel Rosetta 2 fixes |

The most important difference: on macOS the entire x86_64 Wine process runs inside Apple’s **Rosetta 2** translation layer, which introduces extra exception‑handling and timing behaviour that does not exist on native Linux.

---

## 2. Failure modes – what actually crashes

### 2.1 Linux (stock Wine, before dw‑proton)

On Linux the game gets **relatively far** before failing. The documented abort is a clean Wine relay error:

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```python

or, in another report:

```python
wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting
```python

These are **missing‑export aborts** – Wine’s debugger stops the process gracefully. The ACE kernel driver (`ACE‑BASE.sys`) actually loads (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), DXVK initialises on the GPU, and *then* the unimplemented function is hit. This is exactly the class of problem dw‑proton’s `b816be489` commit fixes.

### 2.2 macOS (stock CrossOver, no patches)

On macOS the game **never reaches ACE**. Instead it dies inside `EndfieldBase.dll` (the VMProtect/TenProtect “tpshell” protector) with a very different signature:

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute‑access fault
dispatch_exception  rip=00000000006cd268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```html

The protector jumps to a **constant unmapped address** (`0x6CD268`), Wine delivers an execute‑fault, the protector’s SEH handler re‑enters itself, and after 273 iterations the stack overflows. This is **not** a missing‑export abort – it is an exception‑dispatch loop that is **macOS‑specific** and is **not** fixed by any public Linux patch.

> **Key takeaway:** The Linux fix (dw‑proton) addresses **stage 2** (ACE init). The macOS blocker is an **earlier, stage‑1** fault in the protector itself.

---

## 3. The two‑stage model

Understanding the difference requires splitting the game’s startup into two stages:

```bash
STAGE 1 – Protector self‑check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
   ├─ Linux:  PASSES.  The relocated protector runs its exception‑based control flow
   │          correctly and proceeds to ACE init.
   └─ macOS:  FAILS HERE.  Execute‑fault at 0x6CD268 → collided‑unwind loop
              → stack overflow.  ← WE ARE STUCK HERE.  Not fixed by dw‑proton.

STAGE 2 – ACE init (ace‑base.sys shim + KiUser* dispatcher detection + timing)
   ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
   │          → THIS is what dw‑proton b816be489 fixes.
   └─ macOS:  UNREACHED – we never get here.
```bash

The dw‑proton patch set actually **spans both stages**:

- The **int3 `KiUser*Dispatcher` spoof** targets **tpshell** (`EndfieldBase.dll`) – it is a **stage‑1 fix candidate**.
- The **ntoskrnl em‑backports** target **stage 2** (ACE kernel shim) – they are irrelevant until stage 1 clears.

---

## 4. What must be ported from Linux to macOS

The following table summarises which dw‑proton patches are needed and how they behave under Rosetta 2.

| Patch | Purpose | On Linux (x86_64) | On macOS (x86_64 under Rosetta) |
|---|---|---|---|
| **int3 `KiUser*Dispatcher` spoof** (`dlls/kernel32/module.c`) | Defeats tpshell’s `GetProcAddress` probe of `KiUserApcDispatcher` / `KiUserCallbackDispatcher`. Returns a naked `int3` stub. | ✅ Works. Guarded by `#ifdef __x86_64__`. | ✅ Compiles (x86_64 build). **Potentially the stage‑1 fix.** |
| **ntoskrnl em‑backports** (18 functions) | Implements/stubs kernel routines ACE’s driver calls. | ✅ Works. Portable C. | ✅ Works. Portable C. |
| **`NtDelayExecution` QPC reimplementation** (`dlls/ntdll/unix/sync.c`) | Replaces relative waits with `QueryPerformanceCounter` busy‑select for timing‑sensitive ACE. | ✅ Works. | ⚠️ **Risk:** Rosetta 2 + MSync may perturb timing. |
| **`wdfldr.sys` stubs** | Windows Driver Framework loader stubs for `ace‑base.sys`. | ✅ Works. | ✅ Works. |
| **`KeGetCurrentIrql` stub** | IRQL stub. | ✅ Works. | ✅ Works. |
| **wintrust bypass** (historical) | Hid `winex11.drv` / `winewayland.drv` from ACE’s signature check. | Removed from dw‑proton. | **macOS‑irrelevant** – CrossOver uses `winemac.drv`. |

### 4.1 The int3 stub – the most arch‑fragile patch

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

static BOOL needs_int3_hack(void)
{
    /* matches Endfield.exe or EM‑Win64‑Shipping.exe, or PROTON_ENABLE_INT3_HACK=1 */
    ...
}

# endif

```python

Because it is guarded by `#ifdef __x86_64__`, it **only** compiles into an x86_64 Wine build. On macOS, the DIY FOSS build (and CrossOver 26.3) produces exactly that – an x86_64 binary running under Rosetta 2. A future **native arm64** CrossOver would **not** contain this hack, and a port would need an ARM equivalent (e.g. `brk #0`).

> **Note:** The original patch comment `/* workaround for tpshell */` was **removed** in current dw‑proton sources. Do not grep for it.

---

## 5. Rosetta 2 – two novel macOS‑specific fixes

The macOS build requires **two additional patches** that have no Linux counterpart. Both live in `dlls/ntdll/unix/signal_x86_64.c`.

### 5.1 Rosetta faults on a multi‑byte NOP (`0F 1F`)

VMProtect emits huge numbers of `0F 1F` multi‑byte NOPs (e.g. `0F 1F C1` = `nop ecx`). Under Rosetta 2 some forms of `0F 1F` raise an illegal‑instruction fault, triggering an SEH loop.

**Fix:** In `segv_handler`, extend the existing `handle_cet_nop` hack (which already handles `0F 1E` CET‑space NOPs) with a `case 0x1F` that decodes the NOP length and advances `RIP` past it.

```c
case 0x1F:
{
    /* decode modrm, optional SIB, displacement; advance RIP */
    ...
    break;
}
```text

### 5.2 Rosetta mis‑classifies a privileged instruction (`mov reg, cr3`)

ACE’s driver reads `CR3` (`mov rbx, cr3`) as an anti‑VM probe. On real x86 this causes a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an *invalid‑opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, which ACE rejects (“driver error 13”).

**Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behaviour.

---

## 6. Graphics backend differences

| | Linux (Proton) | macOS (CrossOver) |
|---|---|---|
| **Default renderer** | Vulkan (native) | Vulkan (via MoltenVK) – **experimental** |
| **Recommended** | DXVK (DX11→Vulkan) | **D3DMetal** (DX11→Metal directly) |
| **DirectX 12** | vkd3d → Vulkan → GPU | vkd3d → Vulkan → MoltenVK (**white screen** – DXIL shaders fail) |
| **Upscaling** | DLSS (NVIDIA) / FSR | **DLSS via MetalFX** (adapter spoofed as NVIDIA) |

On macOS the game **must** be forced into DirectX 11 mode (`-force-d3d11` or the launcher’s “Launch with DirectX 11”). The D3DMetal backend then translates DX11 straight to Metal with no intermediate hop, giving the best stability and performance.

---

## 7. Timing and synchronisation

ACE is **timing‑sensitive**. dw‑proton’s `NtDelayExecution` QPC patch was validated on Linux x86_64, but under Rosetta 2 + MSync the timing may diverge. This is an open risk (see [08 — Risks](08-risks-unknowns-open-questions.md)) and may require further tuning after the game launches.

---

## 8. Summary – what the comparison tells us

1. **The Linux fix (dw‑proton) is necessary but not sufficient for macOS.** It solves stage 2 (ACE init) but does not address the stage‑1 protector fault that appears first on macOS.
2. **The stage‑1 fault is a Rosetta 2 / Wine‑on‑macOS compatibility bug**, not a missing kernel function. It may be fixable by the int3 `KiUser*Dispatcher` spoof, or it may require a deeper change to Wine’s exception‑delivery path.
3. **Two extra Rosetta 2 fixes** (NOP skip + privileged‑instruction reclassification) are unique to the macOS port and are already implemented in the project’s patch set.
4. **The graphics path is fundamentally different** – D3DMetal on macOS vs. DXVK+Vulkan on Linux – and the game must be forced into DX11 mode on Mac.

---

## 9. Related documentation

| Doc | What it covers |
|---|---|
| [13 — The working solution](13-working-solution.md) | The final working patch set and deployment. |
| [11 — Linux vs macOS log comparison](11-linux-vs-macos-comparison.md) | Detailed log‑sample analysis of the two failure modes. |
| [02 — dw‑proton ACE patches](02-dwproton-ace-patches.md) | Verbatim patch inventory and architecture‑portability matrix. |
| [12 — Stage 1 protector fault](12-stage1-protector-fault.md) | Deep dive into the `0x6CD268` execute‑fault and the Rosetta NOP bug. |
| [07 — Rosetta 2 & Windows spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta’s detection surface and Wine‑hiding levers. |
| [04 — Building CrossOver Wine from source](04-building-crossover-wine.md) | How to build the x86_64 Wine that makes the `#ifdef __x86_64__` patches compile. |
| [06 — Graphics and GPTK](06-graphics-and-gptk.md) | Backend selection, GPTK4, and the DirectX‑11 rule. |

---

## 10. Quick reference – the three‑layer fix

```text
Layer 1 (macOS‑only)   Rosetta 2 signal fixes        → signal_x86_64.c
Layer 2 (both)         dw‑proton int3 spoof           → kernel32/module.c
Layer 3 (both)         ntoskrnl backports + QPC sync  → ntoskrnl.exe, sync.c
```text
