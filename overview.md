# Endfield_FineWine — Overview

> **Status:** ✅ Working (2026‑09‑23) – verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) and on 16 GB machines.  
> **Last updated:** 2026‑09‑23  

---  

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Hardware & Real‑World Performance](#hardware--real-world-performance)  
3. [Quick Start](#quick-start)  
4. [Technical Architecture](#technical-architecture)  
5. [Backend Options & Graphics Paths](#backend-options--graphics-paths)  
6. [Installation & Deployment](#installation--deployment)  
7. [Debugging & Logging](#debugging--logging)  
8. [Troubleshooting](#troubleshooting)  
9. [License & Ethics](#license--ethics)  
10. [Credits](#credits)  
11. [Contributing](#contributing)  
12. [See Also](#see-also)  

---  

## Project Overview

**Endfield_FineWine** is a community‑maintained compatibility layer that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine** build.  

Key goals:  

- Bypass the **ACE (Anti‑Cheat Expert)** kernel driver requirement by providing user‑mode stubs for the missing `ntoskrnl.exe` exports.  
- Translate DirectX 11 (or Vulkan) rendering through Apple’s **D3DMetal** (or DXMT) to Metal, achieving near‑native performance.  
- Keep the game’s **anti‑cheat** intact – the patches only adjust Wine’s environment and kernel‑mode stubs, not the game logic.  

The repository contains:

- **Patch set** (`patches/`) – the exact Wine modules that must be swapped into a CrossOver bundle.  
- **Build scripts** (`scripts/`) – compile a minimal 64‑bit‑only Wine, apply the patches, and re‑sign the bundle.  
- **Deployment scripts** (`scripts/swap-into-crossover.sh`, `scripts/create-bottle.sh`) – automate the copy‑and‑sign steps.  
- **Full technical documentation** (`docs/`) – architecture deep‑dives, performance analysis, and troubleshooting guides.  

---  

## Project Overview

| Aspect | Details |
|--------|---------|
| **Goal** | Run *Arknights: Endfield* on Apple Silicon macOS via a patched CrossOver Wine build. |
| **Core components** | • Patched CrossOver Wine (64‑bit only, built under Rosetta 2)  <br>• Anti‑cheat patches (int3‑stub, `ntoskrnl` em‑backports, QPC timing)  <br>• Graphics translation: DXMT or D3DMetal → Metal |
| **Supported configurations** | • Apple Silicon (M1‑M4) <br>• macOS 26.5 – 27.x (Sequoia) <br>• CrossOver 26.2 – 26.3 (Wine 11.0) |
| **License** | GNU GPL‑3.0-or‑later (project code) + LGPL‑2.1‑or‑later for Wine patches (cannot be relicensed). |
| **Scope** | Does **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself. Users must provide their own licensed copies. |

---  

## Hardware & Real‑World Performance

| Component | Recommended / Tested |
|-----------|----------------------|
| **CPU** | Apple Silicon (M1‑M4) – 12‑core (M4 Pro) or 8‑core (M3) |
| **GPU** | Integrated Apple Silicon GPU (Metal 3/4) |
| **RAM** | 16 GB – 24 GB unified memory (16 GB is the minimum for playable experience) |
| **macOS** | 26.5 – 27.x (Sequoia/Tahoe) |
| **CrossOver** | 26.2 – 26.3 (Wine 11.0) – **must be 64‑bit only** (no `win32on64` needed) |
| **Typical FPS** | • **DXMT + `-force-d3d11` + TAAU** → **≈120 FPS** on Max settings (M4 Pro, 24 GB) <br>• **D3DMetal fallback** → **≈60 FPS** (Medium settings) |
| **Memory usage** | • **DXMT** ≈ 8‑12 GB RAM (≈ 50 % less than D3DMetal) <br>• **D3DMetal** ≈ 16 GB (full‑resolution, high‑quality) |
| **Thermal** | Expect **≈90 °C** sustained on actively cooled Macs (MacBook Pro, Mac Studio). MacBook Air is **off‑limits** (no active cooling). |
| **Swap pressure** | High – the game competes with the OS for unified memory; quitting background apps is essential. |

> **Tip:** Set a **frame‑rate cap** (`-force-d3d11` + `D3DM_MAX_FPS=60` or in‑game 60 FPS) to keep CPU usage steady and reduce heat.  

---  

## Quick Start

> **Prerequisites**  
> - Apple Silicon Mac (M1‑M4)  
> - macOS 26.5 or newer  
> - Licensed CrossOver 26.3 (or any 26.x version)  
> - Homebrew (for build dependencies)  

### 1️⃣ Build the patched Wine

```bash

# Clone the repo (or your fork)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Install build dependencies (Homebrew)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# Build the minimal 64‑bit Wine (no win32on64 needed)

./scripts/build-wine.sh all   # deps → fetch → configure → build
```python

> **Note:** The script forces an **x86_64** build under Rosetta 2, which is required for the int3‑stub hack (`#ifdef __x86_64__`).  

### 2️⃣ Deploy the patched Wine into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies the patched binaries (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `…/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/`.  
2. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
3. Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

### 3️⃣ Create the game bottle

```bash

# Create a new bottle named "Arknights Endfield"

./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script:

- Sets the bottle name, backend (`d3dmetal` by default), and enables **MSync**.  
- Optionally enables **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) for DLSS‑compatible upscaling.  

### 4️⃣ Install the game

1. Open the **Gryphline Launcher** from the bottle’s **Start** button (or via the direct `wine` command).  
2. Click **Install**, log in, and let the launcher download the game.  

> **Important:** The launcher’s Chromium renderer may crash; use the **direct wine path** workaround (see *Debugging & Logging* section).  

### 5️⃣ Launch the game

- From the bottle’s **Start** button, select **Launch with DirectX 11** (or use `-force-d3d11` if you prefer the script).  
- The game should reach the login screen and become playable.  

---  

## Technical Architecture

### 1. Core Patch Set

| Patched Module | Location in CrossOver | What it fixes |
|---------------|----------------------|---------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | • Decodes & skips multi‑byte NOP (`0F 1F`) <br>• Delivers `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` instructions (Rosetta 2 bug fixes) |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Spoofs `KiUser*Dispatcher` with a naked `int3` stub (defeats ACE dispatcher probe) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em‑backported kernel functions required by ACE (mutexes, process info, timing, etc.) |
| `d3dmetal` / `dxmt` | Backend‑specific shims (D3DMetal or DXMT) | Provide the D3D11→Metal translation layer; DXMT is the recommended path for modding. |

### 2. How the patches fit into CrossOver

1. **Build** a minimal 64‑bit‑only Wine (no graphics libs).  
2. **Swap** the three patched modules into the CrossOver bundle (`lib/wine/…`).  
3. **Re‑sign** the bundle and remove quarantine.  
4. **Launch** the game through the patched CrossOver – the anti‑cheat now loads, and the graphics backend works.  

### 3. Graphics Translation

```text
Endfield.exe (DirectX 11) ──► DXMT (D3D11 → Metal) ──► Metal (Apple GPU)
```text

- **DXMT** is a thin, direct D3D11→Metal translation layer (no extra hop).  
- **D3DMetal** adds an extra abstraction layer (Metal 3 → Metal 4) and is slower but works with GPTK4.  
- **Vulkan** runs through **MoltenVK** (Vulkan → Metal) – works but can be less stable.  

### 4. Why DXMT is the preferred backend for modding

- Full native D3D11 implementation → 3DMigoto/ReShade hooks work out‑of‑the‑box.  
- Lower memory footprint (≈ 50 % less RAM) → more headroom on 16 GB machines.  
- Supports **DLSS via MetalFX** when the DXMT NGX resource‑parameter fix is present.  

---  

## Backend Options & Graphics Paths

| Backend | How to enable | Pros | Cons |
|---------|---------------|------|------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Set in bottle config or via `./scripts/create-bottle.sh` | • Full D3D11 implementation <br>• Best performance & memory usage <br>• Supports DLSS via MetalFX (NGX fix) | • Requires the NGX fix for DLSS; stock DXMT 0.80 lacks it |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | Default in CrossOver 26.x; can be forced via launch flag `-force-metal` | • Uses Apple’s native D3DMetal <br>• Works with GPTK4 (Metal 4) | • Higher CPU overhead <br>• No native DLSS support (needs GPTK4) |
| **DXVK** (`CX_GRAPHICS_BACKGROUND=dxvk`) | Set in bottle config | • Vulkan → MoltenVK → Metal <br>• Works on any backend | • Extra hop adds shader‑compile stutter <br>• EFMI mod support is limited |
| **Wine (wined3d)** | Set `CX_GRAPHICS_BACKEND=wined3d` | • Pure software fallback <br>• No Metal involvement | • Very slow, high CPU usage, poor FPS |

> **Recommendation:** Use **DXMT** for modding and high‑performance play; keep **D3DMetal** for unmodded, “stock” runs.  

---  

## Installation & Deployment

### 1. Build the patched Wine

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all   # deps → fetch → configure → build
```bash

- The script builds a **64‑bit‑only** Wine under Rosetta 2 (required for the int3‑stub).  
- No `win32on64` or `cx-llvm` is needed – Endfield is 64‑bit only.  

### 2. Deploy the patched Wine

```bash
./scripts/swap-into-crossover.sh
```bash

- Copies the patched modules into the CrossOver bundle.  
- Re‑signs the bundle and removes quarantine.  

### 3. Create the bottle

```bash
./scripts/create-bottle.sh "Arknights Endfield"
```bash

- Sets **DXMT** backend (recommended) and enables **MSync**.  
- You can edit the bottle’s `cxbottle.conf` later to tweak backend, DLSS, or MSync.  

### 4. Install the game

1. Launch the **Gryphline** launcher from the bottle’s **Start** button.  
2. Install the game via the launcher (or via the direct `wine` command if the GUI crashes).  

### 5. Launch

- Choose **Launch with DirectX 11** (or add `-force-d3d11` to the launch command).  
- The game should render and be playable.  

---  

## Debugging & Logging

| Goal | Command / Setting |
|------|-----------------|
| **Capture full CrossOver logs** | `CX_LOG="$HOME/endfield-debug/$(date +%s).log" ./scripts/launch-endfield.sh` |
| **Show only Wine errors** | `WINEDEBUG=err+all ./scripts/launch-endfield.sh` |
| **Enable detailed module loading** | `WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh` |
| **Force DirectX 11** (if the game defaults to Vulkan) | `./scripts/launch-endfield.sh -force-d3d11` |
| **Debug the launcher crash** | `WINEDEBUG=+loaddll,+process ./scripts/launch-endfield.sh` (watch for `0xe0000008` in Chromium logs) |

> **Tip:** The `scripts/01-capture-failure.sh` helper automates the above
