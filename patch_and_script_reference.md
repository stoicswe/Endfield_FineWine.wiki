# Patch & Script Reference

> **What this page covers:** The complete inventory of Wine patches and helper scripts that make *Arknights: Endfield* run on Apple Silicon macOS. Use this as a quick reference for what gets built, what gets swapped, and how to drive the process manually.  
>  
> For the *user-facing* steps (build, deploy, launch) see [`installation.md`](installation.md). For the engineering story behind each patch see the **How it works** docs, especially [13 — The working solution](13-working-solution.md).

---

## 1. Patches

All patches are applied to a **CrossOver 26.2 (Wine 11.0) source tree** before building. They are organised into two stages:

| Stage | Directory | Origin | Purpose |
|-------|-----------|--------|---------|
| **1** | `patches/stage1-macos/` | **Our own** Rosetta‑2 fixes | Make the VMProtect/TenProtect protector survive under Rosetta |
| **2** | `patches/stage2-dwproton/` | dw‑proton (Dawn Winery) | ACE anti‑cheat compatibility (int3 spoof, ntoskrnl backports, timing) |

> **Licensing:** Patches in `patches/stage1-macos/` are MIT (see [LICENSE](LICENSE)). Patches in `patches/stage2-dwproton/` originate from dw‑proton and retain their upstream authors’ rights; they are part of Wine and therefore **LGPL‑2.1‑or‑later**. See [patches/README.md](patches/README.md).

---

### 1.1 Stage 1 — macOS / Rosetta fixes

These are the **novel, macOS‑specific** patches that solve the protector crash. They live in `patches/stage1-macos/` and modify a single file:

**File:** `dlls/ntdll/unix/signal_x86_64.c`

| Patch | Mechanism |
|-------|-----------|
| **`0F 1F` NOP‑skip** | Rosetta 2 raises an illegal‑instruction fault on multi‑byte `0F 1F` NOPs emitted pervasively by VMProtect. This adds a `case 0x1F` to the existing `handle_cet_nop` handler that decodes the NOP length and advances `RIP` past it. |
| **Privileged‑instruction fix** | ACE’s driver reads `mov rbx, cr3` (ring‑0 only). Under Rosetta this arrives as an invalid‑opcode fault; Wine must report it as `EXCEPTION_PRIV_INSTRUCTION` to match Linux behaviour. The patch calls `is_privileged_instr()` on the Rosetta path. |

Both fixes are **general CrossOver‑on‑Apple‑Silicon bugs** and are worth upstreaming to CodeWeavers (cf. WineHQ Bug 45083).

---

### 1.2 Stage 2 — dw‑proton ACE patches

Ported from dw‑proton release `11.0‑7`. These are the patches that make the game launch on Linux; on macOS they are applied **after** Stage 1 is cleared.

#### 1.2.1 `dlls/kernel32/module.c` — int3 stub spoof

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) { … }
static void __attribute__((naked)) int3_stub(void) { asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

- Intercepts `GetProcAddress` for **`KiUserApcDispatcher`** and **`KiUserCallbackDispatcher`**.
- Returns a naked 4×`int3` (`0xCC`) stub instead of Wine’s real dispatcher.
- Defeats ACE’s dispatcher‑hook / environment probe.
- **Gated to** `Endfield.exe` **or** `EM‑Win64‑Shipping.exe`, or force‑enabled with `PROTON_ENABLE_INT3_HACK=1`.
- ⚠️ **x86_64‑only** (`#ifdef __x86_64__`) — compiles into the Rosetta‑translated build.

#### 1.2.2 `dlls/ntdll/unix/sync.c` — `NtDelayExecution` via QPC

Reimplements relative (negative‑timeout) waits using `NtQueryPerformanceCounter` + busy‑`select()`. ACE is timing‑sensitive; this matches the Linux behaviour.

#### 1.2.3 `dlls/ntoskrnl.exe/` — em‑backports (17 functions)

Plain portable C implementations of kernel‑driver exports that ACE calls but stock Wine leaves unimplemented:

`KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`, `MmGetVirtualForPhysical`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `PsGetContextThread`, `create_process_object` (fix), `SeLocateProcessImageName` (follow‑up), `KeCapturePersistentThreadState`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`.

> If a needed function is missing, pull it from the related [`wine‑ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project.

#### 1.2.4 Build‑only fix — `dlls/win32u/vulkan.c`

Adds a `SONAME_LIBVULKAN` fallback so a **minimal** Wine build (no bundled graphics libs) compiles.

---

## 2. Scripts

All scripts live in `scripts/`. They are **MIT‑licensed** (see [LICENSE](LICENSE)).

### 2.1 Build

| Script | Purpose |
|--------|---------|
| `build-wine.sh` | **One‑shot build:** deps → fetch source → apply patches → configure → build (~20–60 min). |
| `build-wine.sh deps` | Install Homebrew dependencies (bison ≥3.0, mingw‑w64, meson, pkg‑config, …). |
| `build-wine.sh fetch` | Download CrossOver 26.2 source (~142 MB), `git init` the tree. |
| `build-wine.sh apply` | `git apply` all 24 patches (verified clean). |
| `build-wine.sh configure` | Configure 64‑bit‑only under `arch -x86_64`. |
| `build-wine.sh build` | `make -j$(sysctl -n hw.ncpu)`. |

**Typical usage:**
```bash
./scripts/build-wine.sh all
```bash

### 2.2 Deployment

| Script | Purpose |
|--------|---------|
| `swap-into-crossover.sh` | Copy `CrossOver.app`, swap the 3 patched modules, re‑seal ad‑hoc, verify, install as `/Applications/CrossOver_Endfield_Patch.app`. |
| `create-bottle.sh` | Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync). |

**Swap (scripted):**
```bash
./scripts/swap-into-crossover.sh
```bash

**Swap with optional GPTK4:**
```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Bottle creation:**
```bash
./scripts/create-bottle.sh

# Re-apply settings to an existing bottle:

UPDATE=1 ./scripts/create-bottle.sh
```bash

### 2.3 Launch

| Script | Purpose |
|--------|---------|
| `launch-endfield.sh` | Start the game via the Gryphline launcher’s “Launch with DirectX 11” (or direct `Endfield.exe` with `-force-d3d11`). Handles wineserver cleanup, graphics args, and optional debug logging. |

**Usage:**
```bash
./scripts/launch-endfield.sh

# With debug logging (light = Wine errors only; 1 = full CrossOver log):

DEBUG=light ./scripts/launch-endfield.sh

# Override graphics args:

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```bash

### 2.4 Diagnostics

| Script | Purpose |
|--------|---------|
| `01-capture-failure.sh` | Capture a full failure log (`CX_LOG` + `--wait-children`) for bug reports. |

**Usage:**
```bash
./scripts/01-capture-failure.sh
```bash

---

## 3. Build & Deploy Workflow (End‑to‑End)

The following diagram shows how the patches and scripts fit together. Each numbered step is a script call.

```text
┌─────────────────────────────────────────────────────────────┐
│  1. Build patched Wine                                       │
│     ./scripts/build-wine.sh all                              │
│     Applies: stage1-macos + stage2-dwproton patches          │
└───────────────┬─────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│  2. Deploy into CrossOver                                     │
│     ./scripts/swap-into-crossover.sh                         │
│     Swaps 3 modules:                                         │
│       • ntdll.so          (Stage 1 fixes + NtDelayExecution) │
│       • kernel32.dll      (int3 spoof)                       │
│       • ntoskrnl.exe      (17 em-backports)                  │
│     Re-seals the bundle ad-hoc, verifies signature.          │
└───────────────┬─────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│  3. Create game bottle                                        │
│     ./scripts/create-bottle.sh                               │
│     Bottle: "Arknights Endfield", Win11 64-bit,              │
│     D3DMetal + DLSS + MSync.                                 │
└───────────────┬─────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│  4. Install game (via CrossOver GUI)                         │
│     Install GRYPHLINK launcher → log in → download game.     │
└───────────────┬─────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│  5. Launch                                                    │
│     ./scripts/launch-endfield.sh                             │
│     Uses "Launch with DirectX 11" (dropdown next to Start).  │
│     Or: open /Applications/CrossOver_Endfield_Patch.app      │
└─────────────────────────────────────────────────────────────┘
```text

---

## 4. Manual Reference

### 4.1 Applying patches manually

If you need to re‑apply or inspect a patch:

```bash
cd build/wine-src
git apply ../patches/stage1-macos/*.patch
git apply ../patches/stage2-dwproton/*.patch
```bash

> Patches are verified to apply cleanly to the CrossOver 26.2 source fetched by `build-wine.sh fetch`.

### 4.2 Swapping modules manually

For auditing or customisation, the manual swap is documented in [`installation.md`](installation.md#3-deploy-into-crossover--manual). The key steps:

1. `ditto` a copy of `CrossOver.app`.
2. Move the original modules aside as `.cxorig` backups.
3. Copy the 3 patched modules from `build/wine-build64/dlls/…`.
4. Add the CrossOver rpath to `ntdll.so`:
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" \
     <app>/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash
5. Re‑seal the bundle:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements \
     <app>/Contents/.../CrossOver_Endfield_Patch.app
```bash

### 4.3 Bottle configuration keys

All settings are stored in the bottle’s `cxbottle.conf`:

| GUI setting | Key | Values |
|-------------|-----|--------|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `w
