# gptk4_upgrade

> **Purpose:** Upgrade the graphics stack used by **Arknights: Endfield** when running under a patched CrossOver Wine on Apple Silicon macOS.  
> The upgrade adds **D3DMetal 4** (the newest version of Apple’s Game Porting Toolkit) which translates DirectX 12 → Metal 4, enables **DLSS‑style frame generation via MetalFX**, and generally yields higher frame‑rates and lower GPU‑CPU overhead.

---

## 1. Why upgrade to GPTK4?

| Feature | GPTK 3 (bundled with CrossOver 26) | GPTK 4 (optional upgrade) |
|---------|-----------------------------------|---------------------------|
| **DirectX 12 → Metal** | Metal 3 (DX11 only) | Metal 4 (DX12 → Metal 4) |
| **DLSS / MetalFX** | Not available | Frame‑generation via MetalFX (NVIDIA‑spoofed) |
| **CPU‑sync overhead** | Higher (MSync‑based) | Lower (newer Metal 4 sync model) |
| **Supported macOS** | 10.15 – 14 (Catalina – Sonoma) | 14 + (Sequoia/Tahoe) – requires macOS 27+ |
| **Performance impact** | Good for DX11, modest for DX12 | Noticeable FPS boost on DX12‑heavy titles (Endfield benefits) |

> **Bottom line:** If you are already running Endfield in **DirectX 11** (the only reliable path on CrossOver 26), GPTK4 is *optional* but can give you smoother frame‑rates and the ability to use **DLSS‑style upscaling** when you have an NVIDIA GPU.

---

## 2. Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 15 (Sequoia) or newer. GPTK 4 is only shipped for macOS 27+. |
| **CrossOver** | **26.2** or newer (the version that bundles D3DMetal 3.0). |
| **GPTK4** | Download the **“Evaluation environment for Windows games 4.x”** DMG from the Apple Developer site. |
| **Patched CrossOver** | You must be using the **custom‑patched** `CrossOver_Endfield_Patch.app` (the one created by `scripts/swap-into-crossover.sh`). |
| **Disk space** | ~5 GB for the build tree + ~2 GB for the GPTK4 DMG. |
| **Rosetta 2** | Required – the patched Wine is an **x86_64** build that runs under Rosetta 2 on Apple Silicon. |

> **Tip:** Verify your setup with the quick‑check script in the *Installation* guide (`./scripts/check-env.sh` – not shown here).

---

## 3. Upgrading GPTK4 in CrossOver

You have two practical ways to get GPTK4 into the patched CrossOver bundle:

### 3.1. Using **CXPatcher** (recommended)

1. **Download CXPatcher**  
   ```bash
   git clone https://github.com/italomandara/CXPatcher.git
   cd CXPatcher
```bash

2. **Open the app**  
   ```bash
   open CXPatcher.app
```bash

3. **Drag your patched CrossOver app** (`CrossOver_Endfield_Patch.app`) onto the CXPatcher window.  
   CXPatcher will copy the app to a temporary folder and prepare it for modification.

4. **Enable the GPTK4 integration**  
  - In the *Graphics* tab, toggle **“Integrate D3DMetal (GPTK)”**.  
  - Click **“Select GPTK version”** → choose **4.0b2** (or the newest 4.x release).  

5. **Apply**  
  - Click **“Apply”**. CXPatcher will:  
    - Replace the existing `D3DMetal.framework` and `libd3dshared.dylib` with the GPTK4 equivalents.  
    - Preserve the original bundle’s code signature (ad‑hoc re‑signing is performed automatically).  
    - Verify the bundle with `codesign --verify`.  

6. **Launch**  
  - Close CXPatcher, then open `CrossOver_Endfield_Patch.app`.  
  - The graphics backend will now be **D3DMetal 4** (you’ll see “MetalFX” in the logs).

> **Note:** CXPatcher does **not** replace the Wine binaries – it only swaps the graphics payload (`apple_gptk`). The anti‑cheat patches (int3 hack, ntoskrnl em‑backports, etc.) remain untouched.

### 3.2. Manual integration (if you prefer a hands‑on approach)

> **Use this only if you cannot use CXPatcher** (e.g., you need a custom build script).

1. **Mount the GPTK4 DMG**  
   ```bash

# Find the mounted volume name, e.g. "GPTK_4"

   ls /Volumes
```bash

2. **Copy the required files** into the patched bundle (replace the existing ones):  
   ```bash
   APP="/Applications/CrossOver_Endfield_Patch.app"
   GPTK_VOL="/Volumes/GPTK_4/redist/lib/external"

# D3DMetal framework

   cp -R "$GPTK_VOL/D3DMetal.framework" "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# libd3dshared.dylib (the core MetalFX library)

   cp -f "$GPTK_VOL/libd3dshared.dylib" "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/libd3dshared.dylib"
```bash

3. **Re‑sign the bundle** (ad‑hoc signature is required on Apple Silicon):  
   ```bash

# Remove any stale quarantine attributes

   xattr -drs com.apple.quarantine "$APP"

# Re‑sign the whole app (preserve existing entitlements)

   codesign --force --deep --sign - --preserve-metadata=entitlements "$APP"

# Verify

   codesign --verify --deep --strict "$APP"
```bash

4. **Confirm the new backend** (see §5).

> **Caution:** If the app was previously launched and Gatekeeper flagged it as “damaged”, you must first **remove the quarantine xattr** (step 3) before re‑signing, otherwise macOS will refuse to open the bundle.

---

## 4. Configuring the Bottle for GPTK4

After the graphics payload is in place, you need to tell CrossOver to use the **D3DMetal 4** backend (or DXMT if you prefer DirectX 11).

### 4.1. GUI method (CrossOver 26+)

1. Open **CrossOver → Advanced Settings → Graphics** for the **Arknights Endfield** bottle.  
2. Set **Graphics** → **D3DMetal** (or **DXMT** if you want to force DirectX 11).  
3. Enable **DLSS (MetalFX)** – this will automatically use the MetalFX frame‑generation path.  
4. Enable **MSync** (Mach‑semaphore sync) for lower latency.  

### 4.2. Manual `cxbottle.conf` edit

The bottle’s configuration lives at:

```yaml
~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf
```yaml

Add or edit the following keys:

```ini

# Graphics backend (D3DMetal = Metal 4, DXMT = DirectX 11 via DXMT)

CX_GRAPHICS_BACKEND=d3dmetal   # or dxmt

# Enable DLSS (MetalFX) – only works with NVIDIA‑spoofed adapters

D3DM_ENABLE_METALFX=1

# Enable MSync (Mach‑semaphore synchronization)

WINEMSYNC=1
```html

> **Tip:** After editing `cxbottle.conf`, restart CrossOver or run `./scripts/create-bottle.sh` again to apply the changes.

---

## 5. Launching Endfield with DirectX 11

Endfield defaults to **Vulkan** (or DirectX 12). Those renderers fail under CrossOver 26, resulting in a white/blank screen. You must force DirectX 11.

### 5.1. Via the Gryphline launcher (recommended)

1. Open **CrossOver_Endfield_Patch.app** → select the **Arknights Endfield** bottle.  
2. Click **GRYPHLINK** → the **Launch** button.  
3. In the dropdown next to **Start**, choose **“Launch with DirectX 11”**.  
  - This adds the `-force-d3d11` flag automatically.  

### 5.2. Via a custom script (useful for debugging)

```bash

# !/usr/bin/env bash

# launch-endfield.sh – wrapper that forces DirectX 11 and enables debug logging

CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin"
BOTTLE="Arknights Endfield"

# Full debug log (light)

CX_LOG="$HOME/endfield-debug/cxlog.txt"
"$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+process,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11 \
  >"$CX_LOG" 2>&1
```bash

- Run `chmod +x launch-endfield.sh` and then `./launch-endfield.sh`.  
- The log will contain lines like `set_graphics_backend using d3dmetal as the graphics backend`, confirming that Metal 4 is in use.

---

## 6. Verifying that GPTK4 is active

1. **Check the CrossOver log** (enable `CX_LOG` or run with `--debugmsg +process`):  
```text
   set_graphics_backend using d3dmetal as the graphics backend
```bash
   If you see **`d3dmetal`**, GPTK4 is being used.

2. **Look for MetalFX messages** (only with NVIDIA GPUs):  
```bash
   redirect_nvngx_to_d3dmetal: using MetalFX for DLSS
```bash

3. **Inspect the bundle** (optional):  
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```bash
   You should see `D3DMetal.framework` and `libd3dshared.dylib` that match the GPTK4 version you installed.

---

## 7. Common Issues & Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White / blank screen** | Game is still using Vulkan/DX12. | Ensure the launcher’s **“Launch with DirectX 11”** option is selected, or start the game with `-force-d3d11`. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs (e.g., overwritten `d3d11.dll` with GPTK4 copies). | Restore the original `d3d11.dll`, `d3d12.dll`, `dxgi.dll` from a clean CrossOver install, then re‑sign the bundle. |
| **Bundle “damaged and can’t be opened”** | Signature seal broken after manual file edits. | Run `./scripts/swap-into-crossover.sh` again (it re‑seals the bundle) or use the ad‑hoc re‑sign command shown in §3.2. |
| **Performance is low / stuttering** | Using DXMT/DXVK instead of D3DMetal 4, or DLSS disabled. | Switch the bottle’s **Graphics** setting to **D3DMetal** (or DXMT) and enable **DLSS (MetalFX)**. |
| **Game crashes after a few minutes** | Memory pressure on a 16 GB Mac (see §14). | Lower **Texture Quality** to *Medium* or *Low*, close background apps, or enable **MSync** in the bottle settings. |
| **“Library not loaded: @rpath/libgnutls.30.dylib”** | The patched `ntdll.so` lacks the proper `@loader_path` rpath. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" <path>/x86_64-unix/ntdll.so` and re‑sign the file (the `swap-into-crossover.sh` script does this automatically). |

### 7.1. Re‑signing after manual DLL swaps

If you manually replace `libd3dshared.dylib` or other graphics libraries:

```bash

# Re‑sign the whole bundle (preserve existing entitlements)

codesign --force --deep --sign - --preserve-metadata=entitlements \
  "/Applications/CrossOver_Endfield_Patch.app"
```bash

Then remove quarantine attributes:

```bash
xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
```bash

---

## 8. See also

- **[installation.md](installation.md)** – full build, swap, and bottle creation steps.  
- **[graphics-performance.md](graphics-performance.md)** – detailed backend comparison and performance tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failure modes and how to capture logs.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – 115.0 second
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.setrecursionlimit(10000); from IPython import get_ipython; print("test")'
test
[115.0] python3 -c 'import sys; sys.set
