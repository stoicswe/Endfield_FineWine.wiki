# Patch & Script Reference

Complete reference for every patch, script, and tool in the Endfield_FineWine project. This page is the authoritative index for the **How It Works** section — use it to understand what each component does, how to invoke it, and where it fits in the build/deploy/run pipeline.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
  - [Stage 1 — macOS/Rosetta Fixes (`patches/stage1-macos/`)](#stage-1--macosrosetta-fixes-patchesstage1-macos)
  - [Stage 2 — dw-proton Anti-Cheat Port (`patches/stage2-dwproton/`)](#stage-2--dwproton-anti-cheat-port-patchesstage2-dwproton)
  - [MoltenVK Patches (`patches/moltenvk/`)](#moltenvk-patches-patchesmoltenvk)
- [Script Reference](#script-reference)
  - [Build Scripts](#build-scripts)
  - [Deploy / Swap Scripts](#deploy--swap-scripts)
  - [Bottle & Game Scripts](#bottle--game-scripts)
  - [Diagnostic / Capture Scripts](#diagnostic--capture-scripts)
  - [MoltenVK Build Scripts](#moltenvk-build-scripts)
- [FineWine Patcher.app](#finewine-patcherapp)
- [Patch Application Order](#patch-application-order)
- [Licensing Summary](#licensing-summary)
- [Related Documentation](#related-documentation)

---

## Patch Inventory

All patches live under `patches/` and are applied to the CrossOver Wine 11.0 source tree (`build/wine-src/`) by `scripts/build-wine.sh apply`. The patch set is **minimal and surgical** — only 8 source files are modified across ~394 lines.

### Stage 1 — macOS/Rosetta Fixes (`patches/stage1-macos/`)

> **Origin:** Novel fixes discovered during this project. **Licensing:** LGPL-2.1-or-later (modifications to Wine).

| Patch File | Target File | Lines | Purpose |
|------------|-------------|-------|---------|
| `0001-signal_x86_64-Add-0F-1F-NOP-skip.patch` | `dlls/ntdll/unix/signal_x86_64.c` | ~45 | **Rosetta Bug 1:** Decode and skip multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults on. VMProtect/TenProtect emits these pervasively (100k+/launch). Without this, the protector enters an SEH recursive fault loop → stack overflow. |
| `0002-signal_x86_64-Privileged-instruction-mov-cr3.patch` | `dlls/ntdll/unix/signal_x86_64.c` | ~30 | **Rosetta Bug 2:** When Rosetta delivers an invalid-opcode fault for `mov reg, cr3` (a privileged instruction), re-classify it as `EXCEPTION_PRIV_INSTRUCTION` using Wine's `is_privileged_instr()` so ACE's anti-VM check passes. Without this, ACE aborts with "driver error 13". |
| `0003-ntdll-NtDelayExecution-QPC-relative-wait.patch` | `dlls/ntdll/unix/sync.c` | ~25 | Reimplement relative (negative) `NtDelayExecution` waits using `NtQueryPerformanceCounter` + busy `select()` instead of `NtQuerySystemTime`. Required because ACE is timing-sensitive; the Linux dw-proton patch validated this approach. |

**Key implementation details (from `signal_x86_64.c`):**

```c
// Inside handle_cet_nop(), after the existing 0F 1E (RDSSP) case:
case 0x1F: {                    // 0F 1F /0 = multi-byte NOP
    uint8_t modrm = insn[2];
    unsigned len = 3;
    if ((modrm & 0xC7) == 0x04) { // SIB byte present
        uint8_t sib = insn[3];
        len = 4;
        if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) // disp32
            len += 4;
    } else if ((modrm & 0xC7) == 0x05 && (modrm & 0xC0) == 0x00) { // disp32, no SIB
        len += 4;
    }
    context->Rip += len;
    return TRUE;
}

// Inside segv_handler(), TRAP_x86_PRIVINFLT case, before defaulting to ILLEGAL_INSTRUCTION:
if (is_privileged_instr(context, insn, insn_len)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
```html

> **Why these matter:** Both are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083). They are candidates for upstreaming to CodeWeavers.

---

### Stage 2 — dw-proton Anti-Cheat Port (`patches/stage2-dwproton/`)

> **Origin:** Ported from the **dw-proton (Dawn Winery)** project, release `11.0-7`, commit `b816be489`. **Licensing:** LGPL-2.1-or-later (Wine modifications); upstream authors retain copyright. See [patches/README.md](../patches/README.md).

#### A. `ntoskrnl.exe` Backports (17 functions)

| # | Patch File | Function | Type | Notes |
|---|------------|----------|------|-------|
| 1 | `0001-ntoskrnl-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| 2 | `0002-ntoskrnl-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 3 | `0003-ntoskrnl-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | Implement | Session ID query |
| 4 | `0004-ntoskrnl-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 5 | `0005-ntoskrnl-PsGetThreadProcess.patch` | `PsGetThreadProcess` | Implement | Thread → process |
| 6 | `0006-ntoskrnl-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | Stub | Bug check callback |
| 7 | `0007-ntoskrnl-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | Stub | Reason callback |
| 8 | `0008-ntoskrnl-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister callback |
| 9 | `0009-ntoskrnl-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | Semi-stub | VA ↔ PA translation |
| 10 | `0010-ntoskrnl-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | Implement | **WineHQ 59411 blocker** |
| 11 | `0011-ntoskrnl-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | Implement | Image name lookup |
| 12 | `0012-ntoskrnl-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | Implement | Token reference |
| 13 | `0013-ntoskrnl-PsGetContextThread.patch` | `PsGetContextThread` | Implement | Thread context (no arch guard) |
| 14 | `0014-ntoskrnl-create_process_object-fix.patch` | `create_process_object` | Fix | Process object init — **most likely to conflict** with CrossOver tree |
| 15 | `0015-ntoskrnl-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` | Fix | Follow-up fix |
| 16 | `0016-ntoskrnl-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 17 | `0017-ntoskrnl-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 18 | `0018-ntoskrnl-PsGetProcessPeb.patch` | `PsGetProcessPeb` | Implement | PEB pointer |

> **Export list:** All 18 are declared in `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` (patched by `0000-ntoskrnl-spec.patch`).

#### B. `kernel32.dll` — Int3 Dispatcher Spoof

| Patch File | Target | Purpose |
|------------|--------|---------|
| `0019-kernel32-int3-stub-KiUserDispatchers.patch` | `dlls/kernel32/module.c` | **tpshell workaround:** When `Endfield.exe` or `EM-Win64-Shipping.exe` calls `GetProcAddress("KiUserApcDispatcher")` or `GetProcAddress("KiUserCallbackDispatcher")`, return a naked `int3` (`0xCC`) stub instead of the real dispatcher address. Defeats the protector's dispatcher hook/detection. Guarded by `#ifdef __x86_64__` and `needs_int3_hack()` (process name + `PROTON_ENABLE_INT3_HACK=1`). |

**Verbatim spoof logic (from `module.c`):**

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, L'/')))  name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}
static void __attribute__((naked)) int3_stub(void) { asm("int3\n\tint3\n\tint3\n\tint3\n\t"); }

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```text

#### C. `ntdll.so` — QPC Timing (already listed in Stage 1 as `0003`)

#### D. Build Fix

| Patch File | Target | Purpose |
|------------|--------|---------|
| `0020-win32u-vulkan-SONAME-fallback.patch` | `dlls/win32u/vulkan.c` | Minimal build fix: add `SONAME_LIBVULKAN` fallback so the minimal 64-bit-only Wine compiles without bundled Vulkan loader. |

---

### MoltenVK Patches (`patches/moltenvk/`)

> **Origin:** Ported from [mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield). **Licensing:** Apache-2.0 (MoltenVK license). Applied only when building the optional patched MoltenVK via `scripts/build-moltenvk.sh`.

| Patch | Purpose |
|-------|---------|
| `0001-Fix-swapchain-recreation-black-screen.patch` | Fixes KhronosGroup/MoltenVK#2722 — black window after FPS/V-Sync change. |
| `0002-Fix-Snowy-Forest-GPU-hang.patch` | Prevents GPU hang on teleport to Snowy Forest (macOS kills WindowServer → logout). |
| `0003-Fix-TAAU-FSR3-artifacts.patch` | Fixes rendering artifacts near Recycling Stations with TAAU/FSR3. |

> **Note:** These are **experimental**. The default `swap-into-crossover.sh` now downloads **stock MoltenVK 1.4.2** (which fixes the swapchain bug) instead of building the patched version. Use `scripts/build-moltenvk.sh` + `scripts/apply-modules.sh` if you want the full patched set.

---

## Script Reference

All scripts live in `scripts/` and are executable. Run from the repository root.

### Build Scripts

#### `build-wine.sh` — Main Build Orchestrator

```bash
./scripts/build-wine.sh <stage> [options]
```bash

| Stage | Description | Time (M4 Pro) |
|-------|-------------|---------------|
| `deps` | Install Homebrew dependencies (bison ≥3.0, mingw-w64, meson, pkg-config, etc.) | ~2 min |
| `fetch` | Download CrossOver 26.3 Wine source (~142 MB), git-init it at `build/wine-src/` | ~1 min |
| `apply` | `git apply` all 24 patches (verified clean) | ~10 sec |
| `configure` | Configure 64-bit-only build under `arch -x86_64` (Rosetta host) | ~30 sec |
| `build` | `make -j$(sysctl -n hw.ncpu)` — compile patched Wine | ~15–25 min |
| `all` | Run all stages sequentially (default) | ~20–30 min |

**Environment variables:**

| Variable | Default | Purpose |
|----------|---------|---------|
| `CROSSOVER_VERSION` | `26.3` | CrossOver version to build against (must match installed app) |
| `WINE_SRC_URL` | Auto | Override source tarball URL |
| `JOBS` | `$(sysctl -n hw.ncpu)` | Parallel make jobs |
| `SKIP_PATCHES` | unset | Set to `1` to skip patch application (clean build) |

**Output:** `build/wine-build64/` — minimal 64-bit Wine tree containing only the patched modules.

#### `build-moltenvk.sh` — Build Patched MoltenVK (Optional)

```bash
./scripts/build-moltenvk.sh
```bash

- Requires **full Xcode** (not just CLT) — `xcodebuild` is used.
- Clones MoltenVK, applies `patches/moltenvk/`, builds `libMoltenVK.dylib`.
- Output: `build/moltenvk-build/libMoltenVK.dylib`.

> **Only needed** if you want the experimental patched MoltenVK instead of stock 1.4.2.

---

### Deploy / Swap Scripts

#### `swap-into-crossover.sh` — Deploy Patched Modules into CrossOver

```bash
./scripts/swap-into-crossover.sh [options]
```bash

**What it does:**

1. Copies `/Applications/CrossOver.app` → staging `/tmp/CrossOver_Endfield_Patch_XXXXXX.app` (must be **26.3**).
2. Backs up 3 original modules as `.cxorig`:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`
3. Copies patched modules from `build/wine-build64
