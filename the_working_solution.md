# The Working Solution: Arknights: Endfield on Apple Silicon

> **Status: ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)).

---

## Overview

Arknights: Endfield now runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the **VMProtect/TenProtect** protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

This was universally considered impossible:
- CodeWeavers rated it **"Installs, Will Not Run"**
- Community consensus: CrossOver + Endfield could not work
- **This repository is the first known working setup**, plus the full engineering write-up of how it was found.

---

## What Works

| Component | Status | Notes |
|-----------|--------|-------|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ | Cleared by Rosetta NOP-skip fix |
| ACE anti-cheat (user-mode + kernel driver `ACE-BASE.sys`) | ✅ | Fully passes — no more driver-error-13 |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ | Loads and initializes |
| Graphics via Apple D3DMetal | ✅ | `using d3dmetal as the graphics backend` |
| Login screen renders | ✅ | Game is playable to account login |
| Gameplay (combat, rendering) | ✅ | Stable past login |

> ⚠️ **One non-fatal residual:** An ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless. Trivial stub = clean follow-up.

**Engine correction:** The runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as initial research suggested.

---

## The Two Novel Discoveries

Both are **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions, fixed in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks.

### 1. Rosetta Faults on a Plain NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them and CrossOver's `handle_cet_nop` had no `0F 1F` case.

**Fix:** Decode the NOP length and skip it (it has no side effects).

```c
// In handle_cet_nop, add case for 0x1F (multi-byte NOP)
case 0x1F: {
    // Decode modrm, optional SIB, displacement
    // Advance RIP past the instruction
    break;
}
```text

**Result:** VMProtect executes smoothly without crashing. Cleared stage 1 — the protector runs and ACE loads.

### 2. Rosetta Mis-classifies Privileged Instruction (`mov rbx, cr3`)

**Problem:** ACE's driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects; under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler, TRAP_x86_PRIVINFLT case
if (is_privileged_instr(faulting_rip)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
```html

**Result:** ACE's anti-VM check passes completely.

> **Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patches:** [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed: Surgical Module Swap

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh):

```bash

# 1. Copy CrossOver (must be 26.3, matching the build)

cp -a /Applications/CrossOver.app build/CrossOver_patched.app

# 2. Copy 3 patched modules into Contents/SharedSupport/CrossOver/lib/wine/

# - x86_64-unix/ntdll.so          (both Rosetta fixes + NtDelayExecution)

# - x86_64-windows/kernel32.dll   (int3 hack)

# - x86_64-windows/ntoskrnl.exe   (em-backports)

# 3. Patch bundle identifier (CFBundleIdentifier -> com.codeweavers.CrossOvEF)

# and seed launcher archives (Menu Helper.cpbz2, Bottle Helper.cpbz2)

# so bottle launchers always route to the patched CrossOver.

# 4. codesign --force --sign - swapped Mach-O files

# Re-seal the outer bundle with ad-hoc signature

# xattr -drs com.apple.quarantine

# 5. Run the game through CrossOver_Endfield_Patch.app against the bottle

```javascript

### Why Only 3 Modules?

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Reproduce from Scratch

```bash

# 1. Clone and build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # -> /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# Then install Gryphline launcher via CrossOver GUI

# 4. Run the game (NOT the stock CrossOver app)

open /Applications/CrossOver_Endfield_Patch.app

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt) in launcher dropdown

# or add -force-d3d11 flag

```text

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[Installation Guide](../installation.md)**.

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

### Renderer Selection

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12.
- **DX12 fails under CrossOver 26.3** → white/blank screen (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile).
- **Native Vulkan** renders through MoltenVK, and the patched app bundles a patched MoltenVK ([Graphics Performance](../graphics-performance.md#the-vulkan-renderer)).
- **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice.

Set the renderer in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\Gryphline\Endfield`).

### Game Updates Reset Renderer

A game update can reset the renderer back to **DirectX 12** → white screen returns. Re-select DirectX 11 (or Vulkan). This happened on 2026-07-15.

### CrossOver Backend ≠ Game Renderer

Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does **NOT** reroute the game's DX12 off `vkd3d` — verified. It helps DX11 go to D3DMetal, but will not save you from the game choosing DX12. The game-side DX11 setting is the fix.

### Do NOT Overwrite D3D DLLs

Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies. Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).

### Launcher vs. Direct Launch

The Gryphline launcher sets up the game's working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Prefer the launcher.

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → No D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with:
```text
d3d11: failed to create device and context (80004005)
```text
and fell back to wined3d (which then served D3D11 through its Vulkan renderer) — easily misread as "Vulkan is broken".

### Diagnosis Chain

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game's process — **wined3d**, not D3DMetal, was serving d3d11, and wined3d's Vulkan renderer can't provide the feature levels Unity asks for → `80004005`.

2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).

3. The log's smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is ntdll.so. CodeWeavers' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build's ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.

4. Fix (one command, now automated in `swap-into-crossover.sh`):
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" \
     .../x86_64-unix/ntdll.so
```bash
   then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Adjacent Findings

- **Direct `Endfield.exe` launch does not inherit the launcher's DirectX-11 setting** — the launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal
