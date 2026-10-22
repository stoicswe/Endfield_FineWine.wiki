# The Working Solution — Endfield_FineWine

> **Status: ✅ WORKING**  
> **Tested on:** Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3.0  
> **Verified:** VMProtect/TenProtect, ACE anti-cheat, D3DMetal rendering, login screen

## Overview

Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, to the login screen. This was universally considered impossible (CodeWeavers rated it "Installs, Will Not Run"; the community consensus was that CrossOver + Endfield could not work). It works.

## What Works

- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ ACE anti-cheat fully passes (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ Graphics via Apple D3DMetal (`using d3dmetal as the graphics backend`)
- ✅ Login screen renders — the game is playable to the point of account login
- ⚠️ One non-fatal residual: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton\'s maintainer noted this abort "isn\'t really related" to the blocker; it\'s not in the em-backports). The game reaches login regardless.

## The Two Novel Discoveries

Both are **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions, fixed in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver\'s existing `handle_cet_nop`/`emulate_xgetbv` hacks:

### 1. Rosetta faults on a plain NOP

VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them and CrossOver\'s `handle_cet_nop` had no `0F 1F` case. → Decode the NOP length and skip it (it has no side effects). *Cleared stage 1 — the protector runs and ACE loads.*

### 2. Rosetta mis-classifies a privileged instruction

ACE\'s driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE\'s SEH expects; under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13. → On the Rosetta path, call Wine\'s existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). *Cleared the ACE driver check.*

**Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

## The Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3\'s Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUserApcDispatcher`/`KiUserCallbackDispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE\'s driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

## How It\'s Deployed (the swap into CrossOver)

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build).
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

## Reproduce from Scratch

```bash
scripts/build-wine.sh  # deps→fetch→configure→build under `arch -x86_64`

# Apply all patches (git apply)

scripts/swap-into-crossover.sh
```yaml

Full build details: [04-building-crossover-wine.md](04-building-crossover-wine.md).

## Operational Notes: Graphics Renderer & Game Updates (learned 2026-07-15)

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile). Native Vulkan renders through MoltenVK, and the patched app bundles a patched MoltenVK ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice. Set the renderer in the launcher\'s / in-game graphics settings (persists in the game\'s prefs / `Software\\Gryphline\\Endfield`).
- **A game update can reset the renderer back to DirectX 12** → white screen returns. Re-select DirectX 11 (or Vulkan). (This is exactly what happened on 2026-07-15.)
- **Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does NOT reroute the game\'s DX12 off `vkd3d`** — verified. It helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.
- **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver\'s own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).
- **Launcher vs. direct launch:** the Endfield launcher sets up the game\'s working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Prefer the launcher.
- **The 2026-07-16 regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)**

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d (which then served D3D11 through its Vulkan renderer) — easily misread as "Vulkan is broken". That fallback was the *symptom*; the DX11 device-create failure was the disease. (The game\'s own native Vulkan mode is a separate path and renders through MoltenVK.) Diagnosis chain, for posterity:

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game\'s process — **wined3d**, not D3DMetal, was serving d3d11, and wined3d\'s Vulkan renderer can\'t provide the feature levels Unity asks for → `80004005`.
2. CrossOver applies the bottle\'s `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).
3. The log\'s smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen\'d library\'s `@rpath` dependencies through the **calling image\'s** `LC_RPATH` — the caller is ntdll.so. CodeWeavers\' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build\'s ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.
4. Fix (one command, now automated in `swap-into-crossover.sh`):
   `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

Two adjacent findings from the same investigation:
- **A direct `Endfield.exe` launch does not inherit the launcher\'s DirectX-11 setting** — the launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed during the working period, and is now back to stock 3.0; the rebuilt patch app therefore had 3.0 until GPTK4 was reinstalled from `~/Downloads/GPTK_4/redist/lib/external`. The 80004005 was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is 4.0b1, which is what the patch app now carries. (D3DMetal reports an NVIDIA-spoofed adapter — `vendorID=10de` — so the DLSS/streamline path can bind to MetalFX; this is expected.)
- CodeWeavers\' compat database (`~/Library/Application Support/CrossOver/compatdb-26.dat`, auto-downloaded) was investigated and is **innocent** — no need to touch it.

## Follow-ups (polish, not blockers)

- Add `PsGetProcessExitStatus` as an em-backport stub to silence the one residual ACE-thread abort.
- Play-test past login (combat/rendering stability, the QPC-timing × D3DMetal interaction, DLSS fallback since it\'s NVIDIA-only).
- **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon.
- A distributable: bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3.

## References

- [13-working-solution.md](13-working-solution.md) — the full engineering write-up
- [10-milestone-1-results.md](10-milestone-1-results.md) — the actual failure signature captured on stock CrossOver
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — the stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP)
- [04-building-crossover-wine.md](04-building-crossover-wine.md) — building CrossOver Wine from source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — getting a custom Wine into CrossOver.app
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — the dw-proton ACE patches (patch-level inventory)
- [technical.md](technical.md) — technical architecture & under the hood
- [installation.md](installation.md) — installation & setup
- [graphics-performance.md](graphics-performance.md) — hardware specs & real-world performance
- [troubleshooting.md](troubleshooting.md) — troubleshooting
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — performance on 16 GB Macs

## Quick Start

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: it creates the patched copy, optionally installs **Apple\'s GPTK4 / D3DMetal 4** (with a link to Apple\'s download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

The patcher can also install **Apple\'s GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

Once the game is installed, start it with `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)); the Gryphline launcher is only needed to install and update the game.

### Manual Build and Installation

#### Dependancies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver\'s GUI

open /Applications/CrossOver_Endfield_Patch.app
