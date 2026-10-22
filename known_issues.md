# Known Issues

> **This page documents the most common problems encountered when running *Arknights: Endfield* on Apple Silicon macOS via the patched CrossOver Wine.**  
> It is part of the **Troubleshooting** section of the Endfield_FineWine wiki.  
> For a full description of the compatibility solution, see **[13‑working‑solution.md](13-working-solution.md)**.  
> For deeper engineering details, refer to the research documents linked throughout this page.

---

## Overview

Arknights: Endfield is a Unity IL2CPP game that uses the **ACE (Anti‑Cheat Expert)** anti‑cheat system and a VMProtect/TenProtect “tpshell” protector.  
On macOS it is launched through **CrossOver** (a custom‑patched Wine build) that provides Apple’s **D3DMetal** graphics stack.

The most frequent failure modes are:

| Category | Typical symptom | Primary cause |
|----------|----------------|---------------|
| **Protector (Stage 1)** | Repeated `c0000005` execute‑faults, stack‑overflow, game never reaches ACE | Rosetta 2 rejects plain NOP instructions; missing NOP‑skip fix |
| **ACE (Stage 2)** | “driver error 13”, `KeBugCheckEx 0x65636157`, `0x65636154` | Missing `ntoskrnl.exe` exports, missing `lsass.exe` stub, or kernel‑integrity checks |
| **Graphics** | White/blank screen, low FPS, memory‑pressure freeze | Wrong renderer (DX12/Vulkan), DXMT/D3DMetal backend mismatch, missing DLSS/FSR3 fix |
| **Launcher / UI** | Gryphline launcher crashes instantly, window disappears | Chromium‑under‑Wine renderer OOM (`0xe0000008`) |
| **Bundle / SIP** | “CrossOver.app is damaged” repeatedly, binaries killed with exit 137 | Missing ad‑hoc signature after module swap, quarantine xattr not removed |
| **Bottle / Launcher config** | Launcher opens stock CrossOver, “Uninstall GRYPHLINK” entry missing | Bottle created before patching; launchers baked with stock bundle identifier |
| **Memory‑constrained Macs (16 GB)** | Freeze while sound continues, swap pressure, low free memory | Memory‑pressure freeze (compressor, paging) |
| **Game updates** | Game resets to DirectX 12 → white screen | Game defaults to DX12; DX12 fails under CrossOver 26.3 |

Below you will find **step‑by‑step troubleshooting** for each of these scenarios, with concrete commands, log‑capture tips, and references to the relevant wiki pages.

---

## 1. Protector (Stage 1) – `EndfieldBase.dll` Exception Loop

### 1.1 What happens

1. `EndfieldBase.dll` (the VMProtect/TenProtect “tpshell”) runs heavy anti‑debug checks.  
2. It triggers an **execute‑fault** (`c0000005`) at a **fixed address** (`0x6CD268`).  
3. Wine’s exception dispatcher re‑enters the same SEH handler, causing a **colliding unwind** loop.  
4. After ~273 iterations the thread’s stack overflows and the process is terminated (or relaunched).  
5. ACE never loads – the game is stuck before the anti‑cheat check.

### 1.2 How to verify the fault

```bash

# Capture a full log (use CX_LOG to get timestamps, pid, and SEH info)

CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
CX_BIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
"$CX_BIN" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> "$CX_LOG"
```bash

Look for lines similar to:

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti‑debug probe
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x110000)
```text

If you see **`c0000005`** and a **stack‑overflow** message, the protector loop is active.

### 1.3 Fix (already applied in the repo)

- The fix is the **stage‑1 patch** that adds a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`.  
- It decodes multi‑byte NOP (`0F 1F …`) instructions and skips them, preventing the illegal‑instruction fault.  
- This patch is already baked into the patched Wine used by the CrossOver bundle.

### 1.4 Quick test

After applying the patch (or using the pre‑built CrossOver bundle), re‑run the game. The protector should **not** loop; you should see the game reach the ACE initialization stage.

**Reference:** [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)

---

## 2. ACE Anti‑Cheat Failure (Stage 2)

### 2.1 Typical error messages

- `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`  
- `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` (harmless “Tace” bugcheck)  
- `driver error 13` (ACE fails to load its kernel driver)  

### 2.2 Root causes

| Cause | Explanation |
|-------|-------------|
| **Missing `ntoskrnl.exe` exports** (e.g. `PsGetProcessImageFileName`, `KeTryToAcquireGuardedMutex`) | The patched Wine build must provide these functions; otherwise ACE aborts during `DriverEntry`. |
| **Missing `lsass.exe` stub** | ACE‑CORE driver expects a `lsass.exe` process; without it the driver init fails. |
| **Kernel‑integrity checks** (signature scan, PE header validation) | The new `ACE‑CORE*.sys` driver validates the ntoskrnl image; Wine’s emulated image does not satisfy those checks. |
| **Mismatched Wine ABI** (e.g., using a CrossOver build with a different Wine version) | The patched modules must match the exact Wine ABI (11.0) used by the CrossOver bundle. |

### 2.3 How to confirm the failure

```bash

# Enable detailed ntoskrnl logging

CX_LOG=~/endfield-debug/$(date +%s)/ntoskrnl.log \
CX_BIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
"$CX_BIN" --bottle "Arknights Endfield" \
  --debugmsg "+ntoskrnl,+module,+loaddll,+seh,+process" \
  "C:/Program Files/GRYPHLINK/Launcher.exe" > "$CX_LOG" 2>&1
```python

Search for `KeBugCheckEx` and for the **import warnings** (`No implementation for ntoskrnl.exe.*`). If the warnings disappear and the bugcheck is gone, the patch set is working.

### 2.4 Fix checklist

1. **Ensure the CrossOver bundle is the patched one** (`CrossOver_Endfield_Patch.app`).  
2. **Run the swap script** (`./scripts/swap-into-crossover.sh`) to inject the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. **Verify `lsass.exe` is present** (the stub from `ace-core/0007`). If missing, reinstall the bottle or run `wineboot` again.  
4. **Confirm the bottle backend** (`CX_GRAPHICS_BACKEND`) is set to `dxmt` or `d3dmetal`; the anti‑cheat path is independent of the graphics backend but the bottle must be correctly configured.  

**Reference:** [14‑ace‑core‑regression.md](14-ace-core-regression.md) and [13‑working‑solution.md](13-working-solution.md).

---

## 3. Graphics Renderer Issues

### 3.1 DX12 (vkd3d) white screen

- **Symptom:** After a game update the screen goes white; `Player.log` shows `Cannot load DXIL conversion library`.  
- **Why:** CrossOver 26.3’s bundled `vkd3d` cannot compile the game’s DXIL/SM6 shaders.  
- **Fix:** Force DirectX 11 (`-force-d3d11` flag or “Launch with DirectX 11” in the Gryphline launcher).  

**Reference:** [graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer)

### 3.5 DXMT (D3D11 → Metal) backend

- **Problem:** Stock DXMT 0.80 lacks the NGX resource‑parameter fix → DLSS upscaling produces a black screen (`NGX: missing evaluation parameter Color`).  
- **Solution:**  
  - Use **TAAU** or **AMD FSR3** upscalers with the stock DXMT build.  
  - If you have a patched DXMT build (e.g., from the 3Shain PR #235), enable the `DXMT_ENABLE_NVEXT=1` option in the bottle’s `cxbottle.conf`.  

**Reference:** [graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds)

### 3.5 D3DMetal vs DXMT memory usage

| Backend | Approx. RAM usage (max) | FPS (max settings) |
|---------|------------------------|--------------------|
| **D3DMetal** (stock) | ~16 GB | ~60 FPS |
| **DXMT** (with TAAU/FSR3) | ~8–12 GB | **~120 FPS** |
| **DXVK** (Vulkan → MoltenVK) | ~10 GB | ~45–60 FPS (depends on GPU) |

**Tip:** On a 16 GB Mac, **DXMT** is the recommended backend because it halves RAM usage, leaving more headroom for the OS and other apps.

**Reference:** [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)

---

## 4. Launcher Crash (QtWebEngine / Chromium)

### 4.1 Symptom

- The Gryphline launcher window (`Launcher.exe`) appears for ~1 s, then disappears.  
- Console shows `0xe0000008` (Chromium out‑of‑memory) in the compositor thread.  

### 4.5 Why it happens

The crash is **inside Chromium’s own renderer** (not Wine). The compositor tile workers try to allocate a shared‑memory bitmap; on macOS under Rosetta 2 the allocation fails, causing Chromium to raise its fatal OOM code.

### 4.5 Work‑around

1. **Launch the game directly** (skip the GUI Start button).  
   ```bash

# Direct launch via the bottle

   CX_BIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
   "--bottle" "Arknights Endfield" \
   "--cx-app" "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
2. Or use the provided script:  
   ```bash
   ./scripts/launch-endfield.sh
```bash

**Reference:** [15‑launcher‑qtwebengine‑crash.md](15-launcher-qtwebengine-crash.md)

---

## 5. Bundle Signing / SIP / Quarantine Issues

### 5.1 “CrossOver.app is damaged” errors

- The patched bundle’s **code signature is broken** after the module swap because the outer bundle was not re‑signed.  
- macOS treats any unsigned Mach‑O inside a signed bundle as “damaged”.

### 5.5 Fix steps

```bash

# 1. Remove quarantine attribute (if present)

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"

# 2. Re‑seal the bundle (ad‑hoc signature, preserve entitlements)

codesign --force --sign - --preserve-metadata=entitlements \
  "/Applications/CrossOver_Endfield_Patch.app"

# 3. Verify

codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```yaml

If the bundle still refuses to open, run the **swap script** again; it automatically re‑seals the bundle after the module copy.

**Reference:** [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)

---

## 6. Bottle / Launcher Configuration Problems

### 6.1 Launcher points to the stock CrossOver

- **Problem:** If you created the bottle **before** applying the patch, the launchers (`cxmenu`, `cxstart`) embed the stock CrossOver’s bundle identifier.  
- **Result:** clicking “Start” opens the unpatched CrossOver, which cannot load the anti‑cheat modules.

### 6.2 Fix

1. **Delete the stale launchers** that CrossOver created in `~/Applications/CrossOver/…`.  
2. **Re‑create the bottle** using the patched CrossOver app (the “Automated Setup” wizard does this automatically).  
3. **Re‑register the launcher shortcuts** (optional but recommended):  

   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
     --bottle "Arknights Endfield" --install
```bash

**Reference:** [troubleshooting.md → “Clicking a bottle’s program … opens the stock CrossOver”](troubleshooting.md)

---

## 7. Memory‑Pressure Freeze (16 GB Macs)

### 7.1 What you’ll see

- The game freezes (visuals stop) while **sound continues**.  
- `top` shows **CPU at ~100 %**, **swap usage climbing past 6 GB**, and **free memory near 0 %**.  

### 7.3 Mitigation steps

| Action | Why it helps |
|--------|--------------|
| **Close background apps** (browsers, Discord, Creative Cloud) | Frees physical RAM, reduces swap pressure |
| **Cap FPS** (`-force-d3d11` or in‑game FPS cap) | Reduces CPU load, less Rosetta translation work |
| **Lower render scale / resolution** | Less GPU work → less memory pressure |
| **Disable MSync** for the bottle (`MSYNC=0`) | MSync forces frequent memory flushes that exacerbate compressor load |
| **Use DXMT backend** (`CX_GRAPHICS_BACKEND=dxmt`) | DXMT uses ~50 % less RAM than D3DMetal |
| **Enable TAAU/FSR3** instead of DLSS (stock DXMT) | Avoids the NGX bug that forces extra texture copies |

**Reference:** [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)

---

## 8. Game Updates Reset Renderer

### 8.1 What changes

- A game update may **reset the renderer** from DirectX 11 to DirectX 12.  
- DX12 → `vkd3d` → white screen (`Cannot load DXIL conversion library`).  

### 8.3 Fix

- In the **Gryphline launcher** open the **Graphics** dropdown and select **“Launch with DirectX 11.”**  
- Or launch with the flag:  

  ```bash
  ./scripts/launch-endfield.sh   # adds -force-d3d11 automatically
```bash

**Reference:** [troubleshooting.md → “White / blank screen (very common after a game update)”](troubleshooting.md)

---

## 9. Other Known Issues & Work‑arounds

| # | Issue | Work‑around |
|---|-------|-------------|
| **ACE “driver error 13”** | Patched `ntoskrnl.exe` and `lsass.exe` stub must be loaded; verify with `WINEDEBUG=+ntoskrnl`. |
| **GRYPHLINK not listed** | Re‑run `cxmenu --bottle "Arknights Endfield" --install` after installing the launcher. |
| **High Resolution Mode** (RetinaMode) | Turn it **off** – known to cause a white screen. |
| **Two game instances** | Quit both; only one process may access the game files at a time. |
| **Freeze on 16 GB Macs** | Force‑quit, free memory, relaunch. See [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md). |
| **Late‑2026 update – `KeBugCheckEx 0x65636157`** | Fixed by the **ACE‑CORE** patches (downstream fork `mary-ext/crossover-wine-endfield`). |
| **Harmless bugcheck 0x65636154** | Indicates ACE‑CORE services are stopped; gameplay continues normally. |
| **Launcher crashes after update** | Use the direct `wine` launch path (`scripts/launch-endfield.sh`) instead of the GUI Start button. |

---

## 10. General Debugging Tips

| Tip | Command / Action |
|-----|------------------|
| **Capture a full log** | `CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt "$CX_BIN" --bottle "Arknights Endfield" --debugmsg "+process,+seh,+loaddll,+module" --wait-children` |
| **Inspect Wine debug output** | `WINEDEBUG=+loaddll,+seh,+process ./wine64 …` |
| **Check bottle backend** | `cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf` |
| **Verify module signatures** | `codesign -dv --sign - "/Applications/CrossOver_Endfield_Patch.app"` |
| **Remove quarantine** (if you see “damaged” errors) | `xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"` |
| **Force‑quit leftover Wine processes** | `killall -9 wine64` (or use Activity Monitor) |
| **Check for stale launchers** | `ls ~/Applications/CrossOver/*` – delete any `Arknights Endfield.app` or `Launcher.exe` that were created before patching. |

---

## 11. Where to Find More Information

| Topic | Wiki Page |
|-------|---------------|
| Full installation & build guide | **[installation.md](installation.md)** |
| Graphics back‑ends & GPTK4 | **[graphics-performance.md](graphics-performance.md)** |
| ACE anti‑cheat patches | **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** |
| Stage 1 protector fault | **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** |
| Performance on 16 GB Macs | **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)** |
| Launcher QtWebEngine crash | **[15‑launcher‑qtwebengine‑crash.md](15-launcher-qtwebengine-crash.md)** |
| Bundle signing & SIP | **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** |

---

### Final Note

All of the above issues have **already been solved** in the official “working solution” ([13‑working‑solution.md](13-working-solution.md)). If you encounter any of the problems listed here, follow the corresponding troubleshooting steps, capture the relevant logs, and compare them against the steps in the solution document.  

**Good luck, and enjoy a near‑native macOS gaming experience!**
