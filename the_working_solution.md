# The Working Solution

> **Status:** ✅ **Working** – Arknights: Endfield runs on Apple Silicon macOS under a custom‑patched CrossOver Wine, past the VMProtect/TenProtect protector, past the ACE anti‑cheat, rendering through Apple’s D3DMetal, into the login screen and gameplay.  

This page documents the **complete, de‑risked solution** that was discovered in mid‑2026. It is the reference for anyone who wants to reproduce the fix, understand why it works, and avoid the common pitfalls that still trip up newcomers.

---  

## Overview

Arknights: Endfield (Gryphline / Tencent) was originally considered **impossible** on macOS because:

1. **VMProtect/TenProtect “tpshell” protector** (`EndfieldBase.dll`) caused a **colliding‑unwind exception loop** that crashed the process before ACE could even load.  
2. **ACE (Anti‑Cheat Expert)** required kernel‑mode driver calls (`ntoskrnl.exe` exports) that stock CrossOver Wine did not implement.  
3. **Graphics** needed a DirectX 11 path that maps cleanly to Apple’s D3DMetal stack; the default DX12/Vulkan paths white‑screened or crashed.  

The solution is a **two‑stage approach**:

| Stage | What was fixed | Where the fix lives |
|-------|----------------|---------------------|
| **Stage 1** | Rosetta 2 exception handling (NOP‑skip & privileged‑instruction fix) | `dlls/ntdll/unix/signal_x86_64.c` (patches/x64/stage1-macos/) |
| **Stage 2** | dw‑proton anti‑cheat back‑ports + timing QPC fix | `patches/x64/stage2-dwproton/` (ntoskrnl, kernel32, ntdll) |

Once both stages are applied, the game launches, the ACE anti‑cheat passes, and the game renders through the mature **DXMT** (D3D11 → Metal) path.

---  

## The Two Novel Rosetta 2 Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (patches/x64/stage1-macos/). They address **Rosetta 2’s incorrect handling of CPU exceptions** that prevented the VMProtect/TenProtect protector from running correctly.

### 1. Rosetta 2 NOP‑skip (`0F 1F` multi‑byte NOP)

*Problem*: VMProtect/TenProtect emitted **thousands of `0F 1F` NOPs** (e.g. `0F 1F C1`). Rosetta 2 raised an **illegal‑instruction fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`) on a plain NOP, causing Wine’s unwind handler to re‑enter the same handler repeatedly → stack overflow.

*Fix* (added to `handle_cet_nop`):  

```c
case 0x1F:   // 0F 1F /0  (multi‑byte NOP)
{
    // Decode the NOP length (modrm + optional SIB + displacement) and advance RIP.
    // A plain 0F 1F /0 NOP has zero side‑effects, so skipping it is a no‑op.
    // Decoding logic omitted for brevity – see the final patch.
    break;
}
```text

*Result*: `c000001d` (illegal‑instruction) → 0, the protector runs, ACE loads, and the game proceeds.

### 2. Rosetta 2 privileged‑instruction (`mov rbx, cr3`) → `EXCEPTION_PRIV_INSTRUCTION`

*Problem*: ACE’s kernel driver (`ACE-BASE.sys`) checks the **CR3** register via `mov rbx, cr3`. On real x86 hardware this raises a **General Protection Fault (`#GP`)**, which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raised an **invalid‑opcode fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`), so ACE received the wrong exception code and aborted with “driver error 13”.

*Fix* (added to `segv_handler` before the default `EXCEPTION_ILLEGAL_INSTRUCTION` case):  

```c
if (is_privileged_instr(faulting_opcode)) {
    // Deliver the proper exception code that ACE expects.
    raise_exception(EXCEPTION_PRIV_INSTRUCTION);
}
```html

*Result*: ACE’s anti‑VM check now succeeds; the game reaches the ACE driver initialization stage.

> **Why these fixes matter** – they are **user‑space** fixes that do **not** require kernel‑driver changes, making them safe to ship and easy to test on any CrossOver build that runs under Rosetta 2.

---  

## The Patch Set

The final patch set (8 files, ~394 LOC) is applied to **CrossOver 26.3** Wine 11.0 (`build/wine-src`).  All patches are **LGPL‑2.1‑compatible** because they modify only Wine’s own source.

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** – our two Rosetta fixes | `0F 1F` NOP‑skip + privileged‑instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw‑proton | int3‑stub `KiUser*Dispatcher` spoof (guarded by `#ifdef __x86_64__` and process‑name gate) |
| `dlls/ntdll/unix/sync.c` | dw‑proton | `NtDelayExecution` re‑implemented with QPC busy‑wait (timing‑sensitive) |
| `dlls/ntoskrnl.exe/ntoskrnl.c` | dw‑proton (Etaash Mathamsetty) | 17 **em‑backports** (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, …) |
| `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | dw‑proton | export list for the new functions |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback for minimal builds |
| `patches/x64/stage1-macos/` | our Rosetta fixes | applied to `signal_x86_64.c` |
| `patches/x64/stage2-dwproton/` | dw‑proton back‑ports | `ntoskrnl`, `kernel32`, `ntdll` modules |

All patches are **applied via `scripts/build-wine.sh`** (deps → fetch → configure → build).  The resulting Wine binary is then **swapped** into a copy of `CrossOver.app` (see the deployment section).

---  

## Deployment Steps

The deployment pipeline is fully scripted.  The following commands reproduce the exact steps that were used to get the game running on an M4 Pro (24 GB) machine.

### 1. Build the patched Wine

```bash

# Clone the repo (your fork or the official repo)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build the patched Wine (64‑bit only – Endfield is 64‑bit)

./scripts/build-wine.sh all
```yaml

*What this does*  

- Installs required Homebrew tools (`bison`, `mingw-w64`, `meson`, …).  
- Downloads CrossOver 26.3 source, configures with `--enable-win64 --with-vulkan --disable-tests`.  
- Builds a **64‑bit‑only** Wine binary (no `win32on64` needed).  

> **Tip:** Verify the build succeeded by checking `wine64 --version` (should report `wine-11.0`).

### 2. Deploy the patched Wine into CrossOver

```bash

# This is the exact script used in production

./scripts/swap-into-crossover.sh
```bash

What the script does (high‑level):

1. **Copies** `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
2. **Replaces** the three patched modules:  
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)  
  - `x86_64-windows/kernel32.dll` (int3‑stub)  
  - `x86_64-windows/ntoskrnl.exe` (em‑backports)  
3. **Patches** the bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`).  
4. **Re‑signs** the outer bundle ad‑hoc (`codesign --force --sign -`) and removes the quarantine flag (`xattr -drs com.apple.quarantine`).  
5. **Verifies** that the patched app can launch a trivial `winecfg` process without crashing.

> **Important:** The script **does not** modify any CrossOver‑owned DLLs other than the three swapped modules.  All other files (including the `apple_gptk` D3DMetal payload) remain untouched.

### 3. Create the game bottle

```bash

# Use the patched CrossOver to create a fresh bottle named "Arknights Endfield"

./scripts/create-bottle.sh
```bash

The script:

- Generates a `cxbottle.conf` with `CX_GRAPHICS_BACKEND = dxmt` (DXMT + `-force-d3d11`).  
- Sets `DXMT_ENABLE_NVEXT = 1` (so DLSS works once the NGX fix is present).  
- Enables `MSync` (required for ACE) and `ROSETTA_ADVERTISE_AVX=1` (Rosetta 2 AVX advertising).  

You can inspect the bottle settings with:

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```javascript

### 4. Install the game

1. Open the **patched** CrossOver (`CrossOver_Endfield_Patch.app`).  
2. In the bottle’s **Start** page, click **Install Application into Bottle** and point to the **Gryphline** Windows installer (downloaded from `https://endfield.gryphline.com`).  
3. Log in, let the launcher download the game assets, and let the installer finish.  

> **Note:** The game **must** be launched with `-force-d3d11` (the launcher’s “Launch with DirectX 11” option does this automatically).  

### 5. Verify the graphics backend

```bash

# Inside the bottle, run:

WINEDEBUG=+process CX_LOG=~/debug.log ./scripts/launch-endfield.sh
```bash

You should see a log line similar to:

```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

If you see `wined3d` instead, the DXMT rpath fix (step 2) is missing – re‑run the swap script and ensure the `install_name_tool` command was applied to `ntdll.so`.

---  

## Graphics Backend & Rendering

### Recommended configuration (October 2026)

| Setting | Value | Why |
|---------|-------|-----|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Thin D3D11 → Metal translation; best performance & lowest RAM usage. |
| **Launch flag** | `-force-d3d11` (or “Launch with DirectX 11” in the Gryphline launcher) | Forces the Unity engine to use DirectX 11, which maps cleanly to D3DMetal. |
| **DXMT rpath fix** | `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` | Makes `cxcompatdb.so` load `libgnutls.30.dylib` correctly; otherwise the game falls back to wined3d. |
| **GPTK4 (optional)** | Install Apple’s **Game Porting Toolkit 4** (D3DMetal 4) and replace the `apple_gptk` payload. | Gives you Metal 4, HDR, and MetalFX frame‑generation; not required for the basic solution but highly recommended for max FPS. |
| **Upscaling** | **TAAU** (default) or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** once the NGX rpath fix is present. | DLSS is broken on the stock DXMT 0.80 build; the rpath fix (see below) enables MetalFX‑based DLSS. |

### How the backend is selected

The per‑process backend is chosen from the bottle’s `CX_GRAPHICS_BACKEND` setting (written into `cxbottle.conf` by `create-bottle.sh`).  The possible values are:

| Backend | What it does | When to use |
|---------|--------------|-------------|
| `d3dmetal` | DirectX 11 → Metal (shim) – uses the bundled `D3DMetal.framework`. | Default; works but ~30 % slower and higher RAM usage than DXMT. |
| `dxmt` | D3D11 → Metal (full DXMT implementation). | **Recommended** for Endfield – best FPS, lowest RAM, supports DLSS via MetalFX. |
| `dxvk` | D3D11 → Vulkan → MoltenVK. | Works but adds an extra hop; higher CPU overhead, more shader compilation stutter. |
| `wined3d` | Pure software fallback (no Metal). | Not recommended – very slow, high RAM pressure. |

> **Tip:** If you experience frequent stutters on `d3dmetal`, switch to `dxmt`.  The performance gain on a 16 GB Mac is measurable (see [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

### The DXMT rpath fix (DLSS under DXMT)

The stock DXMT 0.80 build ships a buggy `nvngx.dll` that cannot retrieve textures stored via `SetVoidPointer`.  The fix proposed in **3Shain/dxmt#235** adds the missing `castable()` conversion, allowing the game to use DLSS via MetalFX.

**Apply the fix** (the script does it automatically when you run `swap-into-crossover.sh` on a fresh bottle):

```bash

# Inside the bottle directory (after the swap):

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib64/apple_gpt
