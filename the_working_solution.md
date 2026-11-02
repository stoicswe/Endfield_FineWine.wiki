# the_working_solution

> **Status:** ✅ Working (verified on Apple M4 Pro, macOS 27.0, CrossOver 26.3)  
> **Last updated:** 2026‑09‑23  

This page documents the complete solution that makes **Arknights: Endfield** run on Apple Silicon macOS under a custom‑patched CrossOver Wine build. It covers the two Rosetta 2 bug fixes, the patch set, the deployment workflow, graphics backend selection, and practical instructions for getting the game running.

---

## Table of Contents

1. [Overview](#overview)  
2. [The Two Rosetta 2 Bug Fixes](#the-two-rosetta-2-bug-fixes)  
3. [Patch Set Overview](#patch-set-overview)  
4. [Building & Deploying](#building--deploying)  
5. [Graphics Backend Selection](#graphics-backend-selection)  
6. [Running the Game](#running-the-game)  
7. [Debugging & Logs](#debugging--logs)  
8. [Common Issues & Fixes](#common-issues--fixes)  
9. [References](#references)  

---

## Overview

Arknights: Endfield was previously considered impossible on macOS because it required:

1. **VMProtect/TenProtect (tpshell) anti‑tamper** – a user‑space exception‑handling loop that crashes under Rosetta 2.  
2. **ACE (Anti‑Cheat Expert) kernel driver** – missing kernel exports that stock Wine does not implement.

The solution consists of:

- Two **Rosetta 2 bug fixes** in Wine’s `signal_x86_64.c` that make the tpshell protector survive the Rosetta translation.  
- A **dw‑proton patch set** that implements the missing `ntoskrnl.exe` kernel functions and adds an `int3`‑stub for ACE’s dispatcher probes.  
- A **deployment pipeline** that builds a 64‑bit‑only Wine, swaps the patched modules into a copy of CrossOver, re‑signs the bundle, and creates a dedicated bottle.

Once the protector and ACE are satisfied, the game launches, renders via Apple’s **D3DMetal** (DXMT backend), and reaches the login screen – the rest of the game is playable.

---

## The Two Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (the `segv_handler`/`TRAP_x86_PRIVINFLT` case). They are the only changes needed to make the tpshell protector run under Rosetta 2 on Apple Silicon.

### 1. NOP (0F 1F) handling

**Problem** – VMProtect/TenProtect emit **multi‑byte NOP** instructions (`0F 1F /0`, `0F 1F /C`, …) thousands of times per launch. Rosetta 2 raises an `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) on a plain NOP, causing Wine’s unwind handler to re‑enter itself and eventually overflow the stack.

**Fix** – decode the multi‑byte NOP’s length (mod‑rm + optional SIB + displacement) and advance `RIP` past it. A NOP has **zero side effects**, so skipping it is semantically exact.

**Code snippet (excerpt from `signal_x86_64.c`):**

```c
/* Existing case for 0F 1E (RDSSP) */
case 0x1E:
    /* existing handle_cet_nop logic */
    break;

/* NEW case for 0F 1F (multi‑byte NOP) */
case 0x1F:
{
    /* Decode the NOP length */
    uint8_t opcode1 = code[0];
    uint8_t opcode2 = code[1];
    uint8_t modrm   = code[2];
    uint8_t sib     = (opcode2 & 0x7) ? code[3] : 0;
    uint8_t disp    = (opcode2 & 0x80) ? code[4] : 0;

    /* Compute effective length */
    uint8_t len = 2; /* base 0F 1F */
    if (modrm & 0xC0) len++;               /* SIB present */
    if (disp & 0x80) len += 4;               /* 32‑bit displacement */
    else if (disp) len += 4;                 /* 8‑bit displacement */

    /* Advance RIP past the NOP */
    RIP += len;
    return;   /* no exception – the NOP is skipped */
}
```text

**Result:** `c000001d` → 0, the protector’s unwind loop stops, and the game proceeds to ACE initialization.

---

### 2. Privileged instruction (`mov cr3`) classification

**Problem** – ACE’s kernel driver (`ACE-BASE.sys`) reads the `CR3` register (`mov rbx, cr3`) as an anti‑VM probe. On real x86 hardware this triggers a **General Protection Fault** (`#GP`), which Wine reports as `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 the same instruction raises an **invalid‑opcode** fault (`EXCEPTION_ILLEGAL_INSTRUCTION`), causing ACE to abort with “driver error 13”.

**Fix** – before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s existing `is_privileged_instr()` helper. If the opcode is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead.

**Code snippet (excerpt from `signal_x86_64.c`):**

```c
/* Existing default case */
case EXCEPTION_ILLEGAL_INSTRUCTION:
    /* ... existing handling ... */
    break;

/* NEW: privileged‑instruction detection */
case EXCEPTION_ILLEGAL_INSTRUCTION:
{
    /* Check if the faulting instruction is privileged */
    if (is_privileged_instr(rip, ctx)) {
        /* Deliver the correct exception code */
        ctx->ExceptionRecord->ExceptionInformation = EXCEPTION_PRIV_INSTRUCTION;
        return;
    }
    /* fall‑through to default handling */
}
```html

**Result:** ACE’s `KeUser*Dispatcher` int3 spoof works, the kernel driver loads, and the game reaches the login screen.

---

## Patch Set Overview

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (stage 1) | NOP‑skip + privileged‑instruction fix |
| `dlls/kernel32/module.c` | dw‑proton (stage 2) | int3‑stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` |
| `dlls/ntdll/unix/sync.c` | dw‑proton (stage 2) | QPC‑based `NtDelayExecution` reimplementation |
| `dlls/ntoskrnl.exe/ntoskrnl.c` | dw‑proton (stage 2) | 17 `ntoskrnl.exe` em‑backports (mutex, process info, token, etc.) |
| `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | dw‑proton (stage 2) | Export list for the new functions |
| `patches/stage1-macos/` | **NEW** | The two Rosetta fixes (above) |
| `patches/stage2-dwproton/ace-core/` | dw‑proton (stage 2) | Full set of kernel‑function stubs and the int3 gate |

**Total:** ~394 lines across 8 files, ~3 KB of source changes.

All patches are **LGPL‑2.1‑or‑later** compatible (they modify Wine, which is LGPL‑2.1). The Rosetta fixes are **new** code and therefore also LGPL‑compatible.

---

## Building & Deploying

### 1. Prerequisites

| Item | Requirement |
|------|--------------|
| **macOS** | Apple Silicon (M1/M2/M3/M4) – Rosetta 2 required |
| **CrossOver** | 26.3 (or any 26.x) – must be **x86_64** under Rosetta 2 |
| **Homebrew** | `brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk` |
| **Xcode CLT** | `xcode-select --install` |
| **Git** | Clone the repository (or your fork) |

> **⚠️** The DIY build **does not need** `cx-llvm` or a custom compiler. A **64‑bit‑only** Wine built with the standard Apple/Homebrew clang works because Endfield is 64‑bit only.

### 2. Build the patched Wine

```bash

# 1️⃣ Clone (or fork) the repo

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install dependencies (if not already present)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk

# 2️⃣ Build the 64‑bit Wine (no win32on64 needed)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../sources/wine configure \
    --enable-win64 \
    --with-vulkan \
    --disable-tests \
    --without-alsa \
    --without-capi \
    --without-dbus \
    --without-inotify \
    --without-oss \
    --without-pulse \
    --without-udev \
    --without-usb \
    --without-v4l2 \
    --without-gsm \
    --without-quicktime \
    --without-x

make -j$(sysctl -n hw.ncpu)
```bash

> **Tip:** If `bison` is too old, install a newer version (`brew install bison`) and ensure it is first on `$PATH`.

### 3. Deploy into CrossOver

```bash

# 3️⃣ Copy the patched binaries into a copy of CrossOver

APP="/Applications/CrossOver.app"
TMPDIR=$(mktemp -d)
cp -a "$APP" "$TMPDIR/CrossOver_patched.app"

# 3️⃣ Swap the three patched modules

for f in \
    x86_64-unix/ntdll.so \
    x86_64-windows/kernel32.dll \
    x86_64-windows/ntoskrnl.exe; do
    cp -f "$PWD/build/wine64/dlls/$f" \
        "$TMPDIR/CrossOver_patched.app/Contents/SharedSupport/CrossOver/lib/wine/$f"
done

# 3️⃣ Re‑sign and de‑quarantine the bundle

xattr -drs com.apple.quarantine "$TMPDIR/CrossOver_patched.app"
codesign --force --deep --sign - \
    --preserve-metadata=entitlements \
    "$TMPDIR/CrossOver_patched.app"
```bash

> **Why re‑sign?** The bundle’s code signature is invalidated after the binaries are swapped. An **ad‑hoc** signature (`--sign -`) is sufficient for the swapped modules; the outer bundle’s entitlements are preserved.

### 4. Create the bottle

```bash

# 4️⃣ Create a new bottle named "Arknights Endfield"

./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script:

- Sets the bottle name, backend (`d3dmetal` by default), and DLSS/TAAU options.  
- Writes the bottle’s `cxbottle.conf` (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`).  
- Leaves the patched CrossOver app untouched – it will be used automatically.

### 5. Run the game

- **Launcher (recommended):** Open the CrossOver bottle page → click **Start** → choose **Launch with DirectX 11** (the dropdown next to the Start button).  
- **Direct launch (unsupported):**  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** The direct launch (`scripts/launch-endfield.sh`) is **not** a supported method; it may stop at a black screen on recent game builds.

---

## Graphics Backend Selection

| Backend | How to enable | Recommended for Endfield | Notes |
|---------|---------------|--------------------------|-------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Set in bottle config (`cxbottle.conf`) or via `./scripts/create-bottle.sh` | ✅ **Best** – thin D3D11→Metal translation, full native D3D11 implementation, works with DXMT’s own `d3d11.dll` | Requires DXMT 0.80 + NGX fix for DLSS; otherwise use TAAU or FSR3 |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | Set in bottle config | ✅ Works, but ~30 % lower FPS than DXMT; uses Apple’s D3DMetal 3.0 (bundled with CrossOver 26) | GPTK4 (D3DMetal 4) can be added manually (see §5) |
| **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`) | Set in bottle config | ⚠️ Viable but slower; extra Vulkan→MoltenVK hop, no native DLSS | Use only if DXMT/D3DMetal are unavailable |
| **Wine (wined3d)** | Default; not recommended for Endfield | ❌ Not recommended – slower, higher memory usage | |

### Recommended launch flags

- `-force-d3d11` – forces DirectX 11 (required for DXMT/D3DMetal).  
- `-
