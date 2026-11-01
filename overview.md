# Endfield_FineWine – Overview

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti‑Cheat Expert)** anti‑cheat, rendering through Apple’s **D3DMetal**, into the login screen and gameplay. This page provides the high‑level overview of the project, hardware requirements, quick‑start instructions, and a brief technical deep‑dive.

---

## Project Overview

**Endfield_FineWine** is a community‑maintained compatibility layer that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on Apple Silicon macOS using a **custom‑patched CrossOver Wine** build.

- **Goal:** Provide a near‑native macOS gaming experience while preserving the game’s anti‑cheat integrity.
- **Scope:**  
  - Patches CrossOver’s Wine implementation (x86_64 under Rosetta 2).  
  - Swaps three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) to satisfy ACE’s kernel‑API requirements.  
  - Adds two Rosetta 2 signal‑handling fixes that resolve the VMProtect/TenProtect “tpshell” protector loop.  
  - Provides scripts, a GUI patcher (`FineWine Patcher.app`), and documentation for building, deploying, and using the patched environment.
- **Website:** https://endfield-finewine.web.app  
- **Releases:** https://github.com/stoicswe/Endfield_FineWine/releases  

---

## Hardware Specs & Real‑World Performance

| Mac Tier | Configuration | Expected FPS (Max Settings) |
|----------|---------------|----------------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB)** | DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (24 GB)** | D3DMetal fallback, Medium, 100 % render scale | **~60 FPS** |
| **M3 (base, 8‑core, 24 GB)** | Custom, D3DMetal or DXMT, 1080p‑class | **45–60 FPS** (GPU‑bound above 1440p) |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | **45–60 FPS** |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, severe thermal throttling | — |

> **⚠️ MacBook Air is OFF‑LIMITS** – sustained CPU translation under Rosetta generates intense, continuous heat, causing severe throttling and stalls. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### Performance Highlights

- **CPU bound:** The Unity main thread under Rosetta 2 pegs at ~100 % of a single core; GPU utilisation is 55‑65 %.
- **Memory pressure:** On 16 GB Macs the game’s 5‑6 GB GPU allocation competes with system RAM; free memory drops to ~20‑30 % during play.
- **Thermal limits:** Expect ~90 °C on actively cooled machines; MacBook Air reaches >90 °C quickly and throttles.
- **Recommended settings for 16 GB Macs:** Very Low graphics quality, 1080p‑class resolution, Texture Quality Medium, Volumetric Fog off, Volumetric Cloud Very Low, Texture Quality Medium, Anisotropic ×4, Ambient Occlusion Very Low, Scene/Ambient Details Low, Vegetation Density Low, Screen‑Space Reflections off, Image Enhancement DLAA, Sharpening 0.3‑0.5, Frame cap 60 FPS.

---

## Quick Start

> **⚠️ Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle, then install the Gryphline launcher **from the patched app**. CrossOver stamps the creating app’s bundle identifier into every program launcher it creates, so a bottle or launcher made in the stock app keeps opening the stock CrossOver.

### 1. Using the Patcher.app (recommended)

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Patcher.app** → **Automated Setup…**.  
   - It creates a patched CrossOver copy, optionally installs Apple’s **GPTK4 / D3DMetal 4** (requires you to mount Apple’s *Evaluation environment for Windows games* DMG).  
   - It creates the **Arknights Endfield** bottle (Windows 11 64‑bit, D3DMetal + DLSS + MSync by default).  
   - It starts the Gryphline installer.
3. **Install the game** via the Gryphline launcher (login, download, install).  
4. **Launch** the game via `scripts/launch-endfield.sh` (or the launcher’s **Launch with DirectX 11** button).

### 2. Manual Build & Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed, from https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install`; `brew.sh` (Apple Silicon). |
| **Disk / time** | ~5 GB build tree; ~10 min build on a 10‑core M4, longer on fewer cores. |

#### Build Steps (single‑command)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build (~10‑60 min)
./scripts/swap-into-crossover.sh      # deploy patched Wine into a copy of CrossOver
./scripts/create-bottle.sh            # create "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```

> **Full build details:** see [04‑building‑crossover‑wine.md](04-building-crossover-wine.md).

### 3. Debug Logging (optional)

```bash
DEBUG=1 ./scripts/launch-endfield.sh   # full CrossOver log (heavy)
DEBUG=light ./scripts/launch-endfield.sh # only Wine errors (lightweight)
```

Logs are written to `build/*.log` and the bottle’s `finewine-run.log`.

---

## Technical Architecture (Under The Hood)

### 1. Two Novel Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`):

| Bug | Symptom | Fix |
|-----|---------|-----|
| **Plain NOP (`0F 1F`) fault** | VMProtect/TenProtect emits thousands of `0F 1F` NOPs; Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` → infinite SEH recursion → stack overflow. | Decode the NOP length (mod/rm/SIB/displacement) and advance `RIP` past it. |
| **Privileged‑instruction mis‑classification** (`mov rbx, cr3`) | ACE’s kernel driver treats `mov cr3` as a VM‑probe; Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → ACE aborts with “driver error 13”. | In `segv_handler`, detect privileged instructions via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). |

These fixes are **general** to any VMProtect/TenProtect‑protected game on Apple Silicon and belong upstream in CrossOver’s `handle_cet_nop` logic.

### 2. Anti‑Cheat Port (dw‑proton)

- **4 misc patches** (int3‑stub `KiUser*Dispatcher`, gate, `NtDelayExecution` QPC, wintrust bypass – the latter removed).  
- **17 ntoskrnl.exe backports** (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `create_process_object` fix).  
- **`NtDelayExecution`** reimplementation uses `NtQueryPerformanceCounter` + busy‑`select()` for timing‑sensitive waits.

### 3. Surgical Module Swap

Only three Wine modules are replaced into a copy of `CrossOver.app`:

| Module | Path (patched) | Purpose |
|--------|----------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 NOP‑skip + QPC timing + `cxcompatdb` rpath fix |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 stub (defeats ACE dispatcher probe) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 NT kernel back‑ports required by ACE |

The **`LC_RPATH`** fix (`install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so`) ensures `cxcompatdb.so` can locate `libgnutls.30.dylib`, enabling the D3DMetal backend.

### 4. Graphics Translation Pipeline

- **Recommended backend:** `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`.  
- **DXMT** maps D3D11 → Metal directly; **D3DMetal** (GPTK 3.0) is a shim that forwards D3D11 calls to the system D3DMetal framework.  
- **GPTK4** (June 2026) upgrades D3DMetal to **Metal 4** (DX12 → Metal 4) and is **optional** but highly recommended for best performance.  
- **DXVK** (Vulkan) and **MoltenVK** (Vulkan → Metal) are alternatives but add an extra hop and are less performant on macOS.

### 4.1 DLSS & Upscaling

- **Stock DXMT 0.80** lacks the NGX resource‑parameter fix → DLSS fails (black screen). Use **TAAU** or **AMD FSR3** until the fix lands.  
- **DXMT with the NGX fix** (proposed in #3Shain/dxmt#235) enables DLSS via MetalFX; enable the bottle’s **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`).  

### 4.2 Vulkan Renderer

- Runs via patched **MoltenVK 1.4.2+** (bundled in the patcher).  
- Common issues: black screen after swapchain recreation (fixed by 1.4.2), GPU hangs in “Snowy Forest” (fixed by patched MoltenVK), pipeline‑cache staleness after module changes (delete `vulkan_pso_cache.bin`).  

---

## License

- **Scripts, documentation, and patcher UI:** GNU GPL‑3.0‑or‑later.  
- **Patches (`patches/` directory):** LGPL‑2.1‑or‑later (Wine’s license) – cannot be relicensed.  
- **`stage2-dwproton/` patches:** retain upstream authors’ rights.  

You must provide your own licensed copies of CrossOver, Wine, Apple’s Game Porting Toolkit, and Arknights: Endfield.

---

## Credits

- **dw‑proton / Dawn Winery** – original anti‑cheat patches.  
- **CodeWeavers CrossOver** – foundation Wine distribution.  
- **Apple Game Porting Toolkit (GPTK)** – D3DMetal implementation.  
- **MoltenVK** – Vulkan‑to‑Metal layer (Apache‑2.0).  
- **Community testers & contributors** – many hours of testing, logging, and documentation.  

---

## See Also

- **[installation.md](installation.md)** – full requirements, build steps, and deployment guide.  
- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets, thermal behavior, and tuning tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failure modes and fixes.  
- **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)** – measurements and settings for memory‑constrained Macs.  
- **[13‑working‑solution.md](13-working-solution.md)** – the complete end‑to‑end solution that got the game to the login screen.  

--- 

*End of Overview.*