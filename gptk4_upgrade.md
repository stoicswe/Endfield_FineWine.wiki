# gptk4_upgrade

**Arknights: Endfield – FineWine**  
*Upgrading Apple’s Game Porting Toolkit 4 (GPTK4) for better graphics performance and memory usage.*

---

## Overview

GPTK4 (Apple Game Porting Toolkit 4) is an **evaluation‑only** component that upgrades Apple’s native D3DMetal backend from version 3.0 to **4.0**. It provides:

- Higher frame rates (≈ 120 fps on M4 Pro with DXMT + `-force-d3d11`).  
- About **50 % less RAM** consumption (~8–12 GB vs. ~16 GB).  

> ⚠️ **GPTK4 is NOT a DXMT dependency.** DXMT handles its own D3D11→Metal translation; GPTK4 only changes the *separate* D3DMetal backend. Keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

This page covers how to **download, mount, patch, and install** GPTK4 inside the custom‑patched CrossOver Wine used for *Arknights: Endfield*.

---

## Why install GPTK4?

| Benefit | Detail |
|---|---|
| **FPS boost** | With `-force-d3d11` and GPTK4, measured max settings runs hit **~120 fps** on M4 Pro (24 GB). |
| **RAM savings** | Unified memory usage drops from ~16 GB to ~8–12 GB. |
| **DLSS via MetalFX** | Enables MetalFX upscaling through MetalFX when the NGX resource‑parameter fix is present. |

> **Note:** If you do **not** need GPTK4, simply skip to “Building the patched Wine” below – the default setup already works well.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Hardware** | Apple **Silicon** Mac (M‑series). Intel Macs are unsupported. |
| **macOS** | 15 (Sequoia) or newer. Tested on **27.0** and **26.5**. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed from CodeWeavers). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; build takes ~10 min on a 10‑core M4. |

---

## Step‑by‑Step Manual Build & Deployment

### 1. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot (recommended):

./scripts/build-wine.sh all          # deps → fetch source → apply patches → configure → build

# Or step‑by‑step:

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git‑init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64‑bit‑only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

> **Important:** No `cx-llvm` / `win32on64` needed. This builds a **64‑bit‑only Wine** with the standard toolchain (sidesteps patched CrossOver clang).

### 2. Swap the three patched modules into CrossOver

```bash
./scripts/swap-into-crossover.sh     # copies /Applications/CrossOver.app into staging,

# swaps in the patched modules (+ optionally GPTK4),

# re‑seals the whole bundle.

```text

The script does:
- Copies `/Applications/CrossOver.app` to a staging folder.
- Swaps:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`
- Injects the `@loader_path/../../../lib64` rpath for `cxcompatdb.so`.
- Ad‑hoc signs & re‑seals the outer bundle.

If you prefer manual control, run the commands listed later under **“Installing GPTK4 (manual)”** – they mirror what `swap-into-crossover.sh` does.

### 3. Create the bottle and install the game

```bash
./scripts/create-bottle.sh            # creates the "Arknights Endfield" bottle

# (Windows 11 64‑bit, D3DMetal + DLSS + MSync)

```bash

Then install the **Gryphline launcher** into the bottle:

- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
- Open the patched CrossOver bottle → **Arknights Endfield** → *Install Application into Bottle*.
- Or start the installer directly from the command line:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

> Starting `Endfield.exe` directly without the launcher is **not supported** and can stop at a black window on recent builds.

### 4. Run the game

Open the **Gryphline launcher** from the patched CrossOver’s bottle page (**Start**) and select **Launch with DirectX 11**.

---

## Applying GPTK4 (Optional)

GPTK4 must be mounted from Apple’s “Evaluation environment for Windows games 4.x” DMG. Two ways:

### Option A – Scripted (recommended)

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

- Copy the DMG’s entire `redist/lib` to `~/Downloads/GPTK_4/redist/lib`.
- Point `GPTK_DIR` accordingly.
- The script rebuilds the patched app with D3DMetal 4.0b2, keeps Apple signatures, and re‑seals it.

### Option B – Manual

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>/redist/lib/external"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Move D3DMetal DLLs

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-windows/*.so; do ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"; done

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

> **Caveats**
> - **GPTK4 needs macOS 27 (beta) + Metal 4.** On macOS 26, leave the stock D3DMetal 3.0.
> - **D3DMetal 4.0b3+ requires its own DLLs.** The script refuses to install those without them.
> - Apple Silicon only; Rosetta 2 is mandatory.

### Option C – CXPatcher / Procyon (easier)

- **CXPatcher** (`italomandara/CXPatcher`) drops a GPTK `.dmg`’s D3DMetal automatically (keep “Integrate D3DMetal (GPTK)” on, point at your GPTK dmg). Its author has moved GPTK4 support to **Procy
