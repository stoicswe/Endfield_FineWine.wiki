# Endfield_FineWine Wiki — How It Works: The Working Solution

## Overview

This page documents the complete working solution for running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. After extensive research and engineering, the game now reaches the login screen and is playable with DirectX 11 rendering.

> **Status (2026-09-23):** ✅ Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## 1. Solution Summary

The working solution combines three key components:

| Component | Purpose |
|---|---|
| **Two Rosetta 2 bug fixes** | Fixes in `dlls/ntdll/unix/signal_x86_64.c`: `0F 1F` multi-byte NOP skip and privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` delivery |
| **dw-proton anti-cheat port** | 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing loops |
| **Surgical module swap** | Only 3 Wine modules swapped into CrossOver: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` |

**Result:** Endfield passes VMProtect/TenProtect protector, ACE anti-cheat fully loads, Unity engine initializes, and graphics render through Apple's D3DMetal.

---

## 2. Prerequisites

### Hardware & Software

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **The game** | A licensed Arknights: Endfield |

### Disk & Time

- ~5 GB for the build tree
- Build time: ~10 min on a 10-core M4, 1.5–2.5 h cold on 3-vCPU CI runner

---

## 3. Build and Deploy Workflow

### 3.1 Build Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- Build is intentionally minimal (no bundled fonts/TLS/graphics libs)
- Only 3 core modules are swapped; CrossOver provides everything else
- Patch set details: [patches/README.md](../patches/README.md)

### 3.2 Deploy into CrossOver (Scripted — Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if available)
3. Re-seals the bundle with an ad-hoc signature
4. Creates a double-clickable `Arknights Endfield.app` launcher

### 3.3 Deploy into CrossOver (Manual)

For auditability or custom workflows:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (keeps CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** Details in [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### 3.4 Create Bottle and Install Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher:
1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep default install location, log in, let launcher download the game

### 3.5 Run the Game

**Double-click `Arknights Endfield.app`.** The installer creates it next to the patched CrossOver (`/Applications`, if that's where you put `CrossOver_Endfield_Patch.app`); you can also (re)create it any time with `./scripts/make-launcher-app.sh`.

**Or start the game directly** (once installed, skips the launcher):

```bash
./scripts/launch-endfield.sh
```bash

Or invoke wine directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 4. Technical Architecture

### 4.1 How It Works (Summary Diagram)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 4.2 The Two Rosetta 2 Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

**Fix 1: `0F 1F` Multi-byte NOP Skip**
- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering an infinite SEH recursive fault loop and stack overflow.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

**Fix 2: Privileged `mov cr3` Instruction Classification**
- **Problem:** ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed verification, and aborted with "driver error 13".
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

### 4.3 Anti-Cheat Port (from Linux dw-proton)

Ported from [dw-proton (Dawn Winery)](https://dawn.wine/):

1. **`ntoskrnl.exe` backports (17 kernel routines):** Satisfy ACE's kernel-driver calls including guarded mutex primitives, process metadata functions, token & security functions, bug check callbacks, and memory/thread tracking.
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** Replaces relative waits with high-resolution QueryPerformanceCounter spin loops to avoid anti-cheat timeouts.

### 4.4 Graphics Translation Pipeline

**Recommended Configuration (October 2026):**

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** |

> **⚠️ Critical:** Do **NOT** enable NVIDIA DLSS in in-game settings — it causes a complete black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

**Why DXMT + `-force-d3d11` Wins:**
1. Thinner translation layer: DXMT maps D3D11 API calls almost 1:1 to Metal
2. GPTK4 synergy: Improves Metal shader compilation and resource management
3. Mod compatibility: EFMI's 3DMigoto `d3d11.dll` wrapper chains through DXMT's D3D11 implementation
4. Stable frame pacing: No shader compilation stutter (unlike DXVK)
5. Dramatically lower memory usage: ~8–12 GB RAM vs D3DMetal's ~16 GB — up to 50% reduction

---

## 5. Step
