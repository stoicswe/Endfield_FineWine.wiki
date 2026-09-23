# dwproton_ace_patches - How It Works

## Overview

The `dwproton_ace_patches` page documents the core compatibility patches required to run **Arknights: Endfield** on Apple Silicon macOS through CrossOver Wine. These patches, originally developed for Linux by the **dw-proton (Dawn Winery)** project, form the foundation of the Endfield_FineWine solution.

**Key Insight:** These patches are *necessary but not sufficient* for macOS. They solve the **ACE anti-cheat stage** but don't address the **macOS-specific protector fault** that occurs earlier in the launch sequence.

---

## The Problem: Why These Patches Are Needed

### ACE Architecture Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, a rebranded version of **TenProtect**, which consists of:

- **Kernel driver** (`ACE-BASE.sys`) - Windows kernel-mode component
- **User-mode components** (`ACE-Service64.exe`, `ACE-Setup64.exe`) - Windows user-mode checks

**Critical Challenge:** Wine cannot load real Windows kernel drivers, so Endfield relies on a **user-mode-capable path** that still calls into Windows kernel APIs (`ntoskrnl.exe`) that stock Wine doesn't implement.

### The dw-proton Solution

The dw-proton project identified four key patches that enable Endfield to launch under Wine:

1. **int3-stub hack** - Defeats ACE's dispatcher probing
2. **ntoskrnl.exe em-backports** - Implements missing kernel functions
3. **NtDelayExecution QPC patch** - Handles timing-sensitive ACE checks
4. **wintrust bypass** - Hides graphics driver signatures (removed in later versions)

---

## Patch Inventory: Complete Breakdown

### Patch Family 1: em-backports (ntoskrnl.exe implementations)

**Purpose:** Implement kernel functions ACE calls that stock Wine leaves unimplemented.

| Patch # | Function | Status | Purpose |
|---------|----------|--------|---------|
| 0001 | `KeAcquireGuardedMutex` | Implement | Mutex acquisition for ACE synchronization |
| 0002 | `KeReleaseGuardedMutex` | Implement | Mutex release |
| 0003 | `PsGetProcessSessionId` | Implement | Session ID retrieval |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `PsGetThreadProcess` | Implement | Thread-to-process linking |
| 0006 | `KeRegisterBugCheckCallback` | Stub | Bug check registration |
| 0007 | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason registration |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Stub | Bug check reason deregistration |
| 0009 | `MmGetVirtualForPhysical` | Semi-stub | Virtual address for physical memory |
| 0010 | `PsGetProcessImageFileName` | Implement | Process image file name |
| 0011 | `SeLocateProcessImageName` | Implement | Security image name location |
| 0012 | `PsReferencePrimaryToken` | Implement | Primary token reference |
| 0013 | `PsGetContextThread` | Implement | Thread context retrieval |
| 0014 | `create_process_object` fix | Fix | Process creation object handling |
| 0015 | `SeLocateProcessImageName` fix | Fix | Security image name fix |
| 0016 | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 0017 | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `PsGetProcessPeb` | Implement | Process Environment Block |

### Patch Family 2: misc-dw (the HACKs)

**Purpose:** Various compatibility hacks and workarounds.

| Patch # | Patch | Author | Purpose | Architecture |
|---------|-------|--------|---------|--------------|
| 0001 | `mmdevapi` allow winealsa | dw | ALSA driver under env flag | Portable |
| 0002 | **int3-stub `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | Limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | Timing-sensitivity | Portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | Portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | Portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | Portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | Portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | Mouse-in-pointer | Portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | Timing HACK (process-gated) | Portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | Portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | Overlay | X11-only (macOS-irrelevant) |

### The Critical int3-stub Hack (verbatim)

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
{ asm("int3\nint3\nint3\nint3"); }

# endif

```text

**Mechanism:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks/probe environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

---

## Architecture Considerations for macOS

### x86_64 vs arm64 Compatibility

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|-------|-------------------------------|------------------------|
| int3 hack (misc 0002/0003) | ✅ **compiles** (`#ifdef __x86_64__` satisfied) | ❌ **compiles out entirely** - no ARM equivalent |
| `NtDelayExecution` QPC (misc 0004) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C |
| wdfldr / KeGetCurrentIrql / misc | ✅ portable | ✅ portable |

**Critical Insight:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 CrossOver would lose this essential fix.

---

## Implementation Strategy

### Stage 1: The macOS-Specific Protector Fault

**Current Status:** ✅ **Solved** (2026-07-14)

**Root Cause:** Rosetta 2 raises an illegal-instruction fault on plain `0F 1F` NOPs emitted by VMProtect/TenProtect.

**Fix Applied:** Added `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` to decode and skip multi-byte NOPs.

### Stage 2: dw-proton ACE Patches

**Current Status:** ✅ **Working** (2026-07-14)

**Implementation:** All dw-proton patches successfully applied and integrated with the macOS-specific fixes.

---

## Integration Workflow

### Step 1: Build Custom Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

### Step 2: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for auditing)

./scripts/swap-into-crossover.sh --manual
```bash

### Step 3: Create Bottle and Install Game

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Install the Gryphline launcher into the bottle

# (Use CrossOver GUI or command line)

```bash

### Step 4: Run the Game

```bash

# From the patched CrossOver app

open /Applications/CrossOver_Endfield_Patch.app

# Launch with DirectX 11 (recommended)

# In the launcher: dropdown next to Start -> "Launch with DirectX 11"

```yaml

---

## Key Configuration Settings

### Bottle Configuration (`cxbottle.conf`)

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
WINEMSYNC=1
D3DM_ENABLE_METALFX=1
```bash

### Launch Arguments

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or direct invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Troubleshooting Common Issues

### Issue 1: White/Blank Screen

**Cause:** Game defaults to Vulkan/DX12, which fail under CrossOver 26.2.

**Solution:** Force DirectX 11 mode:
- Use launcher's "Launch with DirectX 11" option
- Add `-force-d3d11` to launch command
- Set graphics renderer in game settings

### Issue 2: Damaged Bundle Error

**Cause:** Broken code signature after module swap.

**Solution:** Re-seal the bundle:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 3: ACE "Driver Error 13"

**Cause:** Patched modules not loading correctly.

**Solution:** Verify swap paths and launch the patched app:
- Ensure `CrossOver_Endfield_Patch.app` is used (not stock CrossOver)
- Check module signatures with `codesign --verify`

---

## Performance Considerations

### Memory Constraints (16 GB Macs)

**Measured Requirements:**
- Endfield.exe: 8.9 GB (D3DMetal 3.0) → 11 GB (GPTK4)
- GPU memory: 5.4 GB → 6.2 GB
- Swap usage: Up to 6.8 GB on memory pressure

**Recommended Settings for 16 GB Macs:**
```ini
Graphics Quality: Very Low
Texture Quality: Medium
Shadow Quality: Very Low
Resolution: 1800×1169 (More Space)
DLSS: DLAA (native resolution AA)
Frame Cap: 60
```sql

### Graphics Backend Selection

| Backend | Performance | Features | Recommendation |
|---------|-------------|----------|----------------|
| D3DMetal | Excellent | DLSS/MetalFX, DX12 support | **Recommended** |
| DXMT | Good | DX11 support | Alternative |
| DXVK | Fair | DX10/11 support | Fallback |
| Vulkan | Poor | No macOS support | Not recommended |

---

## Advanced Configuration

### GPTK4 Integration (Optional)

```bash

# Install GPTK4 from Apple Developer

# Then apply to patched CrossOver

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Debug Logging

```bash

# Light debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,+process,+module" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Known Limitations and Future Work

### Current Limitations

1. **macOS 27+ Compatibility:** Requires manual GPTK4 integration
2. **Memory Usage:** High unified memory consumption on 16 GB Macs
3. **Graphics Settings:** Limited optimization options compared to native Windows

### Future Improvements

1. **Upstream Rosetta Fixes:** Submit signal handling fixes to CodeWeavers
2. **Native arm64 Support:** Develop equivalent patches for native arm64 CrossOver
3. **Performance Optimization:** Further graphics and memory optimizations

---

## Primary Sources and References

- **dw-proton:** <https://dawn.wine/dawn-winery/dwproton>
- **GE-Proton Issue #433:** <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- **WineHQ Bug 45083:** <https://bugs.winehq.org/show_bug.cgi?id=45083>
- **Apple GPTK:** <https://developer.apple.com/games/game-porting-toolkit/>
- **CrossOver 26 Advanced Settings:** <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26>

---

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch with debug

DEBUG=light ./scripts/launch-endfield.sh

# Direct launch with DX11

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Conclusion

The `dwproton_ace_patches` page documents the essential compatibility patches that enable Arknights: Endfield to run on Apple Silicon macOS. While these patches solve the ACE anti-cheat stage, they work in conjunction with macOS-specific fixes (like the Rosetta NOP handling) to provide a complete solution.

The implementation demonstrates that complex Windows games can be successfully ported to macOS through careful engineering and compatibility layer customization, though ongoing optimization and platform evolution present continued challenges.
