# Graphics & Performance (D3DMetal, DX11, GPTK4)

> **TL;DR** – For the best experience on Apple Silicon, run **Arknights: Endfield** in **DirectX 11** with the **DXMT** backend, enable **GPTK4** (Game Porting Toolkit 4) and use **TAAU** or **AMD FSR3** for upscaling. This configuration delivers ~120 FPS at max settings while keeping RAM usage around 8–12 GB.

---

## 1. Overview of Supported Backends

| Backend | CrossOver Flag | How it works | Full implementation? | Typical FPS (Max) | RAM usage | Mod compatibility | Recommended for Endfield |
|---------|----------------|--------------|----------------------|-------------------|-----------|-------------------|--------------------------|
| **D3DMetal** | `-force-metal` or GUI “D3DMetal” | DirectX 11/12 → Metal (Apple’s native graphics API) | ✅ (full Metal 3/4) | 60‑80 FPS (Medium) | ~16 GB | ✅ (EFMI, ReShade) | **Not recommended** – slower than DXMT, higher RAM |
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | `-force-d3d11` or GUI “DXMT” | DirectX 11 → Metal via **3Shain/dxmt** (thin D3D11‑to‑Metal translation) | ✅ (full D3D11) | **≈120 FPS** (Max) | **8‑12 GB** (≈50 % less than D3DMetal) | ✅ (EFMI, 3DMigoto) | **Recommended** |
| **DXVK** | `-force-d3d11` (DXVK) or GUI “DXVK” | DirectX 10/11 → Vulkan → MoltenVK (Vulkan‑on‑Metal) | ✅ (full Vulkan) | 45‑60 FPS (Medium) | 10‑14 GB | ✅ (EFMI) but shader compile stutter | **Experimental** – slower, higher RAM |
| **Vulkan (MoltenVK)** | `-force-vulkan` or GUI “Vulkan” | DirectX 11/12 → Vulkan → MoltenVK (Vulkan‑on‑Metal) | ✅ (full Vulkan) | 45‑60 FPS (Medium) | 10‑14 GB | ✅ (EFMI) but swap‑chain recreation bug (black screen) | **Experimental** – only with patched MoltenVK 1.4.2+ |
| **GPTK4** (Game Porting Toolkit 4) | **Not a backend** – upgrades **D3DMetal** to **Metal 4** (DX12 → Metal 4) and adds MetalFX frame‑generation | Apple’s closed‑source Game Porting Toolkit (requires macOS 27) | ✅ (full Metal 4) | 120 FPS+ (Max) | 8‑12 GB (same as DXMT) | ✅ (EFMI) | **Highly recommended** if you have macOS 27+ and can mount the Apple “Evaluation environment for Windows games” DMG |

> **Key take‑away:** DXMT + DirectX 11 is the fastest, most memory‑efficient path. GPTK4 gives the absolute best performance but requires macOS 27+ and the Apple DMG.

---

## 2. Selecting a Backend in CrossOver

### 2.1 GUI (recommended for most users)

1. Open **CrossOver** → select the **Arknights Endfield** bottle.  
2. Click **Advanced Settings → Graphics**.  
3. Choose **DXMT** (or **D3DMetal** if you prefer).  
4. Enable **DLSS‑powered‑by‑MetalFX** (`DXMT_ENABLE_NVEXT=1`) and **MSync** (`WINEMSYNC=1`).  
5. Click **Apply**.

> The GUI writes the setting to the bottle’s `cxbottle.conf` file under the `[EnvironmentVariables]` section.

### 2.2 Command‑line (scripted or for automation)

```bash

# Force DirectX 11 and DXMT backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Or set the flag directly in the bottle config:

echo 'CX_GRAPHICS_BACKEND=dxmt' >> "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

### 2.3 Config file (manual edit)

Edit the bottle’s `cxbottle.conf` and add/modify:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=dxmt          # or d3dmetal, dxvk, wined3d
DXMT_ENABLE_NVEXT=1               # enable MetalFX (DLSS/FSR3) support
WINEMSYNC=1                       # enable Mach‑semaphore sync
```yaml

> **Note:** Changing the backend after the game has started will not affect the already‑running process; you must restart the game (or the bottle) for the change to take effect.

---

## 3. Recommended Configuration for Endfield

| Setting | Value | Why |
|---------|-------|-----|
| **Renderer** | **DirectX 11** (`-force-d3d11` or GUI “Launch with DirectX 11”) | Endfield defaults to Vulkan/DX12; DX11 uses the mature D3DMetal/DXMT path that works reliably under CrossOver. |
| **Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Full D3D11 implementation, low overhead, best FPS and RAM efficiency. |
| **GPTK4** | **Install** (mount Apple “Evaluation environment for Windows games” DMG, then run `./scripts/swap-into-crossover.sh` or use the FineWine Patcher app) | GPTK4 upgrades D3DMetal to Metal 4, adds MetalFX frame‑generation and reduces RAM usage. |
| **Upscaling** | **TAAU** or **AMD FSR3** (never NVIDIA DLSS) | DLSS causes a black screen under DXMT; TAAU/FSR3 are safe and give good visual quality. |
| **Resolution / Render Scale** | 1080p full‑screen or 70‑80 % render scale | Reduces GPU memory pressure; the CPU remains the bottleneck. |
| **Texture Quality** | **Medium** (or Low on 16 GB machines) | Textures live in unified memory; lower quality reduces RAM pressure. |
| **Shadow / Scene Detail** | **Low** | These settings add draw calls that stress the Rosetta‑translated main thread. |
| **MSync** | **Enabled** (default in the DXMT bottle) | Keeps the game’s frame‑timing stable under Rosetta. |
| **High Resolution Mode** | **Off** | Causes a white screen (see troubleshooting). |

> **Performance tip:** On a 16 GB Mac, start with **Very Low** graphics quality, then raise **Texture Quality** to **Medium** once the game is stable. This balances RAM usage and visual fidelity.

---

## 4. Enabling GPTK4 (Game Porting Toolkit 4)

GPTK4 is **not bundled** with CrossOver; you must provide the Apple “Evaluation environment for Windows games” DMG yourself.

### 4.1 Manual steps

1. **Download** the DMG from Apple’s developer site:  
   <https://developer.apple.com/games/game-porting-toolkit/> → “Evaluation environment for Windows games 4.x”.  
2. **Mount** the DMG (it appears under `/Volumes/…`).  
3. **Run the patcher** (or the swap script) with the DMG path:

   ```bash
   GPTK_DIR="/Volumes/<DMG‑name>/redist/lib/external" \
   ./scripts/swap-into-crossover.sh
```bash

   The script will:
  - Replace the bundled `D3DMetal.framework` with the GPTK4 version.
  - Re‑sign the patched CrossOver bundle.
  - Verify the new bundle.

4. **Launch** the game again. You should see `D3DMetal 4.0b2` (or newer) in the log and benefit from the performance gains.

### 4.2 Using the FineWine Patcher app (GUI)

The **FineWine Patcher.app** can do the same thing with a few clicks:

1. Open **FineWine Patcher.app**.  
2. Drag your CrossOver.app into the “Drop here” area.  
3. Enable **“Integrate D3DMetal (GPTK)”** and point to the mounted DMG.  
4. Click **Patch** – the app will rebuild the bundle, re‑sign it, and verify it.

> **Caution:** GPTK4 only works on **macOS 27 (Sequoia) or newer**. On macOS 26 you must stay on the bundled **D3DMetal 3.0**.

---

## 5. Performance & Resource Considerations

### 5.1 CPU & Memory Bottlenecks

- **CPU:** Rosetta 2 translates every x86_64 instruction block at runtime; the Unity IL2CPP render thread is single‑threaded and runs at ~100 % on one core.  
- **Memory:** Unified memory means the game’s 5‑6 GB GPU allocation competes directly with the OS and other apps. DXMT reduces this pressure by ~50 % compared to D3DMetal.  
- **Thermal:** Expect ~90 °C on an actively cooled M4 Pro; MacBook Air is **off‑limits** (no active cooling).

### 5.2 Real‑world numbers (M4 Pro, 24 GB, macOS 27, CrossOver 26.3)

| Backend | Max FPS (Max settings) | Avg FPS (Medium) | RAM (GB) | Notes |
|---------|------------------------|------------------|----------|-------|
| **DXMT + GPTK4** | **≈120 FPS** | 80‑100 FPS | 8‑12 | Best overall; requires GPTK4. |
| **D3DMetal** | ~60 FPS | 45‑70 FPS | 14‑16 | Slower, higher RAM; works without GPTK4. |
| **DXVK (Vulkan)** | 45‑55 FPS | 30‑50 FPS | 10‑14 | Experimental; needs patched MoltenVK 1.4.2+. |
| **Vulkan (stock MoltenVK)** | 40‑50 FPS | 30‑45 FPS | 12‑16 | Black screen after FPS/V‑Sync changes; not recommended. |

> **Memory‑pressure freeze** (common on 16 GB machines) occurs when the game’s RAM usage exceeds ~6 GB of free unified memory. Quit heavy background apps before launching.

---

## 6. Common Issues & Fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12; DX12 fails (`vkd3d` cannot compile DXIL) | **Force DirectX 11** (`-force-d3d11` or GUI “Launch with DirectX 11”). |
| **Black screen after changing FPS or V‑Sync (Vulkan)** | Swap‑chain recreation bug in stock MoltenVK 1.2.10 | **Upgrade to MoltenVK 1.4.2+** (patched version in `patches/moltenvk`) or stay in DXMT. |
| **Stretched / odd polygons in Vulkan** | Stale pipeline cache after module change | Delete `…/vulkan_pso_cache.bin` and let the game rebuild it. |
| **Pipeline compile errors (`sampler` out of bounds)** | More than 16 combined image samplers (Metal limit) | Reduce texture samplers or use a newer MoltenVK build; this is an upstream MoltenVK limitation. |
| **High RAM usage / stutter on 16 GB Mac** | Background apps + limited free memory | Close browsers, Discord, Creative Cloud; set **Texture Quality** to **Medium/Low**; use **DXMT** backend. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (swap > 6 GB, free memory ≈ 0) | Force‑quit, free memory, relaunch. |
| **High‑Resolution Mode (Retina scaling) shows white screen** | CrossOver renders at “looks like” resolution; High‑Res Mode quadruples pixel count | **Leave High‑Resolution Mode off** (see issue #2). |
| **Vulkan mode crashes after teleporting to Snowy Forest** | GPU hang that kills WindowServer (macOS kills the process) | Use **DXMT** backend or **D3DMetal** with GPTK4; avoid Vulkan on this area. |
| **MoltenVK pipeline cache corruption** | Cache built with previous module version | Delete `…/vulkan_pso_cache.bin` and let the game rebuild. |

---

## 7. Troubleshooting Tips

- **Capture logs** with `CX_LOG=1` (full CrossOver log) or `DEBUG=1` (Wine errors only). Use `scripts/01-capture-failure.sh` for a ready‑made capture loop.  
- **Check the backend** in the log line: `set_graphics_backend using d3dmetal as the graphics backend`. If you see `wined3d`, the backend is not applied.  
- **Verify GPTK4 installation** by looking for `D3DMetal 4.0b2` in the log; if missing, re‑run the swap script or reinstall the DMG.  
- **If the game launches but is very slow**, enable **MSync** (`WINEMSYNC=1`) and ensure **no heavy background apps** are running.  
- **If you see “Failed to load d3d11.dll”** (error 80004005), the `cxcompatdb.so` rpath is missing – re‑run `swap-into-crossover.sh` (it adds `@loader_path/../../../lib64` to `ntdll.so`).  

---

## 8. Quick Reference Cheat‑Sheet

```bash

# 1️⃣ Build the patched Wine (once)

./scripts/build-wine.sh all

# 2️⃣ Deploy into a copy of CrossOver (scripted)

./scripts/swap-into-crossover.sh

# 3️⃣ Create the bottle (DXMT + GPTK4 recommended)

./scripts/create-bottle.sh

# 4️⃣ Launch with DirectX 11 and DXMT

./scripts/launch-endfield.sh   # automatically adds -force-d3d11

# 5️⃣ Enable GPTK4 (if you have the DMG)

GPTK_DIR="/Volumes/<DMG>/redist/lib/external" \
./scripts/swap-into-crossover.sh

# 6️⃣ Debug logging (full CrossOver log)

CX_LOG=1 ./scripts/launch-endfield.sh
```text

---

## 9. See Also

- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets per chip, thermal behavior, and memory‑pressure analysis.  
- **[troubleshooting.md](troubleshooting.md)** – step‑by‑step fixes for common failures.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured numbers and settings for 16 GB machines.  
- **[technical.md](technical.md)** – deep dive into the Rosetta 2 fixes, dw‑proton patches, and module‑swap architecture.  

---

*Document version: 2026‑09‑23 – last updated to reflect GPTK4 4.0b2 and DXMT v0.80.*
