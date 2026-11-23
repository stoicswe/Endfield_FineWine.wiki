# The Working Solution

> **Status:** ✅ **Working** — Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine, past the VMProtect/TenProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, to the login screen and gameplay.

**Verified on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)).

---

## What Works

| Component | Status | Notes |
|-----------|--------|-------|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ | Cleared by Rosetta 2 NOP-skip fix |
| ACE anti-cheat (full stack) | ✅ | `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` — no more driver-error-13 |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ | Loads and initializes (Unity IL2CPP, not Unreal Engine 5) |
| Graphics via Apple D3DMetal | ✅ | `using d3dmetal as the graphics backend` |
| Login screen & gameplay | ✅ | Fully playable to account login and beyond |
| Residual ACE thread abort | ⚠️ Non-fatal | `ntoskrnl.exe.PsGetProcessExitStatus` — dw-proton maintainer notes this "isn't really related" to the blocker; game reaches login regardless |

---

## The Two Novel Discoveries

Both are **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions, fixed in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks:

### 1. Rosetta Faults on a Plain NOP

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them and CrossOver's `handle_cet_nop` had no `0F 1F` case.

**Fix:** Decode the NOP length and skip it (it has no side effects).

**Result:** Cleared stage 1 — the protector runs and ACE loads.

### 2. Rosetta Mis-classifies a Privileged Instruction

**Problem:** ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects; under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13.

**Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux).

**Result:** Cleared the ACE driver check.

> **Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patches:** [patches/x64/stage1-macos/](../patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](../patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (The Swap into CrossOver)

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh):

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

# re-seal the outer bundle with ad-hoc signature

# xattr -drs com.apple.quarantine

# 5. Run the game through CrossOver_Endfield_Patch.app against the bottle → login screen

```bash

---

## Reproduce from Scratch

```bash

# Build the patched Wine

./scripts/build-wine.sh all   # deps → fetch → apply patches → configure → build (~20-60 min)

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle and install the game

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install the Gryphline launcher into it via the patched CrossOver's bottle page

# Start the game from the launcher → "Launch with DirectX 11"

```text

**Full build details:** [04-building-crossover-wine.md](04-building-crossover-wine.md)

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

### Renderer Selection

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12.
- **DX12 fails under CrossOver 26.3** → white/blank screen (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile).
- **Native Vulkan** renders through MoltenVK, and the patched app bundles a patched MoltenVK ([graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer)).
- **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice.
- Set the renderer in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\Gryphline\Endfield`).

### Game Updates Reset the Renderer

- A game update can reset the renderer back to **DirectX 12** → white screen returns.
- **Fix:** Re-select DirectX 11 (or Vulkan) in the launcher.

### CrossOver Backend ≠ Game Renderer

- Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does **NOT** reroute the game's DX12 off `vkd3d` — verified.
- It helps DX11 go to D3DMetal, but will not save you from the game choosing DX12.
- **The game-side DX11 setting is the fix.**

### Don't Swap D3D DLLs Manually

> **Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.**

Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).

### Launcher vs. Direct Launch

- The Gryphline launcher sets up the game's working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`.
- **Use the launcher:** direct launches are not supported and can stop at a black window on recent game builds.

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d (which then served D3D11 through its Vulkan renderer) — easily misread as "Vulkan is broken". That fallback was the *symptom*; the DX11 device-create failure was the disease.

### Diagnosis Chain

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` in the game's process — **wined3d**, not D3DMetal, was serving d3d11, and wined3d's Vulkan renderer can't provide the feature levels Unity asks for → `80004005`.
2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).
3. The log's smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is ntdll.so. CodeWeavers' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build's ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.
4. **Fix (one command, now automated in `swap-into-crossover.sh`):**
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so
```bash
   then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Adjacent Findings

- **A direct `Endfield.exe` launch does not inherit the launcher's DirectX-11 setting** — the launcher passes it at spawn. Without `-force-d3d11` Unity defaults to Vulkan. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed during the working period, and is now back to stock 3.0; the rebuilt patch app therefore had 3.0 until GPTK4 was reinstalled from `~/Downloads/GPTK_4/redist/lib/external`. The 80004005 was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is 4.0b1, which is what the patch app now carries. (D3DMetal reports an NVIDIA-spoofed adapter — `vendorID=10de` — so the DLSS/streamline path can bind to MetalFX; this is expected.)
- CodeWeavers' compat database (`~/Library/Application Support/CrossOver/compatdb-26.dat`, auto-downloaded) was investigated and is **innocent** — no need to touch it.

---

## Follow-ups (Polish, Not Blockers)

- [ ] Add `PsGetProcessExitStatus` as an em-backport stub to silence the one residual ACE-thread abort.
- [ ] Play-test past login (combat/rendering stability, the QPC-timing × D3DMetal interaction, DLSS fallback since it's NVIDIA-only).
- [ ] **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon.
- [ ] A distributable: bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, launching |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4, DXMT, Vulkan, performance tuning |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Macs, settings, freeze diagnosis |
| [technical.md](technical.md) | Deep technical architecture, Rosetta fixes, anti-cheat port, graphics pipeline |
| [14-ace-core-regression.md](14-ace-core-regression.md) | Oct 2026 ACE-CORE driver regression analysis and fix |
| [patches/README.md](../patches/README.md) | Every patch and its provenance |
| [scripts/README.md](../scripts/README.md) | Build, swap, bottle, launch, and capture scripts |

---

## Quick Reference: Key Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy patched modules into CrossOver copy

./scripts/swap-into-crossover.sh

# Create/update the bottle with optimal settings

./scripts/create-bottle.sh

# Launch the game (via launcher, DX11)

./scripts/launch-endfield.sh

# Capture a failure log for debugging

./scripts/01-capture-failure.sh

# Register with NotProton for Steam integration

./scripts/notproton-register.sh
```text

---

## Architecture Diagram

```mermaid
