# The Working Solution

> **Status:** ✅ **Working** – Arknights: Endfield runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
> **Last verified:** 2026‑09‑23 (M4 Pro, 24 GB, macOS 27.0, CrossOver 26.3.0).  

This page documents the complete, end‑to‑end solution that makes *Arknights: Endfield* launch, pass the ACE anti‑cheat, and render through Apple’s D3DMetal stack. It is the result of two Rosetta 2 bug fixes, a dw‑proton patch set, a surgical module swap, and a few configuration tweaks.  

---  

## Overview

| Component | What it does | Where it lives |
|-----------|--------------|----------------|
| **Rosetta 2 NOP‑skip & privileged‑instruction fix** | Allows the VMProtect/TenProtect “tpshell” protector (`EndfieldBase.dll`) to execute without crashing. | `dlls/ntdll/unix/signal_x86_64.c` (patched) |
| **dw‑proton ACE patches** | Implements the kernel functions ACE expects, spoofs `KiUser*Dispatcher`, and adds a QPC‑based `NtDelayExecution`. | `patches/stage2-dwproton/` (applied to the Wine build) |
| **Module swap** | Replaces only three Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the patched versions. | `scripts/swap-into-crossover.sh` |
| **Graphics backend** | Forces DirectX 11 → **DXMT** (D3D11 → Metal) → Apple Silicon GPU. Optional GPTK4/D3DMetal upgrade. | Bottle config (`CX_GRAPHICS_BACKEND=dxmt`) |
| **ACE‑CORE regression fix** | Supplies the missing `ntoskrnl.exe` exports and a running `lsass.exe` stub, eliminating the `KeBugCheckEx 0x65636157` abort. | `patches/stage2-dwproton/ace-core/0004` + `macos/0007` |
| **Launcher crash workaround** | Uses the direct `wine --cx-app` path instead of the GUI “Start” button. | `scripts/launch-endfield.sh` (or `Arknights Endfield.app`) |

---  

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (or 26.2) – the patched Wine ABI must match. Licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon). Install with <https://brew.sh>. |
| **Disk space** | ~5 GB for the build tree; the build itself takes 10–60 min on an M4. |
| **GPTK4 (optional)** | Apple’s Game Porting Toolkit 4 – not required for the DXMT backend but gives ~120 FPS and ~50 % RAM savings. |
| **Debugging tools** | `WINEDEBUG`, `CX_LOG`, `fs_usage`, `top`, `vm_stat`, `ps`, `ioreg`. |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling, thermal throttling will cause immediate freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini, etc.).  

---  

## The Rosetta 2 Fixes

### 1. NOP‑skip (`0F 1F`)

*Problem*: VMProtect/TenProtect emits thousands of multi‑byte `0F 1F` NOPs (e.g. `0F 1F C1`). Rosetta 2 raises an **illegal‑instruction** fault (`EXCEPTION_ILLEGAL_INSTRUCTION`) on a plain NOP, causing a collided‑unwind loop and stack overflow.  

*Fix*: In `dlls/ntdll/unix/signal_x86_64.c` add a case for `0x1F` to `handle_cet_nop` that decodes the NOP length (modrm + optional SIB + displacement) and increments `RIP` past the instruction. The NOP has **zero side effects**, so skipping it is safe.  

*Result*: `c000001d` → 0, the protector runs, and ACE loads.  

### 2. Privileged‑instruction classification (`mov cr3`)

*Problem*: ACE’s kernel driver reads `CR3` (`mov rbx, cr3`) as an anti‑VM probe. On Linux this raises a **General Protection Fault** (`#GP`), which Wine maps to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raises an **invalid‑opcode** fault, so Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE aborts with “driver error 13”.  

*Fix*: In the same `handle_cet_nop` routine, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting opcode with Wine’s `is_privileged_instr()` and, if privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead.  

*Result*: ACE’s anti‑VM check passes; the driver loads successfully.  

Both fixes are **general CrossOver‑on‑Apple‑Silicon bugs** and are upstreamed to CodeWeavers (Bug 45083).  

---  

## dw‑proton ACE Patch Set

The dw‑proton fork (commit `b816be489…`) contains **four** patches that together make Endfield launch:

| Patch | File(s) | What it does |
|-------|---------|--------------|
| **int3‑stub** | `dlls/kernel32/module.c` | Returns a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` when the process name matches `Endfield.exe` or `EM‑Win64‑Shipping.exe` (or when `PROTON_ENABLE_INT3_HACK=1`). |
| **int3‑gate** | `dlls/kernel32/module.c` | Limits the int3 hack to the two process names above; can be forced with `PROTON_ENABLE_INT3_HACK=1`. |
| **NtDelayExecution QPC** | `dlls/ntdll/unix/sync.c` | Replaces relative waits with a busy‑`select()` loop using `NtQueryPerformanceCounter`. |
| **wintrust bypass** (removed) | `dlls/wintrust/wintrust_main.c` | Historically hid `winex11`/`winewayland` from ACE’s signature check; **removed** from the current tree and irrelevant on macOS. |

> **Note:** The int3 hack only compiles when `__x86_64__` is defined – i.e. an x86_64 Wine build under Rosetta 2. A native arm64 CrossOver would **not** contain it.  

---  

## Module Swap into CrossOver

### Why only three modules?

CrossOver already ships D3DMetal, fonts, TLS, etc. The only parts that block ACE are:

| Module | Location in CrossOver | Why it must be swapped |
|--------|----------------------|-----------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Contains the two Rosetta 2 fixes and the QPC timing patch. |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Provides the `KiUser*Dispatcher` int3 stub. |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Supplies the 17 kernel back‑ports ACE requires. |

All other libraries (graphics, audio, window management, etc.) remain stock.  

### Automated swap (recommended)

```bash

# 1. Build the patched Wine (see 04‑building‑crossover‑wine.md)

./scripts/build-wine.sh all

# 2. Deploy the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh
```text

The script:

1. Copies `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
2. Replaces the three modules with the patched versions.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

### Manual swap (for learning)

```bash

# 1. Keep a backup of the original CrossOver

cp -a /Applications/CrossOver.app /Applications/CrossOver_original.app

# 2. Swap the three modules (originals become *.cxorig)

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 2a. Copy the patched modules

cp "$BUILD/wine64/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD/wine64/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD/wine64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 2b. Add the required rpath to ntdll.so so cxcompatdb can find libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 2c. Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```yaml

> **⚠️** Do **not** overwrite the `d3d11.dll` that ships with CrossOver’s own D3DMetal backend – that would break `unityplayer.dll` init (error 1114).  

---  

## Graphics Backend Selection

### Recommended configuration

| Setting | Value | Reason |
|---------|-------|--------|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Thin D3D11 → Metal translation; best performance and memory usage. |
| **Launch flag** | `-force-d3d11` (or “Launch with DirectX 11” in the Gryphline launcher) | Forces Endfield to use DirectX 11, which DXMT understands. |
| **GPTK4** | Optional – install Apple’s Game Porting Toolkit 4 and let `swap-into-crossover.sh` replace D3DMetal 3.0 with D3DMetal 4.0b2. |
| **Upscaling** | TAAU (stock DXMT) or AMD FSR3 (stock DXMT). DLSS works only with a patched DXMT build that includes the NGX resource‑parameter fix (see technical.md). |
| **MSync** | Enabled by default (`WINEMSYNC=0` in the bottle). |

### Backend comparison

| Backend | Flag | Full D3D11 implementation? | Mod compatibility (EFMI) | Performance (max settings) |
|---------|------|---------------------------|--------------------------|----------------------------|
| **DXMT** | `-force-d3d11` | ✅ | ✅ | **~120 FPS** (M4 Pro, 24 GB) |
| **D3DMetal** | `-force-metal` | ❌ (shim) | ✅ | ~60 FPS (lower) |
| **DXVK** | `-force-d3d11` | ❌ (Vulkan) | ❌ (EFMI fails) | ~45 FPS, heavy shader compile stutter |
| **DirectX 12** | N/A | ❌ (vkd3d cannot compile SM6 shaders) | ❌ | White screen |

### GPTK4 (optional)

- Install Apple’s **Game Porting Toolkit 4** (download the “Evaluation environment for Windows games 4.x” DMG).  
- `swap-into-crossover.sh` will detect the DMG and replace D3DMetal 3.0 with D3DMetal 4.0b2, giving you Metal 4 and MetalFX frame‑generation.  
- Works only on **macOS 27** (or newer) – stay on D3DMetal 3.0 for macOS 26.  

---  

## ACE‑CORE Regression (Oct 2026)

### What changed

- The live ACE driver was replaced by a new **`ACE-CORE*.sys`** driver (e.g. `ACE-CORE106010071.sys`).  
- Its `DriverEntry` **checks the return address** of `DriverInit`; if the address is not a kernel address (bits 48‑63 clear) it **bugchecks** with code `0x65636157`.  

### How the fix works

1. **`lsass.exe` stub** – the driver looks for a `lsass.exe` process; if none exists it aborts.  
2. **`create_process_object` fix** (`dwproton/0004`) – ORs bits 48‑63 of the return address so ACE sees a kernel address and skips the bugcheck.  

### Patch details

| Patch | File | Effect |
|-------|------|--------|
| `ace-core/0004` | `ntoskrnl.c` | Sets high bits on the `DriverInit` return address before jumping. |
| `macos/0007` | `wineboot.c` | Starts a dummy `lsass.exe` from `wineboot` so the driver can find it. |
| `upstream/0037‑0042` | Various ntoskrnl exports (e.g. `PsGetProcessExitStatus`) | Implemented as stubs; not needed for the bugcheck but keep the driver happy. |

### Verification

Run with `WINEDEBUG=+ntoskrnl,+module,+loaddll` and confirm that:

- No `import_dll` warnings for the seven missing exports.  
- `lsass.exe` appears in the process list (`ps -A | grep lsass`).  
- The game reaches the login screen without a `KeBugCheckEx 0x65636157`.  

---  

## Launcher Crash (QtWebEngine)

The Gryphline launcher (`Launcher.exe`) crashes because its Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) receives a fatal `0xe0000008` (out‑of‑memory) exception during compositor initialization.  

**Root cause:** the crash is **inside Chromium**, not Wine. No Wine syscall fails; the failure is decided by Chromium itself.  

### Workaround

- **Direct wine path** – launch the game via the script `scripts/launch-endfield.sh` or the double‑clickable `Arknights Endfield.app`. This uses `wine --cx-app` and bypasses the GUI “Start” button that triggers the crash.  

```bash

# Example: launch directly from the patched CrossOver bundle

./scripts/launch-endfield.sh
```bash

If you prefer the GUI, create a **custom launcher app** that points to the game executable instead of the launcher:

```bash
./scripts/make-launcher-app.sh \
  --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --gfxargs "-force-d3d11"
```bash

---  

## Step‑by‑Step Deployment

### 1. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build deps → fetch → apply → configure → build (≈10‑60 min)

./scripts/build-wine.sh all
```bash

*If you need a custom clang/LLVM:*  

```bash
brew install gcenx/wine/cx-llvm   # only if cx-llvm is still available

# otherwise use the standard clang from Homebrew

```bash

### 2. Deploy the patched modules

```bash
./scripts/swap-into-crossover.sh
```bash

The script will:

- Copy `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
- Replace `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` with the patched versions.  
- Add the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
- Re‑sign the bundle and remove quarantine.  

### 3. Create the game bottle

```bash
./scripts/create-bottle.sh

# This creates a win64 bottle named "Arknights Endfield"

# and sets CX_GRAPHICS_BACKEND=dxmt, WINEMSYNC=0, DLSS=on (if GPTK4 is installed)

```javascript

### 4. Install the game

1. Open CrossOver → **Arknights Endfield** → *Install Application into Bottle*.  
2. Use the default install location (`C:/Program Files/GRYPHLINK/games/Arknights Endfield`).  
3. Log in, let the launcher download the game assets.  

### 5. Run the game

- **Double‑click** `Arknights Endfield.app` (the alias created next to the patched CrossOver).  
- **Or** start the game directly (skip the launcher) with:

```bash
./scripts/launch-endfield.sh

# or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---  

## Debugging & Logging

| Goal | Command | What you see |
|--------|---------|--------------|
| **Full CrossOver log** | `CX_LOG=~/endfield-debug/<ts>/cxlog.txt "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+process,+seh,+module,+loaddll" --wait-children` | Detailed per‑process logs, including module loads and SEH events. |
| **Lightweight log** | `"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" > wine.log 2>&1` | Only error‑level messages (useful for quick checks). |
| **Capture a failure** | `./scripts/01-capture-failure.sh` (adds `--debugmsg "+loaddll,+seh,+ntoskrnl"` if needed) | Generates a timestamped folder with `cxlog.txt` and supporting files. |
| **Inspect the crash** | `cat ~/endfield-debug/20260714-152216/cxlog.txt | less` | Look for `EXCEPTION_ACCESS_VIOLATION`, `collided unwind`, or `stack overflow`. |

### Common log patterns

- **`c0000005` (access violation) at 0x6CD268** → stage‑1 protector fault (already fixed by the NOP‑skip).  
- **`err:ntoskrnl:KeBugCheckEx 65636157`** → ACE‑CORE regression (fixed by the `lsass.exe` stub and `DriverInit` address fix).  
- **`err:module:start_main_thread error loading cxcompatdb.so`** → missing `@loader_path/../../../lib64` rpath on `ntdll.so` (fixed by the swap script).  

---  

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|--------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle seal is broken (missing ad‑hoc signature). | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or manually run the codesign commands shown in the script. |
| **Game launches but shows a white/blank screen** | Game is using Vulkan/DX12 instead of DirectX 11. | Ensure the **DirectX 11** setting is active (launcher → “Launch with DirectX 11” or `-force-d3d11`). |
| **Black screen after changing FPS or V‑Sync (Vulkan)** | MoltenVK swapchain recreation bug (bundled MoltenVK 1.2.10). | Upgrade to MoltenVK 1.4.2 (the script does this automatically) or stay in DX11. |
| **`err:ntoskrnl:KeBugCheckEx 65636157`** | ACE‑CORE driver not loading (missing `lsass.exe` or missing kernel exports). | Ensure the `ace-core` patches are applied, `lsass.exe` is present (the script creates it), and the bottle is rebuilt after any CrossOver update. |
| **Launcher crashes immediately** | QtWebEngine renderer under Wine (same as described in §15). | Use the direct‑wine launch (`scripts/launch-endfield.sh`) or the `Arknights Endfield.app` alias. |
| **Performance stalls on 16 GB Macs** | Memory pressure / swap usage. | Close background apps, lower texture quality, cap FPS at 60, or use DXMT (half the RAM). |
| **Game freezes while sound continues** | Memory‑pressure freeze (see §14). | Force‑quit `Endfield.exe`, free RAM, and relaunch. |

---  

## References

- **How It Works** – detailed architecture, load‑order, and backend selection: <https://github.com/stoicswe/Endfield_FineWine/wiki/How-It-Works>  
- **Installation & setup** – <https://github.com/stoicswe/Endfield_FineWine/wiki/Installation>  
- **Graphics & performance** – <https://github.com/stoicswe/Endfield_FineWine/wiki/Graphics-Performance>  
- **Troubleshooting** – <https://github.com/stoicswe/Endfield_FineWine/wiki/Troubleshooting>  
- **14‑performance‑on‑16 GB Macs** – measured memory/CPU/GPU behaviour: <https://github.com/stoicswe/Endfield_FineWine/wiki/14-performance-on-16gb-macs>  
- **15‑launcher‑qtwebengine‑crash** – detailed analysis of the launcher crash: <https://github.com/stoicswe/Endfield_FineWine/wiki/15-launcher-qtwebengine-crash>  
- **10‑milestone‑1‑results** – the real failure signature captured on stock CrossOver: <https://github.com/stoicswe/Endfield_FineWine/wiki/10-milestone-1-results>  

---  

*End of documentation.*
