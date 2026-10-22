# Swapping Into CrossOver

## Overview

The custom-patched Wine modules must be deployed into a copy of **CrossOver** to create a working environment for **Arknights: Endfield** on Apple Silicon. Instead of rebuilding the entire CrossOver application (which bundles proprietary components, custom Clang builds, and graphics runtimes), this project builds a **minimal 64-bit-only Wine** and surgically swaps **only three core modules** into a copy of CrossOver.

This page covers the complete process of swapping the patched modules, re-signing the bundle, and troubleshooting common issues.

> **Prerequisite:** Complete the build step first using [`scripts/build-wine.sh`](../scripts/README.md) to produce the patched Wine modules.

---

## Why Module Swapping?

CrossOver ships a complete, proprietary Wine distribution with:
- Custom `win32on64` support
- D3DMetal / DXMT / DXVK graphics backends
- MSync synchronization
- Bundled fonts, TLS certificates, and system libraries

Rebuilding all of this from scratch would require:
- CodeWeavers' patched Clang/LLVM (which is no longer available)
- Re-implementing the entire graphics stack
- Matching CrossOver's exact build configuration

**The surgical swap approach** avoids all of this by keeping CrossOver's existing infrastructure intact and replacing only the modules that contain our anti-cheat and Rosetta fixes.

---

## The Three Patched Modules

Only three modules are swapped. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

| Module | CrossOver Path | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, `0F 1F` NOP skip, privileged instruction classification, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports for ACE anti-cheat |

### What Each Module Contains

#### `ntdll.so`

- **Rosetta Fix 1:** Decode and skip multi-byte `0F 1F` NOP instructions that Rosetta 2 erroneously faults on (VMProtect emits these by the hundreds of thousands)
- **Rosetta Fix 2:** Classify privileged instructions (`mov reg, cr3`) as `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, matching Linux behavior
- **QPC Timing:** Reimplements `NtDelayExecution` relative waits using high-resolution `QueryPerformanceCounter` spin loops for ACE timing checks

#### `kernel32.dll`

- **int3 Spoof:** When `Endfield.exe` calls `GetProcAddress` for `KiUserApcDispatcher` or `KiUserCallbackDispatcher`, returns a naked 4×`int3` (`0xCC`) stub instead of Wine's real dispatcher addresses. This defeats the tpshell (VMProtect/TenProtect) dispatcher hook that detects debugger presence.

#### `ntoskrnl.exe`

- **17 Em-Backports:** Implements or stubs the NT kernel functions ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls:
  - Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
  - Process/session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
  - Token & security: `PsReferencePrimaryToken`
  - Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
  - Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`
  - Plus additional ACE-CORE imports (`ace-core/` patches)

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves `@rpath` dependencies through the **calling binary's** `LC_RPATH`. Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**The fix:** Bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

---

## Method 1: Scripted Deployment (Recommended)

The swap is fully automated by [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh).

### Basic Usage

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Adds the required `LC_RPATH` to `ntdll.so`
4. Re-seals the whole bundle with an ad-hoc signature
5. Verifies the signature
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### With GPTK4 (Optional)

To include Apple's Game Porting Toolkit 4 D3DMetal upgrade:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the folder to `~/Downloads/GPTK_4/redist/lib/external` first — the script picks it up automatically on subsequent runs.

### Mod Chain Support (EFMI)

To also configure EFMI modding chain support:

```bash
MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

See [`mod-injection/08-patcher-integration-plan.md`](../mod-injection/README.md) for details.

---

## Method 2: Manual Deployment

If you prefer to do it by hand (for understanding or auditing), follow these steps:

### Step 1: Copy CrossOver

```bash

# Must be CrossOver 26.3 — the swapped modules match the Wine 11.0 ABI

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2: Swap the Three Patched Modules

```bash

# Move the originals aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy in the patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Add the Required Rpath to ntdll.so

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Update Bundle Identifier and Launcher Templates

To isolate the patched environment from the stock CrossOver:

```bash

# 1. Change CFBundleIdentifier (25 chars, same length as stock)

/usr/lib/PlistBuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" "$APP/Contents/Info.plist"

# 2. Patch the seed launcher templates

# Unpack Menu Helper.cpbz2 and Bottle Helper.cpbz2, patch their internal

# Info.plist and binaries to target com.codeweavers.CrossOvEF, re-sign, and repack.

```bash

### Step 5: Re-seal the Bundle

```bash

# Remove quarantine and Finder info xattrs

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the outer bundle ad-hoc (preserves CodeWeavers' nested signatures

# and the app's entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE first launch — a broken seal flags every binary as damaged

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** A bundle with a broken signature seal gets flagged as "damaged" and every binary inside is killed. Re-sealing preserves CodeWeavers' Developer ID signatures on nested binaries and keeps the app's entitlements intact.

---

## The Verified Recipe (CrossOver 26.3 / macOS 27.0 / M4)

The following approach has been verified on the reference hardware:

### What Works

- **Re-sealing only the outer bundle** with `codesign --force --sign - --preserve-metadata=entitlements`
- Nested binaries keep CodeWeavers' Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature — stock CrossOver's PE files have none; the bundle seal covers them
- The main executable keeps its entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic)
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

### Critical: Staging in a Temporary Location

Stage the patched app in `$TMPDIR` and then `mv` it into place. If you edit files inside the patched app by hand after it has been launched, macOS tags it with `com.apple.macl` and blocks further edits.

### Replace, Don't Overwrite

Use `mv` + `cp` rather than overwriting in place. Overwriting in place can corrupt the file's metadata and break the bundle seal.

---

## Post-Swap Verification

After swapping, verify that:

1. **The bundle seals correctly:**
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

2. **The rpath is present:**
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

3. **The patched modules are in place:**
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

4. **The originals are backed up:**
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so.cxorig
```bash

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken.

**Fix:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Binaries Killed with Exit 137

This happens when the bundle has a `com.apple.provenance` xattr and the seal was stripped rather than re-sealed. macOS checks the signature at first exec, and with the seal stripped, every binary inside is SIGKILLed.

**Fix:** Always re-seal the outer bundle ad-hoc rather than stripping the signature.

### "Operation not permitted" when Modifying the App

macOS App Management protects apps that have been launched. If you try to modify files inside the patched app after it has been run, you'll get this error.

**Fix:** Use the scripted path, which builds a fresh copy. Or stage the app in a temporary location before moving it into `/Applications/`.

### ACE "driver error 13" Returns

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Fix:** Verify the swap paths and ensure you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver.

### The Game Falls Back to WineD3D (Error 80004005)

The `cxcompatdb.so` library failed to load because `ntdll.so` is missing the `lib64` rpath.

**Fix:** Verify the rpath was added in Step 3 above. The correct rpath is:
```text
@loader_path/../../../lib64
```text

### CrossOver Version Mismatch

The swap needs a matching Wine ABI. If you see version mismatch errors:

**Fix:** Install CrossOver 26.3 specifically. Point builds that all say `26.3` can ship different Wine modules.

---

## Related Documentation

| Document | Topic |
|---|---|
| [`installation.md`](installation.md) | Full installation guide including the swap step |
| [`project-information/05-swapping-into-crossover.md`](project-information/README.md) | Deep technical dive into the swap mechanism, CXPatcher, code-signing, and SIP |
| [`project-information/13-working-solution.md`](project-information/README.md) | The complete working solution including swap lessons learned |
| [`scripts/swap-into-crossover.sh`](../scripts/README.md) | The swap script — reference implementation |
| [`patcher-app/README.md`](patcher-app/README.md) | The FineWine Patcher.app GUI for swapping |
| [`graphics-performance.md`](graphics-performance.md) | Graphics backends and the optional GPTK4 upgrade |
| [`troubleshooting.md`](troubleshooting.md) | Common failures and fixes |

---

## License Note

The swapped modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [`patches/README.md`](../patches/README.md) for the full provenance.
