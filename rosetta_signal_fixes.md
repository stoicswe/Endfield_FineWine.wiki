# Endfield_FineWine — How It Works

## The Rosetta 2 Signal Fixes

Arknights: Endfield (and many other games protected by **VMProtect/TenProtect**) raises CPU exceptions for x86_64 instructions when run under Rosetta 2 on Apple Silicon. Two previously‑undocumented Rosetta bugs caused the game to crash before the anti‑cheat could even load. The fixes were added to `dlls/ntdll/unix/signal_x86_64.c` in the `patches/stage1-macos/` directory.

### Bug 1 – Rosetta faults on a plain NOP (`0F 1F`)

**Problem**  
VMProtect/TenProtect emit thousands of multi‑byte NOP instructions (`0F 1F`, `0F 1F C1`, …). Under Rosetta 2 a *plain* NOP raises an **illegal‑instruction fault** (`EXC_BAD_INSTRUCTION`). Wine’s SEH handler (`handle_cet_nop`) already knew how to skip the CET‑space `0F 1E` (RDSSP) NOP, but it had **no case for `0F 1F`**, so the fault propagated, causing a collided‑unwind loop and stack overflow.

**Fix**  
Add a new case to `handle_cet_nop` that decodes the multi‑byte NOP’s length (modrm + optional SIB + displacement) and increments `RIP` past it. The NOP itself has no side‑effects, so skipping it is semantically exact.

```c
/* signal_x86_64.c – handle_cet_nop() */
case 0x1F: {                     /* 0F 1F /0 */
    uint8_t opcode1 = *(uint8_t *)ip;   /* 0F */
    uint8_t opcode2 = *(uint8_t *)(ip + 1); /* 1F */
    uint8_t modrm   = *(uint8_t *)(ip + 2);
    uint8_t sib      = (modrm & 0xF8);
    uint8_t disp     = *(uint8_t *)(ip + 3);
    /* Decode length: 2‑byte NOP (0F 1F) → 2 bytes, 3‑byte NOP (0F 1F xx) → 3 bytes */
    uint8_t len = (sib & 0x07) ? 3 : 2;
    ip += len;                         /* skip the whole instruction */
    return 0;                          /* no exception */
}
```text

**Result** – The VMProtect protector now runs, ACE loads, and the game reaches the login screen.

### Bug 2 – Rosetta mis‑classifies a privileged instruction (`mov cr3`)

**Problem**  
ACE’s kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti‑VM probe. On real x86 hardware or Linux Wine this raises a **General Protection Fault** (`#GP`), which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. ACE’s SEH handler expects that code and continues. Under Rosetta 2 the same instruction generates an **invalid‑opcode fault** (`EXC_BAD_INSTRUCTION`), so Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong code, fails its internal verification, and aborts with **driver‑error 13**.

**Fix**  
Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION` in `segv_handler`, inspect the faulting opcode with Wine’s `is_privileged_instr()` helper. If the opcode is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` instead.

```c
/* signal_x86_64.c – segv_handler() */
if (is_privileged_instr(faulting_opcode)) {
    /* Linux/KVM expects EXCEPTION_PRIV_INSTRUCTION for privileged ops */
    exc_info.exception_code = EXCEPTION_PRIV_INSTRUCTION;
} else {
    exc_info.exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```text

**Result** – ACE’s anti‑VM check now passes; the game continues past the protector.

---

## dw‑proton Anti‑Cheat Patch Port

The Linux **dw‑proton** (Dawn Winery) project solved the ACE anti‑cheat problem by applying four patches to upstream Wine. Those patches were ported to CrossOver’s `winecx` tree (the `win32on64` fork) and are located in `patches/stage2-dwproton/`.

| Patch | File | Purpose | Key Functions |
|-------|------|---------|---------------|
| **int3‑stub** | `dlls/kernel32/module.c` | Spoof `KiUserApcDispatcher` / `KiUserCallbackDispatcher` so ACE cannot detect the environment. | `int3_stub()` (4×`0xCC`) |
| **int3‑gate** | `dlls/kernel32/module.c` | Only apply the int3 spoof to Endfield processes (or when `PROTON_ENABLE_INT3_HACK=1`). | `needs_int3_hack()` + process‑name gate |
| **NtDelayExecution QPC** | `dlls/ntdll/unix/sync.c` | Replace relative sleeps with high‑resolution `QueryPerformanceCounter` busy‑wait. | `NtDelayExecution` → `NtQueryPerformanceCounter` loop |
| **ntoskrnl em‑backports** | `dlls/ntoskrnl.exe/` | Implement the kernel functions ACE calls (mutexes, process info, token handling, etc.). | 18 functions (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`) |

These patches are **not** required for the game to launch on Linux (dw‑proton already works there), but they are **essential for macOS** because the Rosetta translation changes the timing and the int3‑spoof only compiles for x86_64 (the Rosetta‑translated build).

---

## Surgical Module Swap into CrossOver

Instead of rebuilding the entire CrossOver bundle, we replace **only three core Wine modules** with the patched versions. This keeps the proprietary graphics stack (D3DMetal, DXMT, etc.) untouched and satisfies CrossOver’s code‑signing and SIP requirements.

### Modules to swap

| Module | Path in CrossOver (stock) | Patched version | What it fixes |
|--------|--------------------------|----------------|---------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | `patches/stage1-macos/ntdll.so` | Rosetta 2 NOP‑skip + privileged‑instruction fix; QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `patches/stage2-dwproton/kernel32.dll` | `int3` spoof of `KiUser*Dispatcher` |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | `patches/stage2-dwproton/ntoskrnl.exe` | 18 em‑backported kernel functions required by ACE |

### Swap script (excerpt)

```bash

# !/usr/bin/env bash

set -euo pipefail

APP="/Applications/CrossOver.app"
DEST="${APP}/Contents/SharedSupport/CrossOver"

# 1. Copy the patched app (must match CrossOver version)

ditto --noextattr --noqtn "$APP" "${APP}_Endfield_Patch.app"

# 2. Swap the three modules

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    src="build/wine-build64/dlls/$f"
    dst="${DEST}/lib/wine/$f"
    cp -a "$src" "$dst"

# Preserve original as backup (optional)

    mv "$dst" "${dst}.cxorig"
done

# 3. Add the LC_RPATH so cxcompatdb can find libgnutls.30.dylib

for f in x86_64-unix/ntdll.so; do
    install_name_tool -add_rpath "@loader_path/../../../lib64" "$DEST/lib/wine/$f"
    codesign --force --sign - "$DEST/lib/wine/$f"
done

# 4. Re‑seal the bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "${APP}_Endfield_Patch.app"
xattr -rd  com.apple.FinderInfo  "${APP}_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "${APP}_Endfield_Patch.app"
codesign --verify --deep --strict "${APP}_Endfield_Patch.app" && echo "✅ Patched bundle verified"
```bash

**Why we re‑sign** – macOS Gatekeeper will otherwise flag the bundle as “damaged” and kill every binary inside. The ad‑hoc signature (`--sign -`) preserves the original CodeWeavers entitlements while allowing the swapped binaries to execute.

### Verifying the swap

```bash

# Verify the module signatures (optional)

codesign --verify --deep --strict "${APP}_Endfield_Patch.app"

# Run the game through the patched app

open "${APP}_Endfield_Patch.app"
```python

If the game reaches the login screen, the swap succeeded.

---

## Graphics Translation Pipeline

Endfield defaults to **Vulkan**, which under CrossOver uses **MoltenVK** (Vulkan → Metal). This path is experimental and can fail after a swapchain recreation. The **recommended** and most stable path is **DirectX 11 → DXMT → Metal**.

### Recommended configuration

| Setting | Value | Reason |
|---------|-------|--------|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | DXMT is a thin D3D11→Metal translation layer; it works with the patched modules and avoids the MoltenVK swap‑chain bug. |
| **Launch flag** | `-force-d3d11` | Forces the game to use DirectX 11, which DXMT can handle natively. |
| **GPTK4 (Game Porting Toolkit 4)** | **Optional but highly recommended** | GPTK4 upgrades D3DMetal from version 3 to version 4 (DX12 → Metal 4, MetalFX frame‑generation). It improves performance and reduces RAM usage on 16 GB Macs. |
| **Upscaling** | **TAAU** or **AMD FSR3** | NVIDIA DLSS causes a black screen under DXMT; TAAU/FSR3 are safe and work with the DXMT path. |
| **MSync** | Enabled in the bottle (`WINEMSYNC=1`) | Reduces CPU‑GPU synchronization stalls. |

### Why not use D3DMetal directly?

CrossOver’s bundled **D3DMetal 3.0** translates DirectX 11/12 → Metal 3. While it works for unprotected games, the **DXMT** backend is a *thin* D3D11→Metal layer that maps API calls 1:1 to Metal, resulting in lower overhead and better frame pacing. The **GPTK4** patch adds Metal 4 support and further optimises the Metal path, making it the best choice for Endfield.

### Backend comparison

| Backend | Flag | Full D3D11 implementation? | Performance (max settings) | Notes |
|---------|------|----------------------------|----------------------------|-------|
| **DXMT** | `-force-d3d11` | ✅ (native D3D11) | **~120 FPS** on M4 Pro (24 GB) | Recommended; works with GPTK4 |
| **D3DMetal** | `-force-metal` | ❌ (Metal 3 only) | ~60 FPS | Slower than DXMT; not needed for Endfield |
| **DXVK** | `-force-d3d11` (via DXVK) | ❌ (Vulkan) | ~45–60 FPS | Heavy shader compilation; EFMI injection fails |
| **Vulkan (MoltenVK)** | `-force-vulkan` | ❌ (Vulkan → MoltenVK) | Experimental; may black‑screen after FPS/V‑Sync changes | Requires patched MoltenVK 1.4.2+; see § Experimental Vulkan Renderer |

### Experimental Vulkan Renderer

If you want to try Vulkan, use a **patched MoltenVK** (the version shipped with `patches/moltenvk`). The default CrossOver MoltenVK 1.2.10 has a **swapchain recreation bug** that makes the window stay black after changing FPS or V‑Sync. Upgrading to **MoltenVK 1.4.2** (or the patched build) resolves this.

```bash

# Example: use patched MoltenVK

export GFXARGS="-force-vulkan"
./scripts/launch-endfield.sh
```python

**Caveats**  

- The game’s Vulkan renderer is **DX11‑only**; forcing Vulkan without `-force-d3d11` will still use the default Vulkan path and may crash.  
- The pipeline cache (`vulkan_pso_cache.bin`) must be cleared after any module change (e.g., after swapping MoltenVK).  

---

## Performance & Real‑World Notes

- **Tested hardware**: Apple M4 Pro (12‑core), 24 GB unified memory, macOS 27.0, CrossOver 26.3.  
- **FPS**: ~120 FPS on **max settings** with **DXMT + `-force-d3d11` + TAAU**.  
- **Memory**: 8–12 GB RAM (fluctuates with area loading).  
- **Thermal**: ~90 °C on actively cooled Macs; **MacBook Air is off‑limits** (no active cooling).  
- **CPU bound**: Rosetta 2 JIT translation + Unity IL2CPP main thread peg at ~100 % of a single core.  

> **⚠️ Do NOT enable NVIDIA DLSS** in the in‑game graphics settings – it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12; DX12 → `vkd3d` can’t compile shaders; Vulkan needs newer MoltenVK. | Launch with **Launch with DirectX 11** (dropdown in Gryphline launcher) or add `-force-d3d11`. Do **not** replace `d3d11.dll` with the `apple_gptk` copies – that breaks `unityplayer.dll` init (error 1114). |
| **Black screen after changing FPS or V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK 1.2.10. | Upgrade to **MoltenVK 1.4.2** (or the patched build from `patches/moltenvk`). |
| **Bushes/grass render as stretched polygons after MoltenVK change** | Stale Vulkan pipeline cache compiled against old module. | Delete `…/vulkan_pso_cache.bin` and let the game rebuild it. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Graphics DLLs were overwritten (e.g., with `apple_gptk` copies). | Restore the stock `d3d11.dll`, `dxgi.dll`, `d3d12.dll` from a clean CrossOver install; launch via the Gryphline launcher. |
| **High‑Resolution Mode (bottle setting) → white screen** | The mode forces a higher pixel count that the patched app cannot render. | Keep **High Resolution Mode OFF** (see issue #2). |
| **Freeze with sound still playing** | Memory‑pressure freeze (CPU‑bound, not GPU). | Force‑quit, free memory (close browsers, Discord, etc.), then relaunch. |
| **Two copies of the game running** | Competing for the same files (`Player.log` errors). | Ensure only one instance is launched (use the launcher or a dedicated script). |
| **Freeze on 16 GB Mac** | Memory pressure; swap usage > 6 GB. | Quit background apps, lower texture quality, or use the **16 GB‑optimized settings** (see [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)). |

### Debug logging

- **Light debug** (Wine errors only): `DEBUG=light ./scripts/launch-endfield.sh`  
- **Full CrossOver log** (heavy): `DEBUG=1 ./scripts/launch-endfield.sh`  
- **Process‑level debug** (module loads, SEH, etc.): `CX_LOG=1 ./scripts/launch-endfield.sh` (sets `CX_LOG` env var).  

---

## References

- **Milestone 1 results** – the real failure signature captured on stock CrossOver: [10‑milestone-1-results.md](10-milestone-1-results.md)  
- **Stage 1 protector fault** – detailed analysis of the `EndfieldBase.dll` exception loop: [12‑stage1-protector-fault.md](12-stage1-protector-fault.md)  
- **Linux vs. macOS comparison** – why dw‑proton patches are necessary but not sufficient: [11‑linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)  
- **Graphics & performance** – detailed FPS, memory, and thermal measurements: [graphics-performance.md](graphics-performance.md)  
- **Troubleshooting** – comprehensive guide for common failures: [troubleshooting.md](troubleshooting.md)  

---  

*This page is part of the Endfield_FineWine wiki. For the full engineering write‑up, see the linked research documents.*
