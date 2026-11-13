```markdown

# Endfield_FineWine — Overview

**Project Name:** `Endfield_FineWine`  
**Description:** Bring *Arknights: Endfield* to a near‑native macOS gaming experience by running it inside a custom‑patched CrossOver Wine environment.

---

## 1. Why this project exists

| Layer | Problem |
|------|---------|
| **VMProtect / TenProtect ("tpshell")** | Blocks Endfield before ACE even loads (`EndfieldBase.dll`). |
| **ACE Anti‑Cheat Expert (ACE)** | Kernel driver `ACE-BASE.sys` aborts when it sees certain exports or mis‑classifies instructions. |
| **Graphics Translation** | Unity IL2CPP renders via D3DMetal/DXMT/MoltenVK, but defaults to DirectX 12 which fails on CrossOver 26.3. |

CodeWeavers originally rated the game *"Installs, Will Not Run"*. This repo is the first known working setup and contains the engineering write‑up of how it was found.

> **⚠️ These patches are provided as‑is.** You own the game; they do **not** bypass anti‑cheat or modify game logic. Running in an unsupported configuration may violate the Terms of Service – take the risks yourself.

---

## 2. What this is

A set of **patches to CrossOver’s (LGPL) Wine**, plus **scripts** and **documentation** to build and deploy them.  
It **does NOT** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself – you must supply your own licensed copies.

**Scope & Ethics**

- ✅ Compatibility work only (same category as Valve’s Proton).
- ❌ No in‑game advantage, no modified game logic, no DRM circumvention.
- ⚠️ Running unsupported configurations may breach the game’s ToS – your decision.

[📄 Full scope & legal notes](README)

---

## 3. Hardware & OS Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed, from CodeWeavers) |
| **Disk / time** | ~5 GB for build tree; build ≈10 min on 10‑core M4 (longer on fewer cores) |

> **⚠️ MacBook Air is OFF‑LIMITS** (no active cooling). Expect ~90 °C thermal throttling; performance is CPU + RAM bound, not GPU.

### Performance Tested On

- **Machine:** Apple **M4 Pro** (12‑core, 24 GB unified memory, macOS 27.0, CrossOver 26.2/26.3)  
- **Result:** **~120 FPS** at Max settings using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.  

#### Important Notes

- **GPTK4 is NOT a DXMT dependency**. DXMT has its own D3D11→Metal implementation and does not load D3DMetal.
- **DLSS on DXMT** depends on the installed DXMT build. CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug causing a black screen. Use **TAAU** or **AMD FSR3** with that build. FineWine 1.2.3 does **not** ship the fix.
- See [docs/performance.md](docs/performance.md) for detailed breakdowns.

---

## 4. Quick Start

> **🔴 IMPORTANT:** Fresh installs require ordering: **patch CrossOver FIRST**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in stock CrossOver keeps opening the stock app. Delete launchers under `~/Applications/CrossOver/…` and recreate them from the patched copy.

### Option A – Use the Patcher App (GUI)

1. **Run “Create Patched Copy”** → produces the patched CrossOver on its own (progress window).
2. **Run “Automated Setup”** → does the whole fresh install from the CrossOver selected on the main page:
  - Creates the patched copy,
  - Optionally installs Apple’s GPTK4 / D3DMetal 4 (link to Apple download),
  - Asks you to download the Gryphline installer,
  - Creates the bottle named *Arknights Endfield* (Windows 11 64‑bit, D3DMetal + DLSS + MSync),
  - Starts the installer.
3. Once the game is installed, open the **Gryphline launcher** and choose **“Launch with DirectX 11”** next to Start.

### Option B – Manual Build & Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Dependencies

./scripts/build-wine.sh deps          # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch        # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply       # git apply all 24 patches
./scripts/build-wine.sh configure    # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

```bash

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # swaps the 3 patched modules + optional GPTK4

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64‑bit, D3DMetal + DLSS + MSync

# …then install the Gryphline launcher into it via CrossOver → Install Application into Bottle

# 4. Run the game

./scripts/launch-endfield.sh         # or direct wine command with --debugmsg err+all
```bash

For GUI users: create a Windows 11 64‑bit bottle named `Arknights Endfield`, set **Graphics → D3DMetal**, **DLSS → on**, **MSync → on**, then install the Gryphline launcher.

---

## 5. Technical Architecture (Under the Hood)

### 5.1 Two Novel Rosetta 2 Bug Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Problem | Fix |
|-----|---------|-----|
| **Bug 1** | VMProtect emits multi‑byte `0F 1F` NOPs (e.g., `0F 1F C1 = nop ecx`). Under Rosetta 2 these raise an illegal‑instruction fault, triggering Wine’s SEH loop. | Decode the instruction length (modrm/SIB/disp) and skip past the NOP. |
| **Bug 2** | ACE reads `mov rbx, cr3` as a privileged probe. On Linux it becomes `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an invalid‑opcode fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION`. | Inspect faulting opcode with Wine’s `is_privileged_instr()`. Deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |

These were fixed in **`patches/x64/stage1-macos/`**.

### 5.2 Anti‑Cheat Port (from Linux dw‑proton)

- **17 `ntoskrnl.exe` kernel backports** (guard mutex primitives, process metadata, token checks, etc.).
- **`KiUser*Dispatcher` int3 spoof** in `kernel32.dll` (defeats tpshell hook detection).
- **High‑resolution QPC (QueryPerformanceCounter) timing loops** in `ntdll.so`.
- **Dynamic linker `@loader_path` injection** (`@loader_path/../../../lib64`) so `cxcompatdb.so` resolves correctly.

All originate from the **dw‑proton** (Dawn Winery) patches carried over into CrossOver’s Wine 11.0.

### 5.3 Surgical Module Swap & Dynamic Linking

Only **three core modules** are swapped into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` (unix) | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` (windows) | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) stay stock CodeWeavers binaries.

### 5.4 Graphics Translation Mechanics

```json
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11 → Metal layer)
       │ (Thin, direct D3D11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```json

- **Recommended Configuration (Oct 2026)**
  - Backend: `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
  - Launch flag: `-force-d3d11`
  - GPTK4 (Game Porting Toolkit v4) **highly recommended**.
  - Upscaling: TAAU or AMD FSR3 on stock DXMT; **DLSS via MetalFX** with the NGX fix below.

> **⚠️ GPTK4 note:** Upgrades the separate D3DMetal backend; it does **not** affect DXMT FPS or shader translation.

### 5.5 DLSS under DXMT

Stock CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug that causes a black screen. Use **TAAU** or **AMD FSR3** until the fix is included. With the proposed fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/p
