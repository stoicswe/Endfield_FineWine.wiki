# The Working Solution — How Endfield Runs on Apple Silicon

> **Status: ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and a base M4 with 16 GB (playable, memory-limited).
>
> **Arknights: Endfield** now runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This was universally considered impossible: CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work.

---

## Table of Contents

1. [What Works](#what-works)
2. [The Three Layers of the Blocker](#the-three-layers-of-the-blocker)
3. [Stage 1: The Protector Fault — Two Novel Rosetta 2 Bug Fixes](#stage-1-the-protector-fault)
4. [Stage 2: The ACE Anti-Cheat Port](#stage-2-the-ace-anti-cheat-port)
5. [Stage 3: The Surgical Module Swap](#stage-3-the-surgical-module-swap)
6. [Stage 4: Graphics Translation Pipeline](#stage-4-graphics-translation-pipeline)
7. [How to Verify the Solution](#how-to-verify-the-solution)
8. [Related Documentation](#related-documentation)

---

## What Works

| Component | State |
|---|---|
| **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) | ✅ Fully executes |
| **ACE anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` driver) | ✅ Fully passes — no more "driver error 13" |
| **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes |
| **Graphics via Apple D3DMetal** | ✅ Rendering through Metal |
| **Login screen** | ✅ Renders — the game is playable to account login |

> **Engine correction:** The runtime modules prove Endfield is **Unity IL2CPP** (2021.3.34f5), not Unreal Engine 5 as stated in the initial research phase.

---

## The Three Layers of the Blocker

Endfield was blocked by three independent layers. Each required a different class of fix:

```mermaid
flowchart TD
    subgraph Layer 1 — Protector
        A[Endfield.exe<br/>Unity IL2CPP] --> B[EndfieldBase.dll<br/>VMProtect/TenProtect]
    end
    subgraph Layer 2 — Anti-Cheat
        B --> C[ACE Anti-Cheat<br/>ACE-Base64.dll + ACE-BASE.sys]
    end
    subgraph Layer 3 — Graphics
        C --> D[Unity Renderer]
        D --> E[DirectX 11 / Vulkan / DX12]
    end
    subgraph Fixes
        F[Rosetta 2 signal fixes] -.-> B
        G[dw-proton ACE port] -.-> C
        H[Module swap + rpath] -.-> C
        I[DXMT → Metal pipeline] -.-> E
    end
```python

| Layer | Problem | Why Linux didn't have it |
|---|---|---|
| **1. Protector** | `EndfieldBase.dll` triggers execute-faults and drives control through its own SEH handlers; Wine's exception dispatch collides → infinite loop → stack overflow | Linux Wine's signal path recovers; macOS/Mach exceptions don't |
| **2. ACE** | ACE's kernel driver (`ACE-BASE.sys`) can't load under Wine; user-mode code calls `ntoskrnl.exe` exports that don't exist; probes for Wine | Linux Proton has `ntoskrnl.exe` stubs and the int3 dispatcher spoof |
| **3. Graphics** | Endfield defaults to Vulkan/DX12; both fail under CrossOver 26.3 (DX12 → `vkd3d` can't compile DXIL; Vulkan → MoltenVK swapchain bug) | Linux uses DXVK/vkd3d over native Vulkan |

---

## Stage 1: The Protector Fault

### The Failure Signature (Milestone 1)

On stock CrossOver, the game dies **before ACE even loads** — inside `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper layer:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes
```text

The protector jumps to a **constant invalid address `0x6CD268`** and tries to execute it. Its own SEH handler catches the fault but under Wine's dispatch **re-enters itself repeatedly** — 273× on one thread — until `virtual_setup_exception stack overflow`. The process then relaunches (anti-tamper watchdog behavior). No ACE module ever loads.

### The Root Cause: Rosetta Rejects a Plain NOP

Built a custom CrossOver-26.3 Wine, reproduced the fault, and instrumented the illegal-instruction handler to log the faulting bytes. The culprit was simpler than the AVX-512 hypothesis:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already had a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it had no case for `0F 1F`**. So the NOP fell through to `c000001d`. VMProtect emits `0F 1F` NOPs pervasively (23,227 fire in one launch), and each one Rosetta rejects.

### Fix 1: Skip Multi-Byte `0F 1F` NOPs

In `dlls/ntdll/unix/signal_x86_64.c`, add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
case 0x1F:  /* multi-byte NOP: 0F 1F /0..7 */
    /* decode modrm, optional SIB, displacement; advance rip */
    ...
    break;
```text

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`).

### Fix 2: Deliver `EXCEPTION_PRIV_INSTRUCTION` for Privileged Ops

ACE's driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

```c
/* In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION: */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    ...
}
```html

**Result:** ACE's anti-VM check passes completely.

> **Why this matters generally:** Both fixes are **general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## Stage 2: The ACE Anti-Cheat Port

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

### 1. `ntoskrnl.exe` Backports (17 Kernel Routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Category | Functions |
|---|---|
| **Guarded mutex primitives** | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` |
| **Process & session metadata** | `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName` |
| **Token & security** | `PsReferencePrimaryToken` |
| **Bug check callbacks** | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` |
| **Memory & thread tracking** | `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState` |

### 2. `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    /* Gate: Endfield.exe or EM-Win64-Shipping.exe, or PROTON_ENABLE_INT3_HACK=1 */
    ...
}
static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

⚠️ **Arch-fragile:** guarded by `#ifdef __x86_64__` — it only compiles into an **x86_64 Wine** (the Rosetta-translated build). A future native arm64 CrossOver would not include it.

### 3. `NtDelayExecution` via QPC Timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

Commit message: *"Some applications are very timing sensitive."*

---

## Stage 3: The Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name
