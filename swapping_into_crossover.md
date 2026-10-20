# Swapping into CrossOver — Engineering Reference

## Page Overview

This page documents the process of building and deploying a custom-patched CrossOver Wine build for running **Arknights: Endfield** on Apple Silicon macOS. The process involves building patched Wine modules, swapping them into a CrossOver application bundle, creating a game bottle, and configuring the environment for optimal performance.

**Status**: ✅ Working — verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

> **⚠️ Important**: This process requires a licensed copy of CrossOver 26.3, Apple Silicon Mac, and Rosetta 2. All scripts and documentation are provided as-is.

---

## 1. Prerequisites and Requirements

### Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |

### Software Requirements

| Component | Version/Details |
|---|---|
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10 min on 10-core M4, 1.5–2.5 h on 3-vCPU CI runner |

### Dependencies (install via Homebrew)

```bash
brew install bison gnutls mingw-w64 meson pkg-config \
  freetype gphoto2 gst-plugins-base krb5 sane-backends
```bash

> **⚠️ Critical**: `bison` version must be ≥ 3.0. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

---

## 2. Building the Patched Wine

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Build Script Overview

The build is performed via `scripts/build-wine.sh` with several phases:

#### Option A: One-shot build (recommended)

```bash
./scripts/build-wine.sh all
```bash
This performs: deps → fetch source → apply patches → configure → build

#### Option B: Step-by-step build (for troubleshooting)

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```yaml

### Key Build Notes

- **No `cx-llvm` / `win32on64` needed**: Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain
- **Minimal build**: No bundled fonts/TLS/graphics libs — only 3 core modules are swapped later
- **Patch set**: The 24 patches include Rosetta 2 bug fixes, dw-proton anti-cheat ports, and other compatibility improvements
- **Bison requirement**: Must be ≥ 3.0; older versions cause configure to fail

### Build Target

- CrossOver 26.3 source (the release whose `CrossOver.app` is installed)
- Wine 11.0 ABI (matching CrossOver 26.3)

---

## 3. Deploying into CrossOver

### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher beside it

### Manual Deployment

If you prefer to do it by hand:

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

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why Re-seal Instead of Stripping the Seal?

- A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed by macOS
- Re-sealing preserves CodeWeavers' nested signatures and the app's entitlements
- If you edited files inside the patched app by hand, re-seal it with:
  ```bash
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

### Patched Module Responsibilities

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## 4. Creating the Bottle and Installing the Game

### Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

### Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via CLI: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
3. Keep the default install location
4. Log in and let the launcher download the game

### Bottle Configuration Notes

- **Backend selection**: Set in CrossOver GUI → Advanced Settings → Graphics → D3DMetal or DXMT
- **MSync**: Recommended — enable in bottle Advanced Settings
- **DLSS**: On DXMT, use TAAU or AMD FSR3 with stock DXMT 0.80; DLSS requires NGX fix
- **GPTK4**: Optional — upgrades D3DMetal from 3.0 → 4.0; highly recommended for 120 FPS performance

---

## 5. Running the Game

### Primary Launch Methods

#### Method 1: Double-click the Launcher App

- Double-click `Arknights Endfield.app` next to the patched CrossOver
- This opens the Gryphline launcher through the direct wine path
- Use this to install, update, and play

#### Method 2: Direct Game Launch

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Method 3: Launch with Specific Graphics Args

```bash
./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
```bash

### Graphics Backend Configuration

Set the bottle backend via CrossOver GUI or environment variable:

| Backend | Flag | When to Use |
|---|---|---|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | **Recommended**. Best performance, lowest memory usage (~8–12 GB RAM) |
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` + `-force-d3d11` | Good fallback; ~16 GB RAM usage |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` + `-force-d3d11` | Experimental; Vulkan→MoltenVK path |

> **⚠️ Critical**: Endfield **must run in DirectX 11 mode**. It defaults to Vulkan/DX12, which fail under CrossOver 26.3 → white/blank screen. Use `-force-d3d11` or select "Launch with DirectX 11" in the launcher.

### Launch Script (`launch-endfield.sh`)

```bash

# !/bin/bash

# Full debug log (heavy): DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight (errors only): DEBUG=light ./scripts/launch-endfield.sh

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"

if [ "${DEBUG:-0}" = "1" ]; then
  CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt"
  CX_GRAPHICS_BACKEND="${CX_GRAPHICS_BACKEND:-dxmt}"
  export CX_LOG
  exec "$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+seh,+unwind,+loaddll,+process" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11 2>&1 | tee "$CX_LOG"
else
  exec "$CXR/bin/wine" --bottle "$BOTTLE" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
fi
```bash

---

## 6. Troubleshooting Common Issues

### Setup & Deployment

| Issue | Solution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 — the swap needs a matching Wine ABI |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **"CrossOver_Endfield_Patch is damaged and can't be opened" (repeated)** | You edited files inside the patched app by hand. Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"ACE 'driver error 13' comes back"** | Verify the swap paths and that you launched the *patched* app, not stock CrossOver |
| **"The Gryphline launcher opens and then immediately closes"** | Use the direct `wine --cx-app` path (the generated `Arknights Endfield.app`), not the CrossOver GUI's *Start* button |
| **"Game stopped launching after a late-2026 update"** | The game replaced `ACE-BASE.sys` with `ACE-CORE*.sys`. Fixed by `ace-core/0001–0014` patches. See [14-ace-core-regression.md](14-ace-core-regression.md) |

### In-Graphics Issues

| Issue | Solution |
|---|---|
| **DXMT: enabling DLSS turns the scene black** | Use **TAAU** or **AMD FSR3** with CrossOver 26.3's DXMT 0.80. DLSS requires the NGX fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) |
| **White / blank screen after game update** | Game reset renderer to Vulkan/DX12. **Fix**: run in DirectX 11 — select "Launch with DirectX 11" in launcher dropdown, or launch with `-force-d3d11` |
| **Vulkan mode: black screen after FPS/V-Sync change
