# Endfield_FineWine — Crossover Wine Architecture

*Comprehensive technical documentation for running Arknights: Endfield on Apple Silicon through CrossOver Wine*

---

## Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves three major compatibility layers:

1. **VMProtect/TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DXMT)

The solution combines novel Rosetta 2 bug fixes, a port of Linux dw-proton anti-cheat patches, dynamic linker corrections, and surgical module replacement into CrossOver.

---

## Key Features

- ✅ **VMProtect/TenProtect protector** runs without crashing
- ✅ **ACE anti-cheat fully passes** (no more driver error 13)
- ✅ **Unity engine** loads and initializes
- ✅ **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`)
- ✅ **Login screen renders** - game is playable
- ✅ **One novel Rosetta 2 fix** (multi-byte NOP exception handling)
- ✅ **One novel Rosetta 2 fix** (privileged instruction classification)
- ✅ **17 ntoskrnl.exe kernel backports** from dw-proton
- ✅ **`KiUser*Dispatcher` int3 dispatcher spoof** from dw-proton
- ✅ **`NtDelayExecution` QPC timing** from dw-proton

---

## Technical Architecture Overview

### Core Components

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Module Swap Architecture

Instead of replacing the entire CrossOver app, we surgically swap only three core modules:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

---

## Building the Patched Wine

### Prerequisites

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config git make flex

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install
```bash

### Build Process

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### Build Options

```bash

# Build with minimal dependencies (faster, smaller)

./scripts/build-wine.sh configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb --without-v4l2

# Build with specific optimization flags

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win64 --with-vulkan
```javascript

---

## Deploying into CrossOver

### Scripted Deployment (Recommended)

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# With optional GPTK4 integration

GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Manual Deployment

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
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

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Creating the Bottle

### Bottle Creation Script

```bash

# Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```yaml

### Bottle Configuration

The bottle is configured with these settings:

```ini

# cxbottle.conf settings

"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```bash

### Installing the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Or via command line:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

---

## Running the Game

### Direct Launch (Recommended)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launcher Path (for installation/updates)

```bash

# Start the Gryphline launcher from the patched CrossOver's bottle page

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

```bash

# Lightweight logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Graphics Backend Selection

### Backend Options

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Recommended Configuration

For optimal performance on Apple Silicon:

```bash

# Use DXMT with -force-d3d11 (recommended)

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Or use D3DMetal (slower but works)

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh
```text

---

## Anti-Cheat Fixes

### Rosetta 2 Bug Fixes

Two novel Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:

#### Bug 1: Multi-byte NOP (`0F 1F`) Fault

- **Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOPs; Rosetta raises illegal-instruction fault on them
- **Fix:** Decode instruction length and increment RIP past the instruction
- **Result:** VMProtect executes smoothly without crashing

#### Bug 2: Privileged Instruction (`mov reg, cr3`) Classification

- **Problem:** ACE kernel driver reads `CR3` as anti-VM probe; Rosetta generates invalid opcode fault instead of `#GP`
- **Fix:** Inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`
- **Result:** ACE's anti-VM check passes completely

### dw-proton Anti-Cheat Port

Ported from Linux dw-proton (Dawn Winery):

#### 1. `ntoskrnl.exe` Backports (17 kernel routines)

- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, etc.
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, etc.
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, etc.

#### 2. `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

- **tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
- Patch spoofs `GetProcAddress` for these symbols to return an `int3` stub
- Satisfies the hook without exposing real dispatcher addresses

#### 3. `NtDelayExecution` via QPC Timing (`ntdll.so`)

- ACE performs timing checks sensitive to sleep granularity
- Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops

---

## Modding Support

### EFMI Mod Chain Integration

The project includes support for EFMI (3DMigoto) modding through a chain-load mechanism:

#### Chain Target Table

| `CX_GRAPHICS_BACKEND` | Chain target (in-bottle form) |
|---|---|
| `d3dmetal` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib64\apple_gptk\wine\x86_64-windows\d3d11.dll` |
| `dxmt` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll` |
| `dxvk` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib\dxvk\x86_64-windows\d3d11.dll` |
| *(wined3d / unset)* | **not needed** — the default chain already ends at the system `d3d11.dll`, which *is* wined3d in that case |

#### Mod Chain Script

```bash

# Optional mod chain phase (run after app patch)

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" MOD_APP="$DEST_APP" ./scripts/swap-into-crossover.sh
```python

#### EFMI Integration Steps

1. **Locate EFMI folder:** `XXMI Launcher Config.json` → `Importers.EFMI.Importer.importer_path`
2. **Backup `d3dx.ini`:** Preserve original configuration
3. **Edit `[System]` section:** Uncomment/replace `proxy_d3d11` with backend target
4. **Add marker line:** `; FineWine chain: <backend> <target-hash8> <date>`
5. **Write state file:** `EFMI/d3dx.ini.finewine-chain` with app path, backend, target, hash, mode
6. **Verify:** Check marker presence and proxy_d3d11 line in `[System]`

---

## Performance Optimization

### Hardware Specifications & Real-World Performance

**Tested on:** Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3

| Configuration | Expected FPS | Notes |
|---|---|---|
| **Optimal DX11 setup** | **~120 FPS** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` + TAAU |
| **M4 Pro / M3 Pro** | ~60 FPS | Medium, 100% render scale, D3DMetal |
| **M3 (base, 8-core)** | ~45–60 FPS | 1080p-class, D3DMetal or DXMT |
| **16 GB Macs** | ~45–60 FPS | Medium / Low, DXMT + `-force-d3d11` + TAAU |

### Performance Tips

```bash

# Force 60 FPS cap (reduces heat and memory bandwidth contention)

D3DM_MAX_FPS=60 ./scripts/launch-endfield.sh

# Use DXMT for better memory efficiency

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Close background apps before playing

# (browsers, Discord, Creative Cloud, AI assistants)

```text

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution:** Install CrossOver 26.3 specifically (the swapped modules must match the build's Wine 11.0 ABI).

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`. The script re-seals the bundle.

#### Issue: ACE "driver error 13" comes back

**Solution:** Verify the
