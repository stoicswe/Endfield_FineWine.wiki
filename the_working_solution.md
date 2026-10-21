# the_working_solution

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
> The solution combines two Rosetta 2 bug fixes, a surgical module swap into CrossOver, and the DXMT graphics backend to achieve a near‑native gaming experience.

---

## Overview

Arknights: Endfield was originally marked **“Installs, Will Not Run”** on macOS because it could not:

1. **Pass the VMProtect/TenProtect anti‑tamper** (`EndfieldBase.dll`).
2. **Load the ACE (Anti‑Cheat Expert) kernel driver** (`ACE‑BASE.sys`).
3. **Render via Apple’s D3DMetal** (the game defaults to Vulkan/DX12).

The **working solution** patches CrossOver’s Wine build, swaps three core Wine modules, and forces the game to use the **DXMT** D3D11→Metal translation layer with the `-force-d3d11` flag.

> **Key components**  
> - **Two Rosetta 2 bug fixes** in `dlls/ntdll/unix/signal_x86_64.c` (NOP‑skip and privileged‑instruction handling).  
> - **dw‑proton anti‑cheat patches** (int3‑stub, `ntoskrnl` em‑backports, QPC timing).  
> - **Surgical module swap** into a copy of `CrossOver.app` (only `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
> - **Graphics backend**: `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` (DXMT = D3D11→Metal).

---

## Prerequisites

| Item | Requirement | Notes |
|------|-------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | Rosetta 2 must be enabled. |
| **CrossOver** | **26.3** (exact version) | Must match the Wine ABI used in the build. |
| **Rosetta 2** | Enabled (`softwareupdate --install-rosetta`) | Required for the x86_64‑only Wine build. |
| **Xcode Command Line Tools** | `xcode-select --install` | Provides `make`, `gcc`, etc. |
| **Homebrew** | `brew` (Apple Silicon) | Installs `bison`, `mingw-w64`, `meson`, `pkg-config`, etc. |
| **Disk space** | ~5 GB for the build tree | Build time ≈ 10 min on a 10‑core M4. |
| **Time** | ~20‑60 min for a full build | Longer on machines with fewer cores. |

### Installing the required tools

```bash

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Xcode CLI tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk
```bash

---

## Quick Start

### 1️⃣ Using the Patcher.app (recommended)

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Patcher.app → “Automated Setup…”**.  
  - It creates a patched CrossOver copy (`CrossOver_Endfield_Patch.app`).  
  - Optionally installs Apple’s **GPTK4 / D3DMetal** (requires mounting the Apple “Evaluation environment for Windows games” DMG).  
  - Creates the **Arknights Endfield** bottle with the correct settings (Win11 64‑bit, D3DMetal, DLSS/FSR3, MSync).  
  - Installs the Gryphline launcher into the bottle.

3. **Launch the game** from the patched CrossOver app (`CrossOver_Endfield_Patch.app`).  
  - The game will reach the login screen and be fully playable.

> **Tip:** The Patcher.app also offers “Create Patched Copy…” which produces a standalone patched CrossOver binary (useful for CI or headless setups).

### 2️⃣ Manual build & installation (auditable)

```bash

# 1️⃣ Clone the repo (use your fork if you plan to contribute)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Build the patched Wine (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# 3️⃣ Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4️⃣ Create the bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 5️⃣ Install the Gryphline launcher into the bottle (GUI or CLI)

# – GUI: CrossOver → Arknights Endfield → Install Application into Bottle

# – CLI: ./scripts/install-launcher.sh

# 6️⃣ Run the game

./scripts/launch-endfield.sh   # or use the Gryphline launcher
```text

Full details are in **[docs/installation.md](docs/installation.md)**.

---

## Detailed Technical Architecture

### 1. Rosetta 2 Bug Fixes (the “protector” layer)

| Bug | Symptom | Fix (in `dlls/ntdll/unix/signal_x86_64.c`) |
|-----|---------|-------------------------------------------|
| **Plain NOP (`0F 1F`) fault** | VMProtect emits thousands of `0F 1F` NOPs; Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` → infinite SEH recursion → stack overflow. | Decode the NOP length (modrm + optional SIB + displacement) and advance `RIP` past it. |
| **Privileged instruction (`mov rbx, cr3`)** | ACE’s driver reads `cr3` as an anti‑VM probe; Rosetta reports `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. | In `segv_handler`, call Wine’s `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` when the opcode is privileged. |

These two fixes are **general** for any VMProtect/TenProtect‑protected title on Apple Silicon and are upstreamed as Bug 45083.

### 2. dw‑proton anti‑cheat patches

| Patch | File | Purpose |
|-------|------|---------|
| **int3‑stub** (`dlls/kernel32/module.c`) | Spoofs `KiUserApcDispatcher` / `KiUserCallbackDispatcher` with a 4×`int3` (`0xCC`) stub. |
| **gate** (`needs_int3_hack()`) | Limits the int3 hack to `Endfield.exe` / `EM-Win64-Shipping.exe` or via `PROTON_ENABLE_INT3_HACK=1`. |
| **`NtDelayExecution` QPC reimplementation** (`dlls/ntdll/unix/sync.c`) | Uses `NtQueryPerformanceCounter` + busy‑select instead of relative sleeps – required for ACE timing checks. |
| **ntoskrnl.exe em‑backports** (`dlls/ntoskrnl.exe/…`) | Implements 18 kernel functions ACE expects (`PsGetProcessSessionId`, `KeAcquireGuardedMutex`, etc.). |

These patches are **not** part of the vanilla CrossOver Wine; they are applied to the custom build.

### 3. Module swap into CrossOver

Only three Wine modules are replaced in the patched bundle:

| Module | Original location | Patched location (after swap) |
|--------|-------------------|------------------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` (Rosetta 2 fixes + QPC timing) |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` (int3 stub) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` (em‑backports) |

The swap is performed by `scripts/swap-into-crossover.sh`, which:

1. Copies a **26.3** CrossOver bundle (`CrossOver_Endfield_Patch.app`).  
2. Replaces the three modules.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Removes quarantine (`xattr -drs com.apple.quarantine`).  

> **Why only three modules?**  
> All other libraries (graphics, fonts, TLS, etc.) are supplied by CrossOver itself and remain untouched.

### 4. Graphics backend – DXMT + `-force-d3d11`

- **DXMT** (`3Shain/dxmt`) is a native D3D11→Metal translation layer.  
- The game is forced to **DirectX 11** (`-force-d3d11`) so it talks to DXMT, not to D3DMetal directly.  
- **GPTK4** (Game Porting Toolkit 4) upgrades the separate D3DMetal payload; it does **not** affect DXMT.  
- **Performance**: on an M4 Pro (24 GB) the game runs **~120 FPS** on Max settings with DXMT + TAAU.  

> **Important:** DXMT’s bundled version (0.80) lacks the NGX resource‑parameter fix needed for DLSS. Use **TAAU** or **AMD FSR3** until the fix lands in a newer DXMT build (see [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)).

---

## Performance & Real‑World Numbers

| Machine | macOS | CrossOver | Graphics backend | FPS (Max) | RAM usage | Thermal |
|---------|-------|-----------|------------------|-----------|-----------|---------|
| **M4 Pro** (12‑core, 24 GB) | 27.0 | 26.3 | DXMT + `-force-d3d11` | **~120** | 8‑12 GB | ~90 °C (actively cooled) |
| **M3 (8‑core, 24 GB)** | 27.2 | 26.3 | D3DMetal (fallback) | ~60 | 11‑12 GB | 85 °C |
| **M1/M2 (16 GB)** | 26.5 | 26.3 | DXMT + TAAU | 45‑60 | 9‑11 GB | 80‑85 °C |
| **MacBook Air** (any) | — | — | — | **Not recommended** (no active cooling) | — | **> 90 °C**, thermal‑throttle quickly |

**Memory pressure** on 16 GB machines is the primary limiter; the game’s 5‑6 GB GPU allocation competes with the OS and other apps. Quit heavy background apps before launching.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is “damaged and can’t be opened”** (repeated) | Bundle signature broken after module swap | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or manually `codesign --force --sign - CrossOver_Endfield_Patch.app`. |
| **Exit 137** (process killed) | Bundle seal broken or insufficient memory | Verify the bundle verifies (`codesign --verify`), free memory, and ensure you are using a **26.3** CrossOver. |
| **ACE “driver error 13”** returns after patch | Patched `ntoskrnl.exe` not loading (wrong bottle or wrong CrossOver version) | Verify you launched the **patched** CrossOver app, not the stock one. Check `cxbottle.conf` for `CX_GRAPHICS_BACKEND`. |
| **White/blank screen after update** | Game reset renderer to DirectX 12 (vkd3d) | Launch with **DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in the Gryphline launcher). |
| **Launcher window closes instantly** | QtWebEngine renderer crash (renderer OOM) | Use the **direct wine path**: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` (see [installation.md §5](installation.md#5-run-the-game)). |
| **Game freezes while sound keeps playing** | Memory‑pressure freeze (swap > 6 GB, free memory ≈ 0) | Force‑quit, free memory, and relaunch. |
| **`0xe0000008` (Out‑of‑Memory) in Chromium** | Renderer cannot allocate shared‑memory tiles (GPU‑side) | Ensure you are using a **supported graphics backend** (DXMT or D3DMetal) and that the GPU has enough VRAM; close heavy background apps. |

### Debug logging

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Capture a failure log (useful for bug reports)

./scripts/01-capture-failure.sh
```html

Logs are written to `~/endfield-debug/<timestamp>/`.

---

## FAQ

**Q: Why not bypass the anti‑cheat?**  
A: The patches only make the anti‑cheat **run**; they do **not** modify game logic or give any advantage. The goal is compatibility, not circumvention.

**Q: Why do I need to patch CrossOver instead of using a native macOS build?**  
A: CrossOver provides the D3DMetal/DXMT translation layer that the game expects. Native macOS builds cannot provide the required DirectX 11→Metal path.

**Q: My MacBook Air crashes – is this supported?**  
A: **No.** MacBook Airs have no active cooling; sustained CPU translation under Rosetta leads to severe thermal throttling and frequent freezes. Use an actively‑cooled Mac (MacBook Pro, Mac Studio, Mac mini).

**Q: Can I use Vulkan instead of DX11?**  
A: Yes, but you must use the patched MoltenVK (bundled with the Patcher.app). Vulkan works, but DX11 remains the most stable and lowest‑memory path.

**Q: What if I update the game after it’s working?**  
A: Game updates may reset the renderer to DirectX 12, causing a white screen. Re‑select **DirectX 11** (or Vulkan) in the launcher or via the `-force-d3d11` flag.

---

## References

- **[installation.md](installation.md)** – full build & deployment guide.  
- **[troubleshooting.md](troubleshooting.md)** – detailed error‑handling and log‑capture instructions.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured performance on memory‑constrained Macs.  
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** – deep dive into the Rosetta 2 NOP‑fault investigation.  
- **[13-working-solution.md](13-working-solution.md)** – the complete end‑to‑end story of how the solution was discovered and validated.  

---

*This documentation is maintained as part of the Endfield_FineWine project. For the latest changes, see the project’s GitHub repository.*
