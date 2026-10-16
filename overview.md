# Endfield_FineWine — Overview

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched **CrossOver** Wine build. This project provides the patches, scripts, and documentation needed to make the game launch, pass the **ACE (Anti‑Cheat Expert)** anti‑cheat, and render through Apple’s **D3DMetal** graphics stack.

---  

## Project Information

- **Name:** Endfield_FineWine  
- **Description:** Use the latest available release patcher (see the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)). Releases (and nightlies) also ship **`Arknights.Endfield.app.zip`** — a double‑clickable launcher alias that you can drop next to the patched CrossOver app.  
- **README badge links:**  

  ![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)  

- **⚠️ Disclaimer:** These patches for CrossOver are provided **as‑is**. They allow the Endfield anti‑cheat to operate on macOS like it does on Windows, but you take on all risks associated with using this tool.  

  ![screenshot](./docs/screenshot_2026.09.28.png)  
  [Watch on YouTube](https://www.youtube.com/watch?v=baokvOArBKc)  

- **Scope & ethics:** This is compatibility work (the same category as Valve’s Proton on Linux). You own the game; the patches do **not** bypass anti‑cheat, modify game logic, or provide in‑game advantage. Running the game in an unsupported configuration may violate its Terms of Service — risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.  

---  

## Quick Start

### 1. Using the Patcher.app

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. The release includes **`Arknights.Endfield.app.zip`** – a double‑clickable launcher alias.  
3. Drop the zip file next to the patched CrossOver app (the app you create in the next step).  

> The patcher can also install Apple’s **Game Porting Toolkit (GPTK)** if you mount the *“Evaluation environment for Windows games …”* DMG first (the DMG is never bundled or redistributed).  

### 2. Manual Build and Installation

#### Dependencies

| Dependency | Requirement |
|------------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer – tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed from [codeweavers.com](https://www.codeweavers.com/crossover)). |
| **Xcode CLT / Homebrew** | `xcode-select --install` and [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; build takes ~10 min on a 10‑core M4, longer on fewer cores. |

#### Cloning and Building

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One‑shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

#### Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh   # copies CrossOver, swaps patched modules, re‑signs, creates launcher
```bash

> The script also creates a double‑clickable **`Arknights Endfield.app`** that launches the Gryphline launcher via the direct `wine --cx-app` path (the GUI’s Start button crashes the launcher’s Chromium renderer).  

#### Create the bottle and install the game

```bash
./scripts/create-bottle.sh   # creates a “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```bash

Then install the Gryphline launcher into the bottle (CrossOver → *Install Application into Bottle* → point to the downloaded Windows launcher).  

#### Run the game

- **Double‑click `Arknights Endfield.app`.**  
- **Or launch directly** with the provided script:  

```bash
./scripts/launch-endfield.sh
```bash

- **Or invoke wine manually:**  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Debug logging:** set `DEBUG=light` for Wine errors only, or `DEBUG=1` for the full CrossOver log.  

---  

## Technical Architecture (Under the Hood)

The game runs because of three key contributions:

1. **Rosetta 2 bug fixes** in `dlls/ntdll/unix/signal_x86_64.c` –  
  - Decode and skip multi‑byte NOP (`0F 1F`) instructions that cause infinite SEH recursion.  
  - Correctly classify privileged instructions (`mov rbx, cr3`) and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.  

2. **dw‑proton anti‑cheat port** – 17 `ntoskrnl.exe` kernel back‑ports, int3‑stub `KiUser*Dispatcher` spoof, and QPC‑based `NtDelayExecution` timing loops.  

3. **Surgical module swap** – only three Wine modules are replaced in CrossOver:  
  - `ntdll.so` (Rosetta fixes + QPC timing)  
  - `kernel32.dll` (int3 spoof)  
  - `ntoskrnl.exe` (em‑backports)  

   The swap is performed by `scripts/swap-into-crossover.sh`, which re‑signs the bundle and removes the quarantine flag.  

### Graphics Translation

- **DXMT (`-force-d3d11`)** is the recommended backend. It maps DirectX 11 calls directly to Metal, avoiding the heavier D3DMetal path.  
- **GPTK4** (Game Porting Toolkit 4) upgrades D3DMetal to Metal 4 (DX12 → Metal 4) and is **optional** but highly recommended for performance.  
- **Upscaling:** use **TAAU** or **AMD FSR3**; **do not enable NVIDIA DLSS** (causes a black screen under DXMT).  

---  

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT License.  
- **Patches (`patches/`):** LGPL‑2.1‑or‑later (Wine’s license).  
- **Source:** Does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself. You must provide your own licensed copies.  

---  

## Credits

- **dw‑proton / Dawn Winery** – original Linux ACE/Endfield patches (stage 2).  
- **CodeWeavers CrossOver** and **Wine** – foundation of the compatibility layer.  
- **Apple Game Porting Toolkit** – D3DMetal implementation.  
- **Khronos Group MoltenVK** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **WineHQ Bug 45083 reporters** – prior art that framed the Rosetta VMProtect problem.  

---  

## Contributing / Upstreaming

- The two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs and are worth reporting to **CodeWeavers** (reference Bug 45083).  
- Pull requests that improve the build/deploy scripts, packaging (e.g., a CXPatcher‑style overlay), or testing on additional chips/macOS versions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).  

---  

## See Also

- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets, thermal behaviour, and optimisation tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and how to capture logs for bug reports.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – memory‑constrained Mac performance analysis.  
- **[13-working-solution.md](13-working-solution.md)** – the full story of how the solution was discovered and implemented.  

---  

*End of Overview.*
