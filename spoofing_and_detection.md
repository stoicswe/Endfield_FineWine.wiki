# Spoofing and Detection — Endfield_FineWine Engineering Reference

## Overview

This page documents the **spoofing and detection mechanisms** employed by Endfield_FineWine to enable Arknights: Endfield to run on Apple Silicon macOS through a patched CrossOver Wine. The project must overcome multiple layers of environment detection:

1. **Rosetta 2 translation layer** — Apple's x86_64 → arm64 translation that affects how CPU instructions and exceptions are handled
2. **Wine environment fingerprints** — Tell-tale signs Wine is present that ACE anti-cheat probes
3. **ACE anti-cheat detection** — TenProtect/ACE checks for kernel drivers, dispatcher addresses, and timing sensitivity
4. **Graphics backend selection** — Ensuring the correct rendering path is chosen

> **Note:** This page complements the [technical architecture documentation](technical.md) and the [ACE anti-cheat specifics](01-ace-anticheat-and-endfield.md). Read those first for foundational context.

---

## 1. Rosetta 2 Spoofing

Apple's Rosetta 2 translates x86_64 instructions to arm64 at runtime. Two critical bugs were discovered and fixed in Wine's signal handler:

### 1.1 Multi-byte NOP (`0F 1F`) Exception Faults

**Problem:** VMProtect/TenProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH exception handling and causing infinite recursive faults.

**Fix:** Added `0F 1F` case to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the instruction length and advances `RIP` past it.

```c
/* Example from signal_x86_64.c — 0F 1F NOP skip */
switch (opcode) {
    case 0x0F:
        if (byte2 == 0x1F) {
            /* Multi-byte NOP: decode modrm/sib/disp and skip */
            uint8_t modrm = bytes[2];
            int len = decode_nop_length(modrm, bytes + 3);
            rip += len;
            return; /* Instruction emulated successfully */
        }
        break;
    /* ... existing cases ... */
}
```text

**Result:** VMProtect executes smoothly without crashing. This fix is general — it affects any VMProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083).

### 1.2 Privileged Instruction Mis-classification (`mov rbx, cr3`)

**Problem:** ACE's kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13".

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
/* Example from signal_x86_64.c — privileged instruction fix */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver privilege violation matching Linux/kernel behavior */
    exc->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
    exc->ExceptionRecord->ExceptionFlags = 0;
    return EXCEPTION_EXECUTE_HANDLER;
}
```html

**Result:** ACE's anti-VM check passes completely. This is a general CrossOver-on-Apple-Silicon bug worth upstreaming to CodeWeavers.

---

## 2. Wine Environment Spoofing

### 2.1 Registry-Based Environment Variables

CrossOver uses Wine's registry to spoof environment information. Key spoofs include:

```bash

# Set Windows 10/11 version (affects RtlGetVersion behavior)

winecfg → Windows Version → Windows 10 (or 11)

# Hide telltale Wine exports from ACE detection

reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app:

reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```bash

**What this does:** Filters telltale Wine exports (`wine_get_version`, `wine_get_build_id`, etc.) out of `LdrGetProcedureAddress`. On Linux, ACE tolerates these; on macOS, this is a cheap first try (roadmap milestone 2).

### 2.2 `Z:` Drive Mapping

Default Wine prefix behavior maps `Z:` → `/` (unix root). This is visible in the bottle and can be inspected:

```bash
readlink "$BP/dosdevices/z:"
```bash

**Note:** Some ACE checks reference the `Z:` drive mapping. The bottle templates in CrossOver 26 map `Z:` to the bottle root by default.

### 2.3 Product Name Spoofing

The bottle's `ProductName` is already spoofed to **Windows 11 Pro** in the documented setup. This affects `RtlGetVersion` and `RtlGetNtVersionNumbers` reads:

```text
CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables: WIN10 = 10.0 build 19045 · WIN11 = 10.0 build 22000
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build.

---

## 3. ACE Anti-Cheat Detection Handling

### 3.1 int3-stub `KiUser*Dispatcher` Spoof

The single most Endfield-specific fix. In `dlls/kernel32/module.c`:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/'))) name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Mechanism:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to install hooks / detect the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Architecture note:** This `#ifdef __x86_64__` guard means the hack only compiles into an **x86_64** Wine build. A native arm64 CrossOver Wine would not include it. The DIY FOSS build ([04](04-building-crossover-wine.md)) produces an x86_64 Wine under Rosetta 2 — exactly where the hack compiles.

### 3.2 `NtDelayExecution` QPC Reimplementation

```c
/* From sync.c — relative wait via QPC */
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

**Commit message:** *"Some applications are very timing sensitive."* Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

### 3.3 ntoskrnl.exe Em-Backports

17+ kernel function implementations in `dlls/ntoskrnl.exe/` that satisfy ACE's driver calls. Key functions include:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex` | implement |
| `PsGetProcessImageFileName` | implement |
| `PsReferencePrimaryToken` | implement |
| `MmGetVirtualForPhysical` | semi-stub |
| `KeTryToAcquireGuardedMutex` | implement |
| `KeIpiGenericCall` | implement (synchronous fallback) |
| `ObDereferenceObjectDeferDelete` | implement |

See [02](02-dwproton-ace-patches.md) for the full inventory.

---

## 4. Graphics Backend Spoofing

### 4.1 Backend Selection via `cxbottle.conf`

CrossOver 26 exposes five per-bottle backends:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

**Verification:** The bottle's `cxbottle.conf` stores these in `[EnvironmentVariables]`. Visible with `--debugmsg +process`:

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process" --wait-children --cx-app "$TARGET"
```bash

Look for: `set_graphics_backend using d3dmetal as the graphics backend`

### 4.2 Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

> **Critical:** Endfield must run in **DirectX 11** mode. It defaults to Vulkan/DX12, and under CrossOver 26.3 both fail → white/blank screen. Set the renderer to **DirectX 11** in the launcher's / in-game graphics settings (persists in the game's prefs / `Software\\Gryphline\\Endfield`).

### 4.3 DXMT vs D3DMetal vs DXVK Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 4.4 DLSS under DXMT: Stock and Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

**Fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235):** resource-pointer conversions, preserving the original pointer.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

---

## 5. Code Signing and Bundle Modification

### 5.1 Swapping Patched Modules into CrossOver

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS.

**Automated in `scripts/swap-into-crossover.sh`:**

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport
