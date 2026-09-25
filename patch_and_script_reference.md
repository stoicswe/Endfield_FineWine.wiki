# Patch & Script Reference

> **Location:** `patches/` and `scripts/` directories  
> **Purpose:** This reference documents the Wine patches and automation scripts that constitute the Endfield_FineWine compatibility layer. For the user-facing guides, see [installation.md](installation.md) and [troubleshooting.md](troubleshooting.md). For the engineering background, see [technical.md](technical.md).

---

## Overview

The project consists of two complementary component sets:

| Component | Purpose | Location |
|---|---|---|
| **Patches** | Wine source modifications that fix Rosetta 2 bugs, spoof Windows kernel APIs, and satisfy ACE anti-cheat | `patches/stage1-macos/`, `patches/stage2-dwproton/` |
| **Scripts** | Automation for building, deploying, bottling, launching, and debugging the patched Wine | `scripts/` |

Both are licensed under MIT (scripts/docs) or LGPL-2.1-or-later (patches, derived from Wine). See [LICENSE](LICENSE) and the [README](../README.md) for details.

---

## Patch Reference

### Stage 1 — macOS Rosetta 2 Fixes (`patches/stage1-macos/`)

These are **novel discoveries** specific to running x86_64 Wine under Rosetta 2 on Apple Silicon. They fix two bugs in how Rosetta 2 delivers CPU exceptions for x86 instructions.

#### Bug 1: Multi-byte NOP Fault (`0F 1F` Skip)

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Problem:** VMProtect emits `0F 1F` multi-byte NOPs pervasively (100k+ per launch). Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on these harmless NOPs, triggering a collided-unwind loop and stack overflow in `EndfieldBase.dll`.  
**Fix:** Decode the NOP length (ModRM + optional SIB + displacement) and advance `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping is semantically exact.

```c
// In segv_handler, TRAP_x86_PRIVINFLT case:
case 0x1F:  // multi-byte NOP group
    // Decode length from ModRM/SIB/displacement
    rip += nop_length;
    break;
```text

#### Bug 2: Privileged Instruction Misclassification (`mov cr3`)

**Problem:** ACE's driver reads `mov rbx, cr3` (ring-0 only) as an anti-VM probe. On Linux this delivers `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an invalid-opcode fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE fails with "driver error 13".  
**Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

```c
// In segv_handler:
if (is_privileged_instr(ctx)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
    return;
}
```text

**Scope:** These fixes are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and affect any VMProtect/TenProtect-protected title.

### Stage 2 — dw-proton ACE Patches (`patches/stage2-dwproton/`)

Ported from [dw-proton (Dawn Winery)](https://dawn.wine/), these patches satisfy ACE's kernel-driver and timing requirements. They are applied on top of Stage 1.

#### Patch Family 1: `em-backports` (ntoskrnl.exe)

Author: Etaash Mathamsetty. Plain portable C, no arch guards. Implements/stubs the kernel functions ACE's driver calls.

| # | Function | Status |
|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

**Conflict note:** `create_process_object` (0014) is the only process-creation patch and the most likely to conflict with CrossOver's tree.

#### Patch Family 2: `misc-dw` (HACKs)

| # | Patch | Purpose | Arch |
|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof** `KiUserApcDispatcher`/`KiUserCallbackDispatcher` | Defeat ACE dispatcher probe | ⚠️ x86_64 only |
| 0003 | **Gate the int3 hack** (`needs_int3_hack()`) | Limit to Endfield procs + env override | ⚠️ x86_64 only |
| 0004 | **`NtDelayExecution` via QPC** | Timing-sensitivity fix | portable |
| 0005–0007 | `wdfldr.sys` stubs | WDF loader for driver binding | portable |
| 0008 | `KeGetCurrentIrql` stub | IRQL stub | portable |
| 0009 | `NtUserEnableMouseInPointer` fix | Mouse-in-pointer | portable |
| 0010 | HACK `kernelbase` delay return | Timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on AV | AV unwind fix | portable |
| 0012 | HACK `winex11` skip overlay windows | Overlay (X11-only, macOS-irrelevant) | portable |

**Critical:** The int3 hack (0002/0003) is `#ifdef __x86_64__`-guarded. It only compiles into an x86_64 Wine build (the Rosetta-translated configuration). A native arm64 CrossOver would not include it.

#### The `NtDelayExecution` QPC Patch (verbatim)

`dlls/ntdll/unix/sync.c`, relative-wait branch:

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
        if (select( 0, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

**macOS caveat:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

---

## Script Reference

### Build Scripts

#### `scripts/build-wine.sh`

Builds the patched Wine from source. Requires CrossOver 26.3 source, Xcode CLT, Homebrew, and Rosetta 2.

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (for debugging)

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

**Key notes:**
- Builds a **64-bit-only Wine** (no `win32on64` needed — Endfield is 64-bit only).
- Uses standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping the unavailable patched CrossOver clang.
- Intentionally minimal (no bundled fonts/TLS/graphics libs) — only 3 core modules are swapped later.

#### `scripts/swap-into-crossover.sh`

Deploys the patched Wine into a copy of CrossOver.

```bash
./scripts/swap-into-crossover.sh
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` to `build/CrossOver_patched.app`
2. Swaps 3 patched modules:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 spoof)
  - `x86_64-windows/ntoskrnl.exe` (17 em-backports)
3. Optionally integrates GPTK4 D3DMetal if `GPTK_DIR` is set
4. Fixes `ntdll.so` rpath: `install_name_tool -add_rpath "@loader_path/../../../lib64"`
5. Ad-hoc re-signs the bundle (`codesign --force --sign - --preserve-metadata=entitlements`)
6. Verifies the signature before first launch
7. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

**⚠️ Critical:** The rpath fix is essential. Without it, `cxcompatdb.so` fails to load (missing `libgnutls.30.dylib`), D3DMetal is never applied, and DX11 falls through to wined3d with error `80004005`.

#### `scripts/create-bottle.sh`

Creates the "Arknights Endfield" bottle with optimal settings.

```bash
./scripts/create-bottle.sh           # Create new bottle
UPDATE=1 ./scripts/create-bottle.sh  # Re-apply settings to existing bottle
```bash

**Bottle configuration:**
- Windows 11 64-bit
- Graphics backend: D3DMetal
- DLSS: on (MetalFX)
- MSync: on

Sets `cxbottle.conf` keys:
```ini
[CX_GRAPHICS_BACKEND] = d3dmetal
[D3DM_ENABLE_METALFX] = 1
[WINEMSYNC] = 1
```bash

### Launch Scripts

#### `scripts/launch-endfield.sh`

Launches Endfield with proper working directory, graphics args, and debug logging.

```bash
./scripts/launch-endfield.sh              # Normal launch
DEBUG=light ./scripts/launch-endfield.sh  # Wine errors only (cheap)
DEBUG=1 ./scripts/launch-endfield.sh      # Full CrossOver log (heavy)
GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh  # Override graphics args
```bash

**What it does:**
- Cleans up stale wineserver processes
- Appends `-force-d3d11` to force DirectX 11 mode (overrides with `GFXARGS`)
- Sets debug logging channels
- Launches via the patched CrossOver app

**Why `-force-d3d11`:** Endfield defaults to Vulkan/DX12, which fail under CrossOver 26.3 (DX12 → `vkd3d` can't compile DXIL shaders; Vulkan → MoltenVK fails). DX11 uses the mature D3DMetal/DXMT path.

### Debug/Capture Scripts

#### `scripts/01-capture-failure.sh`

Captures failure logs for bug reports. Uses `CX_LOG` and `--wait-children` because CrossOver's `bin/wine` is a Perl wrapper that overwrites `WINEDEBUG`.

```bash
./scripts/01-capture-failure.sh
```bash

**Output:** `~/endfield-debug/<timestamp>/cxlog.txt`

**Key log channels** (CrossOver always enables with `CX_LOG`):
- `+timestamp`, `+pid`, `+seh`, `+unwind`, `+process`, `+module`, `+loaddll`, `+threadname`

**Manual capture** (if you need specific channels):
```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "+seh,+virtual,+relay" \
  --wait-children --cx-app "$TARGET"
```bash

---

## Integration Notes

### Module Swap Manifest

Only **3 Wine modules** are swapped into CrossOver. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

| Module | CrossOver Path | Patched Content |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta NOP-skip + privileged-instr fix + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl em-backports |

### Code Signing Requirements

macOS requires ad-hoc signatures on all Mach-O binaries. The swap script re-seals the **outer bundle** only (preserving CodeWeavers' nested Developer ID signatures):

```bash
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```bash

**⚠️ Provenance issue:** If the copy has a `com.apple.provenance` xattr (attached to files created by apps that were Gatekeeper-checked after download), stripping the signature alone is insufficient — every binary inside gets SIGKILLed. The script's re-seal approach works around this.

### The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at process start to apply graphics backends.
