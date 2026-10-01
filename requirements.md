# Requirements

*Getting Started – Endfield_FineWine*  

This page lists everything you need to **build the patched Wine**, **deploy it into a copy of CrossOver**, **create the game bottle**, and **run Arknights: Endfield** on an Apple Silicon Mac.  

> **Important:** You must provide your own licensed copies of **CrossOver**, **Apple’s Game Porting Toolkit (GPTK)**, and **Arknights: Endfield**. This repository contains only the patches, scripts, and documentation – it does **not** redistribute any of those components.

---

## 1. Hardware and OS Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series) – **Intel is not supported**. |
| **macOS** | Version **15 (Sequoia)** or newer. Tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required for the x86_64‑only Wine build. Install with:<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **Version 26.3** (the exact version used for the swap). Licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command‑Line Tools** | Install with `xcode-select --install`. |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree. Build time ≈ 10 min on a 10‑core M4, 1.5–2.5 h on a 3‑vCPU CI runner. |
| **Optional – GPTK 4** | Apple’s Game Porting Toolkit 4 (D3DMetal 4). Not bundled; you must mount the *“Evaluation environment for Windows games …”* DMG yourself. See [graphics-performance.md](graphics-performance.md). |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling, expect ~90 °C thermals and full‑CPU load. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) for reliable results.

---

## 2. Software Dependencies

| Dependency | How to install (macOS Apple Silicon) | Notes |
|------------|--------------------------------------|-------|
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Required for the x86_64 Wine build. |
| **CrossOver** | Download a licensed installer from <https://www.codeweavers.com/crossover>. | Must be **26.3** (matching the Wine ABI). |
| **Xcode Command‑Line Tools** | `xcode-select --install` | Provides `clang`, `make`, `git`, etc. |
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Use the Apple‑Silicon path `/opt/homebrew`. |
| **bison** (≥ 3.0) | `brew install bison` | Homebrew’s default `bison` (2.3) is too old; ensure `which bison` points to the Homebrew version. |
| **mingw‑w64** | `brew install mingw-w64` | Required for the 64‑bit Windows toolchain. |
| **meson** | `brew install meson` | Build system used by the Wine source. |
| **pkg‑config** | `brew install pkg-config` | Needed for Wine’s configure script. |
| **freetype**, **gnutls**, **sdl2**, **molten‑vk** | `brew install freetype gnutls sdl2 molten-vk` | Runtime libraries that the patched Wine links against. |
| **git** | Pre‑installed on macOS; otherwise `brew install git`. | Used for cloning the repo. |
| **Python 3** (for scripts) | `brew install python` | Required by `scripts/` utilities. |

> **⚠️ Common failure:** If `bison` is the system version (`/usr/bin/bison`) the build will abort with “Your bison version is too old”. Ensure `which bison` points to the Homebrew binary (`/opt/homebrew/bin/bison`).

---

## 3. Cloning and Building the Patched Wine

The recommended workflow is a **single‑command** script, but the steps are also shown manually for transparency.

### 3.1 One‑shot script (preferred)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build
```bash

> **What the script does** (see `scripts/build-wine.sh` for details):
> 1. Installs missing Homebrew dependencies.  
> 2. Downloads CrossOver 26.3 source (`crossover-sources-26.3.0.tar.gz`).  
> 3. Applies all 24 patches (verified to apply cleanly).  
> 4. Configures Wine for **64‑bit only** under Rosetta 2 (`arch -x86_64`).  
> 5. Compiles the patched Wine (≈ 10–60 min depending on CPU).

### 3.2 Manual, step‑by‑step (useful for debugging)

```bash

# 1️⃣ Clone the repo

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Install dependencies (run once)

./scripts/build-wine.sh deps

# 3️⃣ Fetch the CrossOver source (≈142 MiB)

./scripts/build-wine.sh fetch

# 4️⃣ Apply patches

./scripts/build-wine.sh apply

# 5️⃣ Configure (64‑bit only, Rosetta host)

./scripts/build-wine.sh configure

# 6️⃣ Build

./scripts/build-wine.sh build
```python

**Key notes**

- The build **does not** need `cx-llvm` or a custom compiler – it uses the **standard Homebrew clang** because the game is 64‑bit only.  
- The script forces the host architecture to `x86_64` (`arch -x86_64`) so the `#ifdef __x86_64__` int3 hack in the patches will compile.  
- If you see a “bison version too old” error, reinstall bison from Homebrew (`brew reinstall bison`) and ensure it’s first on your `$PATH`.

---

## 4. Deploying the Patched Wine into CrossOver

### 4.1 Automated script (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies your **CrossOver 26.3** app to a staging folder (`CrossOver_patched.app`).  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the freshly built binaries.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign - …`) and removes quarantine attributes.  
4. Moves the patched bundle to `/Applications/CrossOver_Endfield_Patch.app`.  

> **Why re‑sign?** macOS Gatekeeper and System Integrity Protection (SIP) will otherwise flag the bundle as “damaged” and kill every binary inside it (exit 137).

### 4.2 Manual deployment (for audit or learning)

```bash

# 1️⃣ Copy the original CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2️⃣ Paths

CXR="$APP/Contents/SharedSupport/CrossOver"   # Wine runtime
BUILD_ROOT="$PWD/build/wine-build64"          # where the patched Wine lives

# 3️⃣ Swap the three core modules

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$BUILD_ROOT/$f" "$CXR/lib/wine/$f"
done

# 4️⃣ Add the required rpath to ntdll.so (so cxcompatdb can find libgnutls)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5️⃣ Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

**Verification** – after the steps above, run:

```bash
codesign -dv --entitlements :- "$APP"
spctl -a -vv "$APP"
```bash

Both should report a valid signature and no quarantine flag.

---

## 5. Creating the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named **“Arknights Endfield”** with the following settings (mirrored in `cxbottle.conf`):

| Setting | Value | Effect |
|---------|-------|--------|
| **Graphics backend** | `d3dmetal` | DirectX 11 → Apple D3DMetal (recommended). |
| **DLSS / MetalFX** | `1` | Enables the NVIDIA‑style upscaling path (works with the patched D3DMetal). |
| **MSync** | `1` | Uses Mach‑semaphore synchronization for lower latency. |
| **High Resolution Mode** | *off* | Keeps the game at native Retina resolution; turning it on causes a white screen. |

You can re‑run the script (`UPDATE=1 ./scripts/create-bottle.sh`) to apply the same settings to an existing bottle.

---

## 6. Running the Game

### 6.1 Preferred method – via the Gryphline launcher

1. Open **CrossOver_Endfield_Patch.app** (the patched bundle).  
2. In the CrossOver window, select the **“Arknights Endfield”** bottle.  
3. Click **GRYPHLINK** → **Launch**.  
4. In the dropdown next to **Start**, choose **“Launch with DirectX 11”**.  
  - This launches `Endfield.exe -force-d3d11`, guaranteeing the DirectX 11 renderer.  

### 6.2 Direct launch (advanced)

```bash

# Full path to the patched CrossOver binary

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch the game with DirectX 11

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

*If you want debug logging*:

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (lightweight)
DEBUG=1 ./scripts/launch-endfield.sh      # Full CrossOver log (heavy)
```bash

---

## 7. Troubleshooting Tips

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing ad‑hoc signature) or `com.apple.provenance` xattr present. | Re‑run `swap-into-crossover.sh` (it re‑seals the bundle) or manually execute the signing commands from **4.2**. |
| **White / blank screen after a game update** | Game reverted to Vulkan/DX12; DX12 fails (`vkd3d` cannot compile shaders). | In the launcher, select **“Launch with DirectX 11”** (or start with `-force-d3d11`). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK 1.2.10. | Upgrade MoltenVK to **1.4.2** (the script does this automatically) **or** stay in DirectX 11. |
| **“unityplayer.dll missing or corrupt” (error 1114)** | Wrong graphics DLLs were placed in the Wine tree. | Restore the original `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install; do **not** replace them with the `apple_gptk` copies. |
| **High CPU usage / stutter on 16 GB Macs** | Memory pressure from background apps. | Quit browsers, chat apps, Creative Cloud, etc., before launching. |
| **“Something else?”** | Capture a failure log. | Run `./scripts/01-capture-failure.sh` (it uses `CX_LOG` + `--wait-children` + targeted `--debugmsg` channels). See [troubleshooting.md](troubleshooting.md) for details. |

---

## 8. Quick‑Start Summary

```bash

# 1️⃣ Install prerequisites

softwareupdate --install-rosetta --agree-to-license
brew install bison mingw-w64 meson pkg-config freetype gnutls sdl2 molten-vk python

# 2️⃣ Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 3️⃣ Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4️⃣ Create the game bottle

./scripts/create-bottle.sh

# 5️⃣ Run the game (via launcher or direct command)

open /Applications/CrossOver_Endfield_Patch.app   # then use the launcher UI

# or

./scripts/launch-endfield.sh
```sql

If everything is set up correctly, the game will reach the **login screen** and you’ll be ready to play.

---

## 9. See Also

- **[installation.md](installation.md)** – full requirements, build, and deployment guide.  
- **[graphics-performance.md](graphics-performance.md)** – backend selection, GPTK 4 upgrade, and experimental Vulkan notes.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and fixes.  
- **[13-working-solution.md](13-working-solution.md)** – the complete, verified solution (stage 1 + stage 2).  
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** – detailed build‑toolchain instructions.  
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** – deep dive into code‑signing, SIP, and bundle verification.  

---  

*All commands assume you are in a terminal with the Apple Silicon Homebrew environment (`/opt/homebrew`) active.*
