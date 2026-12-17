# FineWine — Known Issues (Troubleshooting)

## Overview

This page documents the **known issues** and common failures when running Windows games (particularly Arknights: Endfield) on Apple Silicon Macs using FineWine. The content is organized by category for easy reference and includes links to detailed documentation for each issue.

> **Status**: This page is actively maintained and updated as new issues are discovered and resolved. See the [documentation index](../README.md) for the full table of contents.

---

## Performance Issues

### Memory Management on 16 GB Macs

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **Memory-pressure freeze** | Game freezes while sound continues; swap usage climbs past 6 GB with near-zero free memory | Quit background apps; cap frame rate at 60 FPS; lower texture quality to Medium or lower |
| **Emulator memory growth** | Footprint grows from 1 GB to 40+ GB over time | Fixed in FEX patches 0005–0008; commit emulator memory on fault rather than pre-committing |
| **Shader cache bloat** | Unnecessary shader compilation stutters | Use MetalFX upscaling; keep shader caches clean |

> **Reference**: [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — measured numbers and settings for 16 GB Macs

### Frame Rate Performance by Mac Tier

| Mac Tier | Expected FPS (DXMT + `-force-d3d11`) | Notes |
|----------|--------------------------------------|-------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | ~120 FPS on Max settings | Occasional minor stutters |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | ~60 FPS on Medium, 100% render scale | D3DMetal backend |
| **Base M3 (8-core, 24 GB)** | ~45–60 FPS (GPU-bound above 1440p) | GPU becomes co-bottleneck |
| **Base M1/M2/M3/M4 (16 GB)** | ~45–60 FPS on Medium/Low | Memory is the limit, not GPU |
| **MacBook Air (any chip)** | Not recommended | No fan → thermal throttling |

> **Reference**: [performance.md](performance.md) — FPS targets per chip, thermals, swap pressure and tuning

### Thermal and CPU Behavior

- **CPU utilization**: Expect maxed-out cores (~100% sustained) due to Rosetta 2 translation overhead
- **Temperatures**: ~90°C under sustained play on actively cooled machines (normal for Apple Silicon)
- **Swap pressure**: Gameplay dictated by CPU single-core strength and RAM capacity/bandwidth, not GPU

> **Reference**: [technical.md](technical.md) — Rosetta 2 signal handling and timing fixes

---

## Graphics and Backend Issues

### Backend Selection and Compatibility

| Backend | Status | Notes |
|---------|--------|-------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | ✅ Recommended | Best performance; ~50% lower memory use; DLSS requires NGX fix |
| **D3DMetal** | ✅ Works | Slower than DXMT; GPTK4 upgrades D3DMetal 3.0 → 4.0 |
| **DXVK** | ⚠️ Partial | Vulkan path; shader compilation stutter; EFMI injection fails |
| **Vulkan (MoltenVK)** | ✅ Works | Through patched MoltenVK 1.4.2; black window on FPS/V-Sync changes (stock 1.2.10) |
| **DirectX 12** | ❌ Broken | `vkd3d` can't compile DXIL shaders → white screen |

> **Reference**: [graphics-performance.md](graphics-performance.md) — choosing a renderer and backend, GPTK4

### DLSS Compatibility

| DXMT Build | DLSS Upscaling | Recommendation |
|------------|----------------|----------------|
| **Stock CrossOver 26.3 / DXMT 0.80** | ❌ Black screen (`NGX: missing evaluation parameter Color`) | Use **TAAU** or **AMD FSR3** |
| **DXMT with NGX fix** | ✅ Works | Turn on bottle's **DLSS (MetalFX)** toggle |
| **D3DMetal** | ✅ Via MetalFX | Works out of the box |

> **Reference**: [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds) — DLSS compatibility

### Vulkan Renderer Issues

- **Black window after FPS/V-Sync change**: Stock MoltenVK 1.2.10 has swapchain-recreation bug; patched 1.4.2 fixes this
- **Pipeline cache staleness**: Deleting `vulkan_pso_cache.bin` after module changes fixes rendering artifacts
- **Sampler attribute bounds**: `VkShaderModule 'sampler' attribute parameter is out of bounds: must be between 0 and 15` — upstream MoltenVK limitation

> **Reference**: [graphics-performance.md](graphics-performance.md#the-vulkan-renderer) — detailed Vulkan information

### GPTK4 Integration

- **Optional upgrade**: GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame generation, HDR)
- **macOS requirement**: GPTK4 is macOS 27-era software; on macOS 26, stay on bundled D3DMetal 3.0
- **Installation**: Mount Apple's "Evaluation environment for Windows games" DMG; use Patcher or `swap-into-crossover.sh`

> **Reference**: [graphics-performance.md](graphics-performance.md#installing-gptk4-optional) — GPTK4 installation steps

---

## Anti-Cheat and Protector Issues

### ACE Anti-Cheat

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **Driver error 13** | `KeBugCheckEx 65636157` at driver entry | Fixed by stage-1 Rosetta signal fixes + stage-2 dw-proton patches |
| **"Tace" watchdog** | `KeBugCheckEx 65636154` from background thread ~1 s after init | Cosmetic only; gameplay unaffected; user-mode ACE path keeps running |
| **ACE-CORE driver not loading** | Services report `STOPPED` / exit code 1067 | Fixed by `lsass.exe` stub + kernel object implementations |

> **Reference**: [14-ace-core-regression.md](14-ace-core-regression.md) — ACE-CORE regression documentation

### VMProtect/TenProtect Protector

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **0x6CD268 execute-fault loop** | Repeated `c0000005` → collided unwind → stack overflow (273×) | Fixed by Rosetta 2 NOP-skip + privileged-instruction fix in `signal_x86_64.c` |
| **Privileged instruction mis-classification** | `mov rbx, cr3` raises `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` | Fixed by checking `is_privileged_instr()` before defaulting to illegal-instruction path |

> **Reference**: [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — stage 1 protector fault investigation

### Reconciliation with Linux/dw-proton

- **Stage 1 (protector fault)**: Fixed by Rosetta 2 signal fixes; macOS-specific issue not present on Linux
- **Stage 2 (dw-proton port)**: Requires ntoskrnl em-backports + int3 dispatcher spoof; known-good on Linux
- **Two-stage model**: Stage 1 must clear before Stage 2 patches apply

> **Reference**: [10-milestone-1-results.md](10-milestone-1-results.md) — milestone 1 results; [13-working-solution.md](13-working-solution.md) — working solution

---

## Launcher and Startup Issues

### Gryphline Launcher Crashes

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **QtWebEngine renderer crash** | Launcher opens then immediately closes | **Workaround**: Start through `wine --cx-app` instead of GUI Start button |
| **Chromium/QtWebEngineProcess.exe crashes** | `0xe0000008` in renderer threads | Unrelated to ACE; no bottle setting fixes it; use direct `wine` path |

> **Reference**: [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) — launcher QtWebEngine crash details

### Direct vs Launcher Path

| Path | Status | Notes |
|------|--------|-------|
| **Through Gryphline launcher** | ✅ Supported | Use **Launch with DirectX 11** from dropdown; launcher manages working directory |
| **Direct `Endfield.exe` launch** | ⚠️ Not supported | Can stop at black window on recent game builds; use launcher path instead |
| **`scripts/launch-endfield.sh`** | ⚠️ Unsupported direct launch | Kept for reference only |

> **Reference**: [installation.md](installation.md#5-run-the-game) — running the game steps

### Black Screen Issues

| Cause | Resolution |
|-------|------------|
| **Game update resets renderer to DX12** | Run game with **Launch with DirectX 11** or `-force-d3d11` |
| **White/blank screen after update** | Same as above; DX12 fails under CrossOver 26.3 |
| **Overwriting DLLs with GPTK copies** | ❌ **Do not do this**; breaks `unityplayer.dll` init (error 1114) |

> **Reference**: [troubleshooting.md](troubleshooting.md#white-or-blank-screen-very-common-after-a-game-update) — white screen fixes

---

## Memory and Resource Management

### Emulator Memory on macOS

| Issue | Details |
|-------|---------|
| **Committed vs. used memory** | Under Wine on macOS, committed (readable) unused memory counts in footprint; Linux shares zero pages |
| **FEX lookup tables** | Previously committed 272 MB per thread; fixed in FEX patch 0005 (commit-on-fault) |
| **Code map** | 4 GB table with one bit per page; fixed in runtime patch 0035 (reserve on macOS, commit on first read) |

> **Reference**: [30-emulator-memory-on-macos.md](30-emulator-memory-on-macos.md) — emulator memory analysis

### Zero Pages

- **FINEWINE_ZERO_PAGES=1**: Makes reads free by backing committed memory with private mappings of zero-file pages
- **Speed trade-off**: First write to page slower (1.9 µs vs 0.9 µs); overall benefit depends on game behavior

> **Reference**: [project-information/30-emulator-memory-on-macos.md](project-information/30-emulator-memory-on-macos.md) — zero pages prototype

---

## Installation and Deployment Issues

### Code Signing and Bundle Integrity

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **Bundle seal broken** | "CrossOver_Endfield_Patch is damaged and can't be opened" | Re-run `swap-into-crossover.sh`; use `codesign --force --sign - --preserve-metadata=entitlements` |
| **Quarantine flag** | Helper binaries killed at start (exit 137) | Patcher strips quarantine flag; manual copy needs `xattr -drs com.apple.quarantine` |
| **Ad-hoc signature expires** | New app to TCC on every rebuild | Developer ID + notarization recommended for distribution |

> **Reference**: [59-signing-and-notarization.md](59-signing-and-notarization.md) — signing and notarization guide

### Module Swapping

| Issue | Symptoms | Resolution |
|-------|----------|------------|
| **Missing rpath on ntdll.so** | `cxcompatdb.so` silently fails; D3DMetal initialization fails | `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` then re-sign |
| **Launcher helper templates** | Bottle launchers open stock CrossOver instead of patched copy | Patch `Menu Helper.cpbz2` and `Bottle Helper.cpbz2` to target `com.codeweavers.CrossOvEF` |

> **Reference**: [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — getting custom Wine into CrossOver

### CrossOver ARM (Experimental)

| Issue | Status | Notes |
|-------|--------|-------|
| **ACE drivers don't start on ARM** | Experimental; ACE service stops without creating driver services | World-load crash fixed; adapter-list crash fixed in patch 0014 |
| **Vulkan renderer** | Works through patched MoltenVK 1.4.2 (arm64) | First launch looks frozen during shader compilation |
| **DXMT not available** | ARM64-only; D3DMetal not available on ARM | Use Vulkan renderer instead |

> **Reference**: [19-arm-wine-11.21.md](19-arm-wine-11.21.md) — CrossOver ARM on Wine 11.21

---

## Other Known Issues

### CJK Text Support

- **Fonts not rendering**: 27 fonts drew as empty boxes; fixed in runtime patch 0029 (wider for Wine 12)
- **Input methods**: Chinese input method causes keyboard issues in HoYoverse games; fixed in runtime patches 0061, 0114, 0140–0143
- **Language for non-Unicode