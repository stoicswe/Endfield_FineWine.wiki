# Linux vs macOS Comparison

## Overview

This document provides a comprehensive comparison between running Arknights: Endfield on Linux (via Proton/dw-proton) versus macOS (via CrossOver Wine with custom patches). Understanding these differences is crucial for troubleshooting and optimizing the gaming experience on each platform.

## Key Architectural Differences

### CrossOver Wine on macOS

**Apple Silicon Implementation:**
- CrossOver Wine on Apple Silicon is an **x86_64 build** translated by **Rosetta 2** (x86_64 → arm64)
- Uses **win32on64** architecture for 32-bit compatibility
- Graphics stack: **D3DMetal** (DirectX → Metal direct translation)
- Synchronization: **MSync** (Mach semaphores/kqueue)

**Bundle Structure:**
```yaml
/Applications/CrossOver.app/
└── Contents/SharedSupport/CrossOver/
    ├── bin/                    # Wine executables
    ├── lib/wine/              # 32-bit libraries
    ├── lib64/wine/            # 64-bit libraries
    │   └── apple_gpt/         # GPTK/D3DMetal payload
    └── etc/CrossOver.conf     # Configuration
```yaml

### Proton on Linux

**Standard Wine Implementation:**
- Native x86_64 or amd64 architecture
- Uses classic WoW64 for 32-bit compatibility
- Graphics stack: **DXVK/VKD3D** over native Vulkan
- Synchronization: **esync/fsync** (eventfd/futex)

## Failure Signatures Comparison

### Linux (Proton/dw-proton)

**Typical failure pattern:**
```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

**Characteristics:**
- Clean Wine relay abort
- ACE kernel driver loads successfully
- DXVK/Vulkan initializes properly
- Failure occurs at specific unimplemented function calls

### macOS (CrossOver 26/27)

**Actual failure signature:**
```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```text

**Characteristics:**
- Exception-based crash in `EndfieldBase.dll` (VMProtect/TenProtect protector)
- Occurs **before** ACE loads
- Execute-fault at constant address `0x6CD268`
- Collided unwind loop → stack overflow
- Process relaunches automatically (anti-tamper watchdog)

## Critical Path Analysis

### Stage 1: Protector Self-Check (tpshell/EndfieldBase.dll)

| Aspect | Linux | macOS |
|--------|-------|-------|
| **Status** | ✅ PASSES | ❌ FAILS |
| **Location** | After protector runs, before ACE | Inside `EndfieldBase.dll` |
| **Failure Type** | Clean unimplemented function abort | EXCEPTION_ACCESS_VIOLATION at `0x6CD268` |
| **Root Cause** | Missing Wine exports/ntoskrnl functions | Rosetta 2 exception handling + Wine dispatch |

### Stage 2: ACE Initialization

| Aspect | Linux | macOS |
|--------|-------|-------|
| **Status** | ❌ FAILS (without patches) | ⏸️ UNREACHED |
| **Location** | After ACE loads | N/A |
| **Required Patches** | dw-proton int3 hack + ntoskrnl backports | Same patches (if stage 1 is fixed) |

## Platform-Specific Challenges

### macOS-Specific Issues

#### 1. Rosetta 2 Translation Layer

**Impact on Endfield:**
- VMProtect/TenProtect code runs under Rosetta 2 translation
- Multi-byte NOPs (`0F 1F`) cause illegal instruction faults
- Exception delivery differs from native x86_64 Linux

**Evidence:**
```c
// Rosetta faults on plain NOP
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Fix Required:**
- Patch `dlls/ntdll/unix/signal_x86_64.c` to handle `0F 1F` NOPs
- Skip NOP length and advance RIP past it

#### 2. Wine Exception Delivery

**Mach vs BSD Signals:**
- macOS uses Mach exceptions through `winemac.drv`
- Linux uses standard BSD signals
- Different behavior in collided unwind scenarios

#### 3. Memory Layout Differences

**Address Space:**
- Both platforms relocate `EndfieldBase.dll` to `0x6FFFxxxx` region
- Constant jump target `0x6CD268` is unmapped on macOS
- Linux successfully executes the protector's control flow

### Linux Advantages

#### 1. Native Execution

- No translation layer overhead
- Direct hardware access
- Standard Wine signal handling

#### 2. Proton Integration

- Seamless Steam integration
- Automatic Proton version selection
- Community-maintained patches

#### 3. Vulkan Ecosystem

- Mature DXVK/VKD3D implementations
- Better performance characteristics
- More debugging tools available

## Patch Portability Analysis

### dw-proton Patches Applicability

| Patch | Linux Status | macOS Status | Notes |
|-------|--------------|--------------|-------|
| **int3 KiUser*Dispatcher spoof** | ✅ WORKS | ⚠️ NEEDS VERIFICATION | `#ifdef __x86_64__` compiles in CrossOver |
| **ntoskrnl.exe em-backports** | ✅ WORKS | ⚠️ NEEDS PORTING | 17 kernel function implementations |
| **NtDelayExecution QPC** | ✅ WORKS | ⚠️ NEEDS PORTING | Timing-sensitive, Rosetta interaction unknown |
| **wintrust bypass** | ❌ REMOVED | ❌ IRRELEVANT | Targets `winex11.drv`, CrossOver uses `winemac.drv` |

### Architecture Considerations

**x86_64 CrossOver Build:**
```bash

# The int3 hack compiles because:

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```text

**Native arm64 Future Risk:**
- CrossOver moving to native arm64 (CrossOver 27+)
- int3 hack would not compile
- Requires ARM64 equivalent implementation

## Performance Implications

### CPU Overhead

**macOS:**
- Rosetta 2 translation adds CPU overhead
- x86_64 Wine running under translation
- Potential timing discrepancies in ACE checks

**Linux:**
- Native execution with minimal overhead
- Better timing precision for anti-cheat

### GPU Performance

**macOS (D3DMetal):**
```text
DirectX 11/12 → D3DMetal → Metal
```text
- Direct translation path
- CPU sync overhead in D3DMetal
- MetalFX/DLSS support via NVIDIA spoof

**Linux (DXVK/VKD3D):**
```text
DirectX 11/12 → DXVK/VKD3D → Vulkan → Metal (via MoltenVK)
```text
- Two-hop translation
- Better CPU utilization
- Native Vulkan performance

## Troubleshooting Matrix

| Issue | Linux Solution | macOS Solution |
|-------|----------------|----------------|
| **White screen** | Force DX11 via launch options | Force DX11 via `-force-d3d11` |
| **Driver error 13** | Apply dw-proton patches | Apply stage 1 + stage 2 patches |
| **Missing ntoskrnl functions** | Use Proton with dw-proton | Port ntoskrnl em-backports |
| **KiUser*Dispatcher detection** | Set `PROTON_ENABLE_INT3_HACK=1` | Same environment variable |
| **Timing issues** | MSync/esync configuration | MSync + QPC timing patch |

## Recommendations

### For Linux Users

1. Use latest Proton-GE with dw-proton patches
2. Enable Steam Play for all titles
3. Monitor ProtonDB for game-specific settings
4. Use DXVK HUD for performance monitoring

### For macOS Users

1. **Critical:** Build custom x86_64 CrossOver Wine
2. Apply both stage 1 (Rosetta NOP fix) and stage 2 (dw-proton) patches
3. Always launch with `-force-d3d11` flag
4. Monitor memory usage closely (16GB limitation)
5. Keep CrossOver version pinned (26.2 recommended)

## Future Considerations

### CrossOver Native arm64 Transition

- CrossOver 27+ moving to native arm64
- Will break int3 hack compilation
- Requires new ARM64 anti-cheat compatibility work

### GPTK Integration

- macOS 27+ includes GPTK4 with Metal 4 support
- May improve D3DMetal performance
- Requires manual integration with custom CrossOver builds

### Community Collaboration

- Share failure logs between platforms
- Coordinate patch development
- Document platform-specific workarounds

## Conclusion

While the fundamental anti-cheat challenges are similar across platforms, macOS presents unique obstacles due to the Rosetta 2 translation layer and Mach exception handling. The failure signature on macOS is more severe (exception loop vs. clean abort), requiring additional patches beyond the standard dw-proton set. Success on macOS depends on resolving these platform-specific issues while maintaining compatibility with the Linux-proven dw-proton patches.
