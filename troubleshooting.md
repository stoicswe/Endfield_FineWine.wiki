# Endfield_FineWine – Troubleshooting Guide

*Version: 2026‑09‑23*  

> **Purpose** – This guide helps you diagnose, fix, and run **Arknights: Endfield** on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
> It covers common error messages, step‑by‑step diagnostics, installation/setup issues, runtime/performance problems, configuration quirks, debugging procedures, log analysis, system‑requirements troubleshooting, integration/compatibility concerns, and escalation contacts.  

---  

## Table of Contents

1. [Quick‑Start Checklist](#quick-start-checklist)  
2. [Common Error Messages & Solutions](#common-error-messages--solutions)  
3. [Diagnostic Steps & Tools](#diagnostic-steps--tools)  
4. [Installation & Setup Issues](#installation--setup-issues)  
5. [Runtime & Performance Problems](#runtime--performance-problems)  
6. [Configuration & Environment Issues](#configuration--environment-issues)  
7. [Debugging Procedures](#debugging-procedures)  
8. [Log Analysis Guidance](#log-analysis-guidance)  
9. [System‑Requirements Troubleshooting](#system-requirements-troubleshooting)  
10. [Integration & Compatibility Issues](#integration--compatibility-issues)  
11. [Escalation & Support Contact Information](#escalation--support-contact-information)  

---  

## 1. Quick‑Start Checklist

| ✅ | Action | Where |
|---|---|---|
| 1 | Verify **CrossOver version** (26.3.x) and **macOS** (15 +). | `CrossOver.app → About` |
| 2 | Install **Rosetta 2** (`softwareupdate --install-rosetta`). | Terminal |
| 3 | Install **Xcode Command Line Tools** (`xcode-select --install`). | Terminal |
| 4 | Install **Homebrew** (Apple Silicon) and required packages (`brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig freetype gnutls molten-vk sdl2`). | Terminal |
| 5 | Clone the repo and run the **build script** (`./scripts/build-wine.sh all`). | Terminal |
| 6 | Deploy the patched Wine into a copy of CrossOver (`./scripts/swap-into-crossover.sh`). | Terminal |
| 7 | Create the **Arknights Endfield** bottle (`./scripts/create-bottle.sh`). | Terminal |
| 8 | Launch the game via **Gryphline launcher** → **Launch with DirectX 11** (dropdown next to Start). | CrossOver GUI |
| 9 | If you see a white/blank screen, re‑select **DirectX 11** or install a newer **MoltenVK** (1.4.2+). | See [graphics‑performance.md](graphics-performance.md). |

> **Tip:** Keep a copy of the original CrossOver.app untouched. All modifications are made to a *new* bundle (`CrossOver_Endfield_Patch.app`).  

---  

## 2. Common Error Messages & Solutions

| # | Error Message (or Symptom) | Likely Cause | Solution |
|---|----------------------------|--------------|----------|
| 1 | **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle signature is broken after module swap. | 1. **Cancel** the dialog (do **not** move to Trash).<br>2. Re‑run `./scripts/swap-into-crossover.sh` – it re‑seals the bundle.<br>3. If you edited files manually, re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| 2 | **Exit 137** (process killed) | Missing or broken code‑signature / quarantine attribute. | Remove quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. Then re‑sign (see above). |
| 3 | **ACE “driver error 13”** returns after launch | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`). Check that the three patched modules are in `…/SharedSupport/CrossOver/lib/wine/`. |
| 4 | **White / blank screen** (very common after a game update) | Game switched renderer to Vulkan or DirectX 12; CrossOver 26.3’s bundled MoltenVK/DXVK cannot handle it. | **Force DirectX 11**: use the launcher’s **“Launch with DirectX 11”** dropdown, or start `Endfield.exe` with `-force-d3d11`. |
| 4‑a | **Black screen after changing FPS or V‑Sync** (Vulkan) | MoltenVK swapchain recreation bug. | Install **MoltenVK 1.4.2** (or the patched version from `patches/moltenvk`). Run with `GFXARGS=-force-vulkan` or update the bottle’s graphics backend to **DXMT**/**D3DMetal**. |
| 5 | **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest** | GPU hang → WindowServer killed. | Use the patched MoltenVK (1.4.2+) or stay in **DirectX 11**. |
| 6 | **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs (e.g., overwriting `d3d11/d3d12/dxgi.dll` with Apple GPTK copies). | Restore the default DLLs from a fresh CrossOver install, then launch via the **Gryphline launcher** (ensures correct working directory). |
| 7 | **High‑Resolution Mode** (bottle Advanced Settings) → white screen | Known bug – disables pixel doubling. | **Leave High‑Resolution Mode OFF** (see issue #2). |
| 8 | **Black screen on later launches** | Registry data (`HKCU\Software\Gryphline\…`) corrupted. | Delete the registry keys via CrossOver → **Run Command** → `regedit`, then log in again. |
| 9 | **Two copies of the game running** (duplicate processes) | Both launcher script and direct `Endfield.exe` start the game. | Quit **both** processes, then start **one** (prefer the launcher). |
|10| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (swap exhaustion). | Force‑quit, free memory (close heavy apps), then relaunch. See [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). |
|11| **“CrossOver.app is version X, expected 26.3”** | Swapped Wine ABI mismatch (CrossOver version ≠ Wine version used to build). | Install **CrossOver 26.3** (the exact version used for the build). |
|12| **“Something else?”** | Unlisted failure. | Capture a failure log with `scripts/01-capture-failure.sh` and open an issue (see [10‑milestone‑1‑results.md](10-milestone-1-results.md)). |

---  

## 3. Diagnostic Steps & Tools

| Step | Command / Action | What it Shows |
|------|------------------|---------------|
| **A. Verify CrossOver & Wine versions** | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version`<br>`defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` | Confirms you are using the expected CrossOver/Wine build. |
| **B. Check bundle integrity** | `codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app`<br>`spctl -a -vv /Applications/CrossOver_Endfield_Patch.app` | Shows if the app is signed, notarized, and free of quarantine. |
| **C. Capture a full log** | ```bash\nCX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"\n./scripts/01-capture-failure.sh \n# or manually:\nCX_LOG=… ./scripts/launch-endfield.sh --debugmsg "+process,+module,+seh,+unwind,+loaddll,+threadname" > ~/endfield.log 2>&1\n``` | Produces a detailed CrossOver log (`cxlog.txt`) plus any extra debug channels you request. |
| **C. Use `WINEDEBUG`** | `CX_LOG=… ./scripts/launch-endfield.sh --debugmsg "err+all"` | Shows only error‑level messages (lightweight). |
| **D. Inspect the three patched modules** | `ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/*`<br>`file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so` | Confirms the correct `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are present and signed. |
| **E. Verify D3DMetal backend** | `CX_LOG=… ./scripts/launch-endfield.sh --debugmsg "+d3dmetal"` | Log line `set_graphics_backend using d3dmetal as the graphics backend` confirms the backend is applied. |
| **F. Check for memory pressure** | `memory_pressure | tail -1`<br>`sysctl vm.swapusage` | Shows free memory and swap usage – useful for 16 GB Macs. |
| **G. Verify Rosetta 2 detection** | `sysctl -n machdep.cpu.brand_string` (should contain “VirtualApple”) or `defaults read NSGlobalDomain CGDisplayShowAllDisplays` | Confirms you are running under Rosetta (x86_64 → arm64). |

---  

## 4. Installation & Setup Issues

### 4.1 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M1‑M4). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta`). |
| **CrossOver** | **26.3** (licensed). |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | Apple Silicon formula (`/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree; ~10 min (M4) to build. |
| **Game** | Licensed Arknights: Endfield (installed via Gryphline launcher). |

### 4.2 Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all   # deps → fetch → patch → configure → build
```python

*If you need to troubleshoot the build:*  

- **bison** must be ≥ 3.0 and on `PATH` (`which bison`).  
- Ensure `mingw-w64` and `meson` are installed (`brew install mingw-w64 meson`).  
- The build runs under `arch -x86_64` (Rosetta) – this is required for the `#ifdef __x86_64__` int3 hack.  

### 4.3 Deploy into CrossOver

**Scripted (recommended):**  

```bash
./scripts/swap-into-crossover.sh
```bash

*What the script does:*  

1. Copies the original CrossOver.app to a staging folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑applies the `@loader_path/../../../lib64` rpath to `ntdll.so`.  
4. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
5. Removes quarantine attributes (`xattr -drs com.apple.quarantine`).  

**Manual method** (for audit): see [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md).  

### 4.4 Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

*Key settings applied:*  

| Setting | Key | Value |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal` (or `dxmt`/`dxvk` if you prefer) |
| DLSS (MetalFX) | `D3DM_ENABLE_METALFX` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High‑Resolution Mode | – | **off** (prevents white screen) |

### 4.5 Launch the Game

*Preferred:* **Gryphline launcher → “Launch with DirectX 11”** (dropdown next to Start).  

*Alternative:* Direct command line:  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---  

## 5. Runtime & Performance Problems

| Symptom | Likely Cause | Fix |
|---|---|---|
| **CPU pegged at 100 %** (single core) | Rosetta 2 JIT translation + Unity IL2CPP main thread. | Close background apps, enable **MSync** in bottle settings, consider lowering graphics settings. |
| **Temperature ~90 °C** (actively cooled Mac) | Sustained CPU load under Rosetta. | Use a **MacBook Pro** or **Mac Studio**; avoid MacBook Air (no active cooling). |
| **Swap pressure / stutter** | Unified memory contention (5‑6 GB GPU allocation). | Close browsers, Discord, Creative Cloud; lower **Texture Quality** to *Medium* or *Low*. |
| **White / blank screen** | Game running in Vulkan/DX12; CrossOver’s bundled MoltenVK/DXVK cannot handle the shader compilation. | **Force DirectX 11** (`-force-d3d11` or launcher dropdown). |
| **Black screen after FPS/V‑Sync change** (Vulkan) | Swapchain recreation bug in bundled MoltenVK 1.2.10. | Install **MoltenVK 1.4.2** (or patched version) via `scripts/build-moltenvk.sh` and re‑deploy. |
| **Vulkan mode: black screen after teleport** | GPU hang → WindowServer killed. | Use patched MoltenVK or stay in DirectX 11. |
| **High‑Resolution Mode** → white screen | Known bug – disables pixel doubling. | Keep **High‑Resolution Mode OFF**. |
| **Performance on 16 GB Mac** | Memory‑pressure freeze (swap > 6 GB). | Quit heavy apps, lower **Texture Quality**, enable **MSync**, and consider **Low** graphics preset. See [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). |

### 5.1 Performance‑Tuning Checklist

1. **Close all non‑essential apps** (browsers, chat, Creative Cloud).  
2. **Set graphics to “Very Low”** or custom low‑draw‑call settings.  
3. **Enable MSync** (already set by `create-bottle.sh`).  
4. **Force DirectX 11** (launcher dropdown).  
5. **Set render scale** to 70‑80 % if you see VRAM pressure.  
6. **Enable DLAA** (DLSS‑style) for sharper image without extra GPU load.  
7. **Monitor** with `top`, `vm_stat`, `memory_pressure`, and `ioreg -r -d 1 -c IOAccelerator`.  

---  

## 6. Configuration & Environment Issues

| Issue | Description | How to Fix |
|---|---|---|
| **CrossOver version mismatch** | Swapped Wine ABI must match CrossOver version (26.3). | Install CrossOver 26.3; re‑run `swap-into-crossover.sh`. |
| **Bundle signature broken** | After module swap, macOS flags the app as “damaged”. | Run `./scripts/swap-into-crossover.sh` again (re‑seals) or manually `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **Quarantine attribute** | macOS blocks execution of the patched app. | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. |
| **Missing `LC_RPATH` in ntdll.so** | `cxcompatdb.so` fails to load, causing D3DMetal init failure (`80004005`). | The swap script adds `@loader_path/../../../lib64` with `install_name_tool`. Verify with `otool -l ntdll.so | grep rpath`. |
| **Wrong graphics backend** | Bottle set to `Auto` or `DXVK`; game defaults to Vulkan. | In CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics** → select **D3DMetal** (or `dxmt`). |
| **Launcher not using DirectX 11** | Launcher defaults to Vulkan; the “Launch with DirectX 11” option not selected. | Click the dropdown next to **Start** → choose **Launch with DirectX 11**. |
| **Game updates reset renderer** | After a patch, Endfield may revert to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher; the setting is saved in `Software\Gryphline\Endfield`. |
| **`PROTON_ENABLE_INT3_HACK=1` not honored** | Process name gate (`Endfield.exe`/`EM‑Win64‑Shipping.exe`) does not match. | Launch via the **Gryphline launcher** (ensures correct process name) or set the env var before launching: `PROTON_ENABLE_INT3_HACK=1 ./scripts/launch-endfield.sh`. |

---  

## 7. Debugging Procedures

1. **Enable detailed logging**  

   ```bash
   CX_LOG="$HOME/debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
   ./scripts/launch-endfield.sh --debugmsg "+process,+module,+seh,+unwind,+loaddll,+threadname" > "$CX_LOG" 2>&1
```bash

   *Key channels:* `+process`, `+module`, `+seh`, `+unwind`, `+loaddll`, `+threadname`.  

2. **Capture a failure log** (useful for issue reports)  

   ```bash
   ./scripts/01-capture-failure.sh
```bash

   The script runs the game, captures `cxlog.txt`, and stores it under `~/endfield-debug/`.  

3. **Inspect the three patched modules**  

   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
   file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

4. **Check for missing DLLs**  

   ```bash
   otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

   Look for `libgnutls.30.dylib` – if missing, the `LC_RPATH` fix is not applied.  

5. **Run a “dry‑run” of the swap script** (no actual sign) to see what files are being copied:  

   ```bash
   ./scripts/swap-into-crossover.sh --dry-run
```bash

6. **Validate the bundle signature**  

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
   spctl -a -vv /Applications/CrossOver_Endfield_Patch.app
```bash

   The app must verify cleanly before the first launch.  

---  

## 8. Log Analysis Guidance

- **`cxlog.txt`** – the primary log. Search for:  

  - `EXCEPTION_ACCESS_VIOLATION` – indicates the protector fault.  
  - `collided unwind` – shows the SEH recursion loop.  
  - `stack overflow` – confirms the loop reached the guard page.  

- **Typical flow (successful launch):**  

  1. `wineloader` → `wineserver` → `wine` → `Endfield.exe`.  
  2. `EndfieldBase.dll` loads → **no** `EXCEPTION_ACCESS_VIOLATION`.  
  3. ACE modules (`ACE-Service64.exe`, `ACE-Setup64.exe`) load → **no** “driver error 13”.  
  4. Game reaches **login screen** → **success**.  

- **Common failure pattern:**  

```text
  seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
  seh:unwind_exception_handler detected collided unwind
  err:virtual:virtual_setup_exception stack overflow 1984 bytes …
```javascript

  This sequence means the protector tried to jump to an unmapped address, the SEH handler re‑entered itself repeatedly, and finally exhausted the stack.  

- **How to differentiate stage‑1 vs stage‑2 failures:**  

  *Stage‑1* (protector) – appears **before** any ACE module loads; logs show only `EndfieldBase.dll` and `Endfield.exe`.  
  *Stage‑2* (ACE) – logs contain `ACE-Service64.exe`, `ACE-Setup64.exe`, and messages about `ntoskrnl.exe` functions.  

---  

## 9. System‑Requirements Troubleshooting

| Requirement | Check | Fix |
|---|---|---|
| **Apple Silicon** | `uname -m` → `arm64`. | Use an M‑series Mac; Intel Macs are unsupported. |
| **macOS version** | `sw_vers`. | Must be **15** (Sequoia) or newer. |
| **Rosetta 2** | `softwareupdate --install-rosetta`. | Install if missing. |
| **CrossOver version** | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString`. | Must be **26.3** (or 26.2/27‑preview). |
| **Wine arch** | `file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver`. | Must be **x86_64** (Rosetta). |
| **Disk space** | `df -h /`. | Keep at least **5 GB** free for the build tree and bottle. |
| **Memory** | `sysctl -n hw.memsize`. | 16 GB is the minimum; 24 GB is recommended for smoother play. |
| **GPU** | `ioreg -r -d 1 -c IOAccelerator | grep "model"` | Any Apple‑silicon GPU works; performance is CPU‑bound. |

---  

## 10. Integration & Compatibility Issues

| Area | Issue | Resolution |
|---|---|---|
| **Graphics backend** | Game defaults to Vulkan → white screen. | Force **DirectX 11** (`-force-d3d11` or launcher dropdown). |
| **MoltenVK version** | Bundled 1.2.10 → black screen after FPS change. | Install **MoltenVK 1.4.2** (or patched version) via `scripts/build-moltenvk.sh`. |
| **GPTK4 upgrade** | GPTK 4 adds Metal 4 and DLSS‑via‑MetalFX. | Download GPTK 4 from Apple, apply via `swap-into-crossover.sh` (set `GPTK_DIR` to the mounted DMG’s `redist/lib/external`). Keep the patched Wine modules; re‑sign the bundle. |
| **32‑bit support** | `win32on64` requires custom patched clang/LLVM. | Use `brew install gcenx/wine/cx-llvm` (if available) or compile bundled clang/llvm from the CrossOver source tarball. |
| **Code‑signing / SIP** | Ad‑hoc signature may be blocked if the bundle carries a `com.apple.provenance` xattr. | Remove quarantine (`xattr -drs com.apple.quarantine …`) and re‑sign the outer bundle (`codesign --force --sign - …`). |
| **Launcher vs direct launch** | Direct `Endfield.exe` may ignore the “Launch with DirectX 11” setting. | Prefer the **Gryphline launcher**; it sets the working directory and passes `-force-d3d11`. |
| **CrossOver updates** | New CrossOver version may change Wine ABI, breaking the patched modules. | Keep a copy of the **patched bundle** (`CrossOver_Endfield_Patch.app`) and re‑apply the swap script after any CrossOver upgrade. |

---  

## 11. Escalation & Support Contact Information

| Issue Type | Where to Get Help |
|---|---|
| **Build / compilation problems** | Open an issue on the **Endfield_FineWine** GitHub repository (include `build-wine.sh` output and `cxlog.txt`). |
| **Runtime crashes / protector fault** | Post the relevant portion of `cxlog.txt` (the protector loop) on the **Endfield_FineWine** issue tracker. |
| **Graphics / performance problems** | Use the **#graphics** channel on the project’s Discord (or the GitHub Discussions tab). |
| **CrossOver‑specific bugs** | Contact **CodeWeavers Support** (https://support.codeweavers.com) – reference the CrossOver version and the fact you are using a custom‑patched Wine. |
| **Apple‑level SIP / quarantine** | Apple Support (https://support.apple.com) – ask about “System Integrity Protection” and “quarantine attributes” for third‑party apps. |
| **General compatibility questions** | The **Endfield_FineWine** Discord server (invite link in the repo README) – active community with many experienced testers. |

**When reporting an issue, include:**  

1. macOS version and hardware (e.g., “MacBook Pro 14‑inch, M4 Pro, 24 GB”).  
2. CrossOver version and Wine base version.  
3. Full log excerpt (at least the lines around the failure).  
4. Steps you have already tried (e.g., “re‑signed the bundle”, “installed MoltenVK 1.4.2”).  

---  

### Final Note

The Endfield_FineWine project is a **community‑driven compatibility effort**. All patches are LGPL‑2.1‑or‑later (Wine) or dw‑proton derived, and the source code is published for audit. Follow the steps above, keep your logs, and feel free to reach out on the project’s communication channels if you hit a wall. Good luck, and enjoy playing Arknights: Endfield on your Apple Silicon Mac!
