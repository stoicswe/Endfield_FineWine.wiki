# dwproton_ace_patches — Endfield ACE Anti-Cheat Integration

## Overview

The `dwproton_ace_patches` page documents the critical anti-cheat compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through CrossOver Wine. This section explains how the project leverages the **dw-proton (Dawn Winery)** patches to bypass Endfield's ACE anti-cheat detection while maintaining system integrity.

## Why This Matters

Endfield's ACE anti-cheat performs multiple checks to detect Wine/CrossOver environments:
- **Environment fingerprinting** (Wine exports, registry keys, process names)
- **Kernel driver validation** (ACE-BASE.sys driver presence)
- **Timing sensitivity checks** (high-precision QPC timing)
- **Dispatcher hook detection** (KiUserApcDispatcher/KiUserCallbackDispatcher)

Without these patches, Endfield would force-quit immediately after the launcher renders, making the game unplayable on macOS.

## Core Architecture

```mermaid
flowchart TD
    A[Game Process] --> B[EndfieldBase.dll (VMProtect/TenProtect)]
    B --> C[ACE Anti-Cheat Layer]
    C --> D[dw-proton Patches]
    D --> E[CrossOver Wine]
    E --> F[macOS Native APIs]
    
    subgraph "dw-proton Patches"
        G[KiUser*Dispatcher int3 spoof]
        H[ntoskrnl.exe em-backports]
        I[NtDelayExecution QPC timing]
        J[Rosetta 2 signal fixes]
    end
```text

## Patch Categories

### 1. Dispatcher Spoof (kernel32.dll)

**Purpose:** Defeat ACE's TenProtect dispatcher hook detection

**Technical Details:**
- **Target:** `KiUserApcDispatcher` and `KiUserCallbackDispatcher` symbols in `ntdll.dll`
- **Method:** Return a 4-byte `int3` (`0xCC`) stub instead of real dispatcher addresses
- **Scope:** Only active for `Endfield.exe` and `EM-Win64-Shipping.exe` processes
- **Safety:** `#ifdef __x86_64__` guard ensures x86_64 builds only

**Code Implementation:**
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        if ((p = wcsrchr(name, '/')) || (p = wcsrchr(name, '\\')))
            name = p + 1;
        cache = (!wcsicmp(name, L"Endfield.exe") ||
                !wcsicmp(name, L"EM-Win64-Shipping.exe") ||
                GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...));
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

if (needs_int3_hack() &&
    (!strcmp(function, "KiUserApcDispatcher") ||
     !strcmp(function, "KiUserCallbackDispatcher"))) {
    return (FARPROC)&int3_stub;
}

# endif

```javascript

### 2. Kernel Backports (ntoskrnl.exe)

**Purpose:** Implement missing NT kernel functions that ACE's driver expects

**Functions Implemented:**
| Function | Purpose | Status |
|----------|---------|--------|
| `KeAcquireGuardedMutex` | Guarded mutex primitives | ✅ Implemented |
| `KeReleaseGuardedMutex` | Guarded mutex cleanup | ✅ Implemented |
| `PsGetProcessSessionId` | Process session metadata | ✅ Implemented |
| `PsGetProcessCreateTimeQuadPart` | Process creation timing | ✅ Implemented |
| `PsGetThreadProcess` | Thread-to-process linkage | ✅ Implemented |
| `PsGetProcessImageFileName` | Process image name retrieval | ✅ Implemented |
| `SeLocateProcessImageName` | Security image name lookup | ✅ Implemented |
| `PsReferencePrimaryToken` | Token reference management | ✅ Implemented |
| `KeRegisterBugCheckCallback` | Bug check registration | ✅ Stub |
| `KeRegisterBugCheckReasonCallback` | Bug check reason registration | ✅ Stub |
| `KeDeregisterBugCheckReasonCallback` | Bug check cleanup | ✅ Stub |
| `MmGetVirtualForPhysical` | Virtual-to-physical mapping | ✅ Semi-stub |
| `MmGetPhysicalMemoryRanges` | Physical memory enumeration | ✅ Implemented |
| `PsGetContextThread` | Thread context capture | ✅ Implemented |
| `KeCapturePersistentThreadState` | Thread state capture | ✅ Stub |
| `PsGetProcessPeb` | Process Environment Block access | ✅ Implemented |

**Implementation Strategy:**
- **Portable C code** with no architecture-specific guards
- **Selective stubs** for functions not needed by ACE
- **Process-creation fix** to prevent crashes during game startup
- **Security function implementations** to satisfy ACE's driver checks

### 3. Timing Patch (ntdll.dll)

**Purpose:** Handle ACE's timing-sensitive anti-cheat checks

**Technical Details:**
- **Problem:** ACE performs timing checks sensitive to sleep granularity
- **Solution:** Replace relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops
- **Location:** `dlls/ntdll/unix/sync.c`, relative-wait branch
- **Implementation:**
```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

### 4. Rosetta 2 Signal Fixes (ntdll.dll)

**Purpose:** Fix macOS-specific Rosetta 2 bugs that break VMProtect/TenProtect

**Bug 1: Multi-byte NOP Fault**
- **Problem:** VMProtect emits `0F 1F` NOPs (e.g., `0F 1F C1`), Rosetta raises illegal-instruction fault
- **Fix:** Decode instruction length and increment RIP past the instruction
- **Location:** `dlls/ntdll/unix/signal_x86_64.c`, `handle_cet_nop` function

**Bug 2: Privileged Instruction Misclassification**
- **Problem:** ACE reads `mov rbx, cr3` (ring-0 instruction) as anti-VM probe; Rosetta generates invalid opcode instead of #GP
- **Fix:** Inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`
- **Location:** `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`

## Integration Strategy

### Build Process

```bash

# Step 1: Build minimal x86_64 Wine (Rosetta-compatible)

./scripts/build-wine.sh all  # deps → fetch → patch → configure → build

# Step 2: Apply dw-proton patches

git apply patches/stage2-dwproton/

# Step 3: Apply macOS-specific Rosetta fixes

git apply patches/stage1-macos/

# Step 4: Swap into CrossOver

./scripts/swap-into-crossover.sh
```text

### Module Swap Architecture

Instead of replacing the entire CrossOver app, the project performs **surgical module replacement**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Kernel function backports |

**Why Only 3 Modules?**
- All other libraries remain stock CodeWeavers binaries
- Reduces risk and maintenance burden
- Preserves CrossOver's graphics and compatibility features
- Enables clean rollback if needed

### Dependency Management

The patches require careful dependency management:

```bash

# Required Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config

# CrossOver's ntdll.so needs lib64 rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

## Technical Challenges and Solutions

### Challenge 1: Architecture Compatibility

**Problem:** The int3 hack only compiles for x86_64 (`#ifdef __x86_64__`)

**Solution:** Build x86_64 Wine under Rosetta 2, ensuring the hack is active

**Impact:** Future native arm64 CrossOver builds will need updated patches

### Challenge 2: Timing Precision

**Problem:** ACE timing checks are sensitive to system clock precision

**Solution:** QPC-based busy-wait loops avoid system sleep granularity issues

**Validation:** Tested on various macOS versions and hardware configurations

### Challenge 3: Exception Handling

**Problem:** VMProtect exception handling differs between Linux and macOS

**Solution:** Rosetta-specific signal fixes that preserve Windows exception semantics

## Testing and Validation

### Test Matrix

| Configuration | Status | Notes |
|--------------|--------|-------|
| M4 Pro, macOS 27.0 | ✅ Working | 120 FPS with GPTK4 |
| M3, macOS 26.5 | ✅ Working | Native performance |
| M4, 16 GB RAM | ⚠️ Playable | Memory-limited, stutter |
| Intel Mac | ❌ Not supported | Requires Apple Silicon |

### Performance Impact

- **Memory Usage:** ~8-12 GB with GPTK4 (50% reduction vs. D3DMetal)
- **CPU Usage:** ~100% of one core under Rosetta (expected for x86_64 translation)
- **Frame Rate:** 120 FPS on Max settings with GPTK4
- **Thermal:** ~90°C sustained (normal for actively cooled Macs)

## Licensing and Compliance

### Patch Licensing

- **Scripts and Documentation:** MIT License
- **Wine Patches:** LGPL-2.1-or-later (Wine's license)
- **dw-proton Patches:** Retain upstream authors' rights
- **CrossOver:** Proprietary (licensed copy required)

### Legal Considerations

- **Game Ownership:** Users must own a licensed copy of Arknights: Endfield
- **Anti-Cheat:** This project does NOT bypass anti-cheat; it enables ACE to run properly
- **Compatibility Work:** Similar to Valve's Proton on Linux - no in-game advantages
- **Risk Disclosure:** Running in unsupported configurations may violate ToS

## Future Development

### Planned Improvements

1. **Upstream Integration:** Submit Rosetta fixes to CodeWeavers
2. **Native ARM64 Support:** Update patches for future arm64 CrossOver builds
3. **Graphics Optimization:** Further improve DXMT performance
4. **Documentation:** Expand user-facing guides

### Research Areas

- **ACE Detection:** Further analysis of ACE's environment checks
- **Performance Tuning:** Optimize for different Mac models
- **Compatibility:** Test with newer macOS versions

## Related Documentation

For deeper understanding, see these related pages:

- **[13-working-solution.md](13-working-solution.md)** - Complete working solution documentation
- **[10-milestone-1-results.md](10-milestone-1-results.md)** - Actual failure signature captured
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - Detailed patch inventory
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** - Stage 1 protector fault investigation
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** - Rosetta 2 detection surface
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Build process documentation

## Troubleshooting Common Issues

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle

### Issue: ACE "driver error 13" persists

**Solution:** Verify you're launching the patched app (`CrossOver_Endfield_Patch.app`, not stock `CrossOver.app`)

### Issue: White screen after game update

**Solution:** Force DirectX 11 mode via launcher dropdown or `-force-d3d11` flag

### Issue: Performance degradation on 16GB Macs

**Solution:** Lower graphics settings, close background applications, use GPTK4 if available

## Conclusion

The `dwproton_ace_patches` page documents the critical anti-cheat compatibility layer that makes Arknights: Endfield playable on Apple Silicon macOS. By combining:

1. **Rosetta 2 bug fixes** for VMProtect/TenProtect compatibility
2. **ACE anti-cheat patches** from dw-proton
3. **Surgical module replacement** into CrossOver
4. **Graphics optimization** for macOS Metal

The project achieves a near-native macOS gaming experience while maintaining system integrity and respecting licensing requirements. The solution is actively maintained and tested on current Apple Silicon hardware.
