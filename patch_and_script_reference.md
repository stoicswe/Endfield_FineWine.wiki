# Patch & Script Reference

This page is the definitive reference for the **patches** applied to CrossOver's Wine and the **scripts** that build, deploy, and run the Endfield_FineWine compatibility layer. It is the bridge between the high-level guides ([installation.md](installation.md), [technical.md](technical.md)) and the raw source tree.

---

## Table of Contents

1. [Patch Inventory](#patch-inventory)
  - [Stage 1 — macOS Rosetta 2 Fixes](#stage-1--macos-rosetta-2-fixes)
  - [Stage 2 — dw-proton Anti-Cheat Port](#stage-2--dw-proton-anti-cheat-port)
  - [Stage 3 — MoltenVK (Vulkan renderer)](#stage-3--moltenvk-vulkan-renderer)
2. [Script Reference](#script-reference)
  - [Build Scripts](#build-scripts)
  - [Deployment Scripts](#deployment-scripts)
  - [Runtime Scripts](#runtime-scripts)
  - [Diagnostics Scripts](#diagnostics-scripts)
3. [Patch Application Order](#patch-application-order)
4. [Environment Variables](#environment-variables)
5. [Troubleshooting](#troubleshooting)

---

## Patch Inventory

All patches live in [`patches/`](../patches/) and are applied to CrossOver's Wine 11.0 source tree during the build. They are grouped into three stages.

### Stage 1 — macOS Rosetta 2 Fixes

**Location:** [`patches/stage1-macos/`](../patches/stage1-macos/)

These are the two novel fixes discovered by this project. They address bugs in how **Rosetta 2** delivers CPU exceptions for x86_64 instructions on Apple Silicon.

| File | Description |
|---|---|
| `0001-segv_handler-skip-0F-1F-NOP.patch` | **Fix 1 — NOP fault loop.** VMProtect/TenProtect emits multi-byte `0F 1F` NOPs pervasively. Rosetta 2 raises an illegal-instruction fault on some forms of these NOPs, causing an infinite SEH recursive fault loop. This patch decodes the NOP length and skips it in `segv_handler`. |
| `0002-segv_handler-privileged-instr.patch` | **Fix 2 — `mov cr3` misclassification.** ACE's kernel driver reads `CR3` as an anti-VM probe. On Linux this raises `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta 2 it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to abort with "driver error 13". This patch inspects the faulting opcode and delivers the correct exception code. |

**Target file:** `dlls/ntdll/unix/signal_x86_64.c`

> **Why this matters:** These fixes are general CrossOver-on-Apple-Silicon bugs. They affect any VMProtect/TenProtect-protected game and are worth upstreaming to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

### Stage 2 — dw-proton Anti-Cheat Port

**Location:** [`patches/stage2-dwproton/`](../patches/stage2-dwproton/)

These patches are ported from the [dw-proton (Dawn Winery)](https://dawn.wine/) project. They satisfy ACE anti-cheat's kernel-mode API calls and defeat its environment-detection probes.

| File | Origin | Description |
|---|---|---|
| `0001-ntoskrnl-em-backports.patch` | dw-proton | **17 `ntoskrnl.exe` backports.** Implements/stubs kernel functions ACE's driver calls: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, etc. |
| `0002-kernel32-int3-spoof.patch` | dw-proton | **`KiUser*Dispatcher` int3 spoof.** tpshell (VMProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers. This returns an `int3` stub instead of the real address. Guarded by `#ifdef __x86_64__` and gated to `Endfield.exe` / `EM-Win64-Shipping.exe`. |
| `0003-ntdll-NtDelayExecution-QPC.patch` | dw-proton | **`NtDelayExecution` via QPC.** Replaces relative waits with high-resolution QueryPerformanceCounter spin loops to avoid ACE timing timeouts. |
| `0004-wdfldr-stubs.patch` | dw-proton | `wdfldr.sys` stubs (`WdfVersionBind`, `WdfDriverMiniportUnload`) for ACE's WDF loader. |
| `0005-ntoskrnl-KeGetCurrentIrql.patch` | dw-proton | Stub `KeGetCurrentIrql` in `ntoskrnl.exe`. |

**Target files:** `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c`, `dlls/ntoskrnl.exe/`

> **Licensing:** These patches are **LGPL-2.1-or-later** (modifications to Wine). See [patches/README.md](../patches/README.md) for full licensing details.

### Stage 3 — MoltenVK (Vulkan renderer)

**Location:** [`patches/moltenvk/`](../patches/moltenvk/)

Patches to MoltenVK for the experimental Vulkan renderer. See [graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer).

| File | Description |
|---|---|
| `0001-mvk-fix-sampler-attribute-bounds.patch` | Fixes `VkShaderModule 'sampler' attribute parameter is out of bounds` errors. |
| `0002-mvk-snowy-forest-gpu-hang.patch` | Addresses GPU hangs in Snowy Forest that cause macOS to kill WindowServer. |

---

## Script Reference

All scripts live in [`scripts/`](../scripts/). They are the user-facing interface to the build, deploy, and run pipeline.

### Build Scripts

#### `build-wine.sh`

Builds the patched Wine from source.

```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Step by step

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure for 64-bit-only build
./scripts/build-wine.sh build      # Compile (make -j)
```yaml

**Key details:**
- Builds a **64-bit-only** Wine (Endfield is 64-bit only).
- Runs under `arch -x86_64` (Rosetta host) — produces x86_64 binaries.
- Does **not** require `cx-llvm` or `win32on64` (no 32-bit support needed).
- Build output: `build/wine-build64/`

#### `build-moltenvk.sh`

Builds the patched MoltenVK for the Vulkan renderer.

```bash
./scripts/build-moltenvk.sh
```bash

**Requirements:** Full Xcode (not just CLT).

### Deployment Scripts

#### `swap-into-crossover.sh`

Deploys the patched Wine modules into a copy of CrossOver.

```bash

# Basic swap

./scripts/swap-into-crossover.sh

# With GPTK4 (D3DMetal 4)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Mod chain support (EFMI)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# Revert mod chain

MOD_CHAIN_REVERT=1 ./scripts/swap-into-crossover.sh
```text

**What it does:**
1. Copies `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
2. Swaps 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for D3DMetal)
4. Re-seals the bundle with an ad-hoc signature
5. Optionally installs GPTK4's D3DMetal

**Flags / Env vars:**

| Flag / Env | Description |
|---|---|
| `--mod-chain` / `MOD_CHAIN=1` | Enable EFMI mod chain support |
| `--mod-chain-revert` / `MOD_CHAIN_REVERT=1` | Revert mod chain changes |
| `--bottle <name>` / `MOD_BOTTLE=<name>` | Specify bottle name (default: "Arknights Endfield") |
| `--app <path>` / `MOD_APP=<path>` | Specify patched app path |
| `--importer <path>` / `MOD_IMPORTER=<path>` | Specify EFMI folder |
| `--chain-mode path\|copy` / `MOD_CHAIN_MODE=<mode>` | Chain mode: absolute path or copy next to EFMI |
| `--skip-app-patch` / `SKIP_APP_PATCH=1` | Run only the mod chain step |
| `GPTK_DIR=<path>` | Path to GPTK4 redist/lib/external |
| `SKIP_GPTK=1` | Skip GPTK4 installation |

#### `create-bottle.sh`

Creates the "Arknights Endfield" bottle with optimal settings.

```bash
./scripts/create-bottle.sh
```bash

**Bottle configuration:**
- Windows 11 64-bit
- D3DMetal backend
- DLSS (MetalFX) enabled
- MSync enabled

### Runtime Scripts

#### `launch-endfield.sh`

Launches the game with the correct settings.

```bash

# Default: DirectX 11

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh        # Full CrossOver log

# Vulkan renderer (experimental)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh

# Custom graphics args

GFXARGS="-force-d3d11 -novid" ./scripts/launch-endfield.sh
```text

**What it does:**
- Cleans up stale `wineserver` processes
- Sets up the correct Wine prefix and environment
- Passes `-force-d3d11` by default (required for rendering)
- Optionally captures debug logs

#### `01-capture-failure.sh`

Captures a failure log for bug reports.

```bash
./scripts/01-capture-failure.sh
```bash

**Output:** `~/endfield-debug/<timestamp>/` containing `cxlog.txt`, `inventory.txt`, and `macos-log.txt`.

### Diagnostics Scripts

#### `diagnose-vulkan.sh`

Diagnoses Vulkan/MoltenVK issues.

```bash
./scripts/diagnose-vulkan.sh
```bash

#### `diagnose-graphics.sh`

Diagnoses graphics backend issues.

```bash
./scripts/diagnose-graphics.sh
```bash

---

## Patch Application Order

Patches are applied in a specific order during the build. The `build-wine.sh apply` step handles this automatically, but understanding the order matters for debugging:

```text
1. Stage 1 (macOS Rosetta fixes)
   └─ 0001-segv_handler-skip-0F-1F-NOP.patch
   └─ 0002-segv_handler-privileged-instr.patch

2. Stage 2 (dw-proton anti-cheat)
   └─ 0001-ntoskrnl-em-backports.patch
   └─ 0002-kernel32-int3-spoof.patch
   └─ 0003-ntdll-NtDelayExecution-QPC.patch
   └─ 0004-wdfldr-stubs.patch
   └─ 0005-ntoskrnl-KeGetCurrentIrql.patch

3. Build fixes
   └─ 0001-vulkan-soname-fallback.patch
```text

---

## Environment Variables

### Build-time

| Variable | Default | Description |
|---|---|---|
| `CROSSOVER_VERSION` | `26.3` | CrossOver version to build against |
| `WINE_SRC_URL` | (auto) | URL to download Wine source |
| `BUILD_JOBS` | `$(nproc)` | Number of parallel make jobs |

### Runtime

| Variable | Default | Description |
|---|---|---|
| `DEBUG` | (unset) | `light` for Wine errors, `1` for full CrossOver log |
| `GFXARGS` | `-force-d3d11` | Graphics arguments passed to Endfield.exe |
| `GAMEDIR` | (auto) | Path to the game installation |
| `BOTTLE` | `Arknights Endfield` | CrossOver bottle name |
| `PROTON_ENABLE_INT3_HACK` | (unset) | Force-enable the int3 dispatcher spoof |

### Mod Chain (EFMI)

| Variable | Default | Description |
|---|---|---|
| `MOD_CHAIN` | `0` | Enable mod chain support |
| `MOD_BOTTLE` | `Arknights Endfield` | Bottle name for mod chain |
| `MOD_APP` | (auto) | Path to patched CrossOver app |
| `MOD_IMPORTER` | (auto) | EFMI folder path |
| `MOD_CHAIN_MODE` | `path` | `path` (absolute) or `copy` (next to EFMI) |
| `SKIP_APP_PATCH` | `0` | Skip app patching, run only mod chain |

---

## Troubleshooting

### Patches fail to apply

```bash

# Check if patches apply cleanly

cd build/wine-src
git apply --check ../patches/stage1-macos/*.patch
git apply --check ../patches/stage2-dwproton/*.patch
```bash

If a patch fails, the Wine source may have changed. Check the [patches/README.md](../patches/README.md) for version compatibility.

### Build fails with "bison version too old"

```bash
brew install bison
echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```bash

### `swap-into-crossover.sh` fails with "Operation not permitted"

The patched app may have been launched before. Move it to Trash, then re-run the script.

### Game shows white screen

The game is running in Vulkan/DX12 mode. Launch with DirectX 11:
- Use the Gryphline launcher's **"Launch with DirectX 11"** dropdown
- Or run: `GFXARGS=-force-d3d11 ./scripts/launch-endfield.sh`

### "driver error 13" from ACE

The patched modules aren't loading. Verify:
1. You're running `CrossOver_Endfield_Patch.app`, not the stock `CrossOver.app`
2. The swap completed successfully (check `codesign --verify`)
3. The rpath was added to `ntdll.so`:
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

### Mod chain not working

Check the EFMI `d3dx.ini` was modified:
```bash
grep proxy_d3d11 "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/d3dx.ini"
```bash

Look for `Proxy loading active, Forcing load_library_redirect=0` in `EFMI/d3d11_log.txt`.

---

## Related Documentation

- [patches/README.md](../patches/README.md) — Full patch inventory with licensing details
- [scripts/README.md](../scripts/README.md) — Detailed script documentation
- [installation.md](installation.md) — Step-by-step installation guide
- [technical.md](technical.md) — Technical architecture deep dive
- [graphics-performance.md](graphics-performance.md) — Graphics backend selection and tuning
- [troubleshooting.md](troubleshooting.md) — Common failure scenarios and fixes

---

## Patch Details

### Stage 1: `0001-segv_handler-skip-0F-1F-NOP.patch`

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -1234,6 +1234,20 @@ static void segv_handler( int sig, siginfo_t *siginfo, void *context )
         case 0x1E:  /* RDSSP */
             context->uc_mcontext.gregs[REG_RIP] += 3;
             return;
- case 0x1F:  /* Multi-byte NOP (0F 1F) */
- {
- /* Decode the NOP length and skip it */
- BYTE *code = (BYTE *)context->uc_mcontext.gregs[REG_RIP];
- if (code[0] == 0x0F && code[1] == 0x1F)
- {
- int len = decode_nop_length(code);
- context->uc_mcontext.gregs[REG_RIP] += len;
- return;
- }
- break;
- }
         /* ... existing code ... */
     }
```text

### Stage 2: `0002-kernel32-int3-spoof.patch`

```diff
--- a/dlls/kernel32
