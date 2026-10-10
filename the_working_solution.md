# The Working Solution — How Arknights: Endfield Runs on Apple Silicon

> **Status:** ✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [Performance on 16 GB Macs](../performance.md#16-gb-macs)).

This page documents the complete engineering solution that allows **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The game was previously rated *"Installs, Will Not Run"* by CodeWeavers and considered impossible by the community.

---

## What Works

| Component | Status | Details |
|-----------|--------|---------|
| **VMProtect / TenProtect ("tpshell")** | ✅ Passes | `EndfieldBase.dll` protector runs without crashing |
| **ACE Anti-Cheat** | ✅ Fully passes | `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` — **no more driver-error-13** |
| **Unity Engine** | ✅ Loads | `unityplayer.dll`, `GameAssembly.dll` initialize correctly |
| **Graphics** | ✅ Renders | Apple **D3DMetal** backend (`using d3dmetal as the graphics backend`) |
| **Login Screen** | ✅ Reached | Game is playable to account login and beyond |
| **Residual Issue** | ⚠️ Non-fatal | One ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton maintainer noted this "isn't really related" to the blocker; trivial stub = clean follow-up) |

> **Engine Correction:** The runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as initially reported.

---

## The Two Novel Discoveries: Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch; e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

### Bug 2: Rosetta Mis-classifies Privileged Instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

> **Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set (8 Files, ~394 Lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patch locations:**
- Our Rosetta fixes: [`patches/stage1-macos/`](../../patches/stage1-macos/)
- dw-proton set: [`patches/stage2-dwproton/`](../../patches/stage2-dwproton/)

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed: Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules** into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

### Automated Deployment

```bash

# 1. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 4. Run the game — NOT the stock CrossOver app

open /Applications/CrossOver_Endfield_Patch.app
```text

The `swap-into-crossover.sh` script:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Patches `ntdll.so`'s rpath with `install_name_tool`
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature before moving into place

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

### Endfield Must Run in DirectX 11 Mode

- Endfield defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → **white/blank screen**
  - DX12 → `vkd3d` errors `Cannot load DXIL conversion library` (its DXIL/SM6 shaders never compile)
  - Native Vulkan → MoltenVK also fails (see [Vulkan Renderer (Experimental)](../graphics-performance.md#experimental-the-vulkan-renderer))
- **DX11** uses the mature D3DMetal/DXMT path and renders correctly
- Set the renderer to **DirectX 11** in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\Gryphline\Endfield`)

### Game Updates Can Reset the Renderer

- A game update can reset the renderer back to Vulkan/DX12 → white screen returns
- **Fix:** Re-select DirectX 11 in the launcher dropdown (next to Start → "Launch with DirectX 11")

### Setting CrossOver Backend ≠ Game Renderer

- Setting `CX_GRAPHICS_BACKEND=d3dmetal` does **NOT** reroute the game's DX12 off `vkd3d` — verified
- It helps DX11 go to D3DMetal, but will not save you from the game choosing DX12
- **The game-side DX11 setting is the fix**

### Do NOT Overwrite D3D DLLs with `apple_gptk` Copies

> **⚠️ Critical:** Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.

Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).

### Launcher vs. Direct Launch

- The Gryphline launcher sets up the game's working directory (and session)
- Launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`
- **Prefer the launcher** — use the dropdown next to Start → "Launch with DirectX 11"

---

## The 2026-07-16 Regression: `ntdll.so` rpath → `cxcompatdb` → No D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with:
```text
d3d11: failed to create device and context (80004005)
```text
and fell back to Vulkan, which doesn't render — easily misread as "the Vulkan translation broke."

### Diagnosis Chain

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` — **wined3d**, not D3DMetal, was serving d3d11, and its experimental Vulkan renderer can't provide the feature levels Unity asks for → `80004005`.

2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).

3. The log's smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build's `ntdll.so` only had `@loader_path/`**. So `cxcompatdb` silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.

4. **Fix (one command, now automated in `swap-into-crossover.sh`):**
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" .../x86_64-unix/ntdll.so
```bash
   Then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Adjacent Findings

- **Direct `Endfield.exe` launch does not inherit the launcher's DirectX-11 setting** — the launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed during the working period; the rebuilt patch app therefore had 3.0 until GPTK4 was reinstalled. The `80004005` was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is 4.0b1.
- CodeWeavers' compat database (`~/Library/Application Support/CrossOver/compatdb-26.dat`) was investigated and is **innocent** — no need to touch it.

---

## Follow-Ups (Polish, Not Blockers)

- [ ] Add `PsGetProcessExitStatus` as an em-backport stub to silence the one residual ACE-thread abort
- [ ] Play-test past login (combat/rendering stability, the QPC-timing × D3DMetal interaction, DLSS fallback since it's NVIDIA-only)
- [ ] **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon
- [ ] A distributable: bundle the patched modules as a
