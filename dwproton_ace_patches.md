# dwproton_ace_patches — Anti-Cheat Compatibility Layer

> **This is the core of the port.** These are the actual Wine patches that make Endfield launch on Linux; porting them (and resolving conflicts against CrossOver's `win32on64` fork) is milestone 6 in the implementation roadmap.

The dw-proton ACE patches are a set of Wine modifications that enable Arknights: Endfield to bypass its anti-cheat protections when running through compatibility layers like Wine/Proton. These patches address three specific mechanisms the game's ACE (Anti-Cheat Expert) system uses to detect and block execution in non-Windows environments.

## Patch Overview

The dw-proton fix consists of three primary patch families that work together to satisfy ACE's requirements:

| Patch Family | Purpose | Location | Architecture Dependency |
|--------------|---------|----------|-------------------------|
| **int3-stub dispatcher spoof** | Defeats ACE's environment probing via `GetProcAddress` | `dlls/kernel32/module.c` | x86_64 only (`#ifdef __x86_64__`) |
| **ntoskrnl.exe em-backports** | Implements missing kernel functions ACE expects | `dlls/ntoskrnl.exe/` | Portable C |
| **NtDelayExecution via QPC** | Provides timing-sensitive wait functionality | `dlls/ntdll/unix/sync.c` | Portable |

## Detailed Patch Breakdown

### 1. int3-stub Dispatcher Spoof (`misc-dw/0002+0003`)

This is the most Endfield-specific and architecture-fragile patch. It addresses ACE's method of detecting Wine/TenProtect environments by hooking specific ntdll dispatcher functions.

**Location:** `dlls/kernel32/module.c`

**How it works:**
- When the game process (`Endfield.exe` or `EM-Win64-Shipping.exe`) calls `GetProcAddress` for `KiUserApcDispatcher` or `KiUserCallbackDispatcher`
- Instead of returning the real function addresses, the patch returns a pointer to a stub containing four `int3` (`0xCC`) instructions
- This satisfies ACE's expectation that these dispatchers exist while preventing it from successfully hooking or probing them
- The patch is gated by `needs_int3_hack()` which checks the process name and allows override via `PROTON_ENABLE_INT3_HACK=1`

**Code snippet:**
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/')))  name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\\t\\n" "int3\\t\\n" "int3\\t\\n" "int3\\t\\n"); }

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Important notes:**
- This patch **only compiles into x86_64 Wine builds** due to the `#ifdef __x86_64__` guard
- On native arm64 CrossOver, this entire patch is compiled out, requiring an ARM equivalent (like `brk #0`) to be implemented
- The original patch carried the comment `/* workaround for tpshell */` (TenProtect shell), though this was later removed during refactoring

### 2. ntoskrnl.exe Em-backports (`em-backports/`)

This family implements or stubs 18 specific Windows NT kernel functions that ACE's user-mode components expect to find in `ntoskrnl.exe`. Stock Wine leaves these unimplemented, causing ACE to abort when it tries to call them.

**Location:** `dlls/ntoskrnl.exe/` (multiple files)

**Implemented functions:**
| Function | Status | Description |
|----------|--------|-------------|
| `KeAcquireGuardedMutex` | implement | Guarded mutex acquisition |
| `KeReleaseGuardedMutex` | implement | Guarded mutex release |
| `PsGetProcessSessionId` | implement | Retrieves process session ID |
| `PsGetProcessCreateTimeQuadPart` | implement | Process creation time |
| `PsGetThreadProcess` | implement | Gets process from thread |
| `KeRegisterBugCheckCallback` | stub | Bug check callback registration |
| `KeRegisterBugCheckReasonCallback` | stub | Bug check reason callback |
| `KeDeregisterBugCheckReasonCallback` | stub | Deregister bug check reason |
| `MmGetVirtualForPhysical` | semi-stub | Virtual address for physical page |
| `PsGetProcessImageFileName` | implement | Process image file name |
| `SeLocateProcessImageName` | implement | Locate process image name |
| `PsReferencePrimaryToken` | implement | Reference primary token |
| `PsGetContextThread` | implement | Thread context (no arch guards) |
| `create_process_object` fix | fix | Process object creation (in ntoskrnl.c) |
| `SeLocateProcessImageName` follow-up | fix | Follow-up fix |
| `KeCapturePersistentThreadState` | stub | Persistent thread state capture |
| `MmGetPhysicalMemoryRanges` | implement | Physical memory ranges |
| `PsGetProcessPeb` | implement | Process Environment Block |

**Key characteristics:**
- All functions are written in plain portable C with no architecture guards
- The `create_process_object` fix (0014) is the only process-creation patch and is most likely to conflict with CrossOver's `win32on64` patchset
- These patches satisfy ACE's kernel-driver (`ACE-BASE.sys`) probing of `ntoskrnl.exe` exports

### 3. NtDelayExecution via QPC (`misc-dw/0004`)

This patch replaces Wine's standard relative-wait implementation with a high-resolution timing mechanism using QueryPerformanceCounter (QPC), which is critical for ACE's timing-sensitive operations.

**Location:** `dlls/ntdll/unix/sync.c`

**How it works:**
- For negative timeouts (relative waits), instead of using `NtQuerySystemTime`
- The patch uses `NtQueryPerformanceCounter` to get high-resolution timestamps
- Implements a busy-wait loop with `select()` to efficiently wait until the target time is reached
- Converts QPC 100ns ticks to microseconds for the `select()` timeout

**Code snippet:**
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
```python

**Important notes:**
- Commit message: *"Some applications are very timing sensitive."*
- This patch is fully portable and works on both x86_64 and arm64 architectures
- Addresses ACE's sensitivity to sleep granularity and timing jitter

## Architecture Considerations for macOS/CrossOver

The dw-proton patches were originally developed for Linux/Proton, which has different architectural characteristics than CrossOver on Apple Silicon. This creates specific considerations when porting to the Endfield_FineWine project:

| Patch Family | x86_64 under Rosetta 2 (CrossOver) | Native arm64 CrossOver |
|--------------|-----------------------------------|------------------------|
| int3-stub dispatcher spoof | ✅ Compiles (`#ifdef __x86_64__` satisfied) | ❌ Compiles out entirely - requires ARM equivalent |
| ntoskrnl.exe em-backports | ✅ Portable C | ✅ Portable C |
| NtDelayExecution via QPC | ✅ Portable | ✅ Portable |

**Critical implication:** The int3-stub dispatcher spoof is the most architecture-fragile patch. The Endfield_FineWine project specifically targets an **x86_64 CrossOver build running under Rosetta 2** to ensure this patch is included in the build. A native arm64 CrossOver build would lose this patch entirely, requiring significant rework to implement an ARM-equivalent solution.

## Patch Application in Endfield_FineWine

In the Endfield_FineWine project, these patches are applied as follows:

1. **Source:** Patches are obtained from dw-proton release `11.0-7` via the wine-dwproton submodule fork
2. **Application:** Patches are applied to CrossOver 26.3's Wine 11.0 source tree (`build/wine-src`)
3. **Build:** A minimal 64-bit-only Wine is built (avoiding the need for `win32on64`/`cx-llvm` since Endfield is 64-bit only)
4. **Deployment:** Only three core modules are swapped into CrossOver:
  - `ntdll.so` (contains Rosetta 2 fixes + NtDelayExecution QPC)
  - `kernel32.dll` (contains int3-stub dispatcher spoof)
  - `ntoskrnl.exe` (contains the 17 em-backported functions)

**Verification:** The applied patches are verified
