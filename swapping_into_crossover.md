# Swapping Into CrossOver

## Overview

The "swapping into CrossOver" page documents the process of deploying custom Wine modules into CrossOver to enable Arknights: Endfield to run on Apple Silicon macOS. This is a critical step in the Endfield_FineWine project that allows the game to bypass anti-cheat protections and run through the patched CrossOver Wine build.

## Key Concepts

### Why Module Swapping is Necessary

CrossOver's Wine implementation includes several components that prevent Endfield from running:
- VMProtect/TenProtect protector layer
- ACE (Anti-Cheat Expert) anti-cheat system
- Graphics translation pipeline issues

The solution involves building a custom Wine and swapping only the essential modules that fix these issues, while keeping CrossOver's other components intact.

### What Gets Swapped

Three core modules are swapped into CrossOver:

1. **`ntdll.so`** - Contains Rosetta 2 signal handling fixes and QPC timing
2. **`kernel32.dll`** - Contains the `KiUser*Dispatcher` int3 spoof
3. **`ntoskrnl.exe`** - Contains 17 backported NT kernel functions

All other libraries (graphics, audio, window management, etc.) remain stock CodeWeavers binaries.

## Prerequisites

### System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) - Intel not supported |
| **macOS** | 15 (Sequoia) or newer - tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Build Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required packages

brew install bison gnutls meson mingw-w64 pkg-config
```bash

## Building the Custom Wine

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

The build process is automated through `./scripts/build-wine.sh`. This script handles:

1. **Dependencies** - Installs required system packages
2. **Fetch** - Downloads CrossOver 26.3 Wine source (~142 MB)
3. **Apply** - Applies all 24 patches
4. **Configure** - Sets up 64-bit-only build under Rosetta
5. **Build** - Compiles the Wine modules

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step by step for debugging

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile Wine
```bash

### Step 3: Verify the Build

After building, you should have the patched modules in the build directory:

```bash

# Check for the three key modules

ls -la build/wine-build64/dlls/ntdll/ntdll.so
ls -la build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -la build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

## Deploying into CrossOver

### Method 1: Scripted Deployment (Recommended)

The `./scripts/swap-into-crossover.sh` script automates the entire deployment process:

```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 (optional, highly recommended)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support (optional)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```html

#### What the Script Does

1. **Creates a copy** of `/Applications/CrossOver.app` to avoid modifying the original
2. **Swaps the three patched modules** into the copy:
  - `x86_64-unix/ntdll.so`
  - `x86_64-windows/kernel32.dll`
  - `x86_64-windows/ntoskrnl.exe`
3. **Adds the lib64 rpath** to `ntdll.so` for proper dependency resolution
4. **Re-seals the bundle** with an ad-hoc signature
5. **Moves the patched app** to `/Applications/CrossOver_Endfield_Patch.app`

### Method 2: Manual Deployment

For those who prefer to understand or audit each step:

```bash

# 1. Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 3. Copy the patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. Add rpath to ntdll.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Module Details

### ntdll.so (Rosetta Fixes + QPC Timing)

**Purpose:** Fixes two critical Rosetta 2 bugs and provides ACE timing compatibility.

**Key Features:**
- **Rosetta Fix 1:** Skips multi-byte `0F 1F` NOP exception loops
- **Rosetta Fix 2:** Correctly classifies privileged `mov cr3` opcode
- **QPC Timing:** Uses high-resolution QueryPerformanceCounter for ACE timing checks

**File Location:** `lib/wine/x86_64-unix/ntdll.so`

**Technical Details:**
```c
// In signal_x86_64.c, segv_handler function
if (faulting_opcode == 0x0F1F) {
    // Decode and skip multi-byte NOP
    decode_nop_length();
    RIP += instruction_length;
    return EXCEPTION_CONTINUE_EXECUTION;
}

// Privileged instruction detection
if (is_privileged_instr(faulting_opcode)) {
    deliver EXCEPTION_PRIV_INSTRUCTION;
}
```bash

### kernel32.dll (KiUser*Dispatcher Spoof)

**Purpose:** Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return `int3` stubs.

**Why This Is Needed:** ACE's TenProtect shell hooks these dispatcher symbols to detect debuggers and intercept APC/callbacks. Returning `int3` stubs satisfies the hook without exposing real dispatcher addresses.

**File Location:** `lib/wine/x86_64-windows/kernel32.dll`

**Technical Details:**
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    if ((!wcsicmp(name, L"Endfield.exe")) ||
        (!wcsicmp(name, L"EM-Win64-Shipping.exe")))
        return TRUE;
    if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
        if (_wtoi(env) == 1) return TRUE;
    return FALSE;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

# endif

```javascript

### ntoskrnl.exe (ACE Kernel Backports)

**Purpose:** Implements 17 NT kernel functions that ACE's kernel driver (`ACE-BASE.sys`) expects.

**Functions Implemented:**
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, etc.
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, etc.
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, etc.

**File Location:** `lib/wine/x86_64-windows/ntoskrnl.exe`

## Code Signing and Verification

### Why Re-signing is Necessary

When you modify binaries inside a signed `.app` bundle, the bundle's seal becomes invalid. macOS will refuse to launch the app with a message like "CrossOver_Endfield_Patch is damaged and can't be opened."

### Re-signing Process

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-sign with ad-hoc signature (preserves entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Bundle Identifier Separation

To ensure app launchers target the patched CrossOver:

1. **Change Bundle Identifier:** `com.codeweavers.CrossOvEF` (25 characters, same length as original)
2. **Update Seed Launchers:** Patch `Menu Helper.cpbz2` and `Bottle Helper.cpbz2` to target the new identifier
3. **Re-sign and Repack:** Ensure all nested binaries target the patched app

## Testing and Verification

### Step 1: Verify the Patched App

```bash

# Check that the signature is valid

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Check that the modules are swapped

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "rosetta\|qpc"
```bash

### Step 2: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with D3DMetal + DLSS + MSync settings.

### Step 3: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or use the command line:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

### Step 4: Launch the Game

**From the Gryphline launcher (recommended):**
1. Open **`CrossOver_Endfield_Patch`** (not the stock `CrossOver`)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to Start → "Launch with DirectX 11"**

**Or start `Endfield.exe` directly:**
```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting Common Issues

### Issue 1: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The bundle seal is broken or missing.

**Solution:**
```bash

# Click Cancel (not Move to Trash), then re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Issue 2: "CrossOver.app is version X, expected 26.3"

**Cause:** The swap requires a matching Wine ABI.

**Solution:** Install CrossOver 26.3 specifically. The swap script will fail if the version doesn't match.

### Issue 3: ACE "driver error 13" comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Solution:**
- Verify the swap paths are correct
- Ensure you're launching the *patched* app (`CrossOver_Endfield_Patch.app`)
- Check that the bundle signature is valid

### Issue 4: Start programs from the CrossOver window

**Cause:** Per-program app stubs created by CrossOver have invalid signatures.

**Solution:** Always start programs from within the CrossOver window, not from `~/Applications/CrossOver/` (where Spotlight/Launchpad finds them).

### Issue 5: GRYPHLINK isn't listed in the bottle

**Cause:** Launcher shortcuts weren't registered with CrossOver's menus.

**Solution:** Re-register them:
```bash
/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

## Advanced Options

### Installing GPTK4 (Optional)

GPTK4 (Apple Game Porting Toolkit v4) provides significant performance improvements:

```bash

# Mount the "Evaluation environment for Windows games ..." DMG first

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual installation:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Mod Chain Support (EFMI Integration)

The swap script can also configure EFMI (XXMI) mod loading to chain to CrossOver's backend:

```bash

# Enable mod chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

This automatically:
1. Detects the bottle and backend
2. Locates the EFMI folder
3. Backs up `d3dx.ini`
4. Sets `proxy_d3d11` to point to CrossOver's backend `d3d11.dll`
5. Writes state for revert/re-apply

## Performance Considerations

### Memory Usage

With GPTK4 and DXMT + `-force-d3d11`:
- **~8–12 GB RAM** (50% reduction from ~16 GB without GPTK4)
- **120 FPS** on Max settings on M4 Pro

### CPU Usage

- **CPU completely maxed out** due to Rosetta 2 JIT translation
- **1–4 cores** heavily utilized depending on system load
- **Unity IL2CPP main thread** is the primary bottleneck

### Thermal Management

- **~90 °C** thermals under sustained play (normal for Apple Silicon)
- **MacBook Air is OFF-LIMITS** (no active cooling)
- **MacBook Pro, Mac Studio, Mac mini** recommended for sustained gaming

## Cleanup and Reinstallation

### To Remove the Patched App

```bash

# Move to Trash (preserves settings)

rm -rf /Applications/CrossOver_Endfield_Patch.app

# Or completely remove (wipes bottle settings)

rm -rf ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"
rm -rf ~/Library/Application\ Support/CrossOver/CrossOver_Endfield_Patch.app*
```bash

### To Reinstall

```bash

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Recreate the bottle if needed

./scripts/create-bottle.sh

#
