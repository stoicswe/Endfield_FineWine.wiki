# Endfield_FineWine — Engineering Reference: Crossover Wine Architecture

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom-patched CrossOver Wine**. This project represents the first known working setup for CrossOver + Endfield, providing the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

### Key Objectives

- ✅ **Anti-Cheat Compatibility**: Allow Endfield's ACE anti-cheat to operate on macOS
- ✅ **Graphics Translation**: Optimize DX11/Vulkan calls to Apple's D3DMetal
- ✅ **Near-Native Performance**: Achieve 120 FPS on Max settings with minimal compromises
- ✅ **User-Friendly Setup**: Provide scripts and documentation for building and deployment

---

## Architecture Overview

### Core Philosophy: Surgical Module Replacement

Instead of rebuilding the entire CrossOver app, this project takes a **minimalist approach** by building a **64-bit-only Wine** and swapping **only three critical modules** into CrossOver. This preserves all other functionality while fixing the specific compatibility issues.

```mermaid
flowchart LR
    A[Original CrossOver] --> B[Patched Wine Build]
    B --> C[Swap 3 Core Modules]
    C --> D[CrossOver_Endfield_Patch.app]
    D --> E[Arknights Endfield Bottle]
    E --> F[Endfield.exe]
    F --> G[ACE Anti-Cheat]
    G --> H[Graphics Translation]
    H --> I[Apple Silicon GPU]
```html

### The Three Critical Modules

| Module | Location in CrossOver | Responsibility | Status |
|---|---|---|---
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + NtDelayExecution QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ACE kernel service stubs |

---

## Technical Architecture Deep Dive

### 1. Rosetta 2 Bug Fixes (Stage 1)

Two novel discoveries in `dlls/ntdll/unix/signal_x86_64.c`:

#### Bug 1: Rosetta faults on multi-byte NOPs (`0F 1F`)

**Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOPs. Under Rosetta 2, some forms raise illegal instruction faults, triggering infinite SEH exception handling.

**Solution**: When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment RIP past the instruction.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem**: ACE kernel driver reads `CR3` control register as an anti-virtual-machine probe. Under Rosetta 2, executing `mov rbx, cr3` generates an invalid opcode fault instead of `#GP`, causing ACE to abort with "driver error 13".

**Solution**: In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions.

### 2. Anti-Cheat Port (Stage 2)

Ported from Linux dw-proton to CrossOver's Wine 11.0:

#### A. ntoskrnl.exe Backports (17 kernel routines)

ACE communicates with its Windows kernel driver expecting standard NT kernel exports. Backported implementations and stubs for missing functions:

- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

#### B. KiUser*Dispatcher int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

#### C. NtDelayExecution via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### 3. Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended for best performance |
| **Launch Flag** | `-force-d3d11` | Selects DirectX 11 backend |
| **GPTK Patch** | v4 (optional) | Highly recommended for performance |
| **Upscaling** | TAAU or AMD FSR3 | DLSS requires DXMT NGX fix |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` |

### 4. Surgical Module Swap Architecture

#### Why Only 3 Wine Modules Are Swapped

1. **Minimal Surface Area**: Reduces risk of breaking CrossOver functionality
2. **Targeted Fixes**: Addresses specific compatibility issues without wholesale changes
3. **Preserved Functionality**: All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Build Process

### Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all

# Or step by step (useful if something needs attention):

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Module Swap Script

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (if you prefer to do it by hand):

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Graphics Translation Mechanics

### Recommended Configuration

```bash

# For DXMT backend

export CX_GRAPHICS_BACKEND=dxmt
./scripts/launch-endfield.sh -force-d3d11

# For D3DMetal backend (with GPTK4)

export CX_GRAPHICS_BACKEND=d3dmetal

# Mount GPTK DMG and apply GPTK4 patch

```text

### Backend-Specific Considerations

#### DXMT (Recommended)

- **Advantages**: Thinner translation layer, better performance, lower memory usage (~8-12 GB vs D3DMetal's ~16 GB)
- **Limitations**: DLSS requires NGX fix; use TAAU or FSR3 on stock DXMT
- **Best for**: Players seeking maximum performance and memory efficiency

#### D3DMetal (Fallback)

- **Advantages**: Broader compatibility, works with GPTK4
- **Limitations**: Higher memory usage, lower FPS than DXMT
- **Best for**: Players needing maximum compatibility or GPTK4 features

### DLSS Compatibility

DXMT's `nvngx.dll` implements DLSS upscaling through MetalFX Temporal. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug:

- **Problem**: Game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail.
- **Solution**: Use DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) or use TAAU/AMD FSR3 on stock DXMT.

---

## Installation & Setup

### Quick Start (Patcher.app)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on its main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

### Manual Build and Installation

#### Step 1: Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

#### Step 2: Create Patched Copy

```bash
./scripts/swap-into-crossover.sh
```bash

#### Step 3: Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

#### Step 4: Install the Game

Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com), use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, keep the default install location, log in, and let the launcher download the game.

### Running the Game

Start the game from the Gryphline launcher, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

---

## Performance Considerations

### Hardware Requirements

- **Minimum**: Apple Silicon (M-series), macOS 15+, Rosetta 2
- **Recommended**: M4 Pro, 24 GB unified memory, macOS 27.0
- **Not Supported**: Intel Macs, MacBook Air (no active cooling)

### Performance Targets

| Configuration | Expected FPS | RAM Usage | Notes |
|---|---|---|---|
| **DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | ~8-12 GB | Recommended for best performance |
| **D3DMetal + GPTK4** | ~60 FPS | ~16 GB | Higher memory usage, lower FPS |
| **Vulkan + MoltenVK** | ~70 FPS | ~6 GB | Good alternative, different trade-offs |

### Optimization Tips

1. **Close background applications** before launching
2. **Use `-force-d3d11` launch flag** (or select "Launch with DirectX 11" in the Gryphline launcher)
3. **Set in-game resolution to 1080p** or use the 70-80% render scale slider
4. **Enable MSync** in the CrossOver bottle settings
5. **Monitor GPU utilization** and adjust settings accordingly

---

## Troubleshooting

### Common Issues and Solutions

#### 1. Black Screen on Launch

**Cause**: Game defaults to DirectX 12, which doesn't work under CrossOver 26.3

**Solution**:
- Start with the launcher\'s **Launch with DirectX 11** option
- Or launch with `-force-d3d11` flag

#### 2. White Screen After Game Update

**Cause**: Game update resets renderer to DirectX 12

**Solution**: Re-select DirectX 11 renderer in launcher or game settings

#### 3. Launcher Window Closes Immediately

**Cause**: Launcher\'s Chromium/QtWebEngine renderer crashes on GUI path

**Solution**: Start launcher through `wine` command instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

#### 4. Graphics Backend Issues

**DXMT DLSS Black Screen**: Use TAAU or AMD FSR3 with stock DXMT 0.80

**D3DMetal Compatibility**: Ensure GPTK4 DLLs match the framework version

#### 5. Performance Issues

**Memory Pressure Freeze**: Close background applications, reduce in-game settings

**Shader Compilation Stutters**: Allow shader cache to warm up; restart game periodically

### Debug Logging

To capture debug logs:

```bash

# Full log with CrossOver wrapper

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+seh,+loaddll,+process" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Lightweight: only specific channels

"$CXR/bin/wine" --bottle "Ar
