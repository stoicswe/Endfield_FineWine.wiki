# Running the Game (Getting Started)

> **Status:** ✅ Working on Apple Silicon macOS (M4 Pro, macOS 27.0, CrossOver 26.3.0).  
> **Prerequisite:** You must have a **licensed copy of CrossOver 26.3** (or newer) and a **licensed copy of Arknights: Endfield**. This guide shows how to build a patched CrossOver Wine, deploy it, and run the game.

---

## Quick Start

The fastest way to get the game running is to use the **Patcher.app** release:

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run **Patcher.app** – it will:
  - Download the patched CrossOver Wine (if you don’t already have it).  
  - Apply the anti‑cheat and Rosetta‑2 fixes.  
  - Optionally install Apple’s **Game Porting Toolkit 4 (GPTK4) / D3DMetal** if you mount the *“Evaluation environment for Windows games …”* DMG first.  

> **Note:** The patcher does **not** bundle CrossOver, Wine, Apple’s GPTK, or the game. You must provide those yourself.

---

## Manual Build and Installation

If you prefer a hands‑on approach (or need to customize the build), follow the steps below.

### 1. Install Dependencies

| Dependency | Requirement | Install command |
|------------|-------------|-----------------|
| **Mac** | Apple Silicon (M‑series) – Intel not supported | – |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 | – |
| **Rosetta 2** | Required for x86_64 Wine binaries | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (must match the Wine ABI) – licensed from CodeWeavers | <https://www.codeweavers.com/crossover> |
| **Xcode Command‑Line Tools** | Needed for compilers & make | `xcode-select --install` |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`) | <https://brew.sh> |
| **Disk / time** | ~5 GB for the build tree; ~10 min (10‑core M4) to ~2.5 h (3‑vCPU CI) | – |

> **⚠️ MacBook Air is OFF‑LIMITS** – it has no active cooling and will thermal‑throttle quickly.

### 2. Clone and Build Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One‑shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

If you want to see each step:

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64 (Rosetta)
./scripts/build-wine.sh build      # make -j (≈10 min on a 10‑core M4)
```yaml

**Notes**

- No `cx-llvm` or `win32on64` is needed – Endfield is 64‑bit only, so a **standard toolchain** builds a 64‑bit‑only Wine.  
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs); we only swap three core modules into CrossOver.  
- Patch details are in [patches/README.md](../patches/README.md).

### 3. Deploy into CrossOver

#### Scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` into a staging folder.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑seals the bundle with an ad‑hoc signature.  
4. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.  

#### Manual (auditable) steps

```bash

# 1. Copy CrossOver so the original stays untouched

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Paths inside the app

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"   # path to the freshly built Wine

# 3. Swap the three patched modules (back up originals)

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 4. Copy the new modules in

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"   "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 5. Add the required rpath to ntdll.so

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6. Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal?** A bundle with a broken signature is flagged as “damaged” and every binary inside is killed.

### 4. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh   # creates a “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```bash

Then install the Gryphline launcher:

- **GUI:** In CrossOver → *Arknights Endfield* → **Install Application into Bottle** → select the downloaded Windows launcher.  
- **CLI:**  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

The launcher will download the game files into the bottle’s `drive_c` directory.

### 6. Run the Game

#### From the Gryphline launcher (recommended)

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).  
2. Select the **Arknights Endfield** bottle.  
3. Click **GRYPHLINK** → the **dropdown next to the Start button** → **“Launch with DirectX 11”**.  

> The plain **Start** button uses the default Vulkan renderer, which is experimental and may need a newer MoltenVK.

#### Or launch `Endfield.exe` directly

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> **⚠️ Do NOT enable NVIDIA DLSS** in the in‑game graphics settings – it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

### 7. Debug Logging

To capture a debug log, run:

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (light)
DEBUG=1 ./scripts/launch-endfield.sh      # full CrossOver log (heavy)
```bash

If you call `bin/wine` yourself, use `--debugmsg` instead of `WINEDEBUG` (CrossOver overwrites that variable).

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| **“CrossOver.app is version X, expected 26.3”** | Wrong CrossOver version (must be 26.3) | Install CrossOver 26.3 from CodeWeavers. |
| **“damaged and can’t be opened”** (repeated) | Bundle signature broken after module swap | Re‑run `./scripts/swap-into-crossover.sh` (re‑seals the bundle) or manually re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`). |
| **GRYPHLINK not listed in bottle** | Launcher shortcuts not registered with CrossOver | Re‑register: `cxmenu --bottle "Arknights Endfield" --install`. |
| **White / blank screen after update** | Game reset to Vulkan/DX12 | Launch with **DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in launcher). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK | Upgrade to **MoltenVK 1.4.2** (installed automatically by `swap-into-crossover.sh`) or play in DirectX 11. |
| **High‑resolution mode → white screen** | Known bug – keep **High Resolution Mode** off. |
| **Freeze with sound still playing** | Memory‑pressure freeze (CPU‑bound) | Force‑quit, free memory, relaunch. |
| **Two copies of the game running** | Two processes fighting over the same files | Quit both and start only one. |
| **Freeze with sound still playing on 16 GB Mac** | Memory‑pressure freeze (see §14) | Free memory, relaunch. |
| **Other** | Capture a failure log with `scripts/01-capture-failure.sh` and open an issue. |

### In‑game graphics

- **White / blank screen** – most common after a game update. The game may have reset to Vulkan/DX12. **Fix:** run in DirectX 11 (`-force-d3d11` or “Launch with DirectX 11”).  
- **Vulkan mode black screen after FPS/V‑Sync change** – use the patched MoltenVK 1.4.2 or play in DirectX 11.  
- **Vulkan pipeline cache stale** – delete `…/vulkan_pso_cache.bin` and let the game rebuild it.  
- **High‑resolution mode** – leave it **off** (white screen, issue #2).  
- **Black screen on later launches** – delete the game’s registry data (`HKCU\Software\Gryphline\Endfield` and related keys) via CrossOver → *Run Command* → `regedit`.  

### General

- **Two copies of the game running** – avoid launching both a direct script and the launcher.  
- **Memory‑pressure freeze** – quit background apps, free RAM, then relaunch.  

---

## Graphics & Performance

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** (avoid NVIDIA DLSS) |
| **GPTK Patch** | **v4** (Game Porting Toolkit 4) – highly recommended |

> **⚠️ GPTK4 is optional** – it upgrades the D3DMetal backend but does **not** affect DXMT. Keep it optional unless you want the absolute best performance.

### Performance Summary (M4 Pro, 24 GB, macOS 27.0, CrossOver 26.3)

| Tier | Configuration | Expected FPS |
|------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | **~60 FPS** |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | **45–60 FPS** |
| **MacBook Air** | ❌ **Not recommended** (no active cooling) | — |

> **⚠️ Do NOT enable NVIDIA DLSS** – it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

### Thermal & CPU Behaviour

- **CPU:** Rosetta 2 JIT translation + Unity IL2CPP main thread peg at ~100 % on a single core.  
- **Temperature:** Expect ~90 °C on actively cooled machines (normal for this workload).  
- **Swap pressure:** Performance is CPU‑ and RAM‑bound, not GPU‑bound. Keep background apps closed.

### MacBook Air – OFF‑LIMITS

MacBook Airs lack active cooling. Sustained CPU translation under Rosetta generates intense heat, causing severe throttling and stalls. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required**.

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** – every x86_64 block is translated at runtime.  
2. **Unity IL2CPP single‑threaded render dispatch** – the main thread is the hottest.  
3. **Unified memory pressure** – 5–6 GB GPU VRAM competes with OS and game for the same physical RAM pool.

### Tips to Improve Performance

- Close browsers, Discord, Creative Cloud, and other heavy background apps before launching.  
- Use `-force-d3d11` (or the launcher’s “Launch with DirectX 11”) – Vulkan is experimental.  
- Set in‑game resolution to **1080p** or use **70–80 % render scale** to reduce memory pressure.  
- Enable **MSync** in the bottle settings (already configured by `create-bottle.sh`).  
- For 16 GB Macs, lower **Texture Quality** first, then **Shadows**, **Scene Details**, **Vegetation Density**, etc.  

---

## Vulkan Renderer (Experimental)

The game can also run in **Vulkan** mode (requires a newer MoltenVK than CrossOver ships). To enable:

```bash
GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```python

*MoltenVK 1.4.2* fixes the black‑screen after swapchain recreation.  
If you see stretched polygons or pipeline‑cache issues, delete the game’s `vulkan_pso_cache.bin` and let it rebuild.

---

## Checking Your Own Machine

```bash

# Swap usage

sysctl vm.swapusage

# System‑wide free percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation (requires ioreg)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per‑thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## See Also

- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets, thermal behaviour, and optimisation tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and how to fix them.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured performance on 16 GB Macs, memory‑pressure freeze, and settings that work.  
- **[scripts/README.md](../scripts/README.md)** – description of every helper script, including the failure‑capture helper.  

---

*End of documentation.*
