# How It Works: The Working Solution

## Overview

The **Endfield_FineWine working solution** enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom-patched CrossOver Wine**. This represents a significant breakthrough, as CodeWeavers originally rated the game *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible.

### What Makes This Solution Unique

- ✅ **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) now runs successfully
- ✅ **ACE anti-cheat fully passes** with no driver errors
- ✅ **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** with proper backend configuration
- ✅ **Login screen renders** - the game is playable to account login
- ⚠️ One minor residual: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (non-critical)

---

## Technical Architecture (Under the Hood)

### 1. Two Novel Rosetta 2 CPU Bug Fixes

The foundation of this solution lies in two critical Rosetta 2 bug fixes discovered during the research phase:

#### Bug Fix 1: Rosetta faults on multi-byte NOPs (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs (100k+ per launch). Rosetta 2 raises illegal-instruction faults on these valid no-op instructions.
- **Location:** `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, `TRAP_x86_PRIVINFLT` case)
- **Solution:** Added `case 0x1F` to `handle_cet_nop` to decode and skip multi-byte NOPs
- **Impact:** Clears stage 1 - the protector runs and ACE loads

#### Bug Fix 2: Rosetta mis-classifies privileged instructions (`mov rbx, cr3`)

- **Problem:** ACE's driver reads `mov rbx, cr3` (ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`, but under Rosetta it arrives as an *invalid-opcode* fault.
- **Location:** Same file (`signal_x86_64.c`)
- **Solution:** Call Wine\'s existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux)
- **Impact:** Clears the ACE driver check

### 2. dw-proton Anti-Cheat Port

The solution incorporates patches from the **dw-proton (Dawn Winery)** project, which made Endfield launch on Linux:

#### Patch Family 1: `em-backports` (`ntoskrnl.exe` implementations)

- **Purpose:** Implement/stub the 17 kernel functions ACE calls that stock Wine leaves unimplemented
- **Key Functions:** `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, etc.
- **Status:** All 18 confirmed present in dw-proton release `11.0-7`

#### Patch Family 2: `misc-dw` (the HACKs)

- **int3-stub spoof:** Intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and return a naked `int3` stub
- **Gate:** Limited to `Endfield.exe` or `EM-Win64-Shipping.exe` processes
- **Purpose:** Defeats ACE's TenProtect dispatcher-hook / environment probe

#### Patch Family 3: `NtDelayExecution` via QPC

- **Purpose:** Reimplement relative waits using `QueryPerformanceCounter` + busy-select for timing-sensitive applications
- **Location:** `dlls/ntdll/unix/sync.c`

### 3. Surgical Module Swap & Dynamic Linking

Instead of replacing the entire CrossOver app, the solution performs **surgical swaps** of only three core modules:

| Module | Location in CrossOver | Contains | Purpose |
|---|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + NtDelayExecution | Signal handling + timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 hack | Dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backports | Kernel API surface |

#### Dynamic Linking Fix (Critical)

- **Problem:** `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib`
- **Root Cause:** Our minimal Wine build's `ntdll.so` only had `@loader_path/` rpath, missing `@loader_path/../../../lib64`
- **Solution:** Use `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so`
- **Impact:** Ensures D3DMetal backend is applied per process

### 4. Graphics Translation Mechanics

#### Backend Selection in CrossOver 26

CrossOver 26's Advanced Settings expose five per-bottle backends:
- `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`

#### Recommended Graphics Stack

1. **DirectX 11** (forced via `-force-d3d11` or launcher option)
2. **D3DMetal** (Apple's DirectX → Metal translation)
3. **MSync** (Mach-semaphore sync)
4. **DLSS** (MetalFX upscaling)

#### Why DirectX 11 Works

- **DX12:** Fails with `vkd3d` errors (`Cannot load DXIL conversion library`)
- **Vulkan:** Experimental, needs newer MoltenVK than CrossOver ships
- **DX11:** Uses mature D3DMetal/DXMT path and renders correctly

---

## Complete Patch Set

### Applied to CrossOver 26.3's Wine 11.0

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

---

## Step-by-Step Implementation

### Prerequisites

- Apple Silicon Mac (M-series)
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- CrossOver 26.3 (licensed)
- Xcode CLT / Homebrew
- ~5 GB for build tree; build ~10 min on 10-core M4

### Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

### Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Applies GPTK4's D3DMetal if available
4. Re-seals the bundle with ad-hoc signature
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it via CrossOver's GUI.

### Run the Game

**From the Gryphline launcher (recommended):**
1. Open `CrossOver_Endfield_Patch.app` (not stock CrossOver)
2. Select the "Arknights Endfield" bottle
3. Double-click GRYPHLINK
4. Use the dropdown next to Start → **"Launch with DirectX 11"**

**Or start Endfield.exe directly:**
```bash
./scripts/launch-endfield.sh
```bash

---

## Operational Notes & Gotchas

### Graphics Renderer & Game Updates

- **Endfield must run in DirectX 11 mode** - it defaults to Vulkan/DX12, both fail under CrossOver 26.3
- **Game updates can reset the renderer** back to Vulkan/DX12 → white screen returns
- **Do NOT "fix" white screen by overwriting CrossOver's `d3d11/d3d12/dxgi.dll`** with apple_gptk copies - this breaks `unityplayer.dll` init (Windows error 1114)

### The 2026-07-16 Regression: ntdll.so rpath

After a clean rebuild, the game failed with `d3d11: failed to create device and context (80004005)` and fell back to Vulkan. The root cause was missing `@loader_path/../../../lib64` rpath in `ntdll.so`, preventing `cxcompatdb.so` from loading.

### Launcher vs. Direct Launch

- The Gryphline launcher sets up the game's working directory and session
- Launching `Endfield.exe` directly can hit error 1114 on `unityplayer.dll`
- Prefer the launcher for reliability

---

## Performance Considerations

### Memory Requirements

- **Minimum:** 16 GB unified memory (tested on M4, 16 GB)
- **Recommended:** 24 GB+ (M4 Pro tested successfully)
- **MacBook Air:** OFF-LIMITS (no active cooling, ~90°C thermals)

### Performance Tips

1. **Close background applications** before launching
2. **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11")
3. **Set in-game resolution** to 1080p or use 70-80% render scale
4. **Enable MSync** in CrossOver bottle settings
5. **Keep graphics settings moderate** - performance is CPU + RAM bound, not GPU

### Real-World Performance (M4 Pro, 24 GB)

- **~60 FPS on Medium** at 100% render scale
- **CPU completely maxed out** (Rosetta 2 JIT translation overhead)
- **GPU ~55-65% busy** (Unity main thread is the bottleneck)
- **Expect ~90°C thermals** under sustained play

---

## Troubleshooting Common Issues

### Issue: "CrossOver.app is version X, expected 26.3"

- **Solution:** The swap needs a matching Wine ABI. Install CrossOver 26.3.

### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

- **Solution:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

### Issue: ACE "driver error 13" comes back

- **Solution:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify swap paths and that you launched the *patched* app.

### Issue: White / blank screen (very common after a game update)

- **Solution:** Run the game in DirectX 11 mode - start it with the launcher's "Launch with DirectX 11" option.

### Issue: Vulkan mode: screen goes black after changing FPS or V-Sync

- **Solution:** CrossOver's MoltenVK doesn't survive swapchain recreation. Install MoltenVK 1.4.2 or the patched one, or play in DirectX 11.

---

## Verification & Testing

### Debug Logging

To capture debug logs:
```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Performance Monitoring

```bash

# Check system resources during gameplay

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

---

## Related Documentation

### Core Technical Documentation

- **[docs/technical.md](docs/technical.md)** - Full architectural deep dive
- **[docs/installation.md](docs/installation.md)** - Complete build and deployment guide
- **[docs/graphics-performance.md](docs/graphics-performance.md)** - Graphics backends and GPTK4 upgrade

### Research & Investigation

- **[docs/10-milestone-1-results.md](docs/10-milestone-1-results.md)** - Actual failure signature captured
- **[docs/12-stage1-protector-fault.md](docs/12-stage1-protector-fault.md)** - Stage 1 protector fault investigation
- **[docs/11-linux-vs-macos-comparison.md](docs/11-linux-vs-macos-comparison.md)** - Linux vs macOS failure comparison

### Performance & Optimization

- **[docs/performance.md](docs/performance.md)** - Hardware specs and real-world performance
- **[docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)** - Performance on 16 GB Macs

### Troubleshooting

- **[docs/troubleshooting.md](docs/troubleshooting.md)** - Common failures and fixes

---

## Contributing & Upstreaming

### Important Fixes for CodeWeavers

The two Rosetta signal-handling fixes are **general CrossOver-on-Apple-Silicon bugs** and are worth reporting to CodeWeavers (with WineHQ Bug 45083 as reference).

### Community Contributions

- PRs to improve build/deploy scripts
- Packaging improvements (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions

---

## License & Credits

### License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT
- **Patches (`patches/`):** LGCP-2.1-or-later (Wine's license)
- **Source does not include:** Wine, CrossOver, Apple's GPTK, or the game

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer

---

## Quick Reference Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Performance monitoring during gameplay

sysctl vm.swapusage
memory_pressure | tail -1
```text

---

**The Endfield_FineWine working solution** represents a significant achievement in macOS compatibility engineering, combining novel Rosetta 2 bug fixes, anti-cheat patching, and surgical module replacement to bring a previously "impossible" game to life on Apple Silicon.
