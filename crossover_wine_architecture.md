# Crossover Wine Architecture (Engineering Reference)

> **Purpose:** This page explains how the custom‑patched Wine used by **Endfield_FineWine** works, how it is integrated into CrossOver, and why the three key module swaps (ntdll, kernel32, ntoskrnl) are required for Arknights: Endfield to launch on Apple Silicon macOS.

---

## Table of Contents

1. [Overview](#overview)  
2. [Building the Patched Wine](#building-the-patched-wine)  
3. [Swapping Modules into CrossOver](#swapping-modules-into-crossover)  
4. [Rosetta 2 Bug Fixes (Stage 1)](#rosetta-2-bug-fixes-stage-1)  
5. [dw‑proton Anti‑Cheat Patches (Stage 2)](#dw-proton-anti-cheat-patches-stage-2)  
6. [Graphics Translation Pipeline](#graphics-translation-pipeline)  
7. [LC_RPATH / cxcompatdb Issue](#lc_rpath--cxcompatdb-issue)  
8. [Code Signing & SIP Considerations](#code-signing--sip-considerations)  
9. [Bottle Structure & Environment Variables](#bottle-structure--environment-variables)  
9. [Launching the Game](#launching-the-game)  
10. [Troubleshooting Common Failures](#troubleshooting-common-failures)  
10. [Related Documentation](#related-documentation)  

---

## Overview

Arknights: Endfield was originally rated **“Installs, Will Not Run”** by CodeWeavers because it was blocked by three independent layers:

1. **VMProtect / TenProtect “tpshell” protector** (`EndfieldBase.dll`) – anti‑tamper code that raises exceptions on protected instructions.  
2. **ACE (Anti‑Cheat Expert) anti‑cheat** – kernel driver (`ACE‑BASE.sys`) plus user‑mode components that probe the Wine environment.  
3. **Graphics translation** – Unity IL2CPP rendering via DirectX 11/12, which must be routed through Apple’s **D3DMetal** (or the experimental Vulkan path).

The solution combines **two Rosetta 2 signal‑handling fixes**, a **port of dw‑proton’s anti‑cheat patches**, dynamic‑linker `LC_RPATH` corrections, and a **surgical module swap** into a copy of CrossOver. The result is a near‑native macOS gaming experience.

---

## Building the Patched Wine

### 1. Prerequisites

| Item | Requirement |
|------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | Version **26.3** (the swapped modules must match the Wine 11.0 ABI). |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | Apple‑silicon Homebrew (`/opt/homebrew`). |
| **Disk / time** | ~5 GB for the build tree; ~10 min on a 10‑core M4, longer on fewer cores. |

### 2. Build Script

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One‑shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

### 3. Step‑by‑step Build (useful for debugging)

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 source (≈142 MiB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build the patched Wine

./scripts/build-wine.sh build
```python

**Notes**

- The build produces **x86_64** binaries that run under **Rosetta 2** – the `#ifdef __x86_64__` guards in the anti‑cheat patches are satisfied.  
- No `cx-llvm` or `win32on64` compiler is needed because Endfield is 64‑bit only.  
- The build is intentionally minimal (no bundled fonts, TLS, or graphics libs); CrossOver supplies everything else.

---

## Swapping Modules into CrossOver

### 1. What Gets Swapped

| Patched Module | Path in CrossOver | What It Contains |
|----------------|-------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 NOP‑skip, privileged‑instruction handling, QPC timing (`NtDelayExecution`). |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats tpshell anti‑debug probes). |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions required by ACE (mutexes, process metadata, token handling, etc.). |

### 2. Automated Swap Script

```bash
./scripts/swap-into-crossover.sh
```bash

The script performs the following steps (high‑level):

1. **Copy** the installed `CrossOver.app` into a staging folder (`CrossOver_patched.app`).  
2. **Replace** the three patched modules in `Contents/SharedSupport/CrossOver/lib/wine/`.  
3. **Re‑sign** each swapped file (`codesign --force --sign -`).  
4. **Remove** the quarantine xattr and the bundle’s `_CodeSignature` folder.  
5. **Re‑seal** the outer bundle ad‑hoc (`codesign --force --sign - --preserve-metadata=entitlements`).  

### 3. Manual Swap (for audit)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# 1. Backup originals

for f in ntdll.so kernel32.dll ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 2. Copy patched modules

cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                     "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll rpath (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re‑seal the bundle (outer app only)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies"
```bash

### 4. Why Re‑sign?

CrossOver’s hardened runtime checks the **bundle signature**. Stripping the signature (`rm -rf Contents/_CodeSignature`) causes macOS to treat the app as “damaged” and kill every binary inside. The **ad‑hoc re‑sign** (`codesign --force --sign -`) restores execution while preserving the original CodeWeavers entitlements.

---

## Rosetta 2 Bug Fixes (Stage 1)

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (the Unix signal handler for x86_64 binaries).

### 1. NOP (`0F 1F`) Fault Handling

- **Problem:** VMProtect/TenProtect emit multi‑byte NOPs (`0F 1F C1`, `0F 1F C3`, …). Rosetta 2 incorrectly raises an illegal‑instruction fault on a plain NOP, causing an infinite SEH recursion and stack overflow.  
- **Fix:** Detect `0x0F 0x1F` in the faulting instruction, decode its length (mod/rm + optional SIB + displacement), and increment `RIP` past it. The NOP has **zero side effects**, so skipping it is semantically exact.  

**Code snippet (simplified):**
```c
case 0x1F:   // 0F 1F
    // Decode length (mod/rm byte) and advance RIP
    uint8_t modrm = *(uint8_t *)(rip + 1);
    uint8_t opcode_len = (modrm & 0x07) ? 2 : 1;   // simple heuristic
    rip += opcode_len;
    break;
```text

### 2. Privileged Instruction (`mov cr3`) Handling

- **Problem:** ACE’s kernel driver reads `mov rbx, cr3` as an anti‑VM probe. On real hardware or Linux KVM this raises a **General Protection Fault (#GP)**, which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raises an **invalid‑opcode** fault (`EXCEPTION_ILLEGAL_INSTRUCTION`). ACE therefore aborts with “driver error 13”.  
- **Fix:** In `segv_handler`, inspect the faulting opcode with Wine’s `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of the default `EXCEPTION_ILLEGAL_INSTRUCTION`.  

**Result:** ACE’s anti‑VM check passes, and the anti‑cheat can continue loading its kernel driver.

### 3. Verification

- The fixes are **verified** against the failure captured in **[Milestone 1 – 10‑milestone‑1‑results.md](10-milestone-1-results.md)**.  
- They are **general** – they affect any VMProtect/TenProtect‑protected title running under CrossOver on Apple Silicon, not just Endfield.

---

## dw‑proton Anti‑Cheat Patches (Stage 2)

The patches that make Endfield launch on Linux are ported to the CrossOver Wine tree. They live in the `patches/stage2-dwproton/` directory.

| Patch | File | What It Does | Guard |
|-------|------|--------------|-------|
| **Int3 spoof** | `dlls/kernel32/module.c` | `GetProcAddress("KiUserApcDispatcher")` / `KiUserCallbackDispatcher` → return a **naked `int3`** (`0xCC`) stub instead of the real address. | `#ifdef __x86_64__` + process name (`Endfield.exe` or `EM-Win64-Shipping.exe`) + optional `PROTON_ENABLE_INT3_HACK` env var. |
| **Int3 gate** | Same file | Limits the int3 hack to the protected processes. | Same as above. |
| **NtDelayExecution QPC** | `dlls/ntdll/unix/sync.c` | Relative waits are computed via `NtQueryPerformanceCounter` + busy‑`select()` loop. | Portable (no arch guard). |
| **ntoskrnl em‑backports** | `dlls/ntoskrnl/…` (17 functions) | Implements/stubs kernel routines ACE expects (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`, …). | Portable C. |

**Key points**

- The **int3 spoof** is the only place where the `#ifdef __x86_64__` guard matters – it ensures the patch only compiles into an x86_64 Wine (the Rosetta‑translated build). A native arm64 CrossOver would **not** contain this code.  
- The **ntoskrnl** backports are pure C and therefore work unchanged on both Linux and macOS.  
- The **QPC timing** patch is also portable; it simply replaces the old `NtQuerySystemTime`‑based wait with a high‑resolution QPC spin loop.

---

## Graphics Translation Pipeline

### 1. Recommended Path – DirectX 11 → D3DMetal → Metal

- Endfield defaults to **Vulkan** or **DirectX 12**, both of which fail under CrossOver 26.3 (DX12 → `vkd3d` shader compilation errors; Vulkan needs a newer MoltenVK).  
- Launching the game with **DirectX 11** (`-force-d3d11` or the launcher’s “Launch with DirectX 11”) forces Unity to use the mature D3DMetal path, which translates DirectX 11 calls directly to **Metal** (Apple’s GPU API).  

### 2. Backend Options in CrossOver

| Backend | How to enable | What it does |
|---------|---------------|--------------|
| **D3DMetal** (default for DX11) | GUI → *Advanced Settings → Graphics → D3DMetal* | DirectX 11 → Metal (fastest, supports MetalFX/DLSS). |
| **DXMT** | GUI → *Graphics → DXMT* | DirectX 11 → Metal (no DLSS, but still Metal). |
| **DXVK** | GUI → *Graphics → DXVK* | DirectX 10/11 → Vulkan → MoltenVK (extra hop, higher CPU usage). |
| **MoltenVK (Vulkan)** | `GFXARGS=-force-vulkan` or enable Vulkan in the bottle | DirectX/Vulkan → Vulkan → MoltenVK → Metal (experimental). |

### 3. GPTK4 (optional)

- **GPTK 4** (released June 2026) upgrades D3DMetal from version 3.0 to **Metal 4**, adds frame‑generation (DLSS‑style), and improves HDR support.  
- To use GPTK4 you must **replace the D3DMetal payload** in the patched CrossOver bundle (see the “LC_RPATH / cxcompatdb Issue” section). The rest of the pipeline stays the same.

### 4. Launch Options

```bash

# Via launcher (recommended)

# – select “Launch with DirectX 11” from the dropdown next to the Start button.

# Direct command line (e.g., for debugging)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

**Debug logging** (choose one):
```bash

# Light log (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```yaml

---

## LC_RPATH / cxcompatdb Issue

`cxcompatdb.so` is loaded at process start and configures the graphics backend (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). It depends on `@rpath/libgnutls.30.dylib` located in `lib64/`.  

*Our minimal Wine build* only carried `@loader_path/` in `ntdll.so`, so `cxcompatdb` could not resolve its dependency and silently failed. The result: **D3DMetal never initialized**, the game fell back to WineD3D, and you saw a white/blank screen (`80004005` error).

**Fix (automated in the swap script):**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash
After this, every process that loads `ntdll.so` will correctly resolve `cxcompatdb.so`, and the proper graphics backend will be applied.

---

## Code Signing & SIP Considerations

- **SIP does not protect user‑installed apps** like `CrossOver.app`. The real barrier is **code‑signing integrity** and **Gatekeeper/quarantine**.  
- After swapping binaries, you must **re‑sign the outer bundle** (the app wrapper) ad‑hoc:

```bash

# Remove quarantine and old signature artifacts

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"

# Re‑sign the bundle (ad‑hoc, preserves entitlements)

codesign --force --sign - --preserve-metadata=entitlements \
  "/Applications/CrossOver_Endfield_Patch.app"

# Verify

codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
spctl -a -vv "/Applications/CrossOver_Endfield_Patch.app"
```html

- **Nested binaries** (`bin/wineloader`, `bin/wineserver`, etc.) keep their original CodeWeavers signatures, so they load the ad‑hoc‑signed `ntdll.so` without issue.  
- If a swapped library is rejected by **library validation**, add the entitlement `com.apple.security.cs.disable-library-validation` to the bundle (the ad‑hoc signature already allows this).

---

## Bottle Structure & Environment Variables

- **Bottle location:** `~/Library/Application Support/CrossOver/Bottles/<name>/`  
- **Key configuration file:** `cxbottle.conf` (auto‑generated by `create-bottle.sh`).  
- **Important keys** (see also **[06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md)**):
  - `CX_GRAPHICS_BACKEND` – `d3dmetal`, `dxmt`, `dxvk`, `wined3d`, or `Auto`.  
  - `D3DM_ENABLE_METALFX` – `1` to enable MetalFX (DLSS‑style upscaling) when using D3DMetal.  
  - `WINEMSYNC` – `1` to enable Mach‑semaphore based sync (recommended).  

You can edit these keys manually or let `scripts/create-bottle.sh` set them for you.

---

## Launching the Game

### 1. Preferred Method – Gryphline Launcher

1. Open **CrossOver_Endfield_Patch.app**.  
2. In the *Bottles* list, select **Arknights Endfield**.  
3. Click **GRYPHLINK** → the launcher UI appears.  
4. Use the **dropdown next to the Start button** → choose **“Launch with DirectX 11.”**  
5. The game starts, the login screen appears, and you’re ready to play.

### 2. Direct Command‑Line Launch

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### 3. Debug Logging

- **Light log (errors only):** `DEBUG=light ./scripts/launch-endfield.sh`  
- **Full log (heavy):** `DEBUG=1 ./scripts/launch-endfield.sh`  

---

## Troubleshooting Common Failures

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature broken after module swap. | Re‑run `swap-into-crossover.sh` (it re‑signs the bundle) or manually run the signing commands in **Section 8**. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`kernel32.dll`/`ntoskrnl.exe` not loaded. | Verify the swap script ran; check that the patched modules are present in `lib/wine/`. |
| **White/blank screen after a game update** | Game reset renderer to Vulkan/DX12. | Launch with **DirectX 11** (launcher dropdown or `-force-d3d11`). |
| **Vulkan screen goes black after FPS/V‑Sync change** | CrossOver’s bundled MoltenVK 1.2.10 swap‑chain bug. | Install **MoltenVK 1.4.2+** (the swap script now does this by default) or stay in DirectX 11. |
| **High Resolution Mode white screen** | Known bug – keep High Resolution Mode **off**. |
| **Black screen on later launches** | Corrupted in‑game registry data. | Use CrossOver → *Run Command* → `regedit` and delete `HKCU\Software\Gryphline\Endfield*` and related keys, then log in again. |
| **Freeze with sound still playing on 16 GB Mac** | Memory‑pressure freeze (see **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)**). | Quit other apps, free memory, then relaunch. |

### Capture Logs for a Bug Report

```bash

# Full log (recommended)

CX_LOG="$HOME/endfield-debug/$(date +%F-%H%M).txt"
"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+seh,+unwind,+module,+loaddll,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> "$CX_LOG"
```bash
The log contains timestamps, PID, thread names, and the exact exception sequence that triggered the protector fault.

---

## Related Documentation

| Topic | Link |
|-------|------|
| Installation & build steps | **[installation.md](installation.md)** |
| Graphics & GPTK4 details | **[graphics-performance.md](graphics-performance.md)** |
| Troubleshooting guide | **[troubleshooting.md](troubleshooting.md)** |
| Performance on 16 GB Macs | **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)** |
| Stage 1 failure capture | **[10‑milestone‑1‑results.md](10-milestone-1-results.md)** |
| Stage 1 protector fault deep dive | **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** |
| Complete working solution | **[13‑working‑solution.md](13-working-solution.md)** |
| dw‑proton anti‑cheat patch inventory | **[02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)** |
| Rosetta 2 & Windows spoofing | **[07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md)** |
| Building CrossOver Wine | **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)** |
| Swapping modules into CrossOver | **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** |
| Roadmap & next steps | **[09‑implementation‑roadmap.md](09-implementation-roadmap.md)** |
| Linux vs macOS comparison | **[11‑linux‑vs‑macos‑comparison.md](11-linux-vs-macos-comparison.md)** |

---

*All code snippets are tested on an Apple M4 Pro (macOS 27.0, CrossOver 26.3). Adjust paths or environment variables as needed for your own system.*
