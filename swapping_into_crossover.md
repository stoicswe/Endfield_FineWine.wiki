# Swapping Into Crossover – Engineering Reference

**Project:** `Endfield_FineWine`  
**Page:** `swapping_into_crossover`  
**Description:** Procedures and technical details for deploying the **patched CrossOver Wine** (with Rosetta‑2 fixes, anti‑cheat patches, and graphics payloads) into an installed copy of **CrossOver** so that *Arknights: Endfield* runs natively on Apple Silicon macOS without breaking the anti‑cheat or causing black screens.

---

## 1. Purpose

This page explains how to take the **custom‑patched CrossOver Wine** built by the `Endfield_FineWine` repository and **swap only the necessary modules** into a fresh copy of CrossOver. The goal is to keep the game fully functional while preserving the licensing status of CrossOver’s proprietary components.

> ⚠️ These patches are provided **as‑is**. Running the game may violate its Terms of Service; you assume the associated risks.

---

## 2. Project Background

| Item | Detail |
|------|--------|
| Game | *Arknights: Endfield* (Unity IL2CPP) |
| Platform | Apple Silicon Mac (M‑series), macOS 15+ (Sequoia or newer) |
| OS Translation | x86_64 → ARM64 via **Rosetta 2** (required) |
| Anti‑Cheat | ACE (Anti‑Cheat Expert, rebrand of TenProtect “TPShell”) |
| Graphics Stack | DirectX 11 → Metal (via DXMT/D3DMetal/GPTK4) |
| Build Toolchain | Homebrew, Xcode CLT, clang/LLVM (standard toolchain; no `cx-llvm`) |

The original blocker was a **protector exception loop inside `EndfieldBase.dll`** plus missing kernel exports for ACE. The solution combines two novel Rosetta 2 signal fixes, a port of Linux **dw‑proton** anti‑cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

---

## 3. Quick Start

### 3.1 Using the Patcher.app (Recommended)

1. **Download the latest release patcher** from the releases page: <https://github.com/stoicswe/Endfield_FineWine/releases>.
2. Run **`Automated Setup…`** in the Patcher app:

  - Creates the patched CrossOver copy (`/Applications/CrossOver_Endfield_Patch.app`).
  - Offers an optional install of **Apple’s GPTK4 / D3DMetal**.
  - Asks to download the Gryphline installer.
  - Creates the bottle named **“Arknights Endfield”** (Windows 11 64‑bit, D3DMetal + DLSS + MSync).
  - Starts the installer.

3. Open `/Applications/CrossOver_Endfield_Patch.app` and launch **not** the stock CrossOver app. It will open the patched version.

> **Important:** Delete any launcher files created by the stock CrossOver (`~/Applications/CrossOver/…`) before starting the patched app, otherwise it opens the wrong bundle.

### 3.2 Manual Build & Installation

If you prefer a manual approach:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh deps      # dependencies
./scripts/build-wine.sh fetch    # crossover wine source (~142 MB)
./scripts/build-wine.sh apply    # apply patches (24 patches)
./scripts/build-wine.sh configure # 64-bit-only, arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build    # make -j

# 2. Deploy into CrossOver (see §4)

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the game

./scripts/create-bottle.sh        # Windows 11 64‑bit, D3DMetal + DLSS + MSync

# then install the Gryphline launcher via CrossOver → Arknights Endfield → Install Application into Bottle

```text

---

## 4. Deploying into CrossOver – Step‑by‑Step

### 4.1 Full Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed from CodeWeavers |
| **Xcode CLT / Homebrew** | `xcode-select --install` · brew.sh |
| **Disk / time** | ~5 GB for build tree; build ≈10 min on 10‑core M4 |

### 4.2 Build the Patched Wine

```bash
cd Endfield_FineWine

# One shot (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all          # builds minimal 64‑bit Wine
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply     # git apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit‑only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

> **Note:** No `cx-llvm` / `win32on64` needed because Endfield is 64‑bit only. The standard toolchain suffices.

### 4.3 Deploy into CrossOver – Scripted (Recommended)

Run this script to automatically:

- Create the patched CrossOver copy.
- Install **GPTK4 / D3DMetal** if requested (mount DMG path).
- Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync).
- Install the Gryphline launcher into the bottle.

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps the three core modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (Rosetta signal fixes + NtDelayExecution QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `x86_64-windows/ntoskrnl.exe` (ACE em‑backports)
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so`.
4. Re‑seals the outer bundle ad‑hoc, verifies signatures, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### 4.4 Manual Deployment (Auditable)

If you prefer doing it by hand:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
B="$PWD/build/wine-build64"

# Back up originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Install ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc signature & verification

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal?** A bundle with a broken seal gets flagged as “damaged” and every binary killed. Never delete the seal; run `codesign --verify` first.

---

## 5. Technical Architecture (Under the Hood)

### 5.1 Two Novel Rosetta 2 Signal Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Problem | Fix |
|-----|----------|-----|
| **1. Multi‑byte NOP (`0F 1F`)** | VMProtect emits hundreds of thousands of `0F 1F NOP`s. Rosetta raises an illegal‑instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine SEH recursion → stack overflow. | Detect the instruction length (modrm, SIB, displacement) and increment `RIP` past the instruction. Zero side effects. |
| **2. Privileged Instruction Misclassification** | ACE reads `mov rbx, cr3` as an anti‑VM probe. On real hardware/Linux KVM/Wine it causes `#GP` → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION`. Under Rosetta it becomes an invalid‑opcode fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE fails with driver‑error‑13. | Inspect fault opcode with Wine’s `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |

These were fixed in `patches/x64/stage1-macos/` (`signal_x86_64.c`).

### 5.2 dw‑Proton ACE Port

Ported from Linux **dw‑proton (Dawn Winery)**:

- **17 `ntoskrnl.exe` kernel backports** (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `KeRegisterBugCheckCallback`).
- **KiUser\*Dispatcher int3 spoof** (`kernel32.dll`): hacks `GetProcAddress` for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to return a `int3` stub, defeating ACE’s hook detection.
- **NtDelayExecution via QPC**: replaces relative waits with high‑resolution QueryPerformanceCounter spin loops to avoid timing‑sensitive aborts.

### 5.3 Surgical Module Swap Architecture

Only **three core modules** are swapped; everything else stays stock CodeWeavers binaries:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain untouched. The swap uses **full‑path load deduplication** (file identity) rather than base‑name resolution, which is critical for the D3D11→Metal backend chain.

### 5.4 Graphics Translation Mechanics

```text
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11→Metal layer)
       │
       ▼
Metal Framework / Apple Silicon GPU
```html

- **Backend options:**
  - **DXMT** (`-force-d3d11`): best performance, ~8–12 GB RAM, 120 FPS on Max settings.
  - **D3DMetal**: slower, higher memory (~16 GB), works but less smooth.
  - **DXVK**: heavy shader compilation stutter, EFMI won't load.
- **DLSS** works through MetalFX when the NGX resource‑parameter fix is present (see [technical.md#dlss-under-dxmt-stock-and-patched-builds]).
- **GPTK4** (Game Porting Toolkit v4) is **highly recommended** for D3DMetal; does NOT affect DXMT.

> ⚠️ **GPTK4 is not a DXMT dependency.** Keep it optional.

---

## 6. Quick Settings & Launch Options

| Setting | Value | Notes |
|---------|-------|-------|
| `CX_GRAPHICS_BACKEND` | `dxmt` (or `d3dmetal`/`dxvk`) | Choose per bottle; see §7. |
| `-force-d3d11` | Launch flag | Select “Launch with DirectX 11” in the Gryphline launcher dropdown next to Start. |
| GPU Upscaling | TAAU / AMD FSR3 (stock DXMT); **DLSS via MetalFX** with NGX fix | See [technical.md](#technical-architecture-under-the-head) for the NGX bug. |
| MSync | `YES` (default) | Keeps lock wait times low. |
| High Resolution Mode | **OFF** | Prevents white screen. |
| Texture Quality | Medium/Low on 16 GB machines | Reduces unified memory pressure. |

For **DirectX
