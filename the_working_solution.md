# Endfield_FineWine Wiki — The Working Solution

## Overview

**Status (2026-09-23): ✅ Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the ACE (Anti-Cheat Expert) anti-cheat, rendering through Apple's D3DMetal, to the login screen and gameplay. This was universally considered impossible (CodeWeavers rated it "Installs, Will Not Run"; the community consensus was that CrossOver + Endfield could not work).

---

## What Works

- ✅ **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`)
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; **no more driver-error-13**
- ✅ **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`)
- ✅ **Login screen renders** — the game is playable to the point of account login
- ⚠️ One non-fatal residual: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless. Trivial stub = clean follow-up.

> **Engine correction:** the runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as the initial research said.

---

## The Two Novel Discoveries (the parts nobody had solved)

Both are **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions, fixed in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks:

### 1. Rosetta faults on a plain NOP

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them and CrossOver's `handle_cet_nop` had no `0F 1F` case. → Decode the NOP length and skip it (it has no side effects). *Cleared stage 1 — the protector runs and ACE loads.*
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

### 2. Rosetta mis-classifies a privileged instruction

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

> **Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [patches/x64/stage1-macos/](../patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](../patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (the swap into CrossOver)

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build).
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
   - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
   - `x86_64-windows/kernel32.dll` (int3 hack)
   - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

---

## How to Reproduce from Scratch

`scripts/build-wine.sh` (deps→fetch→configure→build under `arch -x86_64`), apply all patches (`git apply`), rebuild, then `scripts/swap-into-crossover.sh`. Full build details: [04-building-crossover-wine.md](04-building-crossover-wine.md).

---

## Operational Notes: Graphics Renderer & Game Updates (learned 2026-07-15)

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile). Native Vulkan renders through MoltenVK, and the patched app bundles a patched MoltenVK ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice. Set the renderer in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\\Gryphline\\Endfield`).
- **A game update can reset the renderer back to DirectX 12** → white screen returns. Re-select DirectX 11 (or Vulkan). (This is exactly what happened on 2026-07-15.)
- **Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does NOT reroute the game's DX12 off `vkd3d`** — verified. It helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.
- **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).
- **Launcher vs. direct launch:** the Gryphline launcher sets up the game's working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Use the launcher: direct launches are not supported and can stop at a black window on recent game builds.

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d (which then served D3D11 through its Vulkan renderer) — easily misread as "Vulkan is broken". That fallback was the *symptom*; the DX11 device-create failure was the disease. Diagnosis chain, for posterity:

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game's process — **wined3d**, not D3DMetal, was serving d3d1