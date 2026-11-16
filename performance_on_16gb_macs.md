# Performance on 16 GB macOS (Apple Silicon)

> **TL;DR** – Arknights: Endfield runs on a 16 GB Apple Silicon Mac, but memory is the bottleneck, not the GPU.  
> • Quit heavy background apps (browsers, chat, Creative Cloud).  
> • Use **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + **TAAU** or **AMD FSR3** (DLSS broken on stock DXMT).  
> • Cap the frame‑rate at 60 FPS, lower render scale to 70‑80 %, and keep texture quality at **Medium**.  
> • Expect ~45‑60 FPS at 1080p with “Very Low” graphics; memory‑pressure freezes appear when swap climbs > 6 GB and free memory falls below ~20 %.  

---

## TL;DR

- **Memory is the limit** – the game’s 5‑6 GB GPU allocation competes with the OS and other apps.  
- **Quit heavy background apps** (Chrome, Discord, Creative Cloud, AI assistants).  
- **Use DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + **TAAU** or **AMD FSR3** (DLSS broken on stock DXMT).  
- **Cap FPS at 60**, lower render scale to 70‑80 %, set texture quality to **Medium**.  
- **Expect 45‑60 FPS** at 1080p with “Very Low” graphics; memory‑pressure freezes appear when swap > 6 GB and free memory < 20 %.  

---

## Hardware Specs (reference machine)

| Component | Value |
|-----------|-------|
| **CPU** | Apple M4 (10‑core: 8 P + 4 E) |
| **GPU** | Apple M4 (10‑core) |
| **Unified Memory** | 16 GB |
| **macOS** | 27.0 |
| **CrossOver** | 26.2 (Wine 11.0) |
| **Game version** | 1.5.3 |
| **Display** | 1800 × 1169 (More Space) – fullscreen |
| **Graphics backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaler** | TAAU (stock DXMT) – DLSS not available on stock DXMT 0.80 |

> **Note:** The same hardware with 24 GB RAM (M4 Pro) reaches ~120 FPS on Max settings, confirming that the 16 GB limit is memory‑bound, not GPU‑bound.

---

## Performance Metrics (single‑session, 1080p, “Very Low” graphics)

| Metric | Value |
|--------|-------|
| **Endfield.exe memory** | 7.7 GB → 11 GB as areas load |
| **GPU memory in use** | 5.3 GB → 6.2 GB |
| **GPU busy (AGX “Device Utilization %”)** | 54 % → 66 % |
| **Swap used** | 2.4 GB → 4.9 GB |
| **Free memory (memory_pressure)** | 70 % → 20‑30 % |
| **Busy game threads (`ps -M`)** | 1 core ≈ 100 % (main/render thread) |
| **CPU load** | 265‑352 % (single core maxed) |
| **`MTLCompilerService`** | 126‑218 % CPU, continuous |
| **Temperature** | ~90 °C (normal for sustained load) |
| **Typical FPS** | 45‑60 FPS (capped at 60 FPS) |

*All numbers are from a single 2026‑09‑23 run on a 16 GB M4 MacBook Pro (10‑core CPU, macOS 27.0, CrossOver 26.2).*

---

## Bottleneck Analysis

| Layer | Typical cause | Impact on 16 GB Mac |
|-------|---------------|---------------------|
| **Rosetta 2 JIT overhead** | Every x86_64 instruction block is translated to ARM64 at runtime; VMProtect’s tpshell creates thousands of unique blocks. | CPU becomes the dominant bottleneck; single‑core maxes out at ~100 % sustained. |
| **Unity IL2CPP render thread** | Main/render thread is single‑threaded and extremely hot. | CPU contention limits FPS even when GPU is idle. |
| **Unified memory pressure** | 5‑6 GB GPU allocation shares the same physical RAM pool as OS, browsers, chat, etc. | When free memory drops below ~20 % the OS starts compressing/paging, causing **memory‑pressure freeze** (visual freeze while sound continues). |
| **GPU utilisation** | 54‑66 % busy, 5‑6 GB VRAM used. | GPU has headroom; the bottleneck is memory, not GPU power. |
| **Swap pressure** | Swap climbs > 6 GB → free memory < 20 % → freeze. | Force‑quit and free memory to recover; avoid heavy background apps. |
| **Rosetta 2 translation** | Each unique instruction block is JIT‑compiled; tpshell’s NOP‑heavy code inflates the count. | The Rosetta fix (skip `0F 1F` NOPs) eliminates the infinite SEH loop and reduces JIT churn. |

### The “memory‑pressure freeze”

- **Symptom:** picture freezes while sound continues; game thread stays at ~100 % CPU; GPU memory drops to ~0.4 GB; no GPU hang in logs.  
- **Root cause:** swap climbs past 6 GB, free memory drops near zero, OS continuously compresses/decompresses pages.  
- **Recovery:** force‑quit `Endfield.exe`, free memory (close browsers, quit Discord, etc.), then relaunch. Progress is saved server‑side.

---

## Practical Tips to Improve Performance

| Action | Why it helps | How to apply |
|--------|--------------|--------------|
| **Close background apps** | Frees unified memory and reduces CPU contention. | Quit Chrome, Discord, Creative Cloud, AI assistants before launching. |
| **Cap FPS at 60** | Prevents the Unity main thread from running at 100 % and reduces memory churn. | In‑game → Settings → **FPS Cap → 60** (or export `D3DM_MAX_FPS=60`). |
| **Lower render scale** | Reduces GPU draw calls and texture memory pressure. | In‑game → Settings → **Render Scale → 70‑80 %** (or use `GFXARGS="-scale 0.75"`). |
| **Set texture quality to Medium** | Textures are the biggest memory consumer; Medium gives a good balance. | In‑game → Settings → **Texture Quality → Medium**. |
| **Enable TAAU or AMD FSR3** | Avoids the DLSS bug on stock DXMT 0.80; provides decent image quality with lower memory cost than native AA. | In‑game → Settings → **Upscaler → TAAU** (or **FSR3**). |
| **Disable MSync** (`WINEMSYNC=0`) | MSync adds extra lock contention and can increase memory pressure. | Set in bottle config: `"WINEMSYNC" = "0"` (or `MSYNC=0` when launching). |
| **Use DXMT backend** | DXMT uses roughly half the RAM of D3DMetal and avoids the D3DMetal shim. | In bottle → **Advanced Settings → Graphics → DXMT** (or set `CX_GRAPHICS_BACKEND=dxmt`). |
| **Avoid “High Resolution Mode”** | The Retina‑mode upscaling quadruples pixel count and can cause white‑screen crashes. | In bottle → **Advanced Settings → High Resolution Mode → Off**. |
| **Set `METAL_HUD=1`** (optional) | Shows real‑time GPU utilisation and memory pressure, helping you spot stalls. | `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh` (or toggle in the Patcher app). |

---

## Troubleshooting Guide

### 1. Capture a debug log

```bash

# Full log (includes all channels)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+seh,+module,+loaddll,+threadname" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1
```bash

- **Lightweight** (only errors):  
  `"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1`

### 2. Check memory pressure

```bash

# Swap usage

sysctl vm.swapusage

# System‑wide free memory %

memory_pressure | tail -1

# Top memory consumers (top or htop)

top -l 1 -o mem -n 10
```bash

- **Swap > 6 GB** + **free memory < 20 %** → memory‑pressure freeze likely.  
- **Swap < 2 GB** + **free memory > 50 %** → healthy.

### 3. Verify the graphics backend

```bash

# Inside the bottle (via winecfg or cxbottle.conf)

grep "CX_GRAPHICS_BACKEND" "$BOTTLE/cxbottle.conf"
```bash

- Expected: `CX_GRAPHICS_BACKEND = "dxmt"` (or `d3dmetal` if you prefer D3DMetal).  
- If you see `d3dmetal` but still experience stutter, try switching to `dxmt`.

### 4. Common error messages & fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White/blank screen after a game update** | Game switched to DirectX 12; DX12 not supported under CrossOver 26.3. | Launch with `-force-d3d11` (launcher dropdown “Launch with DirectX 11”) or use Vulkan. |
| **`err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`** | ACE‑CORE driver bugcheck (kernel‑address check). | Ensure `lsass.exe` is running (patcher installs a stub) and that the `0x65636157` bugcheck is fixed (see §14‑ACE‑core‑regression.md). |
| **`err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0`** | Harmless “Tace” bugcheck; ACE services stop but game continues. | No action needed; gameplay proceeds. |
| **Black screen after clicking “Start”** | Launcher’s Chromium renderer crashes (QtWebEngine). | Use the direct `wine` launch command (see §5 of the installation guide) instead of the GUI “Start” button. |
| **`0xe0000008` crash in `Games.exe`** | Chromium compositor OOM (shared‑memory allocation failure). | Not fixable via Wine; keep the launcher running via the direct `wine` path; ensure the system has enough GPU memory (avoid heavy background GPU apps). |

### 5. Common “black margin” issue (CrossOver ARM)

- The black margin around the Gryphline launcher is fixed by **patches/x64/stage1-macos/0009** and **0010** (int3‑stub and gate).  
- On ARM the same fix is applied at runtime via `patches/ARM/winemac-shim/fwalpha.m`.  
- Ensure you are running **CrossOver Preview ARM** (build 20261111, Wine 11.21) and that the patched `winemac.so` is loaded (check `CX_LOG` for `set_graphics_backend using d3dmetal`).

---

## References & Further Reading

- **[10‑milestone-1-results.md]** – Real failure signature captured on stock CrossOver (protector loop).  
- **[12‑stage1-protector-fault.md]** – Detailed analysis of the `0x6CD268` execute‑fault and Rosetta NOP fix.  
- **[14‑ACE‑core‑regression.md]** – The `0x65636157` bugcheck and the `lsass.exe` stub that resolves it.  
- **[14‑performance-on-16gb-macs.md]** – Full measured numbers for a 16 GB M4 Mac (the source of this page).  
- **[19‑arm-wine-11.21.md]** – ARM64 Wine 11.21 notes, module matching, and the world‑load crash fix.  
- **[22‑performance.md]** – Benchmarks for FEX, Rosetta, Wine ARM64, and Wine + FEX.  

---

*Document generated 2026‑09‑23. For the latest performance numbers, see the latest run of `scripts/bench-finewine-runtime.sh`.*
