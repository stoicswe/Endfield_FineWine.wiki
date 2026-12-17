# The Working Solution: How FineWine Runs Arknights: Endfield on macOS

> **Status**: ✅ Working and extended since initial implementation (2026-07-14). The patch set has grown well beyond the original 8 files. See [project-information/13-working-solution.md](../project-information/13-working-solution.md) for the engineering write-up.

---

## Overview

FineWine enables **Arknights: Endfield** to run on Apple Silicon Macs by combining two novel Rosetta 2 signal-handling fixes with a port of the Linux **dw-proton** anti-cheat patches, surgically swapped into a copy of CrossOver 26.3.

**What works:**
- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` (later `ACE-CORE*.sys`)
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ Graphics via Apple D3DMetal / DXMT
- ✅ Login screen renders — game is playable to account login

> **Engine correction**: Endfield is **Unity IL2CPP** (2021.3.34f5), not Unreal Engine 5.

---

## The Two Novel Discoveries (Rosetta 2 Bug Fixes)

Both fixes are in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks.

### 1. Rosetta Faults on a Plain Multi-Byte NOP (`0F 1F`)

| Aspect | Details |
|--------|---------|
| **Problem** | VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch). Rosetta 2 raises an illegal-instruction fault on them. CrossOver's `handle_cet_nop` only handled `0F 1E` (CET) NOPs. |
| **Result** | Each fault triggered the protector's SEH handler, which mis-computed a recovery address (`0x6CD268`), causing a collided-unwind loop → stack overflow → process relaunch loop. |
| **Fix** | Added `case 0x1F` to `handle_cet_nop` that decodes the NOP length (ModRM + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping is semantically exact. |
| **Impact** | Cleared Stage 1 — the protector runs and ACE loads. |

### 2. Rosetta Mis-classifies Privileged Instructions (`mov cr3`)

| Aspect | Details |
|--------|---------|
| **Problem** | ACE's kernel driver reads `mov rbx, cr3` (CR3 control register, ring-0 only) as an anti-VM probe. On Linux this raises `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with **driver error 13**. |
| **Fix** | In the illegal-instruction path, call Wine's existing `is_privileged_instr()` before defaulting. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux behavior). |
| **Impact** | Cleared the ACE driver check. |

> **Both are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title. Worth upstreaming to CodeWeavers (reference: WineHQ Bug 45083).

---

## Complete Patch Set (Original 8 Files, ~394 Lines)

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — FineWine** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing sensitivity) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patch locations:**
- Rosetta fixes: [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/)
- dw-proton set: [`patches/x64/stage2-dwproton/`](../../patches/x64/stage2-dwproton/)

---

## Deployment: Surgical Module Swap into CrossOver

The custom Wine is built minimal (no graphics libs), so only patched modules are swapped into a copy of `CrossOver.app`. Automated in [`scripts/swap-into-crossover.sh`](../../scripts/swap-into-crossover.sh):

```bash

# 1. Copy CrossOver 26.3 (must match build)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Swap patched modules (originals backed up as .cxorig)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BUILD="$PWD/build/wine-build64"

swap() { mv "$CXR/$2" "$CXR/$2.cxorig" 2>/dev/null; cp "$BUILD/$1" "$CXR/$2"; }

swap dlls/ntdll/ntdll.so                            lib/wine/x86_64-unix/ntdll.so
swap dlls/kernel32/x86_64-windows/kernel32.dll      lib/wine/x86_64-windows/kernel32.dll
swap dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe  lib/wine/x86_64-windows/ntoskrnl.exe

# ... plus lsass.exe, wineboot.exe, wineserver, winemac.so, winemac.drv, dwmapi.dll, rundll32.exe

# 3. Fix ntdll.so rpath for D3DMetal (critical!)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Change bundle ID so launchers route to patched app

# CFBundleIdentifier: com.codeweavers.CrossOver → com.codeweavers.CrossOvEF

# Patch Menu Helper.cpbz2 and Bottle Helper.cpbz2 seed templates

# 5. Re-seal bundle ad-hoc (preserves CodeWeavers signatures & entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

**Output**: `/Applications/CrossOver_Endfield_Patch.app` — original CrossOver untouched.

---

## Operational Notes: Graphics Renderer & Game Updates

### The Renderer Matters

| Renderer | Status | How to Select |
|----------|--------|---------------|
| **DirectX 11** | ✅ Best — mature D3DMetal/DXMT path | Launcher → **Launch with DirectX 11** (passes `-force-d3d11`) |
| **Vulkan** | ✅ Works via patched MoltenVK 1.4.2+ | Launcher → plain **Start** (game default) |
| **DirectX 12** | ❌ White screen (`vkd3d` cannot compile DXIL/SM6 shaders) | Avoid |

> **Critical**: Setting CrossOver backend to `d3dmetal` (`CX_GRAPHICS_BACKEND=d3dmetal`) does **NOT** reroute the game's DX12 off `vkd3d`. The game-side DX11 setting is the fix.

### Game Updates Reset the Renderer

A game update can reset the renderer to DirectX 12 → white screen returns. **Re-select DirectX 11** in the launcher. This is the most common "regression" after updates.

### Do NOT "Fix" White Screen by Overwriting D3D DLLs

Overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies breaks `unityplayer.dll` init (**Windows error 1114**). Those DLLs only load through CrossOver's backend mechanism. Restore from stock CrossOver if done.

### Launcher vs. Direct Launch

- **Supported**: Start via Gryphline launcher (sets working directory, session)
- **Unsupported**: Direct `Endfield.exe` launch (can hit error 1114 or black window on recent builds)

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → No D3DMetal (SOLVED)

After a clean rebuild, DX11 failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d's Vulkan renderer.

**Diagnosis chain:**
1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` — **wined3d**, not D3DMetal, was serving d3d11
2. CrossOver applies `CX_GRAPHICS_BACKEND=d3dmetal` per-process via `lib/wine/x86_64-unix/cxcompatdb.so`, dlopened by `ntdll.so` at process start
3. Log smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: Library not loaded: @rpath/libgnutls.30.dylib`
4. **Root cause**: dyld resolves a dlopen'd library's `@rpath` through the **caller's** `LC_RPATH` (ntdll.so). CodeWeavers' ntdll.so carries `@loader_path/../../../lib64`; the minimal build only had `@loader_path/`.

**Fix** (automated in `swap-into-crossover.sh`):
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" .../x86_64-unix/ntdll.so
codesign --force --sign - .../x86_64-unix/ntdll.so
```bash

**Verified**: Every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds.

---

## Follow-ups (Polish, Not Blockers)

- [x] Add `PsGetProcessExitStatus` stub to silence residual ACE-thread abort
- [ ] Play-test past login (combat/rendering stability, QPC-timing × D3DMetal interaction)
- [ ] **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 reference)
- [ ] DLSS fallback testing (NVIDIA-only path)

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Installation & setup | [installation.md](installation.md) |
| Graphics backends & performance | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting common issues | [troubleshooting.md](troubleshooting.md) |
| Technical architecture deep-dive | [technical.md](technical.md) |
| Performance measurements | [performance.md](performance.md) |
| Engineering write-up (this page) | [project-information/13-working-solution.md](../project-information/13-working-solution.md) |
| ACE-CORE regression (Oct 2026) | [project-information/14-ace-core-regression.md](../project-information/14-ace-core-regression.md) |
| Stage 1 protector fault analysis | [project-information/12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md) |

---

## Quick Reference: Commands

```bash

# Build patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver (creates CrossOver_Endfield_Patch.app)

./scripts/swap-into-crossover.sh

# Create bottle & install game

./scripts/create-bottle.sh

# Run game (supported path)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Debug logging

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" --debugmsg err+all
```bash

---

> **Scope & ethics reminder**: This is compatibility work (same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
