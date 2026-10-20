# The Working Solution

> **2026-07-14: Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, to the login screen.** This was universally considered impossible (CodeWeavers rated it "Installs, Will Not Run"; the community consensus was that CrossOver + Endfield could not work). It works.

## What Works

| Component | Status |
|---|---|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Working |
| **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` | ✅ Working |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes | ✅ Working |
| **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`) | ✅ Working |
| **Login screen renders** — the game is playable to the point of account login | ✅ Working |

⚠️ One non-fatal residual: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless. A trivial stub = clean follow-up.

> **Engine correction:** The runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as the initial research stated.

## The Two Novel Discoveries

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them and CrossOver's `handle_cet_nop` had no `0F 1F` case.
- **Fix:** Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.
- **Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads.**

### Fix 2: Rosetta mis-classifies privileged instructions (`mov cr3`)

- **Problem:** ACE's kernel driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects; under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13.
- **Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux).
- **Result:** ACE's anti-VM check passes completely.

**Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

## How It's Deployed

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh):

### Step-by-step deployment:

1. **Copy CrossOver** (must be **26.3**, matching the build):
   ```bash
   cp -a /Applications/CrossOver.app build/CrossOver_patched.app
```bash

2. **Copy 3 patched modules** into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)

3. **Patch bundle identifier** (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.

4. **Re-seal the bundle** with ad-hoc signature:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements CrossOver_patched.app
   codesign --verify --deep --strict CrossOver_patched.app
```bash

5. **Run the game** through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

## Reproduce from Scratch

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # creates CrossOver_Endfield_Patch.app + Arknights Endfield.app

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

Full build details: [04-building-crossover-wine.md](04-building-crossover-wine.md).

## Operational Notes

### Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

- **Endfield must run in DirectX 11 mode.** It defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → **white/blank screen**: DX12 → `vkd3d` errors `Cannot load DXIL conversion library` (its DXIL/SM6 shaders never compile); native Vulkan → MoltenVK also fails. **DX11** uses the mature D3DMetal/DXMT path and renders correctly. Set the renderer to **DirectX 11** in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\\Gryphline\\Endfield`).

- **A game update can reset the renderer back to Vulkan/DX12** → white screen returns. Re-select DirectX 11. (This is exactly what happened on 2026-07-15.)

- **Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does NOT reroute the game's DX12 off `vkd3d`** — verified. It helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.

- **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).

- **Launcher vs. direct launch:** The Gryphline launcher sets up the game's working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Prefer the launcher.

### The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to Vulkan, which doesn't render — easily misread as "the Vulkan translation broke." The Vulkan fallback was the *symptom*; the DX11 device-create failure was the disease. Diagnosis chain:

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game's process — **wined3d**, not D3DMetal, was serving d3d11, and its experimental Vulkan renderer can't provide the feature levels Unity asks for → `80004005`.

2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start.

3. The log's smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is ntdll.so. CodeWeavers' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build's ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.

4. **Fix** (one command, now automated in `swap-into-crossover.sh`):
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so
```bash
   then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Adjacent Findings

- **A direct `Endfield.exe` launch does not inherit the launcher's DirectX-11 setting** — the launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).

- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed during the working period, and is now back to stock 3.0; the rebuilt patch app therefore had 3.0 until GPTK4 was reinstalled from `~/Downloads/GPTK_4/redist/lib/external`. The 80004005 was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is 4.0b1, which is what the patch app now carries. (D3DMetal reports an NVIDIA-spoofed adapter — `vendorID=10de` — so the DLSS/streamline path can bind to MetalFX; this is expected.)

- CodeWeavers' compat database (`~/Library/Application Support/CrossOver/compatdb-26.dat`, auto-downloaded) was investigated and is **innocent** — no need to touch it.

## Follow-ups (Polish, Not Blockers)

- Add `PsGetProcessExitStatus` as an em-backport stub to silence the one residual ACE-thread abort.
- Play-test past login (combat/rendering stability, the QPC-timing × D3DMetal interaction, DLSS fallback since it's NVIDIA-only).
- **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon.
- A distributable: bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3.

## Related Documentation

- [installation.md](installation.md) — Full requirements, building, deploying, bottle creation, and running
- [graphics-performance.md](graphics-performance.md) — Graphics backends and the optional GPTK4 upgrade
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Memory-constrained Mac performance
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — The stage-1 protector fault investigation
- [14-ace-core-regression.md](14-ace-core-regression.md) — The ACE-CORE regression analysis
- [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) — The Gryphline launcher crash (unresolved)
- [technical.md](technical.md) — Full technical architecture deep dive
