# Known Issues – Troubleshooting

> **Purpose:** This page documents the most common problems users encounter while running **Arknights: Endfield** on Apple Silicon macOS with the patched **CrossOver** build. For each issue you’ll find a clear description of the symptoms, the most likely causes, step‑by‑step troubleshooting procedures, and concrete solutions. All steps assume you are using the **Endfield_FineWine** workflow (patched CrossOver, custom Wine, and the recommended bottle configuration).

---

## Overview

The Endfield_FineWine project solves the three major launch blockers that previously made the game “Installs, Will Not Run” on macOS:

1. **VMProtect/TenProtect anti‑tamper** (`EndfieldBase.dll`) – fixed by the Rosetta 2 NOP‑skip patch (Stage 1).  
2. **ACE (Anti‑Cheat Expert) kernel driver** – fixed by the dw‑proton em‑backports and the `PROTON_ENABLE_INT3_HACK` int3 spoof (Stage 2).  
3. **Graphics backend** – DX11 via **DXMT** or **D3DMetal** is the only reliable path; Vulkan works via patched MoltenVK.

Even after these fixes, a handful of runtime‑level issues can still appear. The sections below group the most frequent problems, explain why they happen, and give you a reproducible way to diagnose and resolve them.

---

## Common Failure Scenarios

### 1. Launcher Crash (QtWebEngineRenderer)

**Symptoms**

- The Gryphline/XXMI launcher window opens, shows a blank or frozen frame for 1–2 seconds, then closes.  
- No error dialog appears; the game may still start if launched via the direct `wine` command.  
- `WINEDEBUG=+loaddll` shows the process exiting with `0xe0000008` (Chromium “out of memory” fatal).

**Root Cause**

- The launcher uses **QtWebEngine** (Chromium‑based) which requires a working GPU‑accelerated shared‑memory path.  
- Under CrossOver on Apple Silicon the **renderer process** (`QtWebEngineProcess.exe`) fails to allocate a shared‑memory bitmap, triggering Chromium’s `0xe0000008` fatal error.

**Troubleshooting Steps**

1. **Confirm the crash is not ACE‑related**  
   ```bash
   WINEDEBUG=+loaddll,+seh ./scripts/launch-endfield.sh 2>&1 | grep -i "ACE"
```bash
   If no ACE messages appear, the problem is isolated to the launcher.

2. **Run the launcher directly (bypass the GUI “Start” button)**  
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
       --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
       --wait-children
```bash
  - If this succeeds, the issue is **specific to the CrossOver GUI start path** (the `cxmenu` wrapper).  
  - If it still crashes, continue to step 3.

3. **Check for shared‑memory allocation failures**  
  - Enable the Metal Performance HUD (see § 7) and watch the GPU memory usage while the launcher starts.  
  - If the GPU memory stays low and the crash still occurs, the problem is **not** GPU‑memory‑related but a **renderer‑process crash** inside Chromium.

4. **Apply the documented workaround**  
  - Use the **direct `wine` command** (as shown in step 2) for all launcher actions.  
  - Optionally set the environment variable `METAL_HUD=1` before launching to see the Metal HUD overlay, which can help confirm that the GPU is not the bottleneck.

**Solution**

- **Primary fix:** always launch the game via the direct `wine` command (see § 5).  
- **Secondary fix:** if you must use the GUI, ensure the bottle’s **Graphics Backend** is set to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) and that **MSync** is enabled (`WINEMSYNC=1`).  
- **Long‑term:** keep the CrossOver version up‑to‑date (26.3 + or 27 Preview) – newer releases improve QtWebEngine stability on Apple Silicon.

**References**

- § 15 – *The Gryphline launcher crash* (launcher‑qtwebengine‑crash.md)  
- § 7 – *Metal Performance HUD* (performance.md)  

---

### 2. Black Screen / White Screen After a Game Update

**Symptoms**

- After a recent Endfield update the game shows a **black screen** immediately after launch, or a **white screen** that never changes.  
- The game may still be running (audio continues) but the UI is frozen.

**Root Cause**

- The update forces the game to use **DirectX 12** (`vkd3d`) which CrossOver 26.3 cannot translate correctly.  
- The underlying `vkd3d` shader compilation fails, resulting in a white/black screen.

**Troubleshooting Steps**

1. **Verify the renderer setting**  
   ```bash
   grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash
  - If it shows `dxvk` or `wined3d`, the game is using the wrong backend.

2. **Force DirectX 11**  
  - In the **Gryphline launcher**, select **Launch with DirectX 11** from the dropdown next to the **Start** button.  
  - Alternatively, add the launch flag:  
     ```bash
     ./scripts/launch-endfield.sh -force-d3d11
```bash
  - If the game now renders, the issue was a DX12 fallback.

3. **Confirm the backend**  
  - Check the log line `set_graphics_backend using d3dmetal as the graphics backend`.  
  - If you see `wined3d` instead, the backend is not being applied correctly.

4. **If DX11 still fails**  
  - Switch to **Vulkan** (the game’s default) and ensure the patched MoltenVK (1.4.2+) is installed.  
  - Verify the bottle’s **Graphics Backend** is set to `dxvk` (`CX_GRAPHICS_BACKEND=dxvk`).

**Solution**

- **Immediate:** use the **Launch with DirectX 11** option or the `-force-d3d11` flag.  
- **Long‑term:** keep the **DXMT** backend (`dxmt`) enabled; it is the most stable DX11 path on macOS.

**References**

- § 14 – *Performance on 16 GB Macs* (memory‑pressure freeze) – also mentions the memory‑pressure freeze that can masquerade as a black screen.  
- § 6 – *Graphics and GPTK* (graphics-performance.md) – explains why DX12 fails under CrossOver.

---

### 3. ACE Driver Errors (e.g., “driver error 13”)

**Symptoms**

- The game launches to the login screen, then immediately crashes with a dialog: **“ACE driver error 13”** or similar.  
- `WINEDEBUG=+ntoskrnl` shows `unimplemented function ntoskrnl.exe.<X>, aborting`.

**Root Cause**

- The **ACE kernel driver** (`ACE-CORE*.sys`) is not loading correctly because the required **ntoskrnl.exe** em‑backports are missing or mismatched.  
- The int3‑spoof (`KiUser*Dispatcher`) may be disabled if the process name does not match the expected pattern.

**Troubleshooting Steps**

1. **Confirm the patched modules are present**  
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/
```bash
   You should see `kernel32.dll`, `ntoskrnl.exe`, and `ntdll.so` with recent timestamps (the latest commit from the `patches/stage2-dwproton` series).

2. **Check the process name guard**  
  - The int3 hack only applies to `Endfield.exe` or `EM-Win64-Shipping.exe`.  
  - Verify the exact image name the game uses:  
     ```bash
     ps aux | grep Endfield
```javascript
  - If you are launching a different executable (e.g., a custom build), the int3 spoof will be ignored.

3. **Enable full ACE logging**  
   ```bash
   WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh 2>&1 | grep -i "ACE"
```javascript
   Look for messages like `ACE-Service64.exe` loading or any `unimplemented function` warnings.

4. **Apply the missing patches** (if any are missing)  
  - Ensure you have applied the **full dw‑proton stage 2** patch set (`patches/stage2-dwproton/`).  
  - Re‑run `./scripts/swap-into-crossover.sh` to re‑apply the patched modules and re‑sign the bundle.

5. **If the error persists**  
  - Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`).  
  - Post the relevant excerpt on the project’s GitHub issue tracker, citing the exact error code and the log lines that precede it.

**Solution**

- **Apply the full dw‑proton stage 2 patch set** (including `ace-core/0004` through `ace-core/0014`).  
- **Ensure the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt`** (DXMT) – the ACE driver expects the DX11 path.  
- **If the problem is still present after a clean rebuild**, file an issue with the log excerpt; the community may need to add a missing export (e.g., `PsGetProcessExitStatus`).

**References**

- § 2 – *dw‑proton ACE patches* (02-dwproton-ace-patches.md)  
- § 13 – *ACE‑Core regression* (14-ace-core-regression.md)  

---

### 4. Memory‑Pressure Freeze (16 GB Macs)

**Symptoms**

- The game freezes (picture stops updating) while **sound continues**.  
- `top` shows the game process using ~100 % CPU, but swap usage climbs to several gigabytes and free memory drops to near zero.

**Root Cause**

- **Unified memory** on Apple Silicon means the GPU’s 5–6 GB VRAM competes directly with the OS and other apps.  
- When free physical RAM drops below ~150 MB, macOS aggressively compresses and pages out memory, causing the Unity main thread to stall.

**Troubleshooting Steps**

1. **Identify the freeze**  
   ```bash
   sysctl vm.swapusage
   memory_pressure | tail -1
```bash
  - If swap > 6 GB and free memory < 150 MB, you are in the freeze zone.

2. **Immediate mitigation**  
  - **Quit all non‑essential background apps** (Chrome, Discord, Creative Cloud, AI assistants).  
  - **Cap the frame rate** to 60 FPS (in‑game settings or `D3DM_MAX_FPS=60`).  
  - **Lower render scale** to 70–80 % and set **Texture Quality** to *Medium* or *Low*.  
  - **Disable Volumetric Fog** and **Volumetric Cloud** (set to *Very Low* or *Off*).

3. **Long‑term fixes**  
  - Use the **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) – it uses roughly half the RAM of the D3DMetal path.  
  - Keep **MSync** enabled (`WINEMSYNC=1`) – it reduces page‑in pressure.  
  - If you have a 16 GB Mac, consider **upgrading RAM** or using a machine with more unified memory.

**Solution**

- **Short‑term:** close background apps, lower graphics settings, cap FPS, and use DXMT.  
- **Long‑term:** consider a machine with more unified memory (e.g., M4 Pro 32 GB) or a dedicated gaming Mac mini with a discrete GPU.

**References**

- § 14 – *Performance on 16 GB Macs* (memory‑pressure freeze)  
- § 7 – *Metal Performance HUD* (graphics-performance.md)  

---

### 5. Bottle / Launcher UI Issues

#### 5.1 Launcher UI Black Margin / “Black Margin” Around the Gryphline Launcher

**Symptoms**

- The Gryphline/XXMI launcher window shows a thin black line or margin around its edges, making the UI look “cropped”.  
- The game itself runs fine; only the launcher UI is affected.

**Root Cause**

- The **Metal HUD** overlay (`METAL_HUD`) can interfere with the launcher’s custom-drawn UI when the bottle’s **Graphics Backend** is `d3dmetal`.  
- The issue is purely visual; it does not affect gameplay.

**Troubleshooting**

1. **Disable the Metal HUD**  
   ```bash
   METAL_HUD=1 ./scripts/create-bottle.sh   # or add to your launch command
```bash
2. **Switch to a different backend** (e.g., `dxmt`) – the margin disappears on DXMT.  
3. **Update CrossOver** to the latest point release (26.3.1 or newer) – the bug was fixed in 26.3.1.

**Solution**

- **Primary:** set `METAL_HUD=1` (or `METAL_HUD=0` if you prefer no HUD).  
- **Secondary:** keep the bottle’s **Graphics Backend** on **DXMT** for the most stable UI.

**References**

- § 7 – *Metal Performance HUD* (graphics-performance.md)  
-
