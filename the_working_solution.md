# The Working Solution

> **How Arknights: Endfield runs on Apple Silicon macOS** — past the VMProtect/TenProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, into the login screen and gameplay.

---

## Overview

Arknights: Endfield was universally considered impossible on macOS. CodeWeavers rated it **"Installs, Will Not Run"** and the community consensus was that CrossOver + Endfield could not work. This project changed that.

The solution combines:

- **Two novel Rosetta 2 signal handling fixes** — discovered by this project
- **A port of the Linux dw-proton anti-cheat patches** — adapted for CrossOver's Wine 11.0
- **Surgical module replacement** — swapping only 3 core modules into CrossOver
- **Dynamic linker `LC_RPATH` corrections** — ensuring D3DMetal initializes correctly

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## 1. The Three Independent Layers

Endfield was blocked by three independent layers that had to be solved in order:

| Layer | Component | Problem | Solution |
|---|---|---|---|
| 1 | **VMProtect/TenProtect** (`EndfieldBase.dll`) | Protector's exception-based obfuscation crashed under Rosetta 2 | Two Rosetta 2 signal fixes |
| 2 | **ACE Anti-Cheat** (`ACE-BASE.sys`, `ACE-Base64.dll`) | Kernel driver probed environment; Wine lacked kernel APIs | dw-proton port: 17 ntoskrnl backports + int3 spoof |
| 3 | **Graphics Translation** (Unity IL2CPP renderer) | DX12/Vulkan failed; DX11 → Metal needed | D3DMetal / DXMT with `-force-d3d11` |

---

## 2. The Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// Simplified: in handle_cet_nop(), add a case for 0x1F
case 0x1F: {
    // Decode multi-byte NOP length: modrm + optional SIB + displacement
    unsigned char modrm = instr[1];
    unsigned len = 2;  // 0F 1F
    if ((modrm & 0xC7) == 0x05) {  // mod=00, rm=101 (no modrm displacement)
        // no SIB, no displacement
    } else if ((modrm & 0x07) == 0x04) {  // SIB byte present
        len++;  // SIB
        if ((modrm & 0x07) == 0x04 && (modrm & 0x38) != 0x38) {
            // SIB with base=101 requires displacement
        }
    }
    // Add displacement if mod != 00 or rm=101
    if ((modrm & 0xC0) != 0x00 || (modrm & 0x07) == 0x05) {
        len += 4;  // 32-bit displacement
    }
    context->Rax += len;  // advance RIP past the NOP
    return TRUE;
}
```html

**Result:** VMProtect executes smoothly without crashing. `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler(), TRAP_x86_PRIVINFLT case:
if (is_privileged_instr(context->Rax, instr_len)) {
    // Rosetta delivered the wrong exception type; fix it
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
    // ... deliver the correct exception to the Windows exception handler
}
```html

**Result:** ACE's anti-VM check passes completely. No more driver-error-13.

> **Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## 3. The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

### 3a. `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

| Function | Purpose |
|---|---|
| `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Guarded mutex primitives |
| `PsGetProcessSessionId` | Process and session metadata |
| `PsGetProcessCreateTimeQuadPart` | Process creation timing |
| `PsGetThreadProcess` / `PsGetProcessImageFileName` | Thread/process identification |
| `SeLocateProcessImageName` | Process image name resolution |
| `PsReferencePrimaryToken` | Token & security |
| `KeRegisterBugCheckCallback` / `KeRegisterBugCheckReasonCallback` | Bug check callbacks |
| `MmGetVirtualForPhysical` / `MmGetPhysicalMemoryRanges` | Memory tracking |
| `PsGetContextThread` / `KeCapturePersistentThreadState` | Thread context capture |

### 3b. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void)
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
{
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;
}

# endif

```html

### 3c. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

---

## 4. The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

This ensures D3DMetal initializes correctly in every process.

---

## 5. Graphics Translation Pipeline

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |

```json
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11-to-Metal translation layer)
       │ (Thin, direct DX11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```javascript

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy:** Metal shader compilation benefits from GPTK4's improvements
3. **Mod compatibility:** EFMI's 3DMigoto wrapper chains correctly through DXMT
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory usage:** ~8–12 GB RAM vs ~16 GB with D3DMetal

---

## 6. The Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

---

## 7. How It's Deployed

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in `scripts/swap-into-crossover.sh`:

1. Copy `/Applications/CrossOver.app` → staging folder (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`
3. Patch bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`)
