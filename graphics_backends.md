# Graphics & Performance (D3DMetal, DXMT, DXVK, and Endfield’s Renderers)

> **TL;DR** – Endfield works best when launched in **DirectX 11** with the **DXMT** graphics backend.  
> GPTK 4 (Game Porting Toolkit 4) is optional but highly recommended for performance and memory savings.  
> Vulkan (via MoltenVK) is experimental and may require newer MoltenVK builds.

---

## 1. Overview

Endfield (Unity IL2CPP) defaults to **Vulkan** or **DirectX 12**. Both renderers fail under CrossOver 26.x:

| Renderer | Typical failure on macOS (CrossOver) |
|----------|--------------------------------------|
| **Vulkan** | Black screen after FPS/V‑Sync changes; requires MoltenVK ≥ 1.4.2 |
| **DirectX 12** | `vkd3d` cannot compile the game’s DXIL/SM6 shaders → white screen |

The **recommended path** is **DirectX 11** → **DXMT** (or D3DMetal) → Apple’s **Metal** backend.  
This path is mature, uses the least translation steps, and has the best performance/memory profile on Apple Silicon.

---

## 2. Supported Graphics Backends

| Backend | How to enable | Description | Pros | Cons | Known Issues |
|---------|-------------|-------------|------|------|--------------|
| **D3DMetal** (Apple GPTK) | `CX_GRAPHICS_BACKEND=d3dmetal` (bottle config) or `-force-metal` launch flag | DirectX 11/12 → Metal (Apple’s native API). Uses **D3DMetal.framework** (bundled with CrossOver 26) or **GPTK 4** (optional). | • Works out‑of‑the‑box with CrossOver.<br>• GPTK 4 adds Metal 4 (DX12 → Metal 4) and MetalFX frame‑generation. | • Higher CPU overhead than DXMT.<br>• GPTK 4 requires macOS 27+ and manual integration. | • D3DMetal 3.0 (bundled) lacks Metal 4 features.<br>• Performance lower than DXMT on the same hardware. |
| **DXMT** (`3Shain/dxmt`) | `CX_GRAPHICS_BACKEND=dxmt` (bottle config) or `-force-d3d11` launch flag | Full native D3D11 → Metal translation layer. Implements its own shader compiler (`airconv`). | • **Best FPS** (≈120 FPS on M4 Pro).<br>• Lowest RAM usage (≈8‑12 GB).<br>• Supports TAAU, FSR3, and DLSS via MetalFX when the NGX resource‑parameter fix is present. | • Requires a **DXMT‑patched build** of `d3d11.dll` (see § 4).<br>• No native D3D12 support. | • DXMT 0.80 (CrossOver 26.3) has an NGX bug that makes DLSS black‑screen.<br>• Must use TAAU or FSR3 until the NGX fix lands. |
| **DXVK** (Vulkan) | `CX_GRAPHICS_BACKEND=dxvk` or `-force-vulkan` | DirectX 9/10/11 → Vulkan → MoltenVK → Metal. | • Proven on Linux/Proton.<br>• Allows Vulkan‑only mods (e.g., ReShade). | • Extra hop (DX → Vulkan → Metal) adds latency.<br>• MoltenVK 1.2.10 is buggy; 1.4.2 fixes swap‑chain recreation.<br>• EFMI (mod loader) does **not** work reliably. | • Black screen after FPS/V‑Sync changes (swap‑chain bug).<br>• Requires newer MoltenVK for stability. |
| **wined3d** (stock) | No flag needed – default backend. | Wine’s built‑in D3D11 implementation (the “wined3d” DLL). | • No extra configuration needed. | • **Not recommended** for Endfield – it falls back to Vulkan or fails to initialise the D3D device. | • Incompatible with DXMT/D3DMetal; may cause `80004005` (device creation) errors. |
| **Other** (e.g., `dxgi`, `d3dcompiler_47`) | Not user‑selectable – handled by the backend. | Internal to the backend; you only need to ensure the correct DLLs are present. | — | — | — |

> **Note:** The backend is chosen **per‑process** by `cxcompatdb.so`. Changing the bottle’s `CX_GRAPHICS_BACKEND` does **not** affect other processes.

---

## 3. Recommended Configuration for Endfield

| Setting | Value | Why |
|---------|-------|-------|
| **Renderer** | **DirectX 11** (`-force-d3d11` or launcher “Launch with DirectX 11”) | DX11 uses the mature D3DMetal/DXMT path; Vulkan/DX12 are unsupported or unstable. |
| **Graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Thin translation layer, full native D3D11 implementation, lowest memory footprint. |
| **Upscaling** | **TAAU** (default) or **AMD FSR3** (if you have a patched DXMT). **DLSS** works only with a DXMT build that includes the NGX resource‑parameter fix (see § 4). | TAAU/FSR3 are the only upscalers that work with stock DXMT; DLSS needs the patched `nvngx.dll`. |
| **MSync** | **Enabled** (`WINEMSYNC=1` in bottle config) | Keeps the game’s memory‑mapped files coherent; required for DXMT and D3DMetal. |
| **High‑Resolution Mode** | **Off** | Causes a white screen (see § 7). |
| **DLSS** | **Only with DXMT + NGX fix** (`DXMT_ENABLE_NVEXT=1` in `cxbottle.conf`). Otherwise use TAAU/FSR3. | DXMT 0.80 lacks the required NGX fix; FineWine 1.2.3 does not replace it. |
| **GPTK 4** | **Optional** – install via the Apple “Evaluation environment for Windows games” DMG and run `swap-into-crossover.sh` with `GPTK_DIR` pointing at the DMG’s `redist/lib/external`. | GPTK 4 upgrades D3DMetal to Metal 4, adds MetalFX frame‑generation and reduces RAM usage (~50 %). |

### 3.1 Example `cxbottle.conf` (Arknights Endfield)

```ini

# Bottle configuration for Arknights Endfield

CX_GRAPHICS_BACKEND=dxmt          # DXMT backend (DX11 → Metal)
CX_ACTIVE_GRAPHICS_BACKEND=dxmt   # same as above, required by cxcompatdb
WINEMSYNC=1                       # enable Mach‑semaphore sync
DXMT_ENABLE_NVEXT=1               # allow DLSS via MetalFX (requires patched DXMT)
```html

---

## 4. DXMT – The Preferred Backend

### 4.1 What DXMT Is

*DXMT* (DirectX 11 → Metal) is an open‑source translation layer created by **3Shain** (see <https://github.com/3Shain/dxmt>). It:

- Maps D3D11 API calls directly to Metal.
- Contains its own shader compiler (`airconv`) that converts DXBC → LLVM IR → Metal.
- Ships a **`d3d11.dll`** that can be swapped into the CrossOver bottle.

### 4.2 Getting a Patched DXMT Build

CrossOver 26.3 bundles **DXMT 0.80**, which has an NGX bug that breaks DLSS. To enable DLSS you must:

1. **Apply the community‑submitted patch** (see <https://github.com/3Shain/dxmt/pull/235>).
2. Re‑build the `d3d11.dll` (or use a pre‑built patched binary from the FineWine Patcher).

**Command‑line example (after cloning the repo):**

```bash
git clone https://github.com/3Shain/dxmt.git
cd dxmt

# apply the NGX fix

git apply 235.patch   # or use the PR from 3Shain/dxmt#235

# rebuild the DLL (requires clang/llvm)

mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(sysctl -n hw.logicalcpu)

# copy the resulting d3d11.dll into the CrossOver bottle:

cp build/d3d11.dll /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/dxmt/x86_64-windows/
```bash

### 4.3 Performance & Memory

| Metric | DXMT (patched) | D3DMetal (stock) | D3DMetal (GPTK 4) |
|--------|--------------|------------------|-------------------|
| **Max FPS (Max settings, 1080p)** | **≈120 FPS** | ~60 FPS | ~70 FPS |
| **Average RAM** | **8‑12 GB** | 16‑20 GB | 12‑15 GB |
| **GPU utilisation** | 60‑95 % | 55‑85 % | 60‑90 % |
| **CPU utilisation** | 30‑50 % (Rosetta JIT) | 80‑100 % (single‑threaded) | 30‑55 % |
| **Shader compile stalls** | Rare (cache warms quickly) | Frequent (first‑time shaders) | Moderate |

> **Why DXMT wins on memory‑constrained Macs** – the game’s GPU allocations (≈5‑6 GB) share unified memory with the OS. DXMT’s lower RAM usage leaves headroom for background apps and avoids the memory‑pressure freeze described in § 14.

### 4.4 DLSS / MetalFX Compatibility

- **Stock DXMT 0.80** – NGX resource‑parameter bug → black screen when DLSS is enabled. Use **TAAU** or **FSR3** instead.
- **Patched DXMT** (NGX fix) – enables **DLSS via MetalFX**. Enable the bottle option `DXMT_ENABLE_NVEXT=1` and select DLSS in‑game.
- **GPTK 4** – does **not** affect DXMT; it only upgrades the separate D3DMetal backend.

---

## 5. GPTK 4 (Game Porting Toolkit 4) – Optional but Recommended

| Feature | Description |
|---------|-------------|
| **D3DMetal 4** | Translates DirectX 12 → Metal 4 (Apple’s newest graphics API). DX11 titles fall back to Metal 3. |
| **MetalFX** | Adds temporal anti‑aliasing, frame‑generation, and HDR support. |
| **Performance** | Reported 120 FPS on M4 Pro with ~50 % less RAM vs. D3DMetal 3.0. |
| **Installation** | 1. Download the **“Evaluation environment for Windows games 4.x”** DMG from Apple’s developer site.<br>2. Mount the DMG; copy `redist/lib/external` into a folder (e.g. `~/Downloads/GPTK_4`).<br>3. Run `./scripts/swap-into-crossover.sh` (or the manual steps in § 5) with `GPTK_DIR=~/Downloads/GPTK_4`. |
| **Compatibility** | Works with DXMT and D3DMetal backends. Not needed for DXVK. |
| **Caveats** | • Requires macOS 27 (or later).<br>• GPTK 4 is **not** bundled with CrossOver 26; you must supply it yourself.<br>• The patched `d3d11.dll` from DXMT still needs to be used for DLSS. |

**Why GPTK 4 is recommended:**  
*Lower RAM usage* (≈50 % less than D3DMetal 3.0) and *higher frame rates* on the same hardware, especially when combined with DXMT. The only downside is the extra step of installing the DMG and re‑signing the patched CrossOver bundle.

---

## 6. Forcing DirectX 11 (the “DX11 rule”)

Endfield will **default to Vulkan** or **DX12**, which both break under CrossOver. Force DX11:

```bash

# Using the launcher (GUI)

# In the Gryphline launcher → dropdown next to Start → "Launch with DirectX 11"

# Or via command line:

./scripts/launch-endfield.sh --gfxargs "-force-d3d11"
```bash

**Why it matters:**  
- The game’s own graphics settings are ignored for the renderer choice; the launcher flag forces the DX11 path, which uses D3DMetal/DXMT and avoids the DX12/Vulkan pitfalls.

---

## 7. Troubleshooting Common Graphics Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher or add `-force-d3d11`. |
| **Black screen on launch** | DXMT 0.80 NGX bug (DLSS) or missing `d3d11.dll` in the bottle. | Use **TAAU** or **FSR3** until you have a DXMT build with the NGX fix (see § 4). |
| **Vulkan black screen after changing FPS/V‑Sync** | MoltenVK swap‑chain recreation bug (≤ 1.4.2). | Upgrade to **MoltenVK 1.4.2** (bundled by `swap-into-crossover.sh`) or stay on DX11. |
| **White screen with High‑Resolution Mode** | RetinaMode forces 192 DPI rendering → white screen. | Disable **High Resolution Mode** in the bottle’s Advanced Settings. |
| **Game crashes with “missing or corrupt unityplayer.dll” (error 1114)** | Overwritten `d3d11.dll`/`d3d12.dll` with Apple’s D3DMetal copies. | Restore the **stock** `lib/wine/x86_64-windows/` DLLs from a clean CrossOver install; do **not** replace them with `apple_gptk` files. |
| **Performance stalls / freezes** | Memory pressure (swap > 6 GB) or Rosetta JIT overhead. | Close background apps, cap FPS (60 FPS), lower render scale, or switch to DXMT for lower RAM usage. |
| **Crash when changing graphics settings** | Swapchain recreation bug in MoltenVK (Vulkan) or DXMT. | Use **DXMT** (more stable) or **DX11**; avoid frequent FPS/V‑Sync changes. |
| **“Device Load: Hardware overloaded” warning** | Rosetta‑bound main thread + high GPU utilisation. | Cap FPS (60 FPS), lower texture/volumetric settings, or use DXMT to reduce GPU load. |

### 7.1 Debug Logging

- **CrossOver log** – `CX_LOG` environment variable or `--debugmsg` flag.  
  Example: `CX_LOG=1 ./scripts/launch-endfield.sh` → writes `~/endfield-debug/<ts>/cxlog.txt`.  
- **Wine debug** – `WINEDEBUG=+loaddll,+seh,+process` (or `+err+all` for heavy logs).  
- **Capture script** – `scripts/01-capture-failure.sh` wraps the above and produces a timestamped folder with logs.

---

## 8. Performance on 16 GB Macs (Measured)

> **Test machine:** Apple M4 Pro (12‑core), 16 GB unified memory, macOS 27.0, CrossOver 26.2, DXMT backend, `-force-d3d11`.

| Metric | Value |
|--------|-------|
| **Endfield.exe memory** | 8.9 GB (peak) |
| **GPU memory in use** | 5.4 GB |
| **GPU busy** | 56 % |
| **Free memory** | ~23 % (≈80 MB truly free) |
| **Swap used** | 6.8 GB of 8 GB (≈1.1 M swap‑outs) |
| **Compressor** | ~9.3 GB compressed, ~80 MB free |
| **Load average** | 13‑16 (8‑core) |
| **Game CPU** | 265‑352 % (single core maxed) |
| **MTLCompilerService** | 126‑218 % CPU (continuous) |
| **Typical FPS (Max settings)** | 45‑60 FPS (GPU‑bound) |
| **Stability** | Stable until teleporting into a large area → **memory‑pressure freeze** (see § 14). |

### 7.1 Memory‑Pressure Freeze (the “freeze” you see)

- **Trigger:** teleporting into a large area while free memory is near zero and swap > 6 GB.  
- **Symptoms:** picture freezes, sound continues, no recovery.  
- **Resolution:** force‑quit `Endfield.exe`, free memory (close apps), relaunch.  

**Tips to avoid it**

- Quit browsers, Discord, Creative Cloud, etc. before launching.  
- Keep **DXMT** enabled (lower RAM usage).  
- Set **FPS cap** to 60 FPS (`D3DM_MAX_FPS=60` or in‑game slider).  
- On 16 GB machines, **lower texture quality** first; it’s the biggest memory lever.

---

## 9. Step‑by‑Step Installation & Deployment

### 9.1 Prerequisites

| Requirement | Details |
|-----------|---------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (must match the Wine ABI of the patched build). |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | `brew.sh` (Apple Silicon). |
| **Disk space** | ~5 GB for the build tree; ~10 min build time on an M4. |
| **GPTK 4** (optional) | Download from Apple, mount the DMG, note its path. |

### 9.2 Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1) Install dependencies

./scripts/build-wine.sh deps          # installs bison, mingw-w64, meson, etc.

# 2) Build the patched Wine (64‑bit only)

./scripts/build-wine.sh all          # deps → fetch → apply → configure → build
```bash

*Notes:*  
- The build script forces an **x86_64** build (Rosetta 2) – this is required for the int3 hack.  
- No `win32on64` compiler is needed; the standard clang/LLVM from Homebrew works.

### 9.3 Deploy the Patched Wine into CrossOver

```bash

# 1) Copy the stock CrossOver app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2) Swap the three patched modules

./scripts/swap-into-crossover.sh
```text

The script:

- Copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into the bottle’s `lib/wine` directory.  
- Re‑signs the bundle (`codesign --force --sign -`) and removes quarantine attributes.  
- Verifies the bundle before the first launch.

### 9.4 Create the Game Bottle

```bash

# Create a new bottle named "Arknights Endfield"

./scripts/create-bottle.sh    # defaults to win64, D3DMetal + DLSS + MSync
```bash

If you experience leftover Wine processes after a crash, you can recreate the bottle with MSync disabled:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### 9.5 Install the Game

1. Open CrossOver → **Arknights Endfield** → **Install Application into Bottle**.  
2. Follow the in‑game login flow; the launcher will download the game assets.

### 9.6 Launch the Game

- **Preferred** – double‑click the generated **`Arknights Endfield.app`** (the alias created by the installer).  
- **Alternative** – run `./scripts/launch-endfield.sh` (handles wineserver cleanup, adds `-force-d3d11`, and optionally enables debug logging).  

```bash

# Example direct launch (bypass launcher)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## 10. Performance Tuning & Best‑Practice Settings

| Setting | Recommended Value | Rationale |
|---------|----------------|-----------|
| **Graphics backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Lowest RAM, best FPS, DLSS support. |
| **Launch flag** | `-force-d3d11` | Guarantees DX11 path; avoids Vulkan/DX12 failures. |
| **FPS cap** | **60 FPS** (or 120 FPS if you have headroom) | Reduces CPU load, keeps thermal headroom, prevents memory pressure. |
| **Render scale** | 70‑80 % (or 1080p) | Cuts GPU workload while keeping image quality. |
| **Texture quality** | **Medium** (or lower on 16 GB Macs) | Textures live in unified memory; lower quality reduces pressure. |
| **Volumetric Fog / Cloud** | **Off** or **Very Low** | Most expensive GPU effects; disable to save memory/bandwidth. |
| **MSync** | **Enabled** (`WINEMSYNC=1`) | Keeps file‑system cache coherent; required for DXMT. |
| **Background apps** | Close browsers, chat, heavy apps | Frees RAM and CPU cycles; the game is CPU‑bound. |
| **Thermal** | Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini). | MacBook Air is **off‑limits** – no active cooling → severe throttling. |

### 9.5 Example `cxbottle.conf` for a 16 GB Mac

```ini
CX_GRAPHICS_BACKEND=dxmt
CX_ACTIVE_GRAPHICS_BACKEND=dxmt
WINEMSYNC=1
DXMT_ENABLE_NVEXT=1          # DLSS via MetalFX (requires patched DXMT)
D3DM_MAX_FPS=60               # cap FPS to avoid memory pressure
```json

---

## 11. Graphics Backend Comparison (Quick Reference)

| Backend | API Path | Full Implementation? | Memory Use | Typical FPS (M4 Pro) | Recommended Use |
|---------|---------|----------------------|------------|----------------------|-----------------|
| **DXMT** | D3D11 → Metal | ✅ Full native D3D11 | 8‑12 GB | **≈120 FPS** (Max) | **Primary recommendation** for Endfield. |
| **D3DMetal** | D3D11 → Metal (Apple) | ✅ (shim) | 16‑20 GB | ~60 FPS | Good fallback; use GPTK 4 for better performance. |
| **DXVK** | D3D11 → Vulkan → MoltenVK | ✅ (full) | 12‑16 GB | 45‑60 FPS (depends on MoltenVK) | Experimental; only if you need Vulkan mods. |
| **wined3d** | D3D11 (stock Wine) | ✅ (built‑in) | 16‑20 GB | 30‑50 FPS (often lower) | Not recommended for Endfield. |
| **Vulkan (native)** | Vulkan → MoltenVK → Metal | ✅ (requires MoltenVK ≥ 1.4.2) | 10‑14 GB | 50‑70 FPS (if stable) | Experimental; only for testing. |

---

## 12. Performance on 16 GB Macs (Measured)

| Metric | Value (M4 Pro, 16 GB) |
|--------|----------------------|
| **Endfield.exe RAM** | 8.9 GB (peak) |
| **GPU VRAM** | 5.4 GB |
| **Swap used** | 6.8 GB (≈1.1 M swap‑outs) |
| **Free RAM** | ~23 % reported, ~80 MB truly free |
| **CPU (single core)** | 100 % sustained (Rosetta JIT) |
| **GPU utilisation** | 55‑65 % |
| **Typical FPS (Max)** | 45‑60 FPS |
| **Memory‑pressure freeze** | Occurs when free memory < 150 MB and swap > 6 GB (see § 14). |

**What to lower first on 16 GB Macs**

1. **Texture Quality** – drop to *Low* or *Medium*.  
2. **Volumetric Fog / Cloud** – set to *Off* / *Very Low*.  
3. **Resolution / Render Scale** – 1080p or 70‑80 % scale.  
4. **FPS cap** – 60 FPS (or lower).  

---

## 13. Common Issues & Fixes

| Issue | Cause | Fix |
|---------|---------|------|
| **White / blank screen after update** | Game switched to Vulkan/DX12. | Set launcher to **Launch with DirectX 11** or add `-force-d3d11`. |
| **Black screen on first launch** | DXMT 0.80 NGX bug (DLSS) or missing `d3d11.dll`. | Use **TAAU** or **FSR3**; upgrade to a DXMT build with the NGX fix. |
| **Game crashes with error 1114** (`unityplayer.dll` missing) | Overwritten `d3d11.dll`/`d3d12.dll` with Apple D3DMetal copies. | Restore the **stock** `lib/wine/x86_64-windows/` DLLs; do **not** replace them with `apple_gptk` files. |
| **Launcher crashes (QtWebEngine)** | Chromium compositor OOM under Wine. | Use the **direct wine path** (`wine --cx-app …`) or the **`Arknights Endfield.app`** alias that bypasses the GUI start button. |
| **Performance stutter / freeze** | Memory pressure or CPU bottleneck. | Close background apps, cap FPS, lower render scale, or switch to DXMT. |
| **“Device Load: Hardware overloaded”** | Rosetta‑bound main thread + high GPU usage. | Cap FPS, lower resolution/AA, or use DXMT (less GPU‑intensive). |
| **Vulkan mode black screen after FPS change** | Swap‑chain recreation bug in stock MoltenVK. | Upgrade to **MoltenVK 1.4.2** (bundled by `swap-into-crossover.sh`) or stay on DX11. |

---

## 13. Quick Reference Cheat‑Sheet

```bash

# 1. Build patched Wine (x86_64)

./scripts/build-wine.sh all

# 2) Deploy into CrossOver (scripted)

./scripts/swap-into-crossover.sh

# 3) Create bottle (DXMT backend, DLSS enabled)

./scripts/create-bottle.sh

# 4) Launch with DX11 (recommended)

./scripts/launch-endfield.sh          # auto‑adds -force-d3d11

# or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## 14. References & Further Reading

- **graphics-performance.md** – detailed performance numbers, thermal behaviour, and per‑chip targets.  
- **14-performance-on-16gb-macs.md** – deep dive into memory‑pressure behaviour on 16 GB Macs.  
- **troubleshooting.md** – comprehensive list of failure modes and fixes.  
- **06-graphics-and-gptk.md** – overview of GPTK4, D3DMetal, DXMT, and DXVK.  
- **05-swapping-into-crossover.md** – detailed steps for swapping modules and code‑signing.  

---

*End of documentation.*
