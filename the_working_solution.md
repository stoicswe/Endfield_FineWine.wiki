# The Working Solution ✅

> **Status:** ✅ Working — verified 2026-07-14 on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3). Also verified on M3 / macOS 26.5 and base M4 (16 GB, playable with memory constraints).

**Arknights: Endfield** now reaches the login screen on Apple Silicon macOS through a custom-patched CrossOver Wine. This page documents **what works**, **why it works**, and **how to reproduce it**.

---

## What Works

| Component | Status |
|---|---|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Runs without crashing |
| **ACE anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | ✅ Passes fully — no driver-error-13 |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes |
| Graphics via Apple D3DMetal | ✅ Renders correctly |
| Login screen | ✅ Reaches login |

> ⚠️ **One residual:** An ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` — this is **not** in the em-backports and is unrelated to the blocker. The game reaches login regardless. Trivial stub = clean follow-up.

**Engine correction:** Runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as earlier research stated.

---

## The Two Novel Discoveries

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case). They fix **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions:

### Bug 1: Rosetta Faults on a Plain NOP

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch). Rosetta raises an illegal-instruction fault on them; CrossOver's `handle_cet_nop` had no `0F 1F` case.

**Fix:** Decode the NOP length and skip it (zero side effects).

**Result:** Clears stage 1 — the protector runs and ACE loads.

### Bug 2: Rosetta Mis-classifies Privileged Instructions

**Problem:** ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it arrives as an *invalid-opcode* fault → Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE fails with driver-error-13.

**Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux).

**Result:** ACE's anti-VM check passes.

> **Both are general CrossOver-on-Apple-Silicon bugs** (affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patch provenance:**
- [patches/stage1-macos/](../patches/stage1-macos/) — our Rosetta fixes
- [patches/stage2-dwproton/](../patches/stage2-dwproton/) — dw-proton set

> The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (The Swap into CrossOver)

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS.

Automated in [scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh):

```bash

# 1. Copy CrossOver (must be 26.3, matching the build)

cp -a /Applications/CrossOver.app build/CrossOver_patched.app

# 2. Swap the 3 patched modules

cp build/wine-build64/dlls/ntdll/ntdll.so \
   "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
cp build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll \
   "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
cp build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe \
   "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath so cxcompatdb loads (D3DMetal dependency)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
   "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-sign and verify

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Critical:** The `@loader_path/../../../lib64` rpath injection is what makes D3DMetal load. Without it, `cxcompatdb.so` fails to load (missing `libgnutls.30.dylib`), the graphics backend is never applied, and d3d11 falls through to wined3d → error `80004005`.

---

## Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**:

### The DirectX 11 Rule

**Endfield must run in DirectX 11 mode.** It defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → **white/blank screen**:

- **DX12** → `vkd3d` errors `Cannot load DXIL conversion library` (its DXIL/SM6 shaders never compile)
- **Vulkan** → MoltenVK also fails (swapchain recreation bug)

**DX11** uses the mature D3DMetal/DXMT path and renders correctly.

**Set the renderer to DirectX 11 in the launcher:**
- Dropdown next to Start button → **"Launch with DirectX 11"**
- Or launch Unity with `-force-d3d11`

> ⚠️ **A game update can reset the renderer back to Vulkan/DX12** → white screen returns. Re-select DirectX 11.

### What NOT to Do

**Do NOT "fix" the white screen by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies.** Those are only meant to load through CrossOver's own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app`.

### Launching

**From the Gryphline launcher (recommended):**
1. Open **`CrossOver_Endfield_Patch`** (not stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use **"Launch with DirectX 11"** from the dropdown

**Or start `Endfield.exe` directly** (both commands add `-force-d3d11`):

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## The 2026-07-16 Regression: ntdll.so rpath → cxcompatdb → No D3DMetal (SOLVED)

After a clean rebuild, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to Vulkan.

**Diagnosis chain:**

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` — **wined3d**, not D3DMetal, was serving d3d11
2. CrossOver applies `CX_GRAPHICS_BACKEND=d3dmetal` per process via `cxcompatdb.so`, which stock `ntdll.so` dlopens at process start
3. The log's smoking gun: `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is ntdll.so
4. Our minimal Wine build's ntdll.so only had `@loader_path/`; CodeWeavers' ntdll.so carries `@loader_path/../../../lib64`
5. **Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` then re-`codesign`

---

## Reproduce from Scratch

```bash

# 1. Build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# …then install the Gryphline launcher into it via CrossOver's GUI

# 4. Run

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```text

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[installation.md](installation.md)**.

---

## Follow-ups (Polish, Not Blockers)

- [ ] Add `PsGetProcessExitStatus` as an em-backport stub to silence the residual ACE-thread abort
- [ ] Play-test past login (combat/rendering stability, QPC-timing × D3DMetal interaction, DLSS fallback since it's NVIDIA-only)
- [ ] **Upstream the two Rosetta signal fixes to CodeWeavers** (with Bug 45083 as reference)
- [ ] A distributable: bundle the patched modules as a CXPatcher-style overlay so others can apply it to their own CrossOver 26.3

---

## Related Documentation

| Doc | What it covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle setup, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, Vulkan experimental path |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114) |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault investigation |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, build flags |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Code-signing, SIP, quarantine, verified recipe |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on 16 GB Macs |

---

## Debug Logging

To capture a debug log when something goes wrong:

```bash

# Light (Wine errors only — cheap enough to leave on while playing):

DEBUG=light ./scripts/launch-endfield.sh

# Full (heavy):

DEBUG=1 ./scripts/launch-endfield.sh
```sql

If calling `bin/wine` yourself, pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

> **Tip:** If the game white-screens after an update, check whether the renderer reset to Vulkan/DX12. Re-select DirectX 11 in the launcher. If the problem persists, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.
