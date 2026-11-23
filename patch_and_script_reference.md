# Patch & Script Reference — How It Works

This page is the technical reference for every **patch** and **script** in the Endfield_FineWine project. It explains what each patch does, where it came from, how patches and scripts fit together, and how to use them to build, deploy, and operate the patched CrossOver build that runs Arknights: Endfield on Apple Silicon.

> **Scope:** This reference covers the **FineWine Patcher** path (patched CrossOver 26.3). The standalone FineWine app has its own runtime format described in [finewine-runtime-format.md](../finewine-runtime-format.md) and its own patches under `patches/runtime/` and `patches/fex/`.

---

## 1. Overview

Endfield_FineWine ships two kinds of artifacts:

| Artifact | Location | Purpose |
|---|---|---|
| **Patches** | `patches/` | Source-level modifications to Wine, DXMT, DXVK, MoltenVK, FEX, and the FineWine runtime. Applied during the build. |
| **Scripts** | `scripts/` | Shell and Swift scripts that build Wine, apply patches, swap modules into CrossOver, create bottles, launch the game, and capture diagnostics. |

The general flow is:

```bash
Build Wine → Apply patches → Swap patched modules into CrossOver → Create bottle → Install game → Launch
   │              │                   │                              │             │           │
scripts/build-wine.sh   scripts/swap-into-crossover.sh   scripts/create-bottle.sh   Gryphline launcher   scripts/launch-endfield.sh
```text

---

## 2. Patch Reference

Patches are organized by **stage** and **target**. The patch inventory and licensing notes live in [`patches/README.md`](../patches/README.md); this section summarizes the operational categories.

### 2.1 Patch Categories

| Category | Directory | Target | What it fixes |
|---|---|---|---|
| **Stage 1 — macOS/Rosetta fixes** | `patches/x64/stage1-macos/` | Wine 11.0 (`ntdll.so`) | Two novel Rosetta 2 signal-handling bugs: multi-byte `0F 1F` NOP faults and privileged-instruction (`mov cr3`) mis-classification. |
| **Stage 2 — dw-proton ACE patches** | `patches/x64/stage2-dwproton/` | Wine 11.0 (`kernel32.dll`, `ntoskrnl.exe`, `ntdll.so`) | Port of the Linux dw-proton anti-cheat patches: `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing, and 17 `ntoskrnl.exe` em-backports. |
| **ACE-CORE regression fixes** | `patches/x64/stage2-dwproton/ace-core/` | Wine 11.0 | Fixes for the Oct-2026 `ACE-CORE*.sys` driver regression (`KeBugCheckEx 0x65636157`, `lsass.exe`, MDL/section-view, notify routines, Ob callbacks). |
| **ARM patches** | `patches/ARM/` | CrossOver ARM Wine 11.21 | `ntdll.dll` EcCodeBitMap bounds fix, `RtlWalkFrameChain` frame-walk fix, `wdfldr.sys`, `nsi.dll`, and related ARM64EC corrections. |
| **Graphics patches** | `patches/dxmt/`, `patches/dxvk/`, `patches/moltenvk/` | DXMT, DXVK, MoltenVK | Direct3D 9-on-Vulkan, ray tracing pipelines, MetalFX/DLSS NGX entry points, MoltenVK 1.4.2 backports. |
| **Runtime patches** | `patches/runtime/` | FineWine standalone runtime | MSync, x18/low-memory ARM64 support, writable/executable pages, full-screen Spaces, Game Mode, Metal HUD, CJK fonts, Mac file panels, NSIS interpreter. |
| **FEX patches** | `patches/fex/` | FEX emulator | Memory granule for self-modifying code, compact block records, x18 repair, thread-churn fixes. |

### 2.2 Stage 1 — Rosetta 2 Signal Fixes (`patches/x64/stage1-macos/`)

These are the **novel discoveries** of the project — bugs in how Apple's Rosetta 2 delivers CPU exceptions for x86_64 instructions on Apple Silicon.

| Patch | File | Purpose |
|---|---|---|
| `0001-rosetta-nop-skip.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Adds a `case 0x1F` to `handle_cet_nop` that decodes multi-byte `0F 1F` NOP length and advances `RIP` past it. VMProtect/TenProtect emits these pervasively; without this, Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` and the protector loops into a stack overflow. |
| `0002-privileged-instr.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspects the faulting opcode with `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` for instructions like `mov rbx, cr3`. ACE's anti-VM probe expects this code. |

> [!NOTE]
> Both fixes are **general CrossOver-on-Apple-Silicon bugs** (cf. WineHQ Bug 45083) and are worth reporting to CodeWeavers. They are not Endfield-specific.

### 2.3 Stage 2 — dw-proton ACE Patches (`patches/x64/stage2-dwproton/`)

Ported from Linux dw-proton release `11.0-7` (commit `b816be489…`). See [`02-dwproton-ace-patches.md`](../project-information/02-dwproton-ace-patches.md) for the verbatim inventory.

| Patch family | Target | Contents |
|---|---|---|
| `em-backports/` | `dlls/ntoskrnl.exe/` | 17 kernel routines ACE's driver calls: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, etc. |
| `misc-dw/` | `dlls/kernel32/`, `dlls/ntdll/unix/` | `KiUserApcDispatcher`/`KiUserCallbackDispatcher` int3 stub spoof (gated to `Endfield.exe` / `EM-Win64-Shipping.exe`), `NtDelayExecution` QPC busy-wait, `wdfldr.sys` stubs. |
| `ace-core/` | `dlls/ntoskrnl.exe/`, `server/` | ACE-CORE regression fixes: `DriverInit` return-address kernel bits, `lsass.exe` stub, MDL implementations, process/thread notify routines, ObRegisterCallbacks, load-image notifications. |

> [!WARNING]
> The int3 dispatcher spoof is `#ifdef __x86_64__`-guarded. It **only compiles into an x86_64 Wine build** (i.e. CrossOver under Rosetta 2). It does not exist in a native arm64 CrossOver build.

### 2.4 How Patches Are Applied

Patches are applied with `git apply` during the Wine build:

```bash
./scripts/build-wine.sh apply   # git apply all patches in the verified series
```bash

The apply order is significant: stage 1 patches, then stage 2 dw-proton patches, then ACE-CORE patches, then graphics/runtime patches. If a patch fails to apply, the script stops and reports which patch and why.

> [!TIP]
> To test a single patch in isolation, use `git apply --check patches/.../0001-name.patch` before running the full build.

---

## 3. Script Reference

Scripts live in [`scripts/`](../scripts/README.md). Each script's full help is available with `--help` or `-h`.

### 3.1 Build Scripts

| Script | Purpose | Key subcommands / flags |
|---|---|---|
| `scripts/build-wine.sh` | Build the patched CrossOver Wine 11.0 (64-bit only) | `deps`, `fetch`, `apply`, `configure`, `build`, `all` |
| `scripts/build-finewine-runtime.sh` | Build the standalone FineWine Wine runtime (Wine 11.21 ARM64X) | `all`, `fetch`, `apply`, `build`, `package` |
| `scripts/build-fex.sh` | Build the FEX emulator for x64 translation | `all` |
| `scripts/build-dxmt.sh` | Build DXMT (D3D11→Metal) for the runtime | `all` |
| `scripts/build-moltenvk.sh` | Build MoltenVK (Vulkan→Metal) | `all`, `MVK_FLAVOR=finewine` |
| `scripts/build-wine-arm.sh` | Build CrossOver ARM Wine 11.21 payload | `ARM_WINE_TAG=wine-11.21` |

**Example — full Wine build:**

```bash
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

This runs, in order: install Homebrew dependencies → download CrossOver 26.3 Wine source → apply all 24+ patches → configure (64-bit-only, under `arch -x86_64`) → build with `make -j`.

> [!NOTE]
> Endfield is 64-bit only, so this builds a **64-bit-only Wine** with the standard toolchain. No `cx-llvm` / `win32on64` is required.

### 3.2 Deploy Scripts

| Script | Purpose |
|---|---|
| `scripts/swap-into-crossover.sh` | Copy CrossOver.app, swap in patched modules (+ optional GPTK4 D3DMetal), re-seal the bundle ad-hoc, verify, output `CrossOver_Endfield_Patch.app` |
| `scripts/package.sh` | Package built modules into the deployable payload |
| `scripts/apply-modules.sh` | Apply a module payload to a CrossOver copy |

**Example — scripted deploy (recommended):**

```bash
./scripts/swap-into-crossover.sh
```python

With GPTK4 (optional, highly recommended for performance):

```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

> [!IMPORTANT]
> The patched bundle must be re-sealed after modification. The script handles this automatically. If you modify files inside the patched app by hand, re-seal with:
> ```bash
> codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
> ```

### 3.3 Bottle & Game Scripts

| Script | Purpose | Key environment variables |
|---|---|---|
| `scripts/create-bottle.sh` | Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync) | `MSYNC`, `BACKEND`, `UPDATE`, `METAL_HUD` |
| `scripts/launch-endfield.sh` | Launch Endfield directly (unsupported reference path) | `DEBUG`, `GFXARGS` |
| `scripts/01-capture-failure.sh` | Capture a failure log with `CX_LOG` + `--wait-children` | `WINEDEBUG`, `CX_LOG` |

**Example — create the bottle:**

```bash
./scripts/create-bottle.sh
```bash

**Example — disable MSync for a bottle with launcher crashes:**

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

**Example — enable Metal Performance HUD:**

```bash
METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### 3.4 Integration Scripts

| Script | Purpose |
|---|---|
| `scripts/notproton-register.sh` | Register the patched CrossOver as a NotProton/Steam compatibility tool (`--app`, `--display-name`, `--unregister`, `--help`) |

**Example — register for Steam/NotProton:**

```bash
./scripts/notproton-register.sh
```python

---

## 4. The Pipeline: From Source to Running Game
