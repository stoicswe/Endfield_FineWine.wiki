# Executive Summary

**Endfield_FineWine** – a community‑driven compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine**.  

---  

## 1. Overview

| Item | Details |
|------|---------|
| **Project name** | Endfield_FineWine |
| **Description** | Provides patches to CrossOver’s Wine, scripts, and documentation that allow the game to launch and run on Apple Silicon macOS. |
| **Scope** | Compatibility work only – no in‑game advantage, no DRM circumvention, no modification of game logic. |
| **Status** | ✅ **Working** – verified on M4 Pro (macOS 27.0, CrossOver 26.3) and on M3 / macOS 26.5. |
| **Website** | <https://endfield-finewine.web.app> |
| **License** | Scripts & docs – GNU GPL‑3.0‑or‑later; patches – LGPL‑2.1‑or‑later (Wine); bundled MoltenVK – Apache‑2.0. |

> **⚠️ Disclaimer** – The patches are provided *as‑is*. You assume all risks associated with using an unsupported configuration; this may violate the game’s Terms of Service.  

---  

## 2. Getting the Latest Patcher

The **Patcher.app** (the graphical front‑end) is the easiest way to obtain a patched CrossOver copy.  

- **Releases page:** <https://github.com/stoicswe/Endfield_FineWine/releases>  
- Download the newest **Patcher.app** release and run **“Create Patched Copy…”** to produce a patched CrossOver bundle.  

The README badge section (shown at the top of the README) contains quick links to CI status, nightly builds, and wiki generation:

```markdown
![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)  
![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)  
![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)
```yaml

---  

## 3. What This Project Is

- **A set of patches** to CrossOver’s (LGPL) Wine implementation, plus **scripts** and **documentation** for building, deploying, and using them.  
- **Does NOT contain** CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself – you must provide your own licensed copies.  
- **Scope & ethics** – this is pure compatibility work (the same category as Valve’s Proton on Linux). No in‑game advantage, no altered game logic, no DRM circumvention.  

### 3.1 Hardware & Real‑World Performance

| Platform | Configuration | Expected FPS (max settings) |
|----------|---------------|-----------------------------|
| **Apple M4 Pro** (12‑core, 24 GB) | DXMT + `-force-d3d11` + TAAU | **≈ 120 FPS** (occasional minor stutters) |
| **M3 (8‑core, 24 GB)** | D3DMetal fallback, 1080p‑class | **≈ 45–60 FPS** |
| **MacBook Air** (any chip) | ❌ **Not recommended** – no active cooling, thermal throttling > 90 °C | — |

- **GPU** is **not** the bottleneck; CPU and RAM pressure dominate performance.  
- **MacBook Air** is **off‑limits** – sustained 90 °C+ temperatures and frequent freezes.  

> **⚠️ Important** – GPTK4 is optional for the D3DMetal backend; DXMT is independent of GPTK4.  

---  

## 4. Quick Start

### 4.1 Using the Patcher.app (recommended)

1. **Download** the latest Patcher.app from the releases page.  
2. Click **“Create Patched Copy…”** – a progress window shows the build.  
3. **Automated Setup…** (optional) – creates a patched CrossOver copy, optionally installs Apple’s GPTK4/D3DMetal, creates the game bottle, and starts the Gryphline installer.  

### 4.2 Manual Build & Installation

#### 4.2.1 Dependencies

| Category | Requirement |
|----------|-------------|
| **Mac** | Apple Silicon (M‑series) – Intel not supported |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** (licensed, from <https://www.codeweavers.com/crossover>) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | <https://brew.sh> (Apple Silicon) |
| **Disk / time** | ~5 GB build tree; ~10 min on a 10‑core M4 (longer on fewer cores) |

#### 4.2.2 Build Steps

```bash

# 1️⃣ Clone the repo (replace <your-fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Build the patched Wine (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

*Alternative step‑by‑step (useful for debugging):*

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source (~142 MB)
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build      # make -j (≈10 min on M4)
```bash

#### 4.2.3 Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

- Copies `/Applications/CrossOver.app` into a staging folder.  
- Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
- Re‑signs the bundle ad‑hoc and removes quarantine attributes.  

> **Tip:** The same operation can be performed manually (see [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)).  

#### 4.2.4 Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

- Bottle name: **Arknights Endfield**  
- Settings (default): Windows 11 64‑bit, **D3DMetal** backend, DLSS enabled, MSync enabled.  

> **Automated Setup** (in the Patcher.app) does all of the above automatically.  

#### 4.2.4 Launch the Game

```bash

# Simple script (handles wineserver cleanup, debug logging, graphics args)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

- **Launcher issue** – if the Gryphline launcher crashes, start it via the direct wine path:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```javascript

---  

## 5. Technical Architecture (Brief)

- **Rosetta 2 CPU bug fixes** – two novel patches in `dlls/ntdll/unix/signal_x86_64.c` that decode multi‑byte NOP (`0F 1F`) and correctly handle privileged `mov cr3` instructions.  
- **dw‑proton anti‑cheat back‑ports** – 17 `ntoskrnl.exe` kernel functions, int3‑stub for `KiUser*Dispatcher`, and QPC‑based timing.  
- **Module swap** – only three Wine modules are replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver; the rest of the Wine stack stays stock.  
- **Graphics translation** – DXMT (`-force-d3d11`) provides a thin D3D11→Metal path; GPTK4 updates the separate D3DMetal backend.  

For a deeper dive, see **[docs/06‑graphics‑and‑gptk.md](docs/06-graphics-and-gptk.md)** and **[docs/13‑working‑solution.md](docs/13-working-solution.md)**.  

---  

## 6. Links to Related Documentation

| Topic | Documentation |
|-------|----------------|
| Troubleshooting | **[docs/troubleshooting.md](docs/troubleshooting.md)** |
| Performance (16 GB Macs) | **[docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)** |
| Installation & build details | **[docs/installation.md](docs/installation.md)** |
| Graphics & GPTK4 | **[docs/06-graphics-and-gptk.md](docs/06-graphics-and-gptk.md)** |
| Technical deep‑dive | **[docs/13-working-solution.md](docs/13-working-solution.md)** |
| Script reference | **[scripts/README.md](../scripts/README.md)** |

---  

## 7. License & Credits

- **Scripts, documentation, and Patcher UI** – GNU GPL‑3.0‑or‑later.  
- **Patches (`patches/`)** – remain LGPL‑2.1‑or‑later (Wine’s license).  
- **Bundled MoltenVK** – Apache‑2.0.  
- **Credits** – dw‑proton (Dawn Winery), CodeWeavers CrossOver & Wine, Apple Game Porting Toolkit, Khronos MoltenVK, and the community that reported Bug 45083.  

---  

## 8. Contributing

- **Documentation** – improvements welcome; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.  
- **Upstreaming** – the two Rosetta signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs; consider filing a report with CodeWeavers (reference Bug 45083).  
- **PRs** – welcome for build scripts, packaging, testing on additional chips/macOS versions, and any enhancements to the patch set.  

---  

*End of Executive Summary.*
