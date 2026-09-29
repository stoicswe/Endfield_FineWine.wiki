# The Working Solution ✅

## Overview

**Arknights: Endfield** now runs on Apple Silicon macOS under a custom-patched CrossOver Wine. This solution bypasses the VMProtect/TenProtect protector, passes the ACE anti-cheat, renders through Apple's D3DMetal, and reaches the login screen for gameplay.

**Status:** ✅ **VERIFIED WORKING** (2026-09-23)
- Tested on Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3.0
- Also verified on M3 / macOS 26.5 and M4 with 16 GB (memory-limited but playable)

---

## What Works

### ✅ Core Compatibility Layers

- **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`)
- **ACE anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
- **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`)
- **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`)
- **Login screen renders** - game is playable to account login

### ⚠️ Minor Residual

- ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton maintainer noted this "isn't really related" to the blocker)

---

## The Two Novel Discoveries

### 1. Rosetta 2 NOP Bug Fix

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 raises illegal-instruction faults on these valid no-ops, causing SEH recursion and stack overflow.

**Fix:** In `dlls/ntdll/unix/signal_x86_64.c`, added `case 0x1F` to `handle_cet_nop` to decode and skip multi-byte NOPs.

**Impact:** Cleared stage 1 - protector runs and ACE loads.

### 2. Rosetta Privileged Instruction Classification Fix

**Problem:** ACE's kernel driver reads `mov rbx, cr3` (ring-0 only) as anti-VM probe. On Linux this causes `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE driver-error-13.

**Fix:** In `segv_handler`, call Wine\'s `is_privileged_instr()` to deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions under Rosetta.

**Impact:** Cleared ACE driver check.

---

## Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3\'s Wine 11.0:

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW** (our fixes) | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE\'s driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patches:** `patches/stage1-macos/` (our Rosetta fixes) + `patches/stage2-dwproton/` (dw-proton set)

---

## How It\'s Deployed

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS.

### Automated Deployment (`scripts/swap-into-crossover.sh`)

1. **Copy CrossOver:** `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. **Swap 3 patched modules** into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. **Code-sign each swapped file** and re-seal the outer bundle ad-hoc
4. **Run the game** through `build/CrossOver_patched.app` against the existing bottle → login screen

---

## Reproduce from Scratch

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all  # deps → fetch → apply patches → configure → build under arch -x86_64

# 2. Swap into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# 4. Install the game via the bottle

# (download Gryphline launcher, use CrossOver → Arknights Endfield → Install Application into Bottle)

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app   # NOT the stock CrossOver app

# In the launcher: dropdown next to Start → "Launch with DirectX 11"

```text

---

## Operational Notes

### Graphics Renderer & Game Updates (learned 2026-07-15)

**Critical:** Endfield must run in **DirectX 11 mode**. It defaults to Vulkan/DX12, and under CrossOver 26.3 both fail:
- **DX12:** `vkd3d` errors `Cannot load DXIL conversion library` (DXIL/SM6 shaders never compile)
- **Vulkan:** CrossOver\'s bundled MoltenVK goes black after swapchain recreation

**Fix:** Run the game in DirectX 11 mode:
- Start with launcher\'s **"Launch with DirectX 11"** (dropdown next to Start button)
- Or launch with `-force-d3d11`
- Set renderer to DirectX 11 in game\'s graphics settings (`HKCU\Software\Gryphline\Endfield`)

**Game updates can reset the renderer back to Vulkan/DX12** → white screen returns. Re-select DirectX 11.

### The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)

**Problem:** After clean rebuild, game failed with `d3d11: failed to create device and context (80004005)` and fell back to Vulkan.

**Root Cause:** The log showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` - **wined3d**, not D3DMetal, was serving d3d11.

**Diagnosis Chain:**
1. `WINEDEBUG=+process` showed `warn:module:start_main_thread error loading cxcompatdb.so: ... Library not loaded: @rpath/libgnutls.30.dylib`
2. CrossOver applies bottle\'s `CX_GRAPHICS_BACKEND=d3dmetal` via `lib/wine/x86_64-unix/cxcompatdb.so`
3. Our minimal Wine build\'s `ntdll.so` only had `@loader_path/` rpath, not `@loader_path/../../../lib64`
4. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d

**Fix:** One command, now automated in `swap-into-crossover.sh`:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

**Verification:** Every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, and the game renders.

---

## Follow-ups (polish, not blockers)

1. **Add `PsGetProcessExitStatus` as an em-backport stub** to silence the one residual ACE-thread abort
2. **Play-test past login** (combat/rendering stability, QPC-timing × D3DMetal interaction, DLSS fallback since it's NVIDIA-only)
3. **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon
4. **Bundle the patched modules as a CXPatcher-style overlay** so others can apply it to their own CrossOver 26.3

---

## Related Documentation

- **[Installation & setup](installation.md)** - Full requirements, building, deployment, bottle creation
- **[Graphics & performance](graphics-performance.md)** - Graphics backends and optional GPTK4 upgrade
- **[Troubleshooting](troubleshooting.md)** - Common failures and fixes
- **[14 - Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained Mac performance
- **[Technical architecture](technical.md)** - Under the hood deep dive

---

## Quick Commands Reference

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Force Vulkan (experimental)

./scripts/launch-endfield.sh -force-vulkan
```text

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

---

**The working solution is complete and verified. Endfield now runs on Apple Silicon macOS through CrossOver Wine, past the anti-cheat and protector layers, to the login screen.**
