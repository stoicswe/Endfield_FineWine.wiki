# dwproton_ace_patches

## Overview

The **dwproton_ace_patches** page documents the anti-cheat compatibility patches required to run Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. These patches originate from the **dw-proton (Dawn Winery)** project and address the **ACE (Anti-Cheat Expert)** anti-cheat system that blocks Endfield from launching under Wine.

### Why These Patches Are Necessary

Arknights: Endfield uses Tencent's ACE anti-cheat system (a rebrand of TenProtect), which:
- Loads a Windows kernel driver (`ACE-BASE.sys`)
- Performs environment detection to identify Wine
- Hooks into Windows internals to detect virtualization
- Requires specific NT kernel functions that Wine doesn't implement

Without these patches, Endfield fails with:
- `"driver error 13"` (ACE detection failure)
- `"unimplemented function ntoskrnl.exe.<name>, aborting"` (missing kernel exports)
- `"d3d11.dll is missing expected entry point"` (module loading conflicts)

## The dw-proton Solution

The dw-proton project (a gacha games-focused Proton fork) successfully runs Endfield on Linux Wine. This page documents the adaptation of those patches for macOS CrossOver.

### Key Differences: Linux vs. macOS

| Component | Linux (dw-proton) | macOS (CrossOver) |
|-----------|-------------------|-------------------|
| Wine Architecture | x86_64 native | x86_64 under Rosetta 2 |
| Anti-cheat Detection | Standard Wine detection | Rosetta-specific detection |
| Graphics Backend | DXVK + MoltenVK | D3DMetal/DXMT + Metal |
| Build Toolchain | Standard Linux toolchain | Custom CrossOver clang/LLVM |

## Patch Inventory

### Stage 1: Protector Compatibility (Rosetta 2 Fixes)

#### 1.1 Rosetta NOP Handling Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions emitted by VMProtect/TenProtect.

**Solution:** Extend `handle_cet_nop` to decode and skip `0F 1F` NOPs.

```c
// In signal_x86_64.c, handle_cet_nop function
case 0x1F: {
    // Decode multi-byte NOP (0F 1F /0, /1, /2, /3)
    // Advance RIP past the instruction
    break;
}
```text

**Impact:** Allows VMProtect/TenProtect to execute without crashing.

#### 1.2 Rosetta Privileged Instruction Classification

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** Rosetta misclassifies privileged `mov rbx, cr3` as invalid opcode instead of general protection fault.

**Solution:** Use Wine\'s `is_privileged_instr()` to correctly identify privileged instructions.

```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(opcode)) {
    deliver EXCEPTION_PRIV_INSTRUCTION;
}
```text

**Impact:** ACE\'s anti-VM check passes correctly.

### Stage 2: ACE Anti-Cheat Compatibility

#### 2.1 KiUser*Dispatcher Int3 Spoof

**File:** `dlls/kernel32/module.c`

**Problem:** ACE\'s TenProtect shell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect Wine.

**Solution:** Return an `int3` stub for these symbols when running Endfield.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    // Extract executable name from path
    if ((!wcsicmp(name, L"Endfield.exe")) ||
        (!wcsicmp(name, L"EM-Win64-Shipping.exe")) ||
        GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...)) {
        return TRUE;
    }
    return FALSE;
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

```text

**Impact:** Defeats ACE\'s dispatcher-based environment detection.

#### 2.2 NtDelayExecution QPC Timing

**File:** `dlls/ntdll/unix/sync.c`

**Problem:** ACE performs timing-sensitive checks that fail with standard sleep.

**Solution:** Replace relative waits with high-resolution QueryPerformanceCounter loops.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

**Impact:** ACE timing checks pass without false positives.

#### 2.3 ntoskrnl.exe Kernel Function Backports

**File:** `dlls/ntoskrnl.exe/` (multiple files)

**Problem:** ACE calls NT kernel functions that Wine doesn't implement.

**Solution:** Implement/stub 17 kernel functions required by ACE.

| Function | Status | Purpose |
|----------|--------|---------|
| `KeAcquireGuardedMutex` | Implement | Mutex primitives |
| `KeReleaseGuardedMutex` | Implement | Mutex cleanup |
| `PsGetProcessSessionId` | Implement | Session metadata |
| `PsGetProcessCreateTimeQuadPart` | Implement | Process timing |
| `PsGetThreadProcess` | Implement | Thread/process linkage |
| `PsGetProcessImageFileName` | Implement | Process image name |
| `SeLocateProcessImageName` | Implement | Security context |
| `PsReferencePrimaryToken` | Implement | Token management |
| `KeRegisterBugCheckCallback` | Stub | Bug check handling |
| `KeRegisterBugCheckReasonCallback` | Stub | Bug check reasons |
| `KeDeregisterBugCheckReasonCallback` | Stub | Bug check cleanup |
| `MmGetVirtualForPhysical` | Semi-stub | Memory mapping |
| `MmGetPhysicalMemoryRanges` | Implement | Physical memory info |
| `PsGetContextThread` | Implement | Thread context |
| `KeCapturePersistentThreadState` | Stub | Thread state |
| `create_process_object` | Fix | Process creation |
| `PsGetProcessPeb` | Implement | Process environment block |

**Impact:** ACE kernel driver can load and function under Wine.

## Implementation Details

### Build Requirements

```bash

# Dependencies for macOS CrossOver Wine build

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Required environment variables

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
```bash

### Building the Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# This creates:

# - build/wine-build64/: 64-bit Wine build

# - build/wine-build32on64/: 32-bit-on-64 Wine build (if needed)

```bash

### Applying Patches

The patches are applied during the build process:

```bash

# Step 1: Apply stage 1 (Rosetta fixes)

git apply patches/stage1-macos/

# Step 2: Apply stage 2 (dw-proton ACE patches)

git apply patches/stage2-dwproton/

# Step 3: Configure and build

./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus \
  --without-inotify --without-oss --without-pulse \
  --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x

make -j$(sysctl -n hw.ncpu)
```bash

### Deploying into CrossOver

```bash

# Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# This:

# 1. Copies CrossOver.app to a staging area

# 2. Swaps in the 3 patched modules:

# - x86_64-unix/ntdll.so (Rosetta fixes + QPC timing)

# - x86_64-windows/kernel32.dll (int3 dispatcher spoof)

# - x86_64-windows/ntoskrnl.exe (kernel function backports)

# 3. Re-signs the bundle

# 4. Creates CrossOver_Endfield_Patch.app

```bash

## Testing and Verification

### Basic Launch Test

```bash

# Launch Endfield through the patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# Should reach the login screen without:

# - "driver error 13"

# - "unimplemented function ntoskrnl.exe.X, aborting"

# - "d3d11.dll is missing expected entry point"

```javascript

### Debug Logging

```bash

# Enable comprehensive debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Or lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# For module loading issues

WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh
```text

### Expected Behavior

1. **Protector Phase:** `EndfieldBase.dll` loads and executes VMProtect/TenProtect checks
2. **ACE Phase:** `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe` load successfully
3. **Graphics Phase:** Unity engine (`unityplayer.dll`) loads and initializes
4. **Login Screen:** Game reaches the login screen (playable state)

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "driver error 13"

**Cause:** ACE detection failure due to missing privileged instruction handling.

**Solution:** Ensure the Rosetta privileged instruction fix is applied.

```bash

# Verify the patch is applied

grep -r "is_privileged_instr" build/wine-build64/dlls/ntdll/unix/
```javascript

#### Issue 2: "unimplemented function ntoskrnl.exe.X, aborting"

**Cause:** Missing kernel function implementation.

**Solution:** Check if the required ntoskrnl function is in the backports list.

```bash

# List all implemented functions

grep -r "KeAcquireGuardedMutex\|PsGetProcessImageFileName" patches/stage2-dwproton/
```javascript

#### Issue 3: "d3d11.dll is missing expected entry point"

**Cause:** Module loading conflict between 3DMigoto and CrossOver backend.

**Solution:** Apply the mod-chain support (see [mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md)).

### Advanced Debugging

```bash

# Capture full debug log

./scripts/01-capture-failure.sh

# Check for Rosetta-specific issues

log stream --predicate 'process CONTAINS "Endfield.exe"'
```text

## Integration with Modding (EFMI)

The dw-proton patches enable Endfield modding through XXMI/EFMI:

```ini
// In EFMI's d3dx.ini
[System]
proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib64\apple_gptk\wine\x86_64-windows\d3d11.dll
load_library_redirect=0
```yaml

This configuration chains 3DMigoto's `d3d11.dll` to CrossOver's D3DMetal backend, allowing mods to work correctly.

## License and Attribution

- **Scripts and Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **dw-proton Origin:** Dawn Winery project - retain upstream authors' rights
- **CrossOver:** Proprietary (licensed from CodeWeavers)

## Future Work

1. **Upstream Integration:** Submit Rosetta fixes to CodeWeavers
2. **Native ARM64 Support:** Adapt patches for future native arm64 CrossOver
3. **Graphics Backend Optimization:** Further optimize DXMT performance
4. **GPTK4 Integration:** Support Apple's Game Porting Toolkit v4

## References

- [dw-proton GitHub](https://github.com/dawn-winery/dwproton)
- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)
- [GE-Proton Issue #433](https://github.com/GloriousEggroll/proton-ge-custom/issues/433)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)

---

*This page documents the anti-cheat compatibility patches that make Arknights: Endfield playable on Apple Silicon macOS through CrossOver Wine. The patches are adapted from the dw-proton project and address specific macOS/Rosetta compatibility issues.*
