# Performance on 16 GB macOS (Endfield_FineWine)

> **TL;DR** – Endfield runs on a 16 GB Mac, but memory is the bottleneck, not the GPU.  
> Quit heavy background apps, use DirectX 11 with the DXMT backend, keep graphics settings low‑medium, and monitor memory pressure.  
> Expect ~45‑60 FPS on Low/Medium settings; the game can freeze with a “memory‑pressure” stall if swap climbs past ~6 GB.

---

## TL;DR

- **16 GB Macs can run Endfield**, but memory (RAM + swap) limits performance.  
- **CPU is the main bottleneck** – Rosetta 2 JIT and the Unity IL2CPP render thread peg at ~100 % of a core.  
- **GPU is under‑utilised** (≈55‑65 % busy) – focus on CPU‑friendly settings.  
- **Recommended settings**: DirectX 11, DXMT backend, Low/Medium graphics, 1080p or 70‑80 % render scale, Medium texture quality, disable shadows/volumetrics, enable MSync.  
- **Monitor memory pressure** (`memory_pressure`, `vm.swapusage`). If swap > 6 GB or free memory < 200 MB, you’ll hit the “freeze” described below.  
- **MacBook Air is not recommended** – no active cooling, severe thermal throttling. Use an actively‑cooled Mac (MacBook Pro, Mac Studio, Mac mini).  

---

## Hardware Specs & Real‑World Performance

> **Tested on:** Apple **M4 Pro** (12‑core: 8 P + 4 E), **24 GB** unified memory, macOS 27.0, CrossOver 26.2/26.3.  
> Also tested on M3 / macOS 26.5.

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB +)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | **~60 FPS** |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | **~45‑60 FPS** |
| **MacBook Air (any chip)** | ❌ **Not recommended** – see warning below | — |

> **⚠️ Important:** DXMT (DirectX 11 → Metal) is independent of GPTK4. GPTK4 upgrades the separate D3DMetal backend; it does **not** affect DXMT FPS or shader translation.

### Thermal & CPU Behaviour

- **CPU Utilization:** Rosetta 2 JIT translation + Unity IL2CPP render thread run at **≈100 %** of a single core.  
- **Temperatures:** Expect the chip to reach **≈90 °C** under sustained play on actively‑cooled machines (Apple Silicon is designed for 100‑105 °C before throttling).  
- **Swap Pressure:** Performance is dictated by **CPU single‑core strength** and **RAM bandwidth**. Even an M4 Pro experiences significant swap pressure under sustained play.  

> **⚠️ MacBook Air – OFF LIMITS**  
> MacBook Airs lack active cooling. Sustained CPU translation under Rosetta generates intense heat, causing severe throttling, stuttering, and freezes very quickly. An actively‑cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** – every x86_64 block is translated at runtime, inflating the number of unique blocks VMProtect emits.  
2. **Unity IL2CPP single‑threaded render dispatch** – the main thread is extremely hot.  
3. **Unified memory pressure** – 5‑6 GB of GPU VRAM competes directly with OS and game RAM.  

---

## Tips to Improve Performance

- **Close heavy background apps** (browsers, Discord, Creative Cloud, AI assistants) before launching.  
- **Use `-force-d3d11`** (or select “Launch with DirectX 11” in the Gryphline launcher) – DX11 uses the mature D3DMetal/DXMT path and avoids the problematic Vulkan/DX12 paths.  
- **Set in‑game resolution to 1080p** or use the **70‑80 % render‑scale** slider to reduce draw‑calls and memory pressure.  
- **Enable MSync** in the CrossOver bottle settings (default for the “Arknights Endfield” bottle).  
- **Lower texture quality first** if you see stutters or freezes; texture memory is the primary RAM consumer.  
- **Turn off High Resolution Mode** (white screen, issue #2).  
- **Use TAAU or AMD FSR3** for upscaling on stock DXMT; DLSS works only with the patched DXMT build that includes the NGX resource‑parameter fix.  
- **Keep the game’s working directory** consistent – launching via the Gryphline launcher (direct `wine --cx-app`) avoids the QtWebEngine crash that occurs when started from the CrossOver GUI’s “Start” button.  

---

## ⚠️ MacBook Air – OFF LIMITS

- **No active cooling fans** → CPU temperature climbs rapidly.  
- **Thermal throttling** leads to severe stutter, freezes, and possible system‑wide unresponsiveness.  
- **Not recommended** for any sustained Endfield session.  

---

## Settings that Work on 16 GB Macs

| Setting | Recommended Value | Reason |
|---------|----------------|----------|
| **Graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Thinner translation layer, lower RAM usage, supports DLSS via MetalFX (with NGX fix). |
| **Launch flag** | `-force-d3d11` | Forces DirectX 11 rendering; avoids DX12/Vulkan failures. |
| **Resolution** | 1080p (or 70‑80 % render scale) | Reduces GPU draw‑calls while keeping visual fidelity. |
| **Texture quality** | **Medium** | Balances memory usage vs. visual fidelity; low can cause texture pop‑in. |
| **Shadow quality** | **Very Low** | Shadows add many draw‑calls; the main thread is already the bottleneck. |
| **Volumetric fog / clouds** | **Very Low** or **off** | Reduces memory pressure and GPU work. |
| **Anisotropic filtering** | **×4** | Minimal impact on FPS, improves texture clarity at distance. |
| **Ambient Occlusion** | **Very Low** | Saves GPU cycles; visual impact is modest. |
| **MSync** | **Enabled** (default) | Prevents memory‑pressure stalls; disables only if you see the freeze. |
| **DLSS** | **TAAU** or **AMD FSR3** (stock DXMT) | DLSS requires the NGX fix in DXMT 0.80+; otherwise use FSR3. |
| **GPTK4** | **Optional** – install if you have macOS 27+ and want the D3DMetal 4 upgrade; not required for DXMT. |

> **Note:** The in‑game “Device Load: Hardware overloaded” warning can be ignored; it reflects the spoofed NVIDIA adapter and Rosetta‑bound main thread.

---

## Vulkan renderer (experimental)

- **MoltenVK 1.4.2+** fixes the black‑screen after FPS/V‑Sync changes.  
- **Patched MoltenVK** (`patches/moltenvk`) addresses three known issues (swap‑chain recreation, TAAU/FSR3 artifacts, Snowy Forest GPU hang).  
- **Pipeline cache** (`…/vulkan_pso_cache.bin`) must be deleted after any module change (e.g., DXMT → DXVK) to avoid wrong shader/descriptor data.  

**Launch command (experimental):**  

```bash
GFXARGS="-force-vulkan" scripts/launch-endfield.sh
```bash

**Recommended Vulkan settings (stock MoltenVK 1.4.2):**

- Graphics Quality: **Custom**  
- Resolution: **1800×1169** (fullscreen)  
- FPS: **60**, V‑Sync **off**  
- Global/Teammate Skill Effects: **Low**  
- Shadow Quality: **Very Low**  
- Texture Quality: **High**  
- Volumetric Fog: **off**, Volumetric Cloud: **Very Low**  
- Anisotropic: **×1**  
- Ambient Occlusion: **Very Low**  
- Scene / Ambient Details & Vegetation Density: **Low**  
- Chromatic Aberration: **off**  
- Screen Space Reflections: **off**  
- Image Enhancement: **AMD FSR3 → Native AA**, Sharpening **0**  
- Frame Generation: **off**  
- Contact Shadows: **on**  

---

## Checking your own machine

Run the following commands to see memory usage, swap, and biggest consumers:

```bash

# Swap usage (GB)

sysctl vm.swapusage

# System‑wide free memory percentage

memory_pressure | tail -1

# Top memory consumers (top -l 1 -o mem -n 10)

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation (requires ioreg)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

**Sample output for a healthy 16 GB run:**

```text
vm.swapusage: 2.4 GB of 8 GB (0.3 GB in use)
memory_pressure: 70% at launch → 20–30% in play
Device Utilization %: 54–66
In use system memory: 5.3 → 6.2 GB
```text

If swap climbs past **6 GB** or free memory drops below **200 MB**, you’ll see the memory‑pressure freeze described next.

---

## The memory‑pressure freeze

During a large‑area teleport (e.g., Snowy Forest) the game can **freeze** while the picture stays static but **sound continues**. What’s happening:

- One Unity thread (the main/render thread) runs at **≈99‑100 %** CPU, mostly in the kernel, with high context‑switch and Mach‑call counts.  
- **GPU memory collapses** from ~5.4 GB to **0.4 GB**, GPU becomes idle, but the stall persists.  
- Disk paging calms to a few MB/s; the freeze does not recover until you **force‑quit** the process and relaunch.

**Early warning:** watch swap usage. If `vm.swapusage` exceeds **6 GB** while free memory is near zero, you’re approaching the freeze.

---

## Vulkan renderer (experimental)

- **MoltenVK 1.4.2** (or the patched version from `patches/moltenvk`) resolves the black‑screen after FPS/V‑Sync changes.  
- **Pipeline cache** (`vulkan_pso_cache.bin`) must be deleted manually after any module change (e.g., DXMT → DXVK) to avoid odd geometry.  
- **Performance:** on a 16 GB M4, Vulkan uses ~50 % less GPU memory than DX11 and can feel smoother, but shader compilation adds ~10 min on first launch.  

**Launch command (experimental):**

```bash
GFXARGS="-force-vulkan" scripts/launch-endfield.sh
```bash

---

## General troubleshooting tips

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **CrossOver.app is damaged and can’t be opened** | Bundle signature broken after module swap | Re‑run `./scripts/swap-into-crossover.sh` (re‑seals the bundle) or run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE “driver error 13” returns** | Patched `ntoskrnl.exe` or `ntdll.so` not loading | Verify you launched the **patched** CrossOver app, not the stock one; check `cxbottle.conf` backend. |
| **Gryphline launcher crashes immediately** | QtWebEngine renderer (`QtWebEngineProcess.exe`) dies under Wine | Use the **direct wine path** (`scripts/launch-endfield.sh` or double‑click `Arknights Endfield.app`) – the launcher stays up. |
| **Game stops after a late‑2026 update** | New `ACE-CORE*.sys` driver aborts during `DriverEntry` | Apply the `ace-core/0001–0014` patches (downstream fork) – they add the missing `DriverInit` return‑address fix. |
| **`KeBugCheckEx 65636154` (Tace) with services STOPPED** | Background watchdog thread waiting for a missed event (process/thread creation notify) | Harmless for gameplay; the user‑mode ACE process stays connected. |
| **Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636157`** | Same as above – the kernel component is not actually running, but the game is fine. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (see § “The memory‑pressure freeze”) | Force‑quit, free memory, relaunch. |
| **Launcher opens inconsistently, then crashes** | Rosetta/ACE timing interacting with MSync, especially with D3DMetal | Disable MSync for the bottle (`MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh`) and retry. |
| **High Resolution Mode** (white screen) | Leaves it **off** – it would quadruple pixel count and cause a white screen. |
| **Game crashes after a game update** | Log ends with `err:ntoskrnl:KeBugCheckEx 65636157` | The new `ACE-CORE*.sys` driver replaced `ACE-BASE.sys`; apply the `ace-core/0001–0014` patches (downstream fork). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without proper working directory | Restore CrossOver’s default `d3d11/d3d12/dxgi.dll`; launch via the Gryphline launcher. |
| **High Resolution Mode** (white screen) | **Leave it off** – it breaks rendering and is known to cause a white screen (issue #2). |
| **Vulkan mode: black screen after FPS/V‑Sync change** | Swapchain recreation bug in stock MoltenVK 1.2.10 | Upgrade to **MoltenVK 1.4.2** (or the patched version) – `swap-into-crossover.sh` does this by default. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons** | Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) | Delete the cache file and let the game rebuild it: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| **Vulkan mode: pipelines fail to compile (`sampler` out of bounds)** | MoltenVK’s 16‑slot limit for combined image samplers; shader uses >16 samplers | Reduce material permutations or use DirectX 11 (not affected). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure from swapping graphics DLLs or launching directly without proper cwd | Use the launcher (`Arknights Endfield.app`) or launch with `-force-d3d11` and ensure the working directory is correct. |
| **High Resolution Mode** (white screen) | **Turn it off** – it would quadruple the pixel count and break rendering. |
| **Vulkan mode: teleport to Snowy Forest → GPU hang → WindowServer kill** | Patched MoltenVK (from `patches/moltenvk`) fixes the GPU hang; otherwise play in DirectX 11. |
| **Vulkan mode: bushes/grass stretched after MoltenVK update** | Stale pipeline cache – delete `vulkan_pso_cache.bin` and restart. |
| **Vulkan mode: pipelines fail to compile (`sampler` out of bounds)** | MoltenVK’s 16‑slot limit for combined image samplers; shader uses >16 samplers | Reduce visible material permutations or use DirectX 11 (not affected). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure from swapping graphics DLLs or launching directly without proper cwd | Restore CrossOver’s default DLLs; launch via the Gryphline launcher. |
| **High Resolution Mode** (white screen) | **Turn it off** – it would quadruple the pixel count and cause a white screen (issue #2). |
| **Vulkan mode: black screen after FPS/V‑Sync change** | Swapchain recreation bug in stock MoltenVK 1.2.10 | Upgrade to **MoltenVK 1.4.2** (default in `swap-into-crossover.sh`) or use DirectX 11. |
| **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest** | GPU hang that kills WindowServer (macOS logs you out) | Use patched MoltenVK or play in DirectX 11. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons after MoltenVK update** | Stale pipeline cache (`vulkan_pso_cache.bin`) | Delete the cache file and restart. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure from swapping graphics DLLs or launching directly without proper cwd | Restore default CrossOver DLLs; launch via the Gryphline launcher. |
| **High Resolution Mode** (white screen) | **Turn it off** – it would quadruple the pixel count and cause a white screen (issue #2). |
| **Vulkan mode: black screen after FPS/V‑Sync change** | Swapchain recreation bug in stock MoltenVK 1.2.10 | Upgrade to **MoltenVK 1.4.2** (default in `swap-into-crossover.sh`) or use DirectX 11. |
| **Vulkan mode: a few pipelines fail to compile (`sampler` out of bounds)** | MoltenVK binds push‑descriptor sets individually; Metal argument buffers are disabled for them, exceeding the 16‑slot limit | Reduce visible material permutations; visible objects missing/black indicate this. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure from swapping graphics DLLs or launching directly without proper working directory | Restore CrossOver’s default DLLs; launch via the Gryphline launcher. |
| **High Resolution Mode** (white screen) | **Turn it off** – it would quadruple the pixel count and cause a white screen (issue #2). |
| **Vulkan mode: black screen after FPS/V‑Sync change** | Stock MoltenVK 1.2.10 swapchain bug | Use **MoltenVK 1.4.2** (default) or play in DirectX 11. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons after MoltenVK update** | Stale pipeline cache (`vulkan_pso_cache.bin`) | Delete the cache file and let the game rebuild it. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLL‑init failure from swapping graphics DLLs or launching directly without proper working directory | Restore default CrossOver DLLs; launch via the Gryphline launcher. |
| **High Resolution Mode** (white screen) | **Turn it off** – it would quadruple the pixel count and cause a white screen (issue #2). |
| **Vulkan mode: black screen on later launches** | Registry data (`HKCU\\Software\\Gryphline\\Endfield` and `sdk_data`) may be stale after an update | Delete the registry keys (via CrossOver → *Run Command* → `regedit`) and log in again. |
| **Game stopped launching after a late‑2026 update** | New `ACE-CORE*.sys` driver aborts during `DriverEntry` (not a missing‑export) | Apply the `ace-core/0001–0014` patches (downstream fork) – they add the missing `DriverInit` return‑address fix. |
| **Game runs, log shows `err:ntoskrnl:KeBugCheckEx 65636154` and services STOPPED, exit 1067** | Harmless for gameplay – kernel component not running, user‑mode ACE stays connected | No action needed; just be aware of the log. |
| **Game runs, log shows `err:ntoskrnl:KeBugCheckEx 65636154` and ACE services STOPPED, exit 1067** | Same as above – kernel component is stopped but user‑mode ACE is fine | No impact on gameplay. |
| **Launcher opens inconsistently, then crashes, leaving `winedevice`/`.exe` processes** | Rosetta/ACE timing path with MSync, especially with D3DMetal | Force‑quit leftover Wine processes, then recreate the bottle with MSync disabled: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **Start programs from CrossOver window, not per‑program stubs** | Stub executables have broken signatures (`codesign` reports “code has no resources but signature indicates they must be present”) | Use the double‑clickable `Arknights Endfield.app` created by the installer or `scripts/launch-endfield.sh`. |
| **GRYPHLINK not listed in bottle** | Launcher shortcuts not registered with CrossOver menus | Re‑register with `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` then reopen the bottle page. |
| **Two copies of the game running** | Competing for files → “The process cannot access the file…” in `Player.log` | Quit both instances and start a single instance. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see § “The memory‑pressure freeze”) | Force‑quit, free memory, relaunch. |
| **Something else?** | Capture a failure log with `scripts/01-capture-failure.sh` and open an issue. | Use the capture script for detailed logs. |

---

## Checking your own machine

Run these commands to get a quick health check:

```bash

# Swap usage (GB)

sysctl vm.swapusage

# System‑wide free memory percentage

memory_pressure | tail -1

# Biggest memory users (top)

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilisation (requires ioreg)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

If swap > 6 GB or free memory < 200 MB, you’re at risk of the memory‑pressure freeze.

---

## General troubleshooting

- **CrossOver.app damaged / can’t open** – re‑run `./scripts/swap-into-crossover.sh` (re‑seals the bundle).  
- **ACE “driver error 13” returns** – ensure you launched the **patched** CrossOver app, not the stock one; verify the bottle backend (`d3dmetal` or `dxmt`).  
- **Launcher crashes (QtWebEngineProcess.exe)** – use the direct `wine --cx-app` path (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app`.  
- **Game freezes with sound** – check `vm.swapusage`; if swap > 6 GB, free memory is low → force‑quit and free RAM.  
- **Vulkan black screen after FPS/V‑Sync change** – upgrade to MoltenVK 1.4.2 (default in `swap-into-crossover.sh`).  
- **Pipeline cache stale after module change** – delete `…/vulkan_pso_cache.bin` and restart.  
- **`d3d11` black screen after update** – ensure the game is launched with `-force-d3d11` (launcher dropdown or `GFXARGS`).  

---

## Quick reference cheat‑sheet

```bash

# 1. Build patched Wine (once)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver (creates patched app)

./scripts/swap-into-crossover.sh

# 3. Create bottle (if needed)

./scripts/create-bottle.sh

# 4. Launch game (direct, no launcher crash)

./scripts/launch-endfield.sh

# 5. Debug log (full CrossOver log)

CX_LOG=~/endfield-debug/$(date +%F_%H%M) ./scripts/launch-endfield.sh
```bash

---

*End of documentation.*
