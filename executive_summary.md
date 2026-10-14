# Executive Summary

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine. The game passes the VMProtect/TenProtect anti‑tamper, the ACE (Anti‑Cheat Expert) anti‑cheat, and renders through Apple’s **D3DMetal** (via DXMT or DXVK) to the login screen and gameplay.  

This document summarizes the **project history**, the **core problem**, the **solution**, and provides **step‑by‑step instructions** for getting the game running. It also includes hardware performance data, troubleshooting tips, and links to deeper technical documentation.

---

## 1. Overview

**Endfield_FineWine** is a community‑maintained repository that enables **Arknights: Endfield** (a Unity‑based, Tencent‑published game) to run on Apple Silicon macOS via a **custom‑patched CrossOver Wine** build.  

- **What it is:** a set of **patches** to CrossOver’s (LGPL‑2.1‑or‑later) Wine, plus **scripts**, **documentation**, and **build instructions**.  
- **What it is NOT:** it does **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself. You must provide your own licensed copies of each.  
- **Ethics & licensing:** the work is purely compatibility‑focused (same category as Valve’s Proton on Linux). No in‑game advantage, no DRM circumvention, and no modification of game logic.  

> **Key links**  
> - [installation.md](installation.md) – full requirements, build steps, deployment.  
> - [graphics-performance.md](graphics-performance.md) – backend selection, performance numbers, GPTK4 recommendation.  
> - [troubleshooting.md](troubleshooting.md) – common failures and fixes.  

---

## 2. Problem Statement

Arknights: Endfield was officially rated **“Installs, Will Not Run”** on macOS by CodeWeavers (CrossOver) because:

1. **VMProtect/TenProtect “tpshell” protector** (`EndfieldBase.dll`) raises illegal‑instruction faults on Rosetta‑translated x86_64 code.  
2. **ACE anti‑cheat** (`ACE‑Base64.dll`, `ACE‑Service64.exe`, kernel driver `ACE‑BASE.sys`) requires kernel‑mode functions (`ntoskrnl.exe`) that stock Wine does not implement.  
3. The game defaults to **Vulkan/DX12**, which fail under CrossOver (white/blank screen, shader compilation errors).  

The community consensus was that **CrossOver + Endfield = impossible** — until the Endfield_FineWine project discovered a set of user‑space fixes that make the game launch.

---

## 3. Solution Overview

| Component | What it does | Where it lives |
|-----------|--------------|----------------|
| **Patched Wine** | Implements two Rosetta 2 bug fixes (NOP‑skip, privileged‑instruction handling) and the dw‑proton anti‑cheat patches (int3‑stub, ntoskrnl em‑backports, QPC timing). | `dlls/ntdll/unix/signal_x86_64.c`, `dlls/kernel32/module.c`, `dlls/ntoskrnl.exe/` |
| **CrossOver bundle** | Holds the patched Wine binaries (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) and re‑signs the app so macOS allows execution. | `/Applications/CrossOver_Endfield_Patch.app` |
| **Scripts** | Automate building, swapping, bottle creation, and launch. | `scripts/` (e.g., `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh`) |
| **Documentation** | Detailed guides for installation, graphics back‑ends, performance tuning, and troubleshooting. | `docs/` (e.g., `installation.md`, `graphics-performance.md`, `troubleshooting.md`) |
| **Community** | Ongoing testing, bug reports, and upstreaming of patches to CodeWeavers. | GitHub issues, pull requests, and the project wiki. |

### 3.1. Core Technical Discoveries

1. **Rosetta 2 NOP‑skip fix** – Decodes multi‑byte `0F 1F` NOPs (`nop ecx`) and advances `RIP` past them, preventing infinite SEH recursion.  
2. **Rosetta 2 privileged‑instruction fix** – Detects `mov rbx, cr3` (or similar) and delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, satisfying ACE’s anti‑VM checks.  
3. **dw‑proton anti‑cheat patches** – 17 `ntoskrnl.exe` em‑backports, `KiUser*Dispatcher` int3 spoof, and QPC‑based timing loops.  

These fixes are **user‑space only**; no kernel driver is loaded, so the solution works under CrossOver’s Rosetta‑translated x86_64 Wine.

---

## 4. Getting Started

### 4.1. Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| **CrossOver** | **26.3** (exact version required for ABI compatibility). |
| **Rosetta 2** | Must be installed: `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree; ~10 min build time on an M4. |
| **GPTK4 (optional but recommended)** | Apple’s Game Porting Toolkit 4 – improves performance and reduces RAM usage. |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling, sustained CPU translation leads to severe thermal throttling.

### 4.2. Quick Start (Patcher.app)

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Mount the “Evaluation environment for Windows games” DMG** (contains the GPTK4 redistributable).  
3. **Run `Patcher.app`** – it will:  
  - Build the patched Wine (deps → fetch → apply → configure → build).  
  - Deploy the patched Wine into a copy of CrossOver (`CrossOver_Endfield_Patch.app`).  
  - Re‑sign the bundle and remove quarantine attributes.  

> **Tip:** The patcher can optionally install GPTK4 if you mount the DMG first.  

### 4.3. Manual Build & Installation

#### 4.3.1. Dependencies

| Category | Packages |
|----------|----------|
| **Mac** | Apple Silicon (M‑series) |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed 26.3 |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2` |
| **Other** | `git`, `make`, `clang` (via `cx-llvm` or bundled from CrossOver source) |

#### 4.3.2. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1️⃣ Install dependencies (if not already)

./scripts/build-wine.sh deps

# 2️⃣ Build the patched Wine (one‑shot)

./scripts/build-wine.sh all
```bash

*Alternative step‑by‑step (useful for debugging):*

```bash
./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

> **Note:** The build produces a **64‑bit‑only** Wine (no `win32on64` needed) that runs under Rosetta 2 on Apple Silicon.

#### 4.3.3. Deploy into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` to a staging folder.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
4. Re‑signs the bundle ad‑hoc and removes quarantine attributes.  

**Manual (auditable) method:**

```bash

# 1️⃣ Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"

# 2️⃣ Swap the 3 patched modules (backups created automatically)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$BUILD/wine-build64/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3️⃣ Add rpath to ntdll.so (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4️⃣ Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies"
```bash

> **⚠️** Do **not** edit files inside the patched app manually; re‑run the script if you need to adjust anything.

#### 4.3.4. Create the bottle & install the game

```bash
./scripts/create-bottle.sh
```bash

- The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield`.  
- Set the graphics backend to **DXMT** (or D3DMetal) and enable **DLSS/FSR3** and **MSync** in CrossOver’s GUI.  

Then install the Gryphline launcher into the bottle (via CrossOver’s *Install Application into Bottle* UI or the command line).

#### 4.3.5. Run the game

**From the Gryphline launcher (recommended):**

1. Open `CrossOver_Endfield_Patch.app`.  
2. Select the **Arknights Endfield** bottle.  
3. Click **GRYPHLINK**, then use the **dropdown next to the Start button → “Launch with DirectX 11”**.  

**Or launch directly:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

> **Important:** Do **not** enable NVIDIA DLSS – it causes a black screen. Use **TAAU** or **AMD FSR3** for upscaling.

---

## 5. Hardware Specs & Real‑World Performance

> **Tested machine:** Apple **M4 Pro** (12‑core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3.  

| Configuration | Expected FPS (max settings) |
|---------------|-----------------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **~120 FPS** (DXMT + `-force-d3d11` + GPTK4) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | ~60 FPS (Medium, 100 % render scale) |
| **Base M1/M2/M3/M4 (16 GB)** | 45–60 FPS (Medium/Low, DXMT + `-force-d3d11` + GPTK4) |
| **MacBook Air** | **Not recommended** (no active cooling, ~90 °C throttling) |

### 5.1. Performance Highlights

- **RAM usage:** ~8–12 GB with GPTK4 (≈ 50 % reduction vs. stock D3DMetal).  
- **CPU bound:** Rosetta 2 JIT translation and Unity IL2CPP render thread peg at ~100 % of a single core.  
- **Thermal:** ~90 °C on actively cooled Macs; **MacBook Air is off‑limits**.  

> **See** [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements on 16 GB machines, memory‑pressure freeze behavior, and recommended in‑game settings.

### 5.2. Recommended Settings for 16 GB Macs

- **Graphics Quality:** Very Low → Medium (lower textures first).  
- **Resolution:** 1800 × 1169 (fullscreen) or “More Space”.  
- **FPS:** 120, V‑Sync off.  
- **Effects:** Shadow Very Low, Texture Medium, Volumetric Fog off, Volumetric Cloud Very Low, Anisotropic ×4, Ambient Occlusion Very Low, Scene/Ambient Details Low, Vegetation Low, Screen‑Space Reflections off, Image Enhancement NVIDIA DLSS → DLAA, Sharpening 0.3–0.5.  

---

## 6. Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is damaged and can’t be opened** | Bundle seal broken after module swap. | Re‑run `./scripts/swap-into-crossover.sh` (re‑seals) or `codesign --force --sign - …` manually. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify you launched the **patched** app, not the stock CrossOver. Check bottle path. |
| **White / blank screen after update** | Game reset renderer to Vulkan/DX12. | Use the launcher’s **“Launch with DirectX 11”** option or start with `-force-d3d11`. |
| **Vulkan screen goes black after FPS/V‑Sync change** | Swapchain recreation bug in bundled MoltenVK. | Upgrade to **MoltenVK 1.4.2** (included by `swap-into-crossover.sh`) or play in DirectX 11. |
| **Vulkan stutter / odd polygons after MoltenVK update** | Stale pipeline cache (`vulkan_pso_cache.bin`). | Delete the cache file and let the game rebuild it. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong graphics DLLs loaded (e.g., overwritten `d3d11.dll`). | Restore stock `d3d11/d3d12/dxgi.dll` from a clean CrossOver install; launch via the Gryphline launcher. |
| **High‑Resolution Mode (bottle) → white screen** | Feature not supported; causes rendering mismatch. | Keep **High Resolution Mode** **off**. |
| **Two copies of the game running** | Competing for files (`Player.log` errors). | Ensure only one instance runs; quit both and start one. |
| **Freeze with sound still playing on 16 GB Mac** | Memory‑pressure freeze (swap > 6 GB). | Free memory, quit background apps, relaunch. |
| **Other** | Capture a failure log with `./scripts/01-capture-failure.sh` and open an issue. | See [10‑milestone‑1‑results.md](10-milestone-1-results.md) for log‑capture details. |

### 6.1. Debug Logging

- **Light log:** `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only).  
- **Full log:** `DEBUG=1 ./scripts/launch-endfield.sh` (heavy CrossOver log).  
- When invoking `wine` directly, use `--debugmsg err+all` or set `CX_LOG` for CrossOver’s own channel list.

---

## 7. Technical Architecture (Under the Hood)

### 7.1. How the Game Starts

1. **Launcher** (`GRYPHLINK`) spawns `Endfield.exe` with `-force-d3d11`.  
2. **CrossOver** loads the **patched Wine** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. **Rosetta 2** translates the x86_64 code to arm64; the two Rosetta bug fixes (NOP‑skip, privileged‑instruction handling) prevent the VMProtect protector from crashing.  
4. **ACE** loads its user‑mode components; the int3‑stub (`KiUser*Dispatcher`) defeats the dispatcher‑probe.  
5. **Graphics** – the game runs in DirectX 11, which is translated by **DXMT** (or DXVK) → **Metal** (Apple Silicon GPU).  

### 7.2. Key Modules

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling (NOP‑skip, QPC timing) |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em‑backports for ACE kernel calls |

### 7.3. Graphics Translation

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) maps DirectX 11 calls directly to Metal, delivering the best performance and lowest RAM usage.  
- **GPTK4** (Game Porting Toolkit 4) upgrades D3DMetal to Metal 4, enabling Metal 4 and MetalFX frame‑generation.  
- **DXVK** (Vulkan) is experimental; requires a newer MoltenVK (1.4.2+) and may black‑screen after swapchain recreation.  

> **⚠️** Do **not** replace the stock `d3d11.dll` with the `apple_gptk` copies – it breaks `unityplayer.dll` init (error 1114).  

### 7.4. References

- Detailed architecture: [docs/03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)  
- Rosetta 2 & Windows spoofing: [docs/07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)  
- Graphics & GPTK4: [docs/06-graphics-and-gptk.md](06-graphics-and-gptk.md)  

---

## 8. License & Credits

- **Scripts & Documentation** – MIT License (see `LICENSE`).  
- **Patches** – LGPL‑2.1‑or‑later (Wine’s license). The `dw-proton` patches retain their upstream authors’ rights.  
- **CrossOver, Wine, GPTK, Game** – you must provide your own licensed copies.  

**Credits**  

- **dw‑proton / Dawn Winery** – anti‑cheat patches.  
- **CodeWeavers CrossOver** and **Wine** – foundation.  
- **Apple Game Porting Toolkit** – D3DMetal.  
- **Khronos MoltenVK** – Vulkan‑on‑Metal layer.  

---

## 9. Contributing

- **Patches** that fix Rosetta 2 signal handling or ACE anti‑cheat are welcome and should be upstreamed to CodeWeavers (reference Bug 45083).  
- Improvements to build scripts, packaging, or testing on additional Apple Silicon chips are encouraged.  
- See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.  

---

## 10. References

- [installation.md](installation.md) – full build & deployment guide.  
- [graphics-performance.md](graphics-performance.md) – backend comparison, performance numbers.  
- [troubleshooting.md](troubleshooting.md) – common failures and remedies.  
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) – measurements on memory‑constrained Macs.  
- [10-milestone-1-results.md](10-milestone-1-results.md) – the real failure signature captured on stock CrossOver.  

---  

*End of Executive Summary*
