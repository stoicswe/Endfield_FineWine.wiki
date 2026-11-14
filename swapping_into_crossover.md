# Swapping Into Crossover

**Project:** Endfield_FineWine  
**Section:** Engineering Reference → *Swapping Into Crossover*  

---

## Purpose

This page describes how to inject the custom patches (anti‑cheat, graphics backend, GPTK4/Game Porting Toolkit) into **CrossOver** so that *Arknights: Endfield* runs on Apple Silicon macOS. Instead of rebuilding the entire CrossOver application, only **three core Wine modules** are replaced inside a copy of CrossOver called **`CrossOver_Endfield_Patch.app`**. After this “module swap”, the patched CrossOver provides the necessary compatibility edits for Endfield’s anti‑cheat services, rendering path (DXMT/D3DMetal), and translated calls to Apple’s Metal stack.

> ⚠️ These patches are provided **as-is** and carry their own risks. Running the game in an unsupported configuration may violate its Terms of Service. Own the game; this is compatibility work (same category as Valve’s Proton on Linux).

---

## Quick Summary

| Step | Command / Action |
|------|------------------|
| 1️⃣ Build patched Wine | `./scripts/build-wine.sh all` |
| 2️⃣ Deploy modules into CrossOver | `./scripts/swap-into-crossover.sh` *(scripted)* **or** manual swap (see below) |
| 3️⃣ Create the game bottle | `./scripts/create-bottle.sh` |
| 4️⃣ Install the Gryphline launcher into the bottle |
| 5️⃣ Launch the game via the launcher |

Full instructions, build details, and deployment options follow.

---

## 1. Prerequisites

- **Mac**: Apple Silicon (M‑series); Intel builds are **not supported**.
- **macOS**: 15 (Sequoia) or newer (tested on 27.0 / 26.5).
- **Rosetta 2**: Required. Install via  
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **CrossOver**: Version **26.3** (licensed from CodeWeavers: [codeweavers.com/crossover](https://www.codeweavers.com/crossover)).
- **Xcode CLI Tools** (`xcode-select --install`).
- **Homebrew** (`brew.sh`).
- **Disk / time**: ~5 GB for the build tree; build takes ~10 min on a 10‑core M4, longer on fewer cores (1.5–2.5 h cold on CI runner).

---

## 2. Building the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot (deps → fetch source → apply patches → configure → build)

./scripts/build-wine.sh all

# Or step‑by‑step (useful if something needs attention):

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git‑init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64‑bit‑only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Notes**

- No `cx-llvm` / `win32on64` needed – Endfield is **64‑bit only**, so this builds a **64‑bit‑only Wine** with the standard toolchain.
- The build renders a live dashboard in the terminal; logs land in `build/*.log`. Set `NO_UI=1` to force plain output.

---

## 3. Deploying the Patch into CrossOver

After building, you have a patched cross‑over wine binary ready. You now need to place the three patched modules into a copy of CrossOver.

### 3.1 Option A – Automated (Recommended)

Run the script that handles everything:

```bash
./scripts/swap-into-crossover.sh
```bash

This performs:

1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the three patched modules (plus optional GPTK4/D3DMetal if requested).
3. Re‑seals the bundle with an ad‑hoc signature and verifies integrity.
4. Moves the result to **`/Applications/CrossOver_Endfield_Patch.app`**.

The GUI **Automated Setup…** will guide you through creating the bottle and installing the Gryphline launcher.

### 3.2 Option B – Manual (Auditable)

If you prefer to understand each step, do it manually:

#### Step 3.2.1 – Prepare your CrossOver copy

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
COPY="/Applications/CrossOver.app"

# Keep original untouched until later

mv "$COPY" "$COPY.cxorig"
```bash

#### Step 3.2.2 – Copy the built artifacts

Assume the build produced these directories:

```bash
$BUILD_ROOT/wine-build64/
  dlls/ntdll/ntdll.so
  dlls/kernel32/kernel32.dll
  dlls/ntoskrnl.exe
```bash

Copy them into the patched CrossOver layout:

```bash
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

cp "$B/dlls/ntdll/ntdll.so"          "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/kernel32.dll"   "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe"            "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

#### Step 3.2.3 – Install Name Tool LC_RPATH

`ntdll.so` dynamically loads `cxcompatdb.so` → depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Without the correct rpath, `cxcompatdb.so` fails silently and falls back to WineD3D → error `80004005`.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

#### Step 3.2.4 – Ad‑hoc Signing & Re‑sealing

```bash
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# … repeat for kernel32.dll and ntoskrnl.exe …

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 3.2.5 – Verify the bundle

Before first launch, click **Cancel** (not *Move to Trash*) then re‑run `./scripts/swap-into-crossover.sh` to re‑seal correctly.

### 3.3 Optional: GPTK4 / D3DMetal 4

To get the best performance (≈120 fps, ~50 % less RAM):

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh   # uses $GPTK_DIR automatically
```javascript

Mount the **“Evaluation environment for Windows games”** DMG, copy its `redist/lib` to `~/Downloads/GPTK_4/redist/lib`, and let the script rebuild the patched app with the new D3DMetal framework.

---

## 4. Creating the Game Bottle & Installing the Game

Once the patched CrossOver is deployed, create the bottle for *Arknights Endfield*:

```bash
./scripts/create-bottle.sh    # Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

You can edit settings afterwards:

- **Backend**: `CX_GRAPHICS_BACKEND = "dxmt"` (recommended), `"d3dmetal"`, `"dxvk"`, or `"auto"`.
- **DLSS**: Enable `D3DM_ENABLE_METALFX` (DXMT) or `DXMT_ENABLE_NVEXT` (D3DMetal).
- **MSync**: Enabled by default (`WINEMSYNC = "1"`).
- **Upscaler**: TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix.

Then install the **Gryphline launcher**:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Open the **Patched CrossOver bottle**’s *Start* button.
3
