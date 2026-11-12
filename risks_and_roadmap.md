# Endfield_FineWine Documentation

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti‑Cheat Expert)** anti‑cheat, rendering through Apple’s **D3DMetal**, to the login screen and gameplay. This folder holds the **user guides** and the **full engineering write‑up** of how the fix was found. The [README](../README.md) is only the quick start — the details live here (and in the project wiki generated from these pages).

---

## Table of Contents

1. [Executive Summary](#executive-summary)  
2. [User Guides](#user-guides)  
   - [Installation & Setup](#installation--setup)  
   - [Graphics & Performance](#graphics--performance)  
   - [Troubleshooting](#troubleshooting)  
   - [Performance Notes](#performance-notes)  
3. [How It Works](#how-it-works)  
   - [The Two Novel Discoveries](#the-two-novel-discoveries)  
   - [The Complete Patch Set](#the-complete-patch-set)  
   - [Deployment & Bottle Creation](#deployment--bottle-creation)  
   - [Graphics Renderer & Game Updates](#graphics-renderer--game-updates)  
   - [Regression & Known Issues](#regression--known-issues)  
4. [Subsystem Research](#subsystem-research)  
   - [ACE Anti‑Cheat & Endfield](#ace-anti-cheat--endfield)  
   - [dw‑proton Patches](#dw-proton-patches)  
   - [CrossOver Wine Architecture](#crossover-wine-architecture)  
   - [Building & Swapping Wine](#building--swapping-wine)  
5. [Project History](#project-history)  
   - [Research‑Phase Archive](#research‑phase-archive)  
   - [Implementation Roadmap](#implementation-roadmap)  
6. [Reference](#reference)  
7. [Conventions](#conventions)  
8. [Project History (Archive)](#project-history-archive)  

---

## Executive Summary <a name="executive-summary"></a>

Arknights: Endfield (Gryphline / Tencent) was previously rated **“Installs, Will Not Run”** on macOS through CrossOver because the game’s **ACE (Anti‑Cheat Expert)** anti‑cheat could not initialize. The blocker was a **protector (VMProtect/TenProtect) exception‑dispatch loop** in `EndfieldBase.dll` that caused a collided‑unwind stack overflow before ACE could load. The solution involved two Rosetta 2 bugs in Wine’s exception handler, a surgical patch set that patches the protector and ACE’s kernel‑mode stubs, and a clean swap of the patched Wine binaries into a copy of CrossOver. After the fix the game launches, passes ACE, and renders through D3DMetal to the login screen.

---

## User Guides <a name="user-guides"></a>

### Installation & Setup <a name="installation--setup"></a>

#### Prerequisites

| Component | Minimum Version | Notes |
|-----------|----------------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5, 27.0 |
| **Apple Silicon** | M‑series (M1‑M4) | Rosetta 2 required for x86_64 Wine |
| **CrossOver** | 26.3 (release) or 27.0 (preview) | Must match the Wine version bundled in the source |
| **Homebrew** | `brew` 4.x | Provides `bison`, `mingw-w64`, `meson`, `pkg-config`, etc. |
| **Xcode CLT** | 15.x | `xcode-select --install` |
| **Git** | any recent version | For cloning the repo |

#### Step‑by‑Step Installation

1. **Install Homebrew and required tools**

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   brew install bison mingw-w64 meson pkg-config git
   ```

2. **Clone the repository**

   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
   ```

3. **Build the patched Wine (minimal build)**

   ```bash
   ./scripts/build-wine.sh all
   ```

   *Notes:*  
   - The script forces an x86_64 build under Rosetta 2 (`arch -x86_64`).  
   - It uses the standard toolchain (Homebrew clang + mingw‑w64) – no `cx-llvm` bottle is required.  

4. **Create a patched CrossOver copy**

   ```bash
   ./scripts/swap-into-crossover.sh
   ```

   This script:
   - Copies the patched `wine64`, `wine32on64`, `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into `CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/`.
   - Re‑signs the bundle with an ad‑hoc signature and removes the quarantine flag.
   - Changes the CrossOver bundle identifier to `com.codeweavers.CrossOvEF` so that bottle launchers target the patched app.

5. **Create the game bottle**

   ```bash
   ./scripts/create-bottle.sh
   ```

   The script creates a bottle named `Arknights Endfield` with the default graphics backend (`d3dmetal`) and MSync disabled.

6. **Launch the game**

   - Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
   - In the bottle’s **Start** button, select **Launch with DirectX 11** (or use the `-force-d3d11` flag via `scripts/launch-endfield.sh`).
   - The game should reach the login screen and be playable.

#### Common Pitfalls

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| “CrossOver.app is damaged and can’t be opened” | Missing or broken code‑signature after swapping binaries | Re‑sign the bundle: `codesign --force --sign - CrossOver_Endfield_Patch.app` and remove quarantine: `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` |
| Game crashes with “unimplemented function … aborting” | Missing ntoskrnl export (e.g., `PsGetProcessImageFileName`) | Apply the dw‑proton em‑backports (see §6) |
| Black screen after launch | Wrong graphics backend (DX12) or missing `-force-d3d11` flag | Set the bottle’s `CX_GRAPHICS_BACKEND=dxmt` or add `-force-d3d11` to the launch command |

---

### Graphics & Performance <a name="graphics--performance"></a>

#### Recommended Backend Configuration

| Backend | How to enable | Pros | Cons |
|---------|---------------|------|------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Set in `cxbottle.conf` or via the Patcher UI | Full native D3D11→Metal implementation, best performance, supports MetalFX upscaling (with the NGX fix) | Requires DX11; Vulkan is not used |
| **D3DMetal** (default) | Default in the patched app | Uses Apple’s D3DMetal framework; works out‑of‑the‑box | Higher CPU sync overhead, lower FPS on some hardware |
| **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`) | Set in `cxbottle.conf` | Uses Vulkan → MoltenVK; good for DX12‑only games | Requires patched MoltenVK 1.4.2+; no DLSS support |
| **wined3d** (no backend) | Not recommended for Endfield | Falls back to Wine’s builtin D3D11; slower, higher memory usage | Not recommended for Endfield |

#### Recommended Settings for 16 GB Macs

- **Graphics Quality:** Very Low → Low → Medium (use Medium for texture‑heavy areas)  
- **Resolution:** 1800×1169 (More Space) or 1512×982 (Default) – keep High Resolution Mode off.  
- **FPS Cap:** 60 FPS (or 120 FPS if stable) – use `-force-d3d11` to force DX11.  
- **Upscaling:** TAAU or AMD FSR3 (no DLSS on macOS).  
- **MSync:** Off (`WINEMSYNC=0`) to reduce stalls.  

#### Performance Notes

- **CPU:** The Unity main thread under Rosetta 2 pegs ~100 % of a single core.  
- **GPU:** Typically 55–65 % busy; GPU memory usage 5–6 GB.  
- **Memory:** Total RAM usage 8–12 GB; free memory ~20–30 % after launch.  
- **Thermal:** Expect ~90 °C on an actively cooled M4 Pro; MacBook Air is **off‑limits**.  

---

### Troubleshooting <a name="troubleshooting"></a>

| Symptom | Likely Cause | Diagnostic Steps | Fix |
|---------|--------------|------------------|-----|
| “CrossOver.app is damaged and can’t be opened” | Broken code signature after binary swap | `codesign --force --sign - CrossOver_Endfield_Patch.app`; `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` | Re‑sign and re‑quarantine |
| Game exits immediately after launcher frame | ACE force‑quit due to missing `KiUser*Dispatcher` int3 hack | Verify `PROTON_ENABLE_INT3_HACK=1` is set; ensure the patched `kernel32.dll` contains the int3 stub | Apply dw‑proton int3 patch (see §6) |
| “Failed to inject d3d11.dll” (error 130) | Module‑name collision (built‑in wined3d vs. mod DLL) | `WINEDEBUG=+loaddll` → look for `C:\\windows\\system32\\d3d11.dll` vs. `…/EFMI/d3d11.dll` | Add `d3d11=native,builtin` override or use DXMT backend |
| “White screen” after game update | Game switched to DirectX 12 | Re‑select **Launch with DirectX 11** in the launcher or add `-force-d3d11` | Verify `CX_GRAPHICS_BACKEND` is set to `dxmt` |
| “unimplemented function ntoskrnl.exe.PsGetProcessImageFileName” | Missing ntoskrnl export | Ensure `em-backports` are applied; rebuild Wine | Apply `patches/x64/stage2-dwproton/ace-core/0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch` |
| “KeBugCheckEx 0x65636154 (Tace)” after login | ACE‑CORE driver integrity check fails (missing `lsass.exe` or MDL/section‑view) | Verify `lsass.exe` is present (installed via `ace-core/0007`); check MDL/section‑view logs (`+ntoskrnl`) | Install `lsass.exe` stub (`ace-core/0007`) and apply MDL/section‑view patches (`ace-core/0010`) |

#### Debug Logging

- Use `CX_LOG` environment variable to direct CrossOver logs to a file:  

  ```bash
  export CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
  ./scripts/launch-endfield.sh