# Known Issues

> **Status:** This page documents known issues, workarounds, and their resolution status for **Endfield_FineWine** (Arknights: Endfield on Apple Silicon via patched CrossOver Wine). Issues marked **✅ RESOLVED** are fixed in the current patch set; others have documented workarounds.

For general troubleshooting steps, see [troubleshooting.md](troubleshooting.md). For graphics-specific guidance, see [graphics-performance.md](graphics-performance.md). For performance on 16 GB Macs, see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## Quick Reference Table

| Category | Issue | Status | Workaround |
|---|---|---|---|
| **Setup** | "CrossOver.app is version X, expected 26.3" | ✅ Resolved | Install CrossOver 26.3 exactly |
| **Setup** | "CrossOver_Endfield_Patch is damaged" / exit 137 | ✅ Resolved | Re-run `swap-into-crossover.sh` (re-seals bundle) |
| **Setup** | ACE "driver error 13" returns | ✅ Resolved | Verify patched modules loaded; launch patched app |
| **Setup** | GRYPHLINK not listed in bottle | ✅ Resolved | Re-register shortcuts via `cxmenu` |
| **Graphics** | White/blank screen after game update | 🔄 Recurring | Select **Launch with DirectX 11** in launcher |
| **Graphics** | Vulkan: black screen after FPS/V-Sync change | ⚠️ Known | Use MoltenVK 1.4.2+ or play in DX11 |
| **Graphics** | Vulkan: logout on Snowy Forest teleport | ⚠️ Known | Use patched MoltenVK or play in DX11 |
| **Graphics** | Vulkan: stretched polygons (bushes/grass) | ⚠️ Known | Delete `vulkan_pso_cache.bin` after MoltenVK update |
| **Graphics** | Vulkan: pipeline compile failures (sampler OOB) | ⚠️ Known | Upstream MoltenVK limitation; use DX11 |
| **Graphics** | `unityplayer.dll` error 1114 | ✅ Resolved | Restore stock `d3d11/d3d12/dxgi.dll`; launch via launcher |
| **Graphics** | High Resolution Mode → white screen | ⚠️ Known | Leave **off** (CrossOver Advanced Settings) |
| **Graphics** | Black screen on later launches | 🔄 Recurring | Delete game registry keys (`regedit`) and re-login |
| **Performance** | Freeze with sound on 16 GB Mac | ⚠️ Known | Quit background apps; monitor swap usage |
| **Performance** | Two game instances running | ✅ Resolved | Quit both; start only one |
| **Core** | Protector exception loop (0x6CD268) | ✅ **Fixed** | Patched in `stage1-macos` (NOP skip + priv-instr fix) |
| **Core** | Collided unwind → stack overflow | ✅ **Fixed** | Same as above |

---

## Setup & Deployment Issues

### 1. CrossOver Version Mismatch

**Symptom:**  
`"CrossOver.app is version X, expected 26.3"` during `swap-into-crossover.sh`.

**Cause:**  
The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI. Other versions have incompatible module interfaces.

**Resolution:**  
Install **CrossOver 26.3** exactly from [codeweavers.com](https://www.codeweavers.com/crossover). Do not use 26.2, 26.4, or 27 Preview.

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / Binaries Killed (Exit 137)

**Symptom:**  
macOS reports the patched app as "damaged" repeatedly. Clicking "Move to Trash" doesn't help. Running any binary inside (e.g., `wineserver --version`) exits with code 137 (SIGKILL).

**Cause:**  
The bundle's code signature seal is broken or missing. On macOS 27 (Tahoe), a `com.apple.provenance` extended attribute triggers strict signature validation on first launch. If the seal is stripped (as CXPatcher does) but not replaced with a valid ad-hoc signature, **every binary in the bundle is killed by the kernel**.

**Resolution:**  
1. Click **Cancel** (not *Move to Trash*) on the damaged-app dialog.
2. Re-run `./scripts/swap-into-crossover.sh` — it stages a fresh copy, swaps modules, and **re-seals the outer bundle with an ad-hoc signature preserving CodeWeavers' entitlements**.
3. If you edited files inside the app manually, re-seal it:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

**Reference:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. ACE "Driver Error 13" Returns After Working

**Symptom:**  
The game previously launched, but now shows ACE "driver error 13" again.

**Cause:**  
The patched `ntdll.so`, `kernel32.dll`, or `ntoskrnl.exe` are not loading. Common causes:
- You launched the **stock** `CrossOver.app` instead of `CrossOver_Endfield_Patch.app`
- A CrossOver update overwrote the patched copy
- The module swap didn't complete (verify files in `lib/wine/`)

**Resolution:**  
1. Ensure you open **`CrossOver_Endfield_Patch.app`** (not the original CrossOver).
2. Verify the patched modules exist:
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
3. If missing, re-run `./scripts/swap-into-crossover.sh`.

---

### 4. Launching from Spotlight/Launchpad/~/Applications/CrossOver Stubs Fails

**Symptom:**  
Clicking the Endfield icon in Launchpad, Spotlight, or `~/Applications/CrossOver/` shows "damaged" or fails to launch.

**Cause:**  
CrossOver creates per-program app stubs in `~/Applications/CrossOver/`. These stubs have **invalid signatures** (`codesign` reports: "code has no resources but signature indicates they must be present"). macOS flags them as damaged.

**Resolution:**  
**Always start programs from the CrossOver window** (`CrossOver_Endfield_Patch.app` → Bottles → Arknights Endfield → GRYPHLINK). Do not use the stubs in `~/Applications/CrossOver/`, Spotlight, or Launchpad.

---

### 5. GRYPHLINK Not Listed in Bottle (Only "Uninstall GRYPHLINK" Shows)

**Symptom:**  
In CrossOver's bottle view, GRYPHLINK shows only "Uninstall GRYPHLINK" — no "Launch" or "Run Command" options.

**Cause:**  
The launcher's shortcuts weren't registered with CrossOver's menu system (common after installing the launcher via command line).

**Resolution:**  
Re-register the shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

---

## Graphics & Rendering Issues

### 6. White / Blank Screen (Very Common After Game Update) 🔄 **Recurring**

**Symptom:**  
Game launches but shows a white or blank screen. Often happens after a game update.

**Cause:**  
The game update **resets the renderer to Vulkan or DirectX 12**. Neither works well under CrossOver 26.3:
- **DX12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** → Needs newer MoltenVK than CrossOver ships (see Issue 8)

**Resolution:**  
**Force DirectX 11 mode:**
- In the Gryphline launcher: click the **dropdown next to the Start button → "Launch with DirectX 11"**
- Or launch with `-force-d3d11` (done automatically by `scripts/launch-endfield.sh`)

**Do NOT** try to "fix" this by overwriting CrossOver's `d3d11.dll`, `d3d12.dll`, or `dxgi.dll` with the `apple_gptk` (D3DMetal) copies. Those DLLs are only meant to load through CrossOver's backend mechanism; dropping them in as defaults breaks `unityplayer.dll` init (Windows error **1114**).

**Background:** [graphics-performance.md](graphics-performance.md) · [13-working-solution.md → Operational notes](13-working-solution.md#operational-notes-graphics-renderer--game-updates-learned-2026-07-15)

---

### 7. Vulkan Mode: Black Screen After Changing FPS or V-Sync

**Symptom:**  
Running in Vulkan mode (default), changing FPS limit or V-Sync in settings causes the screen to go black. The game process stays alive but won't close normally.

**Cause:**  
CrossOver's bundled MoltenVK (1.2.10) doesn't survive swapchain recreation ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).

**Workaround:**  
Force-close the game:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
Then either:
- Install **MoltenVK 1.4.2+** (see [graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer))
- **Play in DirectX 11** (recommended)

---

### 8. Vulkan Mode: Logged Out After Teleporting to Snowy Forest

**Symptom:**  
Teleporting to the Snowy Forest area causes a GPU hang; macOS kills WindowServer, logging you out completely.

**Cause:**  
A GPU hang in the Vulkan → MoltenVK → Metal path ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Workaround:**  
- Use the **patched MoltenVK** from this repo (`patches/moltenvk`, built via `scripts/build-moltenvk.sh` + `scripts/apply-modules.sh`)
- Or **play that area in DirectX 11**

---

### 9. Vulkan Mode: Stretched/Blocky Polygons (Bushes, Grass) After MoltenVK Update

**Symptom:**  
After updating MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), vegetation renders as odd stretched polygons or blocky lines.

**Cause:**  
The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) was compiled by the **previous** MoltenVK build. When the module changes, the game reuses stale pipeline entries with mismatched shader/descriptor data.

**Resolution:**  
Delete the pipeline cache and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch will be slower while pipelines recompile (normal cold-cache behavior). **Only the Vulkan renderer is affected — DirectX 11 is not.**

This project deliberately does **not** delete the cache automatically.

---

### 10. Vulkan Mode: Pipeline Compile Failures (Sampler Attribute Out of Bounds)

**Symptom:**  
Log shows: `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`

**Cause:**  
MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers disabled for them). A shader using >16 combined image samplers exceeds Metal's 16-slot limit, so its pipeline isn't created. Usually affects unused material permutations; if a visible object is missing/black, this is the cause.

**Status:**  
Upstream MoltenVK limitation. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture. **Use DirectX 11 for guaranteed correctness.**

---

### 11. `unityplayer.dll` "Missing or Corrupt" (Error 1114)

**Symptom:**  
Game fails to launch with Windows error 1114: `unityplayer.dll` missing or corrupt.

**Cause:**  
DLL initialization failure, usually from:
- Swapping graphics DLLs (`d3d11/d3d12/dxgi.dll`) with
