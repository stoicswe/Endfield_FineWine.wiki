# Endfield_FineWine — CrossOver Wine Architecture

## Overview

This page provides a comprehensive technical overview of the **CrossOver Wine architecture** as implemented in the Endfield_FineWine project. It explains how the compatibility layer is constructed, the novel Rosetta 2 bug fixes, the anti-cheat port from dw-proton, and the graphics translation pipeline that enables **Arknights: Endfield** to run on Apple Silicon macOS.

> **Note:** This documentation assumes familiarity with CrossOver, Wine, and Apple's Game Porting Toolkit. For user-facing setup instructions, see [installation.md](installation.md).

---

## 1. Architecture Summary

The Endfield_FineWine project builds a **minimal 64-bit-only Wine** and surgically swaps **only three core modules** into a copy of CrossOver, leaving all other libraries (graphics, audio, window management) as stock CodeWeavers binaries.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] -->|Loads via Wine| Wine["Patched Wine 11.0"]
    Wine -->|Rosetta 2 signal fixes| Rosetta["Rosetta 2 (x86_64 → arm64)"]
    Rosetta -->|ACE/VMProtect execution| ACE["ACE Anti-Cheat"]
    ACE -->|Graphics pipeline| Graphics["D3DMetal / DXMT / DXVK + MoltenVK"]
    Graphics -->|Apple Silicon GPU| Metal["Metal 3 / 4"]
```

**Key design decisions:**

- **Minimal Wine build** — only 64-bit, no 32-bit WoW64, no bundled fonts/TLS/graphics libs
- **Surgical module swap** — only `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` are replaced
- **RPATH injection** — `@loader_path/../../../lib64` baked into `ntdll.so` for D3DMetal initialization
- **Rosetta 2 signal handling** — two novel fixes for VMProtect/TenProtect and ACE anti-cheat

---

## 2. Core Patched Modules

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### 2.1 `ntdll.so` — Rosetta 2 Signal Handling

The two core fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

**Bug 1: Multi-byte NOP (`0F 1F`) fault under Rosetta 2**
- VMProtect emits `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`) by the hundreds of thousands
- Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on these forms
- Wine's SEH handler enters an infinite recursive fault loop ("collided unwind") → stack overflow
- **Fix:** Decode the `0F 1F` instruction length (mod/rm, SIB, displacement) and advance `RIP` past it

**Bug 2: Privileged instruction (`mov rbx, cr3`) mis-classification under Rosetta 2**
- ACE kernel driver reads `CR3` as an anti-virtual-machine probe
- On real x86: General Protection Fault (`#GP`) → Wine converts to `EXCEPTION_PRIV_INSTRUCTION`
- Under Rosetta 2: generates `EXCEPTION_ILLEGAL_INSTRUCTION` instead → ACE fails with "driver error 13"
- **Fix:** In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`

### 2.2 `kernel32.dll` — `KiUser*Dispatcher` Int3 Spoof

Ported from dw-proton (Dawn Winery):

- Intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
- Returns a naked 4×`int3` (`0xCC`) stub instead of real dispatcher addresses
- Satisfies tpshell (VMProtect/TenProtect) hooks without exposing real addresses
- Comment in original code: `/* workaround for tpshell */`

### 2.3 `ntoskrnl.exe` — 17 Kernel Backports

Ported from dw-proton to implement/stub the kernel functions ACE's user-mode calls:

- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- `PsGetThreadProcess`, `PsGetProcessImageFileName`
- `PsReferencePrimaryToken`
- `KeRegisterBugCheckCallback`, `KeDeregisterBugCheckReasonCallback`
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`
- `PsGetContextThread`, `KeCapturePersistentThreadState`

---

## 3. Graphics Translation Pipeline

Endfield defaults to **Vulkan**, but the mature macOS translation paths are DirectX→Metal. The practical question (once ACE is satisfied) is which backend to use.

### 3.1 Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **MSync** | Enabled (already configured by `create-bottle.sh`) |

### 3.2 Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 3.3 DXMT vs D3DMetal vs DXVK

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`): DirectX 11 → Metal translation layer (3Shain/dxmt). Thin, direct API mapping. Supports DLSS via MetalFX when NGX fix present.
- **D3DMetal**: Apple's Game Porting Toolkit translator. D3D11/12 → Metal directly. GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, frame-generation, HDR).
- **DXVK**: DirectX 10/11 → Vulkan → MoltenVK. Extra hop, no DLSS. Shader compilation stutter.

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

### 3.4 DLSS under DXMT

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**.

- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3**. Bug: `SetVoidPointer` → `ID3D11Resource*` conversion missing → black scene.
- **DXMT with NGX fix (3Shain/dxmt#235):** DLSS upscaling works through MetalFX. Enable `DXMT_ENABLE_NVEXT=1` in bottle config.
- **FineWine 1.2.3:** Retains CrossOver's DXMT modules; does not install the NGX fix.

---

## 4. Module Swap Architecture

Instead of compiling and replacing the entire CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**.

### 4.1 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (`CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**Problem:** Our minimal build did not carry the custom rpath, so `cxcompatdb.so` silently failed to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Solution:** Scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```

This ensures D3DMetal initializes correctly.

### 4.2 Deployment Workflow

1. **Build patched Wine** via `./scripts/build-wine.sh all`
2. **Deploy into CrossOver** via `./scripts/swap-into-crossover.sh`
3. **Create bottle** via `./scripts/create-bottle.sh`
4. **Install game** via Gryphline launcher from patched CrossOver GUI
5. **Launch game** via `./scripts/launch-endfield.sh` or `scripts/launch-endfield.sh`

---

## 5. Performance Considerations

### 5.1 Hardware Specs & Real-World Performance

**Tested Machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0.

| Metric | DXMT (`-force-d3d11`) | D3DMetal (`-force-metal`) |
|--------|----------------------|--------------------------|
| **RAM Usage** | ~8–12 GB | ~16 GB |
| **Max Settings FPS** | **~120 FPS** | Playable but lower |
| **Shader Stutters** | Occasional (less frequent) | Occasional |
| **Upscaling** | TAAU/FSR3; DLSS with NGX fix | DLSS via MetalFX |

### 5.2 16 GB Macs

Endfield fits on 16 GB Macs, but memory is the limit, not the GPU. Unified memory means the game's 5–6 GB GPU allocations share the same pool as the OS and other apps.

**Settings that work on 16 GB:**

| Setting | Recommendation |
|---------|---------------|
| **Texture Quality** | Medium (main memory lever) |
| **Shadow Quality** | Very Low |
| **Volumetric Fog** | Off |
| **Volumetric Cloud** | Very Low |
| **Resolution** | 1080p-class or 70–80% render scale |
| **Anti-aliasing** | TAAU or FSR3 Native AA |
| **Frame cap** | 120 FPS (if stable) or 60 FPS for steadier pacing |

### 5.3 Thermal & CPU Behaviour

- **CPU Utilization:** Rosetta 2 JIT translation + Unity IL2CPP main thread pegs at least one core at ~100% sustained
- **Temperatures:** ~90 °C under sustained play (normal for Apple Silicon; designed up to 100–105 °C)
- **Swap Pressure:** Gameplay dictated by CPU single-core strength and RAM capacity/bandwidth, not GPU

### 5.4 MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling. **Actively cooled Mac (Pro, Studio, mini) required.**

---

## 6. Troubleshooting

### 6.1 Common Failures & Fixes

| Issue | Fix |
|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 |
| **Patched bundle damaged, can't open** | Re-run `swap-into-crossover.sh` which re-seals the bundle |
| **ACE "driver error 13"** | Verify patched modules loaded; launch from patched app only |
| **Bottle/launcher opens stock CrossOver** | Delete stock launchers (`~/Applications/CrossOver/…`), recreate from patched app |
| **ACE "driver error 13" returns** | Verify swap paths; ensure launching from patched app |
| **Launcher crashes immediately (QtWebEngine)** | Use direct wine path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Game stopped launching after late-2026 update** | Apply `ace-core` patches (see `14-ace-core-regression.md`) |
| **White/blank screen after game update** | Reset renderer to DirectX 11 via launcher dropdown or `-force-d3d11` |
| **DLSS turns scene black** | Use TAAU/FSR3 on stock DXMT 0.80; DLSS needs NGX fix |
| **Vulkan black