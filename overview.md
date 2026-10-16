# Endfield_FineWine — Overview

*The Home page for the Endfield_FineWine wiki.*  

---  

## Project Overview

**Endfield_FineWine** is a community‑driven compatibility layer that enables **Arknights: Endfield** (Gryphline / Tencent) to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine** build.  

- **Goal:** Provide a near‑native gaming experience on macOS by fixing the anti‑cheat (ACE) and graphics translation layers, without modifying the game itself.  
- **Scope:**  
  - Patches to CrossOver’s Wine implementation (Rosetta 2 signal handling, privileged‑instruction fixes, ACE‑kernel back‑ports).  
  - Scripts and documentation for building, deploying, and using the patched Wine.  
  - No redistribution of CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game.  

> **⚠️ Disclaimer** – These patches are provided **as‑is**. Using them carries the risk that the anti‑cheat may be violated, which could breach the game’s Terms of Service.  

---  

## Project Information

| Item | Details |
|------|---------|
| **Name** | Endfield_FineWine |
| **Description** | Enables Arknights: Endfield to run on Apple Silicon macOS via a custom‑patched CrossOver Wine build. |
| **Repository** | <https://github.com/stoicswe/Endfield_FineWine> |
| **Build & Release** | <https://github.com/stoicswe/Endfield_FineWine/releases> (latest release patcher & `Arknights.Endfield.app.zip`) |
| **Build Badge** | ![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) <https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml> |
| **Nightly** | ![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg) <https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml> |
| **Wiki Docs** | <https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml> |
| **License** | MIT for scripts & docs; LGPL‑2.1‑or‑later for Wine patches; see [LICENSE](LICENSE) for full details. |
| **Credits** | dw‑proton (Dawn Winery), CodeWeavers CrossOver, Apple GPTK, MoltenVK, Khronos Group, and the broader gacha‑modding community. |

### What this is

- **Patches** to CrossOver’s Wine (LGPL‑2.1) that enable the game’s anti‑cheat and graphics layers to work on macOS.  
- **Scripts** (`scripts/…`) that automate building, swapping, and signing the patched Wine bundle.  
- **Documentation** that explains the architecture, hardware requirements, and step‑by‑step usage.  

> **⚠️ You must provide your own licensed copies of CrossOver, Wine, Apple’s GPTK, and Arknights: Endfield.** The repository does **not** contain or redistribute any of these components.  

---  

## Hardware Specs & Real‑World Performance

> **Tested on:** Apple **M4 Pro** (12‑core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3.  
> **Result:** ~120 FPS on Max settings with **DXMT + `-force-d3d11`**, using **TAAU** upscaling.  

### Performance Table

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | 45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, severe thermal throttling | — |

> **⚠️ MacBook Air is OFF‑LIMITS** – sustained CPU translation under Rosetta generates ~90 °C thermals and can cause freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.  

### Bottleneck Summary

- **CPU‑bound:** Rosetta 2 JIT translation + Unity IL2CPP main‑thread hotspot.  
- **Memory‑bound:** Unified memory limits GPU VRAM (5–6 GB) against the same pool used by the OS and other apps.  
- **GPU is not the limiting factor** – the game rarely exceeds 60 % GPU utilization.  

### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.  
- Use the **`-force-d3d11`** launch flag (or select “Launch with DirectX 11” in the Gryphline launcher).  
- Set in‑game resolution to 1080p or lower the render‑scale slider to 70–80 % to reduce draw‑call pressure.  
- Enable **MSync** in the CrossOver bottle settings (configured by `create-bottle.sh`).  

---  

## Quick Start

### 1. Using the Patcher.app

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. The patcher also ships `Arknights.Endfield.app.zip` – drop this zip next to the patched CrossOver app.  

The patcher will:  

- Build the patched Wine (or use a pre‑built binary).  
- Deploy the patched Wine into a copy of CrossOver (`CrossOver_Endfield_Patch.app`).  
- Create a double‑clickable **`Arknights Endfield.app`** launcher that opens the Gryphline launcher via the direct `wine --cx-app` path (avoids the QtWebEngine crash).  

> **Tip:** Run the game **directly** with `scripts/launch-endfield.sh` after installation, or use the launcher app for install/update/play.  

### 2. Manual Build & Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed from <https://www.codeweavers.com/crossover>). |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon `/opt/homebrew`). |
| **Disk / time** | ~5 GB build tree; ~20–60 min build on an M4. |

#### 2.1 Clone & Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One‑shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):  

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

#### 2.2 Deploy into CrossOver (scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:  

1. Copies the stock `CrossOver.app` to `CrossOver_Endfield_Patch.app`.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑signs the bundle ad‑hoc and removes quarantine attributes.  
4. Generates a double‑clickable `Arknights Endfield.app` launcher.  

#### 2.3 Create the Bottle

```bash
./scripts/create-bottle.sh    # creates "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```bash

If you need to re‑apply the bottle settings later:  

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

#### 2.4 Run the Game

- **Double‑click** `Arknights Endfield.app` (the launcher).  
- **Or** start the game directly (bypasses the launcher):  

```bash
./scripts/launch-endfield.sh
```bash

- **Or** launch manually:  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---  

## Technical Architecture (Under the Hood)

### 1. Core Problem

Arknights: Endfield was previously **“Installs, Will Not Run”** on macOS because it required:  

1. **VMProtect/TenProtect “tpshell”** anti‑tamper (`EndfieldBase.dll`).  
2. **ACE (Anti‑Cheat Expert) kernel driver** (`ACE-BASE.sys`).  
3. **Graphics translation** (Unity IL2CPP → DirectX 11/12 → Metal).  

The dw‑proton project solved these issues on Linux; we port the needed patches to CrossOver on macOS.  

### 2. Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (the exception handler):  

| Bug | Fix |
|-----|-----|
| **Plain NOP (`0F 1F`) raises an illegal‑instruction fault** | Decode the NOP length (modrm + SIB + displacement) and skip it in `handle_cet_nop`. |
| **Privileged instruction (`mov rbx, cr3`) mis‑classified** | Call Wine’s `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. |

These are **general CrossOver‑on‑Apple‑Silicon bugs** (Bug 45083) and are worth upstreaming.  

### 3. dw‑proton ACE Back‑ports

The dw‑proton patches (commit `b816be489…`) provide:  

| Patch | What it does |
|-------|--------------|
| **Int3‑stub** (`KiUser*Dispatcher`) | Spoofs the dispatcher entry points with a naked `int3` (`0xCC`) to defeat ACE’s tpshell probe. |
| **Gate** (`needs_int3_hack()`) | Limits the int3 hack to `Endfield.exe` / `EM‑Win64‑Shipping.exe` or when `PROTON_ENABLE_INT3_HACK=1`. |
| **`NtDelayExecution` QPC reimplementation** | Uses `QueryPerformanceCounter` + busy‑wait for timing‑sensitive ACE checks. |
| **`ntoskrnl.exe` em‑backports** (18 functions) | Implements the kernel functions ACE expects (mutexes, process info, token handling, etc.). |
| **`lsass.exe` stub** | Starts a lightweight `lsass.exe` process so ACE can locate its own process handle. |

### 4. Graphics Translation

- **Recommended backend:** `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`.  
- **DXMT** is a native D3D11→Metal translation layer (3Shain/dxmt).  
- **GPTK4** (Game Porting Toolkit 4) upgrades the separate D3DMetal backend (Metal 4) and is **optional** but highly recommended for performance.  

> **⚠️ GPTK4 is not a DXMT dependency** – DXMT handles its own D3D11→Metal path; GPTK only affects the D3DMetal backend.  

### 5. Module Swap & `LC_RPATH`

Only three Wine modules are swapped into the patched CrossOver bundle:  

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP‑skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ACE kernel back‑ports |

The patched `ntdll.so` must have the **`@loader_path/../../../lib64`** rpath so that `cxcompatdb.so` can locate `libgnutls.30.dylib` and enable D3DMetal.  

### 6. Launching & Debugging

- **Launch with DirectX 11:** `-force-d3d11` or the launcher’s “Launch with DirectX 11” option.  
- **Debug logging:** `WINEDEBUG=+loaddll,+seh,+process` or `CX_LOG` environment variable.  
- **Failure capture:** `scripts/01-capture-failure.sh` creates a log for post‑mortem analysis.  

---  

## License

- **Scripts & Documentation** – MIT License (`LICENSE`).  
- **Patches** – LGPL‑2.1‑or‑later (the same license as Wine).  
- **Patcher.app** – MIT (see `patcher-app/README.md`).  

> **Important:** The patched Wine modules are **not** relicensed; they retain the original LGPL terms.  

---  

## Credits

- **dw‑proton / Dawn Winery** – original Linux ACE/Endfield patches.  
- **CodeWeavers CrossOver** – foundation Wine distribution.  
- **Apple Game Porting Toolkit (GPTK)** – D3DMetal implementation.  
- **MoltenVK** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **Community contributors** – many developers, testers, and bug‑reporters (see `CONTRIBUTING.md`).  

---  

## Contributing

We welcome contributions!  

- **Documentation** – improve the wiki, add examples, clarify steps.  
- **Build scripts** – enhance `scripts/` for better cross‑platform support.  
- **Patches** – submit pull requests that add or improve Wine patches (follow the patch‑level inventory in `patches/README.md`).  
- **Testing** – run the provided test suite (`tests/`) and report any regressions.  

All contributions should respect the project’s **code of conduct** and **license** (see `CONTRIBUTING.md`).  

---  

*End of Overview page.*
