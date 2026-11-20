# Swapping Custom Wine Modules into CrossOver

## Overview

The module swapping process is a core component of the Endfield_FineWine solution. Instead of building a complete custom Wine distribution, we surgically replace only the three critical modules inside a licensed copy of CrossOver. This approach preserves CrossOver's existing graphics stack (D3DMetal, MoltenVK, fonts, TLS) while injecting the anti-cheat compatibility fixes and Rosetta 2 workarounds.

The swap is performed on a **copy** of your licensed CrossOver 26.3 installation — your original app is never modified.

## Why Module Swapping?

CrossOver 26.3 bundles Wine 11.0 with CodeWeavers' proprietary patches. Building a complete replacement would mean losing:

- **D3DMetal / GPTK integration** — Direct3D → Metal translation
- **MoltenVK** — Vulkan → Metal translation  
- **MSync** — Mach semaphore synchronization
- **Fonts, TLS, and other bundled libraries**
- **CrossOver's bottle management and GUI**

By swapping only the three patched modules, we keep all of the above intact while adding the necessary fixes for Arknights: Endfield's ACE anti-cheat and VMProtect protector.

## The Three Swapped Modules

| Module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backported NT kernel functions |

### What Each Module Fixes

**ntdll.so** — The most critical module:
- **Rosetta NOP fix**: Decodes and skips multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults on (VMProtect emits these by the hundreds of thousands)
- **Privileged instruction fix**: Maps `mov reg, cr3` (ACE's anti-VM probe) to `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior
- **QPC timing**: Reimplements `NtDelayExecution` relative waits using `QueryPerformanceCounter` for anti-cheat timing checks

**kernel32.dll** — The tpshell workaround:
- Returns `int3` stubs for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress`, defeating the protector's dispatcher hooking

**ntoskrnl.exe** — The ACE kernel interface:
- Implements 17 NT kernel functions that ACE's driver calls but stock Wine leaves unimplemented
- Includes `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsReferencePrimaryToken`, and others

## Prerequisites

Before starting, ensure you have:

- [ ] **CrossOver 26.3** installed and licensed from [CodeWeavers](https://www.codeweavers.com/crossover)
- [ ] **Rosetta 2** installed: `softwareupdate --install-rosetta --agree-to-license`
- [ ] **Xcode CLT**: `xcode-select --install`
- [ ] **Homebrew** installed (Apple Silicon, `/opt/homebrew`)
- [ ] **The game** — licensed Arknights: Endfield via the Gryphline launcher
- [ ] **~5 GB free disk space** for the build tree
- [ ] **macOS 15 (Sequoia) or newer** (tested on macOS 26.5 and 27.0)

## Scripted Deployment (Recommended)

The `swap-into-crossover.sh` script automates the entire process. First, build the patched Wine:

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (deps → fetch → apply patches → configure → build)

./scripts/build-wine.sh all
```bash

Then deploy into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

### What the Script Does

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the three patched modules (backing up originals as `.cxorig`)
3. Adds the required `LC_RPATH` to `ntdll.so` for `cxcompatdb.so` → `libgnutls` resolution
4. Re-seals the entire bundle with an ad-hoc signature
5. Verifies the signature before moving into place
6. Installs as `/Applications/CrossOver_Endfield_Patch.app`

### Optional GPTK4 Integration

For best performance, you can also integrate Apple's Game Porting Toolkit 4:

```bash

# Mount the GPTK DMG (downloaded from Apple's developer site)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Manual Deployment

If you prefer to perform the swap by hand (for understanding or auditing):

### Step 1: Copy CrossOver

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2: Swap the Three Modules

```bash

# Move originals aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Fix ntdll.so RPATH

This step is **critical** — without it, `cxcompatdb.so` fails to load and D3DMetal won't engage:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Re-seal the Bundle

```bash

# Remove quarantine and Finder info

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-seal with ad-hoc signature, preserving entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping?** A bundle with a broken seal gets flagged as "damaged" and every binary inside is killed. The re-seal preserves CodeWeavers' nested signatures and the app's entitlements.

## The LC_RPATH / cxcompatdb Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to apply the bottle's graphics backend (`CX_GRAPHICS_BACKEND`). The `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves `@rpath` through the **calling binary's** `LC_RPATH`. Our minimal build's `ntdll.so` only had `@loader_path/`, so `cxcompatdb.so` silently failed to load — falling back to WineD3D and producing `80004005` DirectX device creation errors.

The `install_name_tool` command above bakes `@loader_path/../../../lib64` directly into `ntdll.so`, ensuring D3DMetal initializes correctly.

## Code-Signing Details

### What Works on Apple Silicon

On Apple Silicon, every Mach-O must carry at least an ad-hoc signature to execute. The verified approach (tested on CrossOver 26.3.0 / macOS 27.0 / M4):

- **Nested binaries** keep CodeWeavers' Developer ID signatures
- **`bin/wineloader` and `bin/wineserver`** carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- **PE modules** (`kernel32.dll`, `ntoskrnl.exe`) need no signature — stock CrossOver's PE files have none
- **The main executable** keeps its entitlements but loses the hardened runtime
- **GPTK's frameworks** keep Apple's signatures when copied with `ditto --noextattr`

### What Fails

- **Stripping only** works while the copy has no `com.apple.provenance` xattr. A provenance-tagged bundle has its signature checked at first exec, and with the seal stripped, every binary inside is SIGKILLed (exit 137).
- **`--deep` re-signing** throws away CodeWeavers' signatures and entitlements — not needed here.

## Post-Deployment: Bottle Creation

After patching, create the game bottle **from the patched app**:

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```python

> **Important:** CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it. A bottle or launcher made in the stock CrossOver keeps opening the **stock** CrossOver. Delete launchers from `~/Applications/CrossOver/` and re-create them from `CrossOver_Endfield_Patch.app`.

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`.

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the **patched** app.

### Clicking a bottle's program opens the stock CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub. Delete the stubs under `~/Applications/CrossOver/` and recreate the bottle from `CrossOver_Endfield_Patch.app`.

### Game runs but log shows `KeBugCheckEx 65636154`

This is **harmless for gameplay**. ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 second for the event, then bug-checks. The user-mode ACE process is separate and stays connected.

### White screen after a game update

The game reset its renderer to DirectX 12. Re-select DirectX 11 in the launcher.

### Debugging the Swap

To verify the swap worked correctly:

```bash

# Check that patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# Verify the bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check that cxcompatdb loads correctly (run any DX11 program)

CX_LOG=/tmp/cxlog.txt /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --debugmsg +process notepad
grep "set_graphics_backend" /tmp/cxlog.txt
```text

## Related Documentation

- [Installation Guide](installation.md) — Full setup including building the patched Wine
- [Technical Architecture](technical.md) — How the patches work under the hood
- [Graphics & Performance](graphics-performance.md) — D3DMetal, DXMT, GPTK4 details
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Patches Reference](patches/README.md) — Every patch and its origin
- [Building CrossOver Wine](project-information/04-building-crossover-wine.md) — Build process details
- [Swapping into CrossOver (Research)](project-information/05-swapping-into-crossover.md) — Original research on the swap mechanism
- [FineWine Patcher App](patcher-app/README.md) — GUI alternative to the script
