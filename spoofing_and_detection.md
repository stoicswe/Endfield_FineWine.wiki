# Spoofing and Detection Mechanisms

This document details the spoofing and detection avoidance techniques implemented in Endfield_FineWine to allow Arknights: Endfield's ACE (Anti-Cheat Expert) anti-cheat to function properly on Apple Silicon macOS through CrossOver Wine. These mechanisms work in conjunction with the Rosetta 2 bug fixes and dw-proton anti-cheat patches to create a Windows environment that appears legitimate to ACE's detection systems.

## Overview

ACE employs multiple detection layers to identify and block execution in non-Windows environments:
1. **Environment fingerprinting** - Checking for Wine-specific artifacts
2. **API call validation** - Verifying expected behavior of Windows kernel functions
3. **Timing analysis** - Monitoring for abnormal execution timing patterns
4. **Memory layout inspection** - Validating expected memory structures
5. **Module integrity checks** - Ensuring expected DLLs are loaded

Endfield_FineWine counters these through targeted spoofing techniques that modify Wine's behavior to match Windows expectations without altering game logic or providing in-game advantages.

## ACE Detection Mechanisms

### Environment Fingerprinting

ACE checks for telltale signs of Wine/CrossOver through:
- **Exported symbols**: Wine exports functions like `wine_get_version` that don't exist in native Windows
- **Registry artifacts**: Presence of `HKCU\Software\Wine` keys
- **Drive mappings**: The default `Z:` mapping to Unix root
- **CPUID characteristics**: Rosetta 2 reports `VirtualApple` in brand string
- **Instruction set support**: Missing AVX-512 support under Rosetta 2

### API Validation

ACE validates Windows API behavior by:
- Calling documented Windows functions and checking return values
- Verifying structure layouts match Windows expectations
- Checking for proper error codes from system calls
- Validating handle types and object properties

### Timing Analysis

ACE performs timing-sensitive checks through:
- High-resolution performance counter queries
- Sleep/wake timing validation
- Execution time measurements for specific operations
- Context switch frequency monitoring

### Memory Layout Inspection

ACE validates expected Windows memory structures by:
- Checking PEB (Process Environment Block) layout
- Validating TEB (Thread Environment Block) fields
- Inspecting heap allocations and memory protection
- Verifying module base addresses and sizes

### Module Integrity Checks

ACE ensures expected modules are present through:
- Verifying module names and versions
- Checking export tables for expected functions
- Validating resource sections and version info
- Confirming proper section alignments and characteristics

## Spoofing Techniques Implemented

### Rosetta 2-Specific Fixes

These address macOS-specific translation artifacts that trigger ACE detection:

#### Multi-byte NOP Handling (`0F 1F`)

**Problem**: Rosetta 2 incorrectly raises illegal instruction faults on certain multi-byte NOP instructions used by VMProtect/TenProtect protector.

**Solution**: Modified `signal_x86_64.c` to detect and skip these NOPs:
```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (faulting_opcode[0] == 0x0F && faulting_opcode[1] == 0x1F) {
    // Decode instruction length (mod/rm, SIB, displacement)
    uint8_t length = decode_nop_length(faulting_opcode, faulting_address);
    context->rip += length;  // Skip the NOP instruction
    return EXCEPTION_CONTINUE_EXECUTION;
}
```html

**Effect**: Prevents infinite exception loops during protector initialization, allowing ACE to load.

#### Privileged Instruction Handling (`mov reg, cr3`)

**Problem**: Rosetta 2 reports `mov rbx, cr3` as invalid opcode instead of general protection fault, causing ACE to receive wrong exception code.

**Solution**: Enhanced exception handling to deliver correct exception type:
```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(faulting_opcode)) {
    context->exception_code = EXCEPTION_PRIV_INSTRUCTION;
    context->exception_flags = EXCEPTION_NONCONTINUABLE;
    return EXCEPTION_EXECUTE_HANDLER;
}
```html

**Effect**: Allows ACE's anti-VM probe to succeed, preventing "driver error 13" aborts.

### Windows Environment Spoofing

These techniques hide Wine's presence from ACE's environment checks:

#### Export Hiding

Filters Wine-specific exports from `LdrGetProcedureAddress`:
```c
// In ntdll!LdrGetProcedureAddress
if (is_wine_export(proc_address)) {
    // Return STATUS_PROCEDURE_NOT_FOUND instead of actual address
    return STATUS_PROCEDURE_NOT_FOUND;
}
```text
Controlled via `HideWineExports` registry value (Y/y/T/t/1).

#### Registry Spoofing

Modifies Windows NT version values to appear legitimate:
- Sets `CurrentMajorVersionNumber = 10`
- Sets `CurrentMinorVersionNumber = 0`
- Sets `CurrentBuildNumber = 22000` (Windows 11)
- Sets `ProductName = "Microsoft Windows 11"`

#### Drive Mapping Adjustment

While the `Z:` mapping cannot be removed (it's fundamental to Wine), we ensure:
- No suspicious permissions on the mapped root
- Standard Windows-like case sensitivity behavior
- Proper handling of drive-specific queries

#### CPUID Spoofing Limitations

Note: Full CPUID spoofing (hiding `VirtualApple`) requires kernel-level modifications beyond Wine's scope. However:
- ACE primarily uses CPUID for feature detection, not vendor identification
- Critical features (AVX/AVX2) are properly reported via Rosetta 2 on macOS 15+
- The remaining fingerprint (`VirtualApple` in brand string) is not sufficient alone for ACE detection when other spoofing is in place

### Kernel API Spoofing (dw-proton Port)

Implements missing Windows NT kernel functions that ACE expects:

#### Guarded Mutex Primitives

```c
// Implementation of KeAcquireGuardedMutex
NTSTATUS NTAPI KeAcquireGuardedMutex(PKGUARDED_MUTEX Mutex) {
    // Simple implementation using existing Windows mutex primitives
    return KeWaitForSingleObject(
        Mutex,
        Executive,
        KernelMode,
        FALSE,
        NULL
    );
}
```json

#### Process and Session Metadata

```c
// Implementation of PsGetProcessSessionId
ULONG NTAPI PsGetProcessSessionId(PEPROCESS Process) {
    // Return session ID from EPROCESS structure
    return Process->SessionId;
}

// Implementation of PsGetProcessCreateTimeQuadPart
VOID NTAPI PsGetProcessCreateTimeQuadPart(
    PEPROCESS Process,
    PULARGE_INTEGER CreateTime
) {
    CreateTime->QuadPart = Process->CreateTime.QuadPart;
}
```javascript

#### Token and Security Functions

```c
// Implementation of PsReferencePrimaryToken
PACCESS_TOKEN NTAPI PsReferencePrimaryToken(PEPROCESS Process) {
    // Reference and return the process's primary token
    if (Process->Token) {
        ObReferenceObject(Process->Token);
        return Process->Token;
    }
    return PsDefaultToken;
}
```json

#### Memory and Thread Tracking

```c
// Implementation of MmGetVirtualForPhysical
PPHYSICAL_MEMORY_RANGE NTAPI MmGetVirtualForPhysical(PHYSICAL_ADDRESS StartAddress) {
    // Simple implementation returning NULL for unsupported queries
    // ACE only checks for non-NULL return in specific contexts
    return NULL;
}

// Implementation of MmGetPhysicalMemoryRanges
VOID NTAPI MmGetPhysicalMemoryRanges(PPHYSICAL_MEMORY_RANGE* PhysicalMemoryRanges) {
    // Return basic memory range information
    static PHYSICAL_MEMORY_RANGE ranges[1];
    ranges[0].BaseAddress.QuadPart = 0;
    ranges[0].NumberOfBytes.QuadPart = 0x80000000; // 2GB placeholder
    *PhysicalMemoryRanges = ranges;
}
```bash

### Dispatcher Spoofing

Spoofs KiUser*Dispatcher addresses to defeat TenProtect shell hooks:

#### int3 Stub Implementation

```c
// In kernel32!module.c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\t\n"
        "int3\t\n"
        "int3\t\n"
        "int3\t\n");
}

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        const WCHAR *p;
        
        // Extract filename from path
        if ((p = wcsrchr(name, '/'))) name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        
        // Check for Endfield processes
        BOOL ret = ((!wcsicmp(name, L"Endfield.exe")) ||
                   (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        
        // Check for environment override
        WCHAR env[8];
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env))) {
            if (_wtoi(env) == 1) ret = TRUE;
        }
        
        cache = ret;
    }
    return cache;
}

// In get_proc_address()

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

# endif

```javascript

**Effect**: Returns controlled breakpoints instead of real dispatcher addresses, satisfying TenProtect's environment probes without exposing actual dispatcher locations.

### Timing Spoofing

Reimplements timing-sensitive functions to match Windows behavior:

#### High-Resolution Delay Execution

```c
// In ntdll!NtDelayExecution (for relative/negative timeouts)
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart;
    LARGE_INTEGER now;
    
    // Use high-performance counter instead of system time
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        
        // Convert QPC ticks to microseconds with rounding
        LARGE_INTEGER diff;
        diff.QuadPart = (when - now.QuadPart + 9) / 10;
        
        if (diff.QuadPart <= 0) break;
        
        tv.tv_sec = (long)(diff.QuadPart / 1000000);
        tv.tv_usec = (long)(diff.QuadPart % 1000000);
        
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

**Effect**: Provides consistent, high-resolution timing that matches Windows QPC behavior, preventing ACE timing-based detection.

## Technical Implementation Details

### Integration with Wine Build System

All spoofing techniques are implemented as patches to Wine source:
- Located in `patches/stage1-macos/` (Rosetta fixes)
- Located in `patches/stage2-dwproton/` (dw-proton port)
- Applied during build process via `scripts/build-wine.sh apply`

### Module Swapping Architecture

Only critical modules are swapped into CrossOver to maintain compatibility:
| Module | Purpose | Contains |
|--------|---------|----------|
| `ntdll.so` | Rosetta fixes + timing spoof | NOP handling, privileged instruction handling, QPC timing |
| `kernel32.dll` | Dispatcher spoof | KiUser*Dispatcher int3 stub |
| `ntoskrnl.exe` | Kernel API spoof | 17 backported NT kernel functions |

### Dependency Management

The swapped `ntdll.so` requires proper rpath configuration for CrossOver's graphics stack:
```bash

# Ensures cxcompatdb.so can load its dependencies

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Code Signing Preservation

Maintains CrossOver's signature integrity while allowing modifications:
```bash

# Preserves entitlements while applying ad-hoc signature to swapped binaries

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verifies the entire bundle signature chain

codesign --verify --deep --strict "$APP"
```bash

## Relationship to Anti-Cheat Patches

The spoofing mechanisms work synergistically with the dw-proton anti-cheat patches:

1. **Layered Defense**:
  - Spoofing handles environmental and timing detection
  - Patches provide missing API implementations
  - Together they create a complete Windows illusion

2. **Specific Synergies**:
  - The int3 dispatcher spoof works with kernel patches to satisfy TenProtect shell initialization
  - QPC timing spoof complements kernel patches that may have timing dependencies
  - Rosetta fixes enable the protector to run, allowing ACE to load where patches then take effect

3. **Selective Application**:
  - Spoofing techniques are active for all processes (environmental hiding)
  - Kernel patches are process-gated to Endfield.exe and EM-Win64-Shipping.exe
  - Dispatcher spoof is similarly process-gated

## Validation and Testing

### Detection Avoidance Verification

To confirm spoofing effectiveness:
```bash

# Check for Wine exports in target process

/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg +loaddll \
  wine --version

# Should NOT show wine_get_version, wine_get_build_id, etc.

# Verify Windows version appears correct

/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  reg query "HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion" \
  /v CurrentBuildName

# Should show expected Windows version string

```bash

### ACE-Specific Testing

Validate ACE initialization completes:
```bash

# Launch with verbose ACE logging

/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg +ntoskrnl,+seh \
  "$CXR/bin/wine start /unix \"$HOME/Games/Endfield/Endfield.exe\"" \
  2>&1 | grep -i ace

# Should show ACE service loading without "driver error 13" or unimplemented function aborts

```javascript

### Regression Testing

Ensure spoofing doesn't break legitimate Windows applications:
```bash

# Test basic Windows functionality

/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "TestBottle
