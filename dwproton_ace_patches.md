# dwproton_ace_patches

## Overview

The `dwproton_ace_patches` page documents the essential anti-cheat compatibility patches required to run **Arknights: Endfield** on Apple Silicon macOS through CrossOver Wine. These patches form the core of the compatibility layer that enables the game to bypass ACE anti-cheat detection while maintaining system integrity.

## Key Components

### 1. The Anti-Cheat Challenge

**ACE (Anti-Cheat Expert)** is Tencent's anti-cheat system, a rebrand of TenProtect. It consists of:
- A Windows kernel driver (`ACE-BASE.sys`)
- User-mode components (`ACE-Service64.exe`, `ACE-Setup64.exe`)
- Protectors (`EndfieldBase.dll` - VMProtect/TenProtect)

**The Problem:** Wine cannot load Windows kernel drivers, and ACE's user-mode code calls Windows kernel APIs (`ntoskrnl.exe`) that Wine doesn't implement. Additionally, ACE probes for Wine-specific artifacts.

### 2. The dw-proton Solution

The **dw-proton (Dawn Winery)** project provides the essential patches that make Endfield work on Linux. We port these patches to macOS:

#### A. Kernel Function Backports (`ntoskrnl.exe`)

**Purpose:** Implement missing NT kernel functions that ACE calls

**Key Functions:**
- `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex`
- `PsGetProcessImageFileName`
- `PsGetProcessSessionId`
- `PsReferencePrimaryToken`
- `MmGetPhysicalMemoryRanges`
- `PsGetProcessPeb`
- And 11 other functions

**Implementation:** Pure C backports that satisfy ACE's driver calls without requiring the actual Windows kernel driver.

#### B. Dispatcher Spoof (`kernel32.dll`)

**Purpose:** Defeat ACE's dispatcher hooking mechanism

**Mechanism:**
- Intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
- Return a 4-byte `int3` (`0xCC`) stub instead of real dispatcher addresses
- Prevents ACE from hooking legitimate dispatchers

**Guard:** Only active for `Endfield.exe` or `EM-Win64-Shipping.exe` processes

#### C. Timing Fix (`ntdll.so`)

**Purpose:** Handle ACE's timing-sensitive checks

**Implementation:** Reimplement `NtDelayExecution` using `QueryPerformanceCounter` instead of `NtQuerySystemTime` for precise relative waits.

### 3. Architecture-Specific Considerations

#### x86_64 Under Rosetta 2 (Current Path)

The dw-proton patches are designed for x86_64 builds, which is exactly what our DIY CrossOver Wine produces:

```c
// Only compiles in x86_64 mode

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

# endif

```text

#### Native ARM64 Future (Risk)

Future native arm64 CrossOver builds would lose the int3 hack, requiring ARM-equivalent fixes.

### 4. Patch Application Strategy

#### Minimal Load-Bearing Set

Based on Linux testing, the essential patches are:

1. **int3 dispatcher spoof** - Required for ACE to initialize
2. **ntoskrnl backports** - Required for kernel API calls
3. **NtDelayExecution QPC fix** - Required for timing checks

#### Rebase Considerations

- dw-proton patches target upstream Wine
- CrossOver uses `winecx` fork with `win32on64`
- Requires careful rebasing to avoid conflicts

### 5. Integration Workflow

```bash

# Build custom Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all

# Apply dw-proton patches

git apply patches/stage2-dwproton/

# Swap into CrossOver

./scripts/swap-into-crossover.sh

# Test

./scripts/launch-endfield.sh
```text

### 6. Known Issues & Limitations

#### macOS-Specific Challenges

1. **Rosetta 2 Signal Handling:** Two novel bugs discovered:
  - Multi-byte NOP (`0F 1F`) faults
  - Privileged instruction (`mov cr3`) misclassification

2. **Stage 1 Protector Fault:** Earlier than ACE:
  - `EndfieldBase.dll` exception handling loop
  - `0x6CD268` execute fault before ACE loads
  - Requires separate fix from dw-proton patches

#### Porting Complexity

- Requires custom Clang/LLVM for `win32on64`
- Complex rebasing against CrossOver's Wine fork
- Code-signing and SIP considerations

### 7. Testing & Validation

#### Linux Baseline

```bash

# Verify fix on Linux (reference)

# Install dw-proton via ProtonPlus/Heroic

# Launch Endfield - should work

```bash

#### macOS Verification

```bash

# Capture failure signature

./scripts/01-capture-failure.sh

# Compare with Linux baseline

# Identify macOS-specific differences

```text

### 8. Future Directions

#### Upstream Integration

- The Rosetta 2 signal handling fixes should be upstreamed to CodeWeavers
- Reference WineHQ Bug 45083

#### Native ARM64 Path

- Develop ARM64 equivalents of the int3 hack
- Consider future-proofing for native arm64 CrossOver

#### Graphics Integration

- Once ACE is bypassed, focus shifts to graphics pipeline
- D3DMetal vs Vulkan renderer selection
- GPTK4 integration for enhanced performance

## Related Documentation

- [Installation Guide](installation.md) - Build and setup instructions
- [Technical Architecture](technical.md) - Deep dive into the compatibility layer
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance Guide](performance.md) - Optimization and settings

## Key Takeaways

1. **dw-proton patches are necessary but not sufficient** for macOS
2. **Stage 1 protector fault** must be resolved before ACE patches matter
3. **x86_64 under Rosetta 2** is the current viable path
4. **Careful rebasing** required against CrossOver's Wine fork
5. **Code-signing and SIP** are manageable with proper workflow

The dw-proton ACE patches form the foundation of the Endfield compatibility layer, but macOS-specific challenges require additional fixes and careful integration strategy.
