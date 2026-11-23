# Endfield_FineWine Documentation

> **Endfield_FineWine** is the community‑maintained solution that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on Apple Silicon macOS using a **custom‑patched CrossOver Wine** build.  
> It bypasses the VMProtect/TenProtect anti‑tamper, the ACE anti‑cheat, and the Windows‑only graphics stack, rendering the game through Apple’s **D3DMetal** (via DXMT) or **Vulkan** (via MoltenVK).  

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Installation](#installation)  
  - 3.1 Build the patched Wine  
  - 3.2 Deploy into CrossOver (swap modules, code‑signing, quarantine removal)  
  - 3.3 Create the bottle and install the game  
4. [Configuration](#configuration)  
  - 6.1 Graphics backend selection  
  - 6.2 DLSS, MetalFX, and Metal 4  
  - 6.3 Ray tracing support  
5. [Running the game](#running-the-game)  
  - 6.1 Launch options  
  - 6.2 Using the Gryphline launcher  
  - 6.3 Direct launch (unsupported)  
  - 6.4 Debug logging  
6. [Advanced topics](#advanced-topics)  
  - 6.5 GPTK4 integration  
  - 6.3 Ray tracing support  
  - 6.4 Metal 4 backend  
7. [Performance analysis](#performance-analysis)  
8. [Troubleshooting](#troubleshooting)  
7. [Advanced topics](#advanced-topics)  
  - 6.5 GPTK4 integration  
  - 6.6 Ray tracing support  
  - 6.7 Metal 4 backend  
8. [Performance analysis](#performance-analysis)  
9. [Troubleshooting](#troubleshooting)  
  - 8.1 Common failures  
  - 8.2 Debug logging  
  - 8.3 Specific error codes  
  - 8.5 Known issues & open questions  
12. [References & related documentation](#references--related-documentation)  
12. [Appendices](#appendices)  

---

## Overview

Arknights: Endfield is a Unity IL2CPP game that ships with **ACE (Anti‑Cheat Expert)**, a kernel‑driver‑based anti‑cheat. On macOS, the game cannot run under stock CrossOver because:

- The **VMProtect/TenProtect** anti‑tamper (`EndfieldBase.dll`) raises execute‑fault exceptions that Wine’s exception handler cannot resolve.  
- ACE’s kernel driver (`ACE‑BASE.sys`) cannot be loaded, but the user‑mode ACE path can run if the required kernel exports are present.  
- The graphics stack defaults to **Vulkan** (via MoltenVK) or **DirectX 11** (via DXMT). DX12 is unsupported; DX11 is the recommended path.

**Endfield_FineWine** solves these problems by:

1. **Applying two Rosetta 2 Rosetta‑2 fixes** to `EndfieldBase.dll` (NOP‑skip and privileged‑instruction handling).  
2. **Swapping three core Wine modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched versions that implement the missing ACE kernel exports and the int3‑dispatch spoof.  
3. **Deploying the patched Wine into a copy of CrossOver**, re‑signing the bundle, and removing the quarantine flag so the app can launch.  
4. **Configuring the graphics backend** (DXMT → D3DMetal) and enabling **DLSS/MetalFX** for upscaling.  

The result is a **fully playable** game that reaches the login screen, runs at 60 fps on an M4 Pro, and is memory‑constrained on 16 GB machines.

---

## Prerequisites

| Item | Minimum version | Notes |
|------|----------------|-------|
| **macOS** | 15 (Sequoia) or newer | Apple Silicon (M1/M2/M3/M4) required. |
| **CrossOver** | 26.3 (or 27‑Preview) | Must be the same Wine base version as the patched build. |
| **Homebrew** | ≥ 4.0 | `brew install bison mingw-w64 meson pkg-config freetype gnutls sdl2` |
| **Xcode Command Line Tools** | latest | `xcode-select --install` |
| **Git** | any | for cloning the repository |
| **Python 3.10+** | for the Patcher.app GUI | `brew install python` |
| **Apple Developer account** (optional) | – | Required only if you want to sign the patched bundle yourself. |

> **Note:** The patched Wine is **x86_64‑only** (run under Rosetta 2). Native arm64 CrossOver is not supported yet.

---

## Installation

### 3.1 Build the patched Wine

```bash

# 1️⃣ Clone the repository (replace <url> with your fork or the official repo)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install Homebrew dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls sdl2

# 3️⃣ Build the 64‑bit Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all
```yaml

**What the script does**

| Step | Description |
|------|-------------|
| `deps` | Installs Homebrew packages (`bison`, `mingw-w64`, `meson`, …). |
| `fetch` | Downloads CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`). |
| `apply` | Applies the 24‑patch series (`patches/x64/…`) that implement the Rosetta 2 fixes and the dw‑proton ACE patches. |
| `configure` | Runs `./configure` with `--enable-win64 --with-vulkan --disable-tests` (no 32‑bit support). |
| `build` | Compiles `wine64` and `wine32on64` using Apple’s clang (or Homebrew clang). |

**Important notes**

- The script forces the compiler to `arch -x86_64` so the `win32on64` modules are built for Rosetta.  
- The build produces `wine64` (64‑bit) and `wine32on64` (32‑bit under Rosetta).  
- The output is placed in `build/wine64/` and `build/wine32on64/`.

### 3.2 Deploy into CrossOver

```bash

# 1️⃣ Make a copy of the installed CrossOver.app (must match the Wine base version)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Swap the three patched modules into the copy

./scripts/swap-into-crossover.sh
```text

**What `swap-into-crossover.sh` does**

| Action | Details |
|--------|---------|
| **Copy** | `cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app` |
| **Patch modules** | Copies `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` from the Wine build into `Contents/SharedSupport/CrossOver/lib/wine/`. |
| **Patch bundle identifier** | Changes `CFBundleIdentifier` from `com.codeweavers.CrossOver` to `com.codeweavers.CrossOvEF`. |
| **Patch launcher archives** | Updates `Menu Helper.cpbz2` and `Bottle Helper.cpbz2` so they always launch the patched CrossOver. |
| **Code‑sign & quarantine** | `codesign --force --deep --sign - CrossOver_Endfield_Patch.app` <br> `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` |
| **Verify** | `codesign --verify --deep --strict CrossOver_Endfield_Patch.app` |

> **Important** – The script preserves the original CrossOver.app, so you can keep both versions side‑by‑side.

### 3.3 Create the bottle and install the game

```bash

# 1️⃣ Create a new bottle (Windows 11 64‑bit, D3DMetal backend, DLSS on)

./scripts/create-bottle.sh \
  --name "Arknights Endfield" \
  --backend d3dmetal \
  --dlss on \
  --msync on

# 2️⃣ Install the Gryphline launcher (download from https://endfield.gryphline.com)

# Use CrossOver → Arknights Endfield → Install Application into Bottle

# 3️⃣ Launch the game from the bottle’s “Start” button (or via the direct wine command)

CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt"
"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+seh,+process,+module,+loaddll" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Key points**

- The bottle’s `cxbottle.conf` will contain `CX_GRAPHICS_BACKEND=d3dmetal`, `DXMT_ENABLE_NVEXT=1`, `WINEMSYNC=0`.  
- The game’s own graphics settings must be set to **Launch with DirectX 11** (the launcher dropdown).  
- The game’s own `Endfield.exe` will be launched via the launcher; direct `Endfield.exe` launches are **not supported** and may produce a black screen.

---

## Configuration

### 6.1 Graphics backend selection

CrossOver’s **Advanced Settings** expose the `CX_GRAPHICS_BACKEND` key. The recommended values for Endfield are:

| Backend | When to use | Notes |
|---------|-------------|-------|
| `d3dmetal` | Default for Endfield (DX11 → Metal). | Uses the GPTK 4 D3DMetal shim; works with DLSS/MetalFX. |
| `dxmt` | DirectX 11 → Metal translation layer. | Best performance on M4 Pro; lower RAM usage (~8‑12 GB). |
| `dxvk` | Vulkan → MoltenVK. | Works but higher memory usage; not recommended unless you prefer Vulkan. |
| `wined3d` | Wine’s built‑in D3D11 implementation. | Not recommended; slower and higher RAM usage. |

**How to set it**

*Via the GUI*: **Advanced Settings → Graphics → Backend** → select the desired backend.  
*Via CLI*: `CX_GRAPHICS_BACKEND=dxmt ./scripts/create-bottle.sh …`  

### 6.2 DLSS, MetalFX, and Metal 4

| Feature | How to enable | What it does |
|---------|---------------|--------------|
| **DLSS (MetalFX)** | Set `DXMT_ENABLE_NVEXT=1` in the bottle’s `cxbottle.conf` (or enable “DLSS through MetalFX” in the GUI). | Upscales the rendered frame using Apple’s MetalFX temporal scaler. |
| **Metal 4 (GPTK 4)** | Install **Apple’s Game Porting Toolkit 4** (download from Apple’s developer site) and run the **GPTK4 installer** on the patched CrossOver bundle. | Converts DirectX 12 → Metal 4, adds frame‑generation, and improves shader compilation. |
| **DLSS on DXMT** | `DXMT_ENABLE_NVEXT=1` in `cxbottle.conf`. | Enables DLSS on the DXMT backend (requires the NGX resource‑parameter fix, see §6.2). |

> **Important** – The **DXMT** backend does **not** support Metal 4 directly; you must use the **MetalFX** path (DLSS) for upscaling.

### 6.3 Ray tracing support

| API | Current status | How to enable |
|-----|----------------|---------------|
| **Vulkan** | Fully supported via **MoltenVK** (patched 1.4.2). | Use the **Vulkan** backend (`dxvk`) and enable `VK_KHR_acceleration_structure` + `VK_KHR_ray_query` + `VK_KHR_ray_tracing_pipeline`. |
| **DirectX 12** | Not implemented in the runtime; white‑screen on DX12. | Not recommended. |
| **DirectX 11** | Fully supported via **DXMT** (preferred) or **D3DMetal** (less efficient). | Set `CX_GRAPHICS_BACKEND=dxmt` and launch with `-force-d3d11`. |

**What is implemented** (as of 2026‑11‑23)

- `V
