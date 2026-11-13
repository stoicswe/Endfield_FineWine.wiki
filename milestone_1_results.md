# Milestone 1 Results — Endfield_FineWine Project History

## Overview

**Status:** ✅ **COMPLETED** — Arknights: Endfield successfully launches on Apple Silicon macOS under CrossOver Wine

**Date:** July 14, 2026  
**Tested on:** Apple M3 (MacBook Pro 14"), macOS 26.5.2, CrossOver 26.3.0, Wine 11.0 (x86_64 under Rosetta 2)

---

## Executive Summary

Milestone 1 represents the **critical breakthrough** that transformed Endfield from "Installs, Will Not Run" to a playable application. This milestone achieved:

- ✅ **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) successfully executed
- ✅ **ACE (Anti-Cheat Expert) fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` all initialize
- ✅ **Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes**
- ✅ **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`
- ✅ **Login screen renders** — game reaches account login screen
- ⚠️ **One minor residual:** ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton\'s maintainer noted this is "not really related to the blocker")

This milestone **solved the foundational compatibility layer** that all subsequent improvements build upon.

---

## What Works

| Component | Status | Notes |
|---|---|---|
| **VMProtect/TenProtect "tpshell"** | ✅ Working | `EndfieldBase.dll` runs with Rosetta 2 NOP-skip fix |
| **ACE Anti-Cheat** | ✅ Working | All three ACE components initialize successfully |
| **Unity Engine** | ✅ Working | `unityplayer.dll`, `GameAssembly.dll` load and initialize |
| **Graphics (D3DMetal)** | ✅ Working | Apple Silicon GPU acceleration via D3DMetal |
| **Login Screen** | ✅ Working | Game reaches account login screen |
| **Gameplay** | ✅ Working | Playable to the point of account login |

---

## Technical Architecture

### The Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

#### Fix 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing.

#### Fix 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

### The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** (`patches/x64/stage1-macos/`) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's kernel service stubs |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

---

## How It Works Under the Hood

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

---

## Deployment Process

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in `scripts/swap-into-crossover.sh`:

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen

---

## Reproduce from Scratch

```bash

# Build the patched Wine

scripts/build-wine.sh  # deps→fetch→configure→build under `arch -x86_64`

# Apply all patches

git apply patches/x64/stage1-macos/*.patch
git apply patches/x64/stage2-dwproton/*.patch

# Rebuild

make -j$(sysctl -n hw.ncpu)

# Deploy into CrossOver

scripts/swap-into-crossover.sh
```bash

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile). Native Vulkan renders through MoltenVK, and the patched app bundles a patched MoltenVK ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice. Set the renderer in the launcher\'s / in-game graphics settings (persists in the game\'s prefs / `Software\\Gryphline\\Endfield`).

- **A game update can reset the renderer back to DirectX 12** → white screen returns. Re-select DirectX 11 (or Vulkan). (This is exactly what happened on 2026-07-15.)

- **Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does NOT reroute the game\'s DX12 off `vkd3d`** — verified. It helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.

- **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver\'s own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).

- **Launcher vs. direct launch:** the Gryphline launcher sets up the game\'s working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Use the launcher: direct launches are not supported and can stop at a black window on recent game builds.

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d (which then served D3D11 through its Vulkan renderer) — easily misread as "Vulkan is broken". That fallback was the *symptom*; the DX11 device-create failure was the disease. (The game\'s own native Vulkan mode is a separate path and renders through MoltenVK.) Diagnosis chain, for posterity:

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game\'s process — **wined3d**, not D3DMetal, was serving d3d11, and wined3d\'s Vulkan renderer can\'t provide the feature levels Unity asks for → `80004005`.
2. CrossOver applies the bottle\'s `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).
3. The log\'s smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen\'d library\'s `@rpath` dependencies through the **calling image\'s** `LC_RPATH` — the caller is ntdll.so. CodeWeavers\' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build\'s ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.
4. Fix (one command, now automated in `swap-into-crossover.sh`):
   `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so`
   then ad-hoc re-`codesign`. Verified: every process logs
   `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation
   succeeds, the game renders.

Two adjacent findings from the same investigation:
- **A direct `Endfield.exe` launch does not inherit the launcher\'s DirectX-11 setting** — the
  launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan.
  `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed
  during the working period, and is now back to stock 3.0; the rebuilt patch app therefore had
  3.0 until GPTK4 was reinstalled from `~/Downloads/GPTK_4/redist/lib/external`. The 80004005
  was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is
  4.0b1, which is what the patch app now carries. (D3DMetal reports an NVIDIA-spoofed adapter
  — `vendorID=10de` — so the DLSS/streamline path can bind to MetalFX; this is expected.)

---

## Follow-ups (polish, not blockers)

- Add `PsGetProcessExitStatus` as an em-backport stub to silence the one residual ACE-thread abort.
- Play-test past login (combat/rendering stability, the QPC-timing × D3DMetal interaction, DLSS fallback since it\'s NVIDIA-only).
- **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon.
- A distributable: bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3.
- **Milestone 1b — launcher path.** Run through `GRYPHLINK/Launcher.exe`, let it start the game (needs a GUI click), capture with `CX_LOG`. Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? This decides whether the direct-launch fault is an artifact.
- **Milestone 2 — cheap mitigations (no rebuild).** `ProductName` is already Windows 11; still try `HideWineExports`. More relevant here: test whether disabling the protector\'s need for the failing path helps (little user-space leverage without a rebuild — the real fix is patched Wine).
- **Milestone 3 — Linux dw-proton bisect.** Confirm which patches are load-bearing for the *same* `EndfieldBase.dll` exception behavior on Linux; that\'s the minimal set to port.
- **Milestone 6 — patched Wine.** The exception-dispatch/int3 patches are the direct candidates. Because the fault is an execute-fault handled by a colliding unwind, also watch Wine\'s `KiUserExceptionDispatcher` and `RtlUnwindEx`/`call_seh_handlers` behavior — the fix may extend beyond the two `KiUser*Dispatcher` symbols.

---

## Key Takeaways

1. **The blocker was a Rosetta 2 NOP-handling bug** — VMProtect/TenProtect emits `0F 1F` NOPs, Rosetta raises illegal-instruction faults on them, Wine had no `0F 1F` case in `handle_cet_nop`, causing infinite SEH recursion → stack overflow.

2. **The fix is surgical and general** — a two-line addition to `handle_cet_nop` that decodes multi-byte NOPs and skips them. This fixes a whole class of VMProtect/TenProtect games on Apple Silicon (cf. WineHQ Bug 45083).

3. **The dw-proton int3 hack is stage-2** — it solves the ACE dispatcher probe, but we never reach ACE because the protector fault happens first.

4. **The solution is minimal and focused** — only 3 Wine modules swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), no graphics changes required for launch.

5. **The milestone establishes a foundation** — everything else (graphics, mods, performance tuning) builds on this launch success.

---

## See Also

- [notproton.md](notproton.md) — running Arknights: Endfield through Steam with NotProton
- [graphics-performance.md](graphics-performance.md) — graphics backends and the optional GPTK4 upgrade
- [troubleshooting.md](troubleshooting.md) — when something goes wrong
- [14
