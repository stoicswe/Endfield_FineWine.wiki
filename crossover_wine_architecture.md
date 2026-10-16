# Endfield_FineWine — CrossOver Wine Architecture

## Overview

This document provides a comprehensive technical overview of the **CrossOver Wine architecture** as implemented in the Endfield_FineWine project. It covers the core components, patching mechanisms, module swapping, and deployment pipeline that enable Arknights: Endfield to run on Apple Silicon macOS.

> **Note:** This architecture documentation complements the user guides in `installation.md`, `graphics-performance.md`, and `troubleshooting.md`. For end-user setup instructions, refer to those documents first.

---

## 1. Architecture Overview

### 1.1 Core Components

The Endfield_FineWine project builds upon CodeWeavers CrossOver with surgical module replacements. The architecture follows this layered model:

```text
┌──────────────────────────────────────────────────────────────┐
│  Application Layer (Gryphline Launcher + Endfield.exe)       │
├──────────────────────────────────────────────────────────────┤
│  CrossOver Patched Wine (x86_64 under Rosetta 2)             │
│  ├─ ntdll.so      → Rosetta signal fixes + QPC timing         │
│  ├─ kernel32.dll  → int3 dispatcher spoof                     │
│  ├─ ntoskrnl.exe  → 17 kernel backports (ACE)                │
│  └─ Other modules → Stock CodeWeavers binaries               │
├──────────────────────────────────────────────────────────────┤
│  macOS System Layer                                            │
│  ├─ Rosetta 2 (x86_64 → arm64 translation)                   │
│  ├─ D3DMetal / DXMT / DXVK + MoltenVK (graphics)            │
│  └─ SIP / Code-signing / Gatekeeper (security)              │
└──────────────────────────────────────────────────────────────┘
```python

### 1.2 Key Architecture Decisions

| Decision | Rationale |
|----------|-----------|
| **x86_64 Wine under Rosetta 2** | Required for `#ifdef __x86_64__` dw-proton patches (int3 hack, em-backports). Native arm64 CrossOver would not compile these fixes. |
| **Minimal Wine build** | Only 3 modules swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`); CrossOver provides D3DMetal, fonts, TLS, etc. |
| **Module swap over full rebuild** | Avoids needing CodeWeavers' patched clang/LLVM (`win32on64`); builds with standard Homebrew clang + `mingw-w64`. |
| **Ad-hoc code-signing** | SIP on Apple Silicon requires at least ad-hoc signature for swapped binaries; provenance xattr can block stripping. |

---

## 2. The Three Patched Modules

### 2.1 `ntdll.so` — Rosetta Signal Handling

**Location:** `lib/wine/x86_64-unix/ntdll.so` (in patched CrossOver)

**Patches applied:**
- `0F 1F` multi-byte NOP skip (VMProtect/TenProtect fault workaround)
- Privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` classification (ACE anti-cheat fix)
- `NtDelayExecution` QPC timing reimplementation

**Technical details:**
```c
// In signal_x86_64.c segv_handler, case 0x1F:
decode instruction length (mod/rm, SIB, displacement)
increment RIP past the NOP instruction
// Previously: fault raised, infinite SEH recursive loop occurred
```text

**Why it matters:** VMProtect emits ~23,000 `0F 1F` NOPs per launch. Without the skip, Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION`, triggering Wine's SEH handler and causing stack overflow before the game even loads.

### 2.2 `kernel32.dll` — Dispatcher Spoof

**Location:** `lib/wine/x86_64-windows/kernel32.dll`

**Patches applied:**
- `KiUserApcDispatcher` → 4× `int3` (`0xCC`) stub
- `KiUserCallbackDispatcher` → 4× `int3` (`0xCC`) stub
- Process-name gate: only applies to `Endfield.exe` or `EM-Win64-Shipping.exe`

**Technical details:**
```c
// In kernel32/module.c get_proc_address():

# ifdef __x86_64__

if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 ||
     strcmp(function,"KiUserCallbackDispatcher")==0))
{
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;
}

# endif

```javascript

**Why it matters:** ACE's TenProtect "tpshell" hooks these dispatcher entry points to detect debuggers/probes. Returning `int3` breakpoints defeats the hook without exposing real addresses.

### 2.3 `ntoskrnl.exe` — Kernel Backports

**Location:** `lib/wine/x86_64-windows/ntoskrnl.exe`

**Patches applied (17 functions):**
- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- `PsGetThreadProcess`, `PsGetProcessImageFileName`
- `SeLocateProcessImageName`, `PsReferencePrimaryToken`
- `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`
- `PsGetContextThread`, `KeCapturePersistentThreadState`

**Technical details:** These are user-mode stubs that emulate Windows kernel functions ACE's driver (`ACE-BASE.sys`) calls during initialization. Without them, ACE aborts with "driver error 13".

---

## 3. Module Swap Mechanism

### 3.1 Swap-into-Crossover Script

The `scripts/swap-into-crossover.sh` script automates the deployment:

```bash

# 1. Copy CrossOver.app to staging

cp -a /Applications/CrossOver.app build/CrossOver_patched.app

# 2. Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Add rpath for cxcompatdb.so → libgnutls

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Code-sign and re-seal

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3.2 Manual Module Swap (Audit-Friendly)

For users who prefer auditing over scripting:

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Install patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath and re-sign

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** A bundle with a broken code signature gets macOS's Gatekeeper flagging it as "damaged" and killing every binary with exit 137. Re-sealing preserves the entitlements while replacing the ad-hoc signature.

---

## 4. Rosetta 2 Integration

### 4.1 Architecture

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64. The full translation stack:

```json
Windows API → Wine (x86_64) → Rosetta 2 (x86_64→arm64) → arm64 CPU
```json

### 4.2 Runtime Behavior

- **Wine binaries** (`wineserver`, `wineloader`, all `lib/wine` and `lib64/wine` PE files) are `Mach-O x86_64`
- **Rosetta 2** transparently translates x86_64 instructions at runtime
- **win32on64** 32-on-64 support runs 32-bit guest code inside a 64-bit process using LDT/i386 set_ldt
- **Graphics backends** (D3DMetal, DXMT, DXVK+MoltenVK) translate to Metal via their own pathways

### 4.3 Critical Caveat

The dw-proton int3 hack is `#ifdef __x86_64__` — it **only compiles into an x86_64 Wine build**. A future native arm64 CrossOver would not include it. This is why the project targets the DIY FOSS build path that produces x86_64 Wine under Rosetta 2.

---

## 5. Graphics Backend Configuration

### 5.1 Backend Options

CrossOver 26 exposes five per-bottle backends:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **Wine (wined3d)** | Auto | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without flag |

### 5.2 Recommended Configuration

```bash

# Set bottle backend to DXMT (DXMT + -force-d3d11)

CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11 flag

-force-d3d11

# Upscaling: TAAU or FSR3 on stock DXMT 0.80

# DLSS requires NGX resource-parameter fix (3Shain/dxmt#235)

```bash

### 5.3 GPTK4 / D3DMetal 4 (Optional Upgrade)

> **Highly recommended** for 120 FPS and ~50% RAM reduction.

```bash

# Install GPTK4 from Apple's DMG

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh

# Or manually:

GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

---

## 6. Build and Deployment Pipeline

### 6.1 Build Workflow

```bash

# 1. Clone and enter directory

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps
