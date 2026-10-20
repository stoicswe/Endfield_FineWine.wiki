# dwproton_ace_patches

> **Purpose:** This page documents the **dw‑proton** patches that enable **Arknights: Endfield** to run on Apple Silicon macOS under a custom‑patched **CrossOver** Wine. It explains what the patches do, how they are built and applied, and how they integrate with the rest of the Endfield‑FineWine workflow.

---

## Table of Contents

1. [Why the patches are needed](#why-the-patches-are-needed)  
2. [The dw‑proton patch set](#the-dw-proton-patch-set)  
3. [How the patches work](#how-the-patches-work)  
4. [Building and applying the patches](#building-and-applying-the-patches)  
5. [Swapping the patched Wine into CrossOver](#swapping-the-patched-wine-into-crossover)  
6. [Creating the bottle and installing the game](#creating-the-bottle-and-installing-the-game)  
7. [Launching the game](#launching-the-game)  
8. [Verification & debugging](#verification--debugging)  
9. [Troubleshooting common failures](#troubleshooting-common-failures)  
10. [Related documentation & references](#related-documentation--references)  

---

## 1. Why the patches are needed

Arknights: Endfield uses **ACE (Anti‑Cheat Expert)**, a re‑branded **TenProtect** kernel‑driver + user‑mode anti‑cheat.  
On macOS the game must:

1. **Pass the TenProtect “tpshell” protector** (`EndfieldBase.dll`).  
2. **Load the ACE kernel driver** (`ACE-BASE.sys`).  
3. **Call a set of `ntoskrnl.exe` kernel functions** that stock Wine (and CrossOver) does **not** implement.  

If any of these steps fails, the game aborts with a driver‑error or never reaches the login screen.  
The dw‑proton patches solve the three failure points:

| Failure point | dw‑proton patch | What it fixes |
|---------------|----------------|---------------|
| **tpshell / VMProtect** | `0F 1F` NOP‑skip & privileged‑instruction (`mov cr3`) fix in `signal_x86_64.c` | Prevents Rosetta‑2 from raising spurious illegal‑instruction faults that cause a “collided unwind” loop. |
| **Missing kernel exports** | **em‑backports** (`ntoskrnl.c` / `ntoskrnl.spec`) | Implements the 18+ `ntoskrnl.exe` functions ACE calls (e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, …). |
| **Timing‑sensitive checks** | `NtDelayExecution` → QPC busy‑wait in `sync.c` | Makes relative sleeps work under Rosetta 2, avoiding ACE time‑outs. |
| **Wintrust detection** | Removed wintrust bypass (no longer needed) | Prevents ACE from seeing the Wine graphics driver as unsigned. |

> **Note:** The int3‑spoof (`KiUser*Dispatcher`) is **only compiled for x86_64** (the Rosetta‑translated build). A native arm64 CrossOver would not contain it, so the patches must be built for an x86_64 Wine binary.

---

## 2. The dw‑proton patch set

All patches live in the **`dawn-winery/wine-dwproton`** submodule (branch `base`). The current version used by Endfield is **commit `b816be489049a10453b470c6a12dcf552ea41773`** (released 2026‑01‑26).  

### 2.1 Patch family 1 – `em-backports` (`ntoskrnl.exe`)

| Patch | File(s) | Description |
|------|----------|-------------|
| **0001‑0002** | `dlls/ntoskrnl.c` | Implement `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` (non‑blocking mutex). |
| **0003‑0004** | `dlls/ntoskrnl.c` | Implement `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`. |
| **0005‑0006** | `dlls/ntoskrnl.c` | Implement `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`. |
| **0007‑0008** | `dlls/ntoskrnl.c` | Implement `MmGetVirtualForPhysical`, `PsGetContextThread`, `KeCapturePersistentThreadState`. |
| **0009‑0018** | `dlls/ntoskrnl.c` / `dlls/ntoskrnl.spec` | Additional backports (e.g. `PsGetProcessImageFileName`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`, `create_process_object` fix, etc.). |

All patches are **portable C**, no `#ifdef __x86_64__` guards, and they compile cleanly against CrossOver’s Wine 11.0 source.

### 2.2 Patch family 2 – `misc-dw` (the HACKS)

| # | Patch | File | Description |
|---|-------|------|-------------|
| **0001** | `dlls/kernel32/module.c` | **int3‑stub** for `KiUserApcDispatcher` / `KiUserCallbackDispatcher`. Returns a 4×`int3` (`0xCC`) stub instead of the real address. |
| **0002** | `dlls/kernel32/module.c` | **Gate** (`needs_int3_hack()`) – only applies when the process name is `Endfield.exe` or `EM-Win64-Shipping.exe` **and** `PROTON_ENABLE_INT3_HACK=1`. |
| **0003** | `dlls/ntdll/unix/sync.c` | **QPC‑based `NtDelayExecution`** – replaces relative waits with `NtQueryPerformanceCounter` + `select()` loop. |
| **0003‑0008** | `dlls/wintrust/wintrust_main.c` | **Wintrust bypass** – forces `err = 0` for `winex11.drv` / `winewayland.drv`. *Removed* from the current tree (macOS‑irrelevant). |
| **0005‑0008** | `dlls/ntoskrnl.c` / `dlls/ntoskrnl.spec` | Minor tweaks (e.g. `KeGetCurrentIrql` stub, `wdfldr.sys` table updates). |

> **Key point:** The int3 hack is the *only* patch that depends on the architecture guard (`#ifdef __x86_64__`). All other patches are architecture‑agnostic.

---

## 3. How the patches work

### 3.1 Rosetta‑2 NOP‑skip (stage‑1 protector fix)

- **Problem:** VMProtect/TenProtect emits **multi‑byte NOPs** (`0F 1F C1`, `0F 1F C2`, …). Rosetta 2 raises an **illegal‑instruction fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`) on any NOP, causing a *collided unwind* loop that eventually overflows the stack.  
- **Fix:** In `dlls/ntdll/unix/signal_x86_64.c` the `handle_cet_nop` function now **decodes the NOP length** (modrm + optional SIB + displacement) and **advances `RIP` past the instruction**. The NOP itself has no side effects, so skipping it is safe.  
- **Result:** The protector’s SEH handler no longer crashes; the game proceeds to ACE initialization.

### 3.3 Privileged‑instruction fix (stage‑1)

- **Problem:** ACE’s driver reads `mov rbx, cr3` (CR3 is ring‑0 only). On Linux this raises a **General Protection Fault** (`#GP`) which Wine maps to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raises an **invalid‑opcode** fault, so ACE receives the wrong exception code and aborts with “driver error 13”.  
- **Fix:** In `segv_handler` (same file as above) we inspect the faulting opcode with Wine’s `is_privileged_instr()` and, if it is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.  

### 3.4 ntoskrnl em‑backports

- The **em‑backports** are **plain C implementations** of the kernel functions ACE expects.  
- They are placed in `dlls/ntoskrnl.c` and referenced via the `ntoskrnl.exe.spec` export table.  
- The Wine loader (`loader.c`) resolves a missing export by calling `find_existing_module()`; because the em‑backports **provide the exact symbol name**, the loader can resolve the call without needing a real Windows kernel.  

### 3.5 QPC timing (`NtDelayExecution`)

- The original Wine implementation used `NtQuerySystemTime` (absolute time) for negative‑timeout waits, which can drift under Rosetta 2.  
- The dw‑proton patch replaces that branch with a **high‑resolution `NtQueryPerformanceCounter`** read, computes the remaining time in microseconds, and then spins in a `select()` loop until the target is reached.  
- This gives deterministic timing even when the underlying CPU frequency changes due to Rosetta translation.

### 3.6 Wintrust bypass (historical)

- The **wintrust bypass** (patch `0003‑dna/0018`) forced ACE to skip signature verification for `winex11.drv` / `winewayland.drv`.  
- It has been **removed** from the current dw‑proton tree (the commit that removed it is `b816be489…`).  
- On macOS the graphics driver is `winemac.drv`, so the bypass is irrelevant; the current patches rely on the **D3DMetal** backend instead.

### 3.7 The int3‑spoof (`KiUser*Dispatcher`)

- The **int3 hack** (`0xCC`) replaces the real dispatcher address with a **naked breakpoint**.  
- ACE resolves `KiUserApcDispatcher` / `KiUserCallbackDispatcher` via `GetProcAddress`; the stub short‑circuits the probe, preventing ACE from detecting the Wine environment.  
- The patch is guarded by `needs_int3_hack()` which checks:  

  ```c
  if (needs_int3_hack() &&
      (strcmp(function, "KiUserApcDispatcher") == 0 ||
       strcmp(function, "KiUserCallbackDispatcher") == 0))
```javascript

  The function also checks the environment variable `PROTON_ENABLE_INT3_HACK` (set to `1` to force it).

---

## 4. Building and applying the patches

### 4.1 Prerequisites

| Tool | Command |
|------|---------|
| Homebrew (Apple Silicon) | `brew install git bison flex mingw-w64 pkg-config` |
| CrossOver 26.3 (or newer) | Download from <https://www.codeweavers.com/crossover> |
| Xcode Command Line Tools | `xcode-select --install` |
| CrossOver‑compatible clang/LLVM | **Do NOT use `cx-llvm`** – the DIY build uses the system clang (see §4.3). |

### 4.3 Build a **64‑bit‑only** Wine (the recommended path)

```bash

# 1. Clone the CrossOver source (matching the version you have installed)

git clone https://github.com/Gcenx/winecx.git
cd winecx
git checkout crossover-wine   # or the tag that matches your CrossOver version

# 2. Install system dependencies

brew install bison gnutls freetype gnutls moltenvk meson pkg-config

# 3. Configure – note the `--enable-win64` flag (no win32on64 needed)

./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --without-quicktime --without-x

# 4. Build

make -j$(sysctl -n hw.ncpu)

# 5. Install (optional, for testing)

sudo make install
```bash

> **Why this works:** The CrossOver source is a **64‑bit‑only** Wine build. The `win32on64` compiler is unnecessary because Endfield is 64‑bit only. The system clang/LLVM from Homebrew is sufficient.

### 4.4 Apply the dw‑proton patches

```bash

# Inside the wine source directory

git checkout base                     # ensure you are on the correct branch
git pull origin base                  # get the latest base commit
git submodule update --init --recursive # fetch the dwproton submodule

# Apply the patch series (the order matters)

git am patches/stage1-macos/*.patch
git am patches/stage2-dwproton/*.patch
```bash

If any patch fails, the output will show the offending hunk. Adjust the source if needed, then re‑run `git am` for the remaining patches.

### 4.4 Re‑sign the patched bundle (mandatory on Apple Silicon)

```bash

# 1. Copy the patched binaries into a fresh CrossOver copy

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Replace the Wine binaries and libraries

cp -r build/wine64/* /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/
cp -r build/wine/* /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
cp -r build/ntoskrnl.exe /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/

# 3. Strip the quarantine attribute and re‑sign the bundle

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```html

> **Why we re‑sign:** macOS enforces a **code‑signature** on every bundle. Stripping the quarantine attribute and re‑signing with an ad‑hoc signature (`-`) lets the patched binaries load without triggering the “damaged” Gatekeeper warning.

---

## 5. Swapping the patched Wine into CrossOver

CrossOver’s architecture lets you **replace only the Wine binaries** while keeping the rest of the app (D3DMetal, GPTK, fonts, etc.) untouched.

### 5.1 Copy the patched bundle

```bash

# Make a clean copy so you can roll back if needed

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

### 5.2 Replace the Wine binaries

```bash

# 1. Replace the executable stubs

cp -r build/wine64/* /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/

# 2. Replace the Wine libraries (the three core modules)

cp build/ntdll/ntdll.so \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

cp build/kernel32/kernel32.dll \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll

cp build/ntoskrnl.exe \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### 5.3 Adjust the bundle identifier (optional but recommended)

```bash

# Change the CFBundleIdentifier so Launch Services treats this as a distinct app

/usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist
```bash

### 5.4 Re‑sign and de‑quarantine

```bash
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

---

## 5. Creating the bottle and installing the game

### 5.1 Create a new bottle

```bash

# Use the script that ships with Endfield‑FineWine

./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with:

- `CX_GRAPHICS_BACKEND = d3dmetal` (default)  
- `WINEMSYNC = 0` (MSync disabled)  
- `CX_GRAPHICS_BACKEND` can be changed later via the CrossOver GUI or by editing `cxbottle.conf`.

### 5.2 Install the game

1. Open CrossOver → **Arknights Endfield** → **Install Application into Bottle**.  
2. Point to the Windows installer you downloaded from the official site (or use the portable installer).  
3. Let the launcher download the game assets; the process may take 10‑30 minutes depending on connection speed.

### 5.3 Verify the bottle configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

You should see something like:

```bash
CX_GRAPHICS_BACKEND = d3dmetal
CX_ACTIVE_GRAPHICS_BACKEND = d3dmetal
WINEMSYNC = 0
```bash

If you need to switch to **DXMT** (the DX11→Metal path) set:

```bash
CX_GRAPHICS_BACKEND = dxmt
```bash

and re‑run `./scripts/create-bottle.sh` (or edit the config manually).

---

## 6. Launching the game

### 6.1 Preferred method – the Gryphline launcher alias

The installer creates a **double‑clickable alias** named `Arknights Endfield.app` next to the patched CrossOver bundle. It launches the Gryphline launcher via the **direct wine path**, bypassing the CrossOver GUI “Start” button that crashes the QtWebEngine renderer.

```bash
open /Applications/CrossOver_Endfield_Patch.app/Arknights\ Endfield.app
```bash

### 6.4 Direct launch (if you prefer)

```bash

# Using the script that sets the proper graphics args and cleans up wineserver

./scripts/launch-endfield.sh
```bash

Or manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
CX_ROOT="$CXR"
"$CXR/bin/wine" --bottle "$WINEPREFIX" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> **Why `-force-d3d11`?** Endfield defaults to Vulkan/DX12, which fail under CrossOver. The flag forces the Unity engine to use DirectX 11, which maps cleanly to D3DMetal/DXMT.

---

## 7. Verification & debugging

### 7.1 Capture a full log

```bash
CX_LOG=~/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt \
  ./scripts/launch-endfield.sh 2>&1 | tee ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/launch.log
```bash

- `CX_LOG` enables CrossOver’s built‑in debug channels (`+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll`).  
- For deeper insight add `WINEDEBUG=+loaddll,+seh,+ntoskrnl` to the command line.

### 7.2 Expected success markers

- `set_graphics_backend using d3dmetal as the graphics backend` in the log.  
- No `err:ntoskrnl:KeBugCheckEx 0x65636157` or `0x65636154` lines.  
- ACE services (`ACE-Service64.exe`, `ACE-Setup64.exe`) appear in the log and stay **RUNNING**.  

### 7.3 Quick sanity check

```bash

# Verify the patched ntsdll is loaded

WINEDEBUG=+loaddll ./scripts/launch-endfield.sh | grep ntdll.so

# Expected: a line containing "ntdll.so" followed by the patched hash (different from stock)

```text

---

## 8. Troubleshooting common failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver_Endfield_Patch.app is “damaged and can’t be opened”** | Bundle seal broken (missing ad‑hoc signature) or quarantine xattr present. | Delete the quarantine attribute (`xattr -drs com.apple.quarantine …`) and re‑sign with `codesign --force --sign - …`. |
| **Game shows a white/blank screen** | Game launched in Vulkan/DX12 instead of DX11. | Ensure the launcher or `launch-endfield.sh` uses `-force-d3d11`. Verify the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt` or `d3dmetal`. |
| **Error 1114 – “missing or corrupt”** | Overwritten `d3d11.dll` / `d3d12.dll` / `dxgi.dll` with the Apple‑GPTK copies. | Restore the original `lib/wine/x86_64-windows/` DLLs from a clean CrossOver copy, then re‑apply the patch. |
| **Launcher crashes immediately** | QtWebEngine/Chromium renderer under Wine (the same issue that broke the stock CrossOver launcher). | Use the **direct‑wine path** (`scripts/launch-endfield.sh` or the `Arknights Endfield.app` alias). |
| **`KeBugCheckEx 0x65636157` still appears** | The `DriverInit` return‑address fix (patch `0004`) not applied, or the `lsass.exe` stub missing. | Ensure `lsass.exe` is present (the `ace-core/0007` patch) and that the `ntoskrnl.exe` build includes the `create_process_object` fix (`0014`). |
| **Performance is low on a 16 GB Mac** | Memory pressure (swap) and CPU single‑core bottleneck. | Lower in‑game settings (Texture Quality → Medium/Low, Volumetric Fog/Cloud → Low), cap FPS to 60, and close background apps. |
| **Game crashes after a recent update** | The update reset the graphics backend to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher or add `-force-d3d11` to the launch command. |

### 8.1 Quick “reset” checklist

1. **Quit all CrossOver instances** (including `wineserver`).  
2. Delete the quarantine attribute: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`.  
3. Re‑sign the bundle: `codesign --force --sign - /Applications/CrossOver_Endfield_Patch.app`.  
4. Re‑run the bottle creation script (`./scripts/create-bottle.sh`).  
5. Launch via the **alias** (`Arknights Endfield.app`) – not the CrossOver GUI Start button.

---

## 9. Related documentation & references

| Topic | Link |
|-------|------|
| **Milestone 1 – real failure signature** | [10‑milestone-1-results.md](10-milestone-1-results.md) |
| **Stage‑1 protector fault (Rosetta NOP fix)** | [12‑stage1-protector-fault.md](12-stage1-protector-fault.md) |
| **Full working solution** | [13‑working-solution.md](13-working-solution.md) |
| **Performance on 16 GB Macs** | [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Graphics & backend selection** | [graphics-performance.md](graphics-performance.md) |
| **Troubleshooting** | [troubleshooting.md](troubleshooting.md) |
| **Implementation roadmap** | [09‑implementation-roadmap.md](09-implementation-roadmap.md) |
| **Linux vs macOS comparison** | [11‑linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) |
| **How to swap Wine into CrossOver** | [05‑swapping-into-crossover.md](05-swapping-into-crossover.md) |
| **Rosetta 2 & Windows spoofing** | [07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) |
| **Building the patched Wine** | [04‑building-crossover-wine.md](04-building-crossover-wine.md) |
| **ACE‑Core regression (Oct 2026)** | [14‑ace-core-regression.md](14-ace-core-regression.md) |
| **Launcher QtWebEngine crash** | [15‑launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) |
| **dw‑proton ACE patches** | [02‑dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| **CrossOver Wine build guide** | [04‑building-crossover-wine.md](04-building-crossover-wine.md) |
| **CrossOver bottle configuration** | [05‑swapping-into-crossover.md](05-swapping-into-crossover.md) |
| **General wiki generation** | [00‑EXECUTIVE‑SUMMARY.md](00-EXECUTIVE-SUMMARY.md) |

---

## 10. FAQs (quick reference)

| Question | Answer |
|----------|--------|
| **Do I need to rebuild CrossOver itself?** | No. Only the Wine binaries inside `CrossOver.app/Contents/SharedSupport/CrossOver` need to be swapped. |
| **Can I use the GUI “Start” button?** | No. The GUI’s Start button launches the QtWebEngine renderer, which crashes. Use the **direct‑wine path** (`scripts/launch-endfield.sh` or the `Arknights Endfield.app` alias). |
| **Will the patches break other games?** | The patches are targeted to Endfield’s ACE checks. They are safe for other games, but you should test any new game after applying them. |
| **Can I use GPTK4 instead of DXMT?** | Yes – GPTK4 upgrades the D3DMetal backend, but it does **not** affect the DXMT path. If you want DLSS via MetalFX you still need a DXMT build with the NGX fix. |
| **What if I want to run on a native arm64 CrossOver?** | The int3‑spoof patch (`#ifdef __x86_64__`) will not compile. You would need a separate ARM64‑specific int3 stub, which is not currently provided. Stick with the x86_64‑under‑Rosetta build for now. |
| **Is there a way to automate the whole process?** | Yes – the `scripts/` directory contains `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, and `launch-endfield.sh`. Run them in order; they are fully scripted. |

---

*Document generated on 2026‑09‑23. For any questions, open an issue on the Endfield_FineWine GitHub repository.*
