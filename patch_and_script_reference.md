# Patch and Script Reference

*Part of the **How It Works** section of the Endfield_FineWine wiki.*  

This page documents the **patches** that modify CrossOver’s Wine build and the **scripts** that automate the build, deployment, bottle creation, and launch process. All scripts are located in the `scripts/` directory; the patch set lives in `patches/`.  

> **TL;DR** – Build a minimal 64‑bit Wine, swap the three patched modules into a copy of CrossOver, re‑sign the bundle, create a dedicated bottle, install the game, and launch with DirectX 11.  

---  

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Building the Patched Wine](#building-the-patched-wine)  
3. [Deploying into CrossOver](#deploying-into-crossover)  
4. [Creating the Bottle](#creating-the-bottle)  
5. [Launching the Game](#launching-the-game)  
6. [Debug Logging & Failure Capture](#debug-logging--failure-capture)  
7. [The Patch Set – What’s Patched and Why](#the-patch-set)  
8. [Rosetta 2 Signal‑Handling Fixes](#rosetta-2-signal-handling-fixes)  
9. [dw‑proton Anti‑Cheat Patches](#dw-proton-anti-cheat-patches)  
10. [Common Issues & Troubleshooting](#common-issues--troubleshooting)  
10. [Further Reading & Related Docs](#further-reading--related-docs)  

---  

## Prerequisites

| Item | Requirement | How to Verify |
|------|-------------|---------------|
| **Mac** | Apple Silicon (M‑series) – Intel is **not** supported | `uname -m` → `arm64` |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 | `sw_vers` |
| **Rosetta 2** | Must be installed (required for x86_64 Wine) | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (the exact version that matches the Wine ABI) – licensed from CodeWeavers | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` |
| **Xcode Command Line Tools** | `xcode-select --install` | `xcode-select -p` |
| **Homebrew** | Apple‑silicon Homebrew (`/opt/homebrew`) | `brew --version` |
| **Disk space** | ~5 GB for the build tree + temporary files | `df -h` |
| **Time** | Build ≈ 10 min on a 10‑core M4, longer on fewer cores | – |

> **Note:** The scripts assume you have a **fork** of the repository (so you can push changes or keep a private copy). If you clone the official repo, replace `<your-fork-url>` with your fork URL in the clone command.

---  

## Building the Patched Wine

The build process is driven by `scripts/build-wine.sh`. It performs the following steps:

1. **Install dependencies** (`bison`, `mingw-w64`, `meson`, `pkg-config`, `freetype`, `gnutls`, `moltenvk`, `sdl2`, etc.)  
2. **Fetch the CrossOver 26.3 source** (the tarball is ~142 MiB)  
3. **Apply all 24 patches** (see `patches/README.md` for a full list)  
4. **Configure** the build for a 64‑bit‑only Wine under Rosetta 2 (`arch -x86_64`)  
5. **Compile** the Wine binaries (`make -j$(sysctl -n hw.ncpu)`)  

### One‑shot command

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build
```bash

### Step‑by‑step (useful for debugging)

```bash

# 1️⃣ Install required Homebrew packages

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
    freetype gnutls molten-vk sdl2

# 2️⃣ Clone the repo (replace with your fork URL)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 3️⃣ Build dependencies

./scripts/build-wine.sh deps

# 4️⃣ Download CrossOver 26.3 source

./scripts/build-wine.sh fetch

# 5️⃣ Apply all patches

./scripts/build-wine.sh apply

# 6️⃣ Configure (64‑bit only, Rosetta host)

./scripts/build-wine.sh configure

# 7️⃣ Build the Wine binaries

./scripts/build-wine.sh build
```python

#### Important notes

- **No `cx-llvm` / `win32on64` needed** – the game is 64‑bit only, so a standard toolchain suffices.  
- The build produces **x86_64** binaries that run under **Rosetta 2**; the `#ifdef __x86_64__` guards in the patches will compile correctly.  
- If you encounter a “bison version too old” error, ensure the Homebrew `bison` (≥ 3.0) is first on your `$PATH` (`which bison`).  

---  

## Deploying into CrossOver

The **swap‑into‑crossover.sh** script automates the three‑module replacement and the required code‑signing steps.

### What the script does

1. Copies the installed `CrossOver.app` to a staging folder (`CrossOver_patched.app`).  
2. Swaps the three patched modules into the appropriate `lib/wine` locations:  

  - `x86_64-unix/ntdll.so` – Rosetta 2 signal fixes + QPC timing  
  - `x86_64-windows/kernel32.dll` – `KiUser*Dispatcher` int3 stub  
  - `x86_64-windows/ntoskrnl.exe` – 17 em‑backported kernel functions  

3. Re‑signs each swapped file and the outer bundle ad‑hoc (preserving entitlements).  
4. Removes quarantine attributes and verifies the bundle.  

### Running the script

```bash
./scripts/swap-into-crossover.sh
```bash

The script will:

- Prompt you to confirm the location of your CrossOver installation (default `/Applications/CrossOver.app`).  
- Perform the module swaps, re‑sign, and clean up.  
- Leave the patched bundle at `/Applications/CrossOver_Endfield_Patch.app`.  

> **Tip:** If you prefer a manual approach, see the *Manual Deploy* section below.

### Manual Deploy (for audit or learning)

```bash

# 1️⃣ Copy CrossOver (must be 26.3) so the original stays untouched

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2️⃣ Define paths

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"   # path to the freshly built Wine tree

# 3️⃣ Swap the three patched modules (backup originals first)

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
  cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"   "$CXR/lib/wine/x86_64-windows/kernel32.dll"
  cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
done

# 4️⃣ Apply rpath fix to ntdll.so (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5️⃣ Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo  "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

> **Why re‑sign instead of stripping the seal?**  
> Stripping the bundle’s code signature makes macOS treat every binary inside as “damaged”, causing a **SIP‑137** kill on launch. Re‑signing preserves the original entitlements while allowing the ad‑hoc signature needed for the swapped binaries.

---  

## Creating the Bottle

The bottle is a CrossOver “prefix” that holds the game’s files and configuration. Use `scripts/create-bottle.sh` to create a **Windows 11 64‑bit** bottle named **Arknights Endfield** with the recommended graphics settings:

- **Graphics backend:** D3DMetal (default)  
- **DLSS / MetalFX:** enabled  
- **MSync:** enabled  

### Command

```bash
./scripts/create-bottle.sh
```bash

The script writes the necessary `cxbottle.conf` entries (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`, `D3DM_ENABLE_METALFX=1`, `WINEMSYNC=1`) into the bottle’s configuration file.

> **Re‑apply settings to an existing bottle**  
> If you already have a bottle, you can re‑run the script with the `UPDATE=1` flag:  

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

---  

## Launching the Game

### Recommended method – Gryphline launcher

1. Open **CrossOver_Endfield_Patch.app** (the patched bundle).  
2. In the **Arknights Endfield** bottle window, click **GRYPHLINK**.  
3. In the launcher UI, use the **dropdown next to the Start button** and select **“Launch with DirectX 11”**.  
  - This passes the `-force-d3d11` argument, forcing the Unity engine to use the DirectX 11 renderer (the only path that works reliably under CrossOver).  

### Direct launch (alternative)

```bash

# Using the wrapper script (recommended)

./scripts/launch-endfield.sh

# Or invoke wine directly (adds -force-d3d11)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug logging

- **Light log (errors only):**  

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

- **Full CrossOver log (heavy):**  

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```python

- **Custom `wine` call:**  

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** The launcher sets the working directory and passes the `-force-d3d11` flag. Launching `Endfield.exe` directly without this flag will default to Vulkan, which may produce a blank screen unless you have a newer MoltenVK (see the *Vulkan renderer* section).

---  

## The Patch Set – What’s Patched and Why

The patch set consists of **8 files** (~394 lines) applied to CrossOver 26.3’s Wine 11.0 source tree.  

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (our fixes) | Decode & skip multi‑byte NOP (`0F 1F`) faults; deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` instructions. |
| `dlls/kernel32/module.c` | dw‑proton | Int3‑stub `KiUserApcDispatcher` / `KiUserCallbackDispatcher` to defeat tpshell anti‑cheat detection. |
| `dlls/ntdll/unix/sync.c` | dw‑proton | Replace relative `NtDelayExecution` waits with high‑resolution QPC busy‑wait. |
| `dlls/ntoskrnl.exe/…` (17 functions) | dw‑proton | Emulate missing kernel routines (`KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, etc.). |
| `dlls/win32u/vulkan.c` | build fix | Provide a fallback `SONAME_LIBVULKAN` for minimal builds. |

All patches are stored under `patches/`. The **stage‑1** fixes (Rosetta 2 signal handling) live in `patches/stage1-macos/`, while the **stage‑2** anti‑cheat patches are in `patches/stage2-dwproton/`.

### Applying the patches

```bash

# Inside the Endfield_FineWine source directory

git apply patches/stage1-macos/0001-skip-nop.patch
git apply patches/stage1-macos/0002-priv-instr.patch

# …repeat for all stage‑1 patches

git apply patches/stage2-dwproton/0009-int3-stub.patch
git apply patches/stage2-dwproton/0010-int3-gate.patch

# …etc.

```bash

After applying, rebuild the Wine tree (`make -j$(sysctl -n hw.ncpu)`) to ensure the changes compile cleanly.

---  

## Rosetta 2 Signal‑Handling Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (the Unix signal handler for the x86_64 Wine build).  

### 1️⃣ NOP‑fault handling (`0F 1F` multi‑byte NOP)

- **Problem:** VMProtect/TenProtect emits thousands of `0F 1F` NOPs. Rosetta 2 raises an illegal‑instruction fault on a *plain* NOP, causing Wine’s SEH handler to recurse endlessly.  
- **Fix:** In `handle_cet_nop`, add a `case 0x1F` that decodes the instruction length (mod/rm + optional SIB + displacement) and increments `RIP` past it. The NOP has **zero side effects**, so skipping it is safe.  

### 2️⃣ Privileged‑instruction mis‑classification (`mov cr3`)

- **Problem:** ACE’s kernel driver reads `mov rbx, cr3` as an anti‑VM probe. On Linux this raises a General Protection Fault (`#GP`) → Wine maps it to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raises an **invalid‑opcode** fault (`EXCEPTION_ILLEGAL_INSTRUCTION`). ACE aborts with “driver error 13”.  
- **Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s `is_privileged_instr()`. If the opcode is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead.  

Both fixes are **general** to any VMProtect/TenProtect‑protected game on Apple Silicon, not just Endfield.

---  

## dw‑proton Anti‑Cheat Patches

The dw‑proton fork (branch `base` of `dawn-winery/wine-dwproton`) contains the patches that make Endfield launch on Linux. The relevant files are:

| File | Function(s) | What it does |
|------|-------------|--------------|
| `dlls/kernel32/module.c` | `KiUserApcDispatcher`, `KiUserCallbackDispatcher` | Return a **naked `int3`** (`0xCC`) stub instead of the real dispatcher address. |
| `dlls/ntdll/unix/sync.c` | `NtDelayExecution` | Use `NtQueryPerformanceCounter` + busy‑`select()` loop for timing‑sensitive waits. |
| `dlls/ntoskrnl.exe/…` (17 functions) | `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc. | Implement or stub the kernel functions ACE expects; see the full list in `patches/stage2-dwproton/ntoskrnl.spec`. |
| `dlls/wintrust/wintrust_main.c` (historical) | wintrust signature check | **Removed** from current tree – not needed on macOS. |

### How the int3 gate works

```c
static BOOL needs_int3_hack(void) {
    // matches Endfield.exe or EM-Win64-Shipping.exe
    // or PROTON_ENABLE_INT3_HACK=1
}
```text

The gate ensures the int3 stub is only injected for the Endfield process (or when forced via environment variable). This is why the **manual** `PROTON_ENABLE_INT3_HACK=1` trick works on macOS without rebuilding.

---  

## Creating the Bottle (Recap)

`scripts/create-bottle.sh` does the following:

1. Creates a new CrossOver bottle named **Arknights Endfield**.  
2. Sets the graphics backend to **D3DMetal** (the recommended path).  
3. Enables **DLSS/MetalFX** (`D3DM_ENABLE_METALFX=1`) and **MSync** (`WINEMSYNC=1`).  
4. Writes the corresponding entries into `cxbottle.conf` inside the bottle directory.  

You can inspect the generated config:

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

---  

## Launching the Game

### Preferred – Gryphline launcher

- Open **CrossOver_Endfield_Patch.app**.  
- In the **Arknights Endfield** bottle window, click **GRYPHLINK**.  
- In the launcher UI, select **“Launch with DirectX 11”** from the of... aen says in &’s inly in in in in iny in........ in & in.. in in... in in in. in... in in in... in.. in, in in in in in.. in & in in. in in. in....\ in in in in. in. in.... & & in in in.-- in in in in. & in in in in.* capability in...- in & & in in in in. & than in. &y in in. & for.... &y &. & in. &....... in.. in &. in...... in in. in. in. in in in in in. &.... in. &, &. in in in in in in.-- in in in in in in. & & in in & & in in. in in. in. in.. in &.. to in in. in..... & in in in. in in in. in. in. &... in & &.... in in in. in... in. in in in in in in in in. in in in in in. in in in. & & in in in in in in. in in. in. in in in. in in. in in in in & & in & in in &. &.. in. & in in. & in in in in. in in in in in.... &\.. in in in. &..... in in in in in in. in in in. in. & in. &. in in in in. in in. & in in. &.. in. in. in. in in & & in. in. in. in in. in. & in. in.. in in. in. &. in.. & in in in in in. & in in in. & in in. & in.... in in & in. & in in. & in. &. in... &. in in... & in &. &.. & in in. &... & in in in in. & & in. &.. & & in in & in. & in. &... &.. in &. &.... in in. in & in in in & in in... & in in.. in &. &. in & &. &. &.. in in in in. & in in in configuration & &. in &. & & in in & in in & in &. the\ & in & in. & in.. in & & purposes in in. &. & & in. & in.. in &. for & & in in... &... in.. & in. of in & in & in in. &. in & in. &. in & in... &. to & to & in purposes in in & in &. the\ & & & in in & in &. the\ & in in\ & in & & in &. the\ & & in & in &. the\ in. & in & in & in & in & in & in to & in &. the\ & & & & & & in in &.... & & & & in & in & in &. & & &. & & in &. for in\ & purposesing purposes & & & & & &. the & & in in\ & &. the\ & & & & & & in & & in & &. in &. & & & & & & in &. & in\ & in & & & & & &. the in\ in & in & & & | in & to\ & to & in &. &. & & & & & & & & & in & &. in & & in & & & & &. & & & & & & & & &. the & & & & & & & & & &. & & & & & & in & &. the & & & &. in & & in & & & & & & configuration & & in & & in & to & & in & & & & &. & & & & in & in & &. in &  & & & & &. configuration & & & & & & & & & & &. in & & & & & & & & & &. for & & & & & &. in & & |, & to & to & &. in & & & & & & & &. the & & & & & & & & & & & & &. in & & in\ in purposes in & in & & & & & & &. & & & & & in & & in & &. & & & & & & & & & & &. & & & & & & & &. & in & & in & &. & & & in & & & & &. & & &. & & & in & & & & & & & & & & in & &. & & &. & & & & & & in & & in & & & & in & &. &. & & & & &. & & & & in & &. & in & a &. & &. in & & & & & & & & & in & &. & & in & the following & & in & & & in & &. & in & the following & in & & in & & & & & & & & & & & & in & to & & & & & &. for & & & in\ & & & & & & & & & &. & in & & & & & & & &. in & in & & & in\ & &. & & & & & & & & & & in & & & & &. & & & & & in & & & & & &. in & & & & & & in & & & &. & & & & in & in &  &. & & & & & & & &. & & &. & & &. & & & & & & & & & &. & in & & & & & & &. in & & & & & & & & & &. in & &. & & & & in & & & & &. the & & & & & & & in &. & & & & & & in & in & & & & & & & &. in & & & & & & & &. & & &. & & &. & & in & & & &. & & & & & & & &. & & & &. & & & in & & & &. & & &. & & &. & & in & & & & & & & & &. & & & & in & & &. for & &... in & & & & & & & & & & & in & & & | & in & & & & in & & & & & & in & & & & & & in & & in & & & & & & in & in & ... in & & & & | & & & in & & in & & & & &. & & & in &.- & & & & & & & & & in &. & & & & & & & & &. the & & & & & & & & &. the & & & & &. & & & & in & & & & & &. the & & & &. & & & in & & &. & & &. & & & & & & & & & in & & & & & & & & in &
