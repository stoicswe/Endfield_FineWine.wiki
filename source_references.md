# Source References

> **Purpose:** This page documents all external and internal references used in the **Endfield_FineWine** project. It serves as a living catalog of documentation, code repositories, community resources, and technical references that informed the development of the compatibility layer for **Arknights: Endfield** on Apple Silicon macOS.

---

## Overview

The Endfield_FineWine project is a community‑driven effort to enable **Arknights: Endfield** to run on Apple Silicon macOS via a custom‑patched CrossOver Wine build. This page consolidates all references that were consulted during research, development, and testing. References are grouped by category for easy navigation and include links to official documentation, code repositories, community guides, and technical references.

---

## 1. Project Documentation

### 1.1 Core Documentation

| Document | Description | Link |
|----------|-------------|------|
| **Installation Guide** | Step‑by‑step instructions for building the patched Wine, swapping modules into CrossOver, creating the game bottle, and launching the game. | [installation.md](installation.md) |
| **Graphics & Performance Guide** | Details on backend selection (D3DMetal, DXMT, DXVK), performance tuning, and the optional GPTK4 upgrade. | [graphics-performance.md](graphics-performance.md) |
| **Troubleshooting Guide** | Common failure modes, error codes, and step‑by‑step fixes (e.g., white screen, error 1114, launcher crashes). | [troubleshooting.md](troubleshooting.md) |
| **Performance on 16 GB Macs** | Measured memory/CPU/GPU behavior, memory‑pressure freeze, and recommended settings for low‑memory machines. | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Implementation Roadmap** | Milestones, de‑risking plan, and step‑by‑step build instructions. | [09-implementation-roadmap.md](09-implementation-roadmap.md) |
| **Source Code Repository** | The main repository containing scripts, patches, and documentation. | <https://github.com/stoicswe/Endfield_FineWine> |

### 1.2 Scripts & Automation

| Script | Purpose | Example Usage |
|--------|---------|---------------|
| `scripts/build-wine.sh` | Builds the patched Wine from source (deps → fetch → configure → build). | `./scripts/build-wine.sh all` |
| `scripts/swap-into-crossover.sh` | Deploys the patched Wine modules into a copy of CrossOver and re‑signs the bundle. | `MOD_CHAIN=1 ./scripts/swap-into-crossover.sh` |
| `scripts/create-bottle.sh` | Creates a new CrossOver bottle with the desired graphics backend and settings. | `./scripts/create-bottle.sh --backend dxmt` |
| `scripts/01-capture-failure.sh` | Captures detailed logs for debugging (uses `CX_LOG` and `WINEDEBUG`). | `WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh` |
| `scripts/swap-into-crossover.sh` (optional flags) | Supports optional mod‑chain configuration via environment variables. | `MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" ./scripts/swap-into-crossover.sh` |

> **Tip:** All scripts accept `--help` to display usage information.

---

## 2. Technical References

### 2.1 Core Wine & CrossOver Architecture

| Reference | Description | Link |
|-----------|-------------|------|
| **CrossOver Source** | Official source tree for CodeWeavers’ CrossOver Wine fork. | <https://www.codeweavers.com/crossover/source> |
| **Gcenx/winecx** | Community‑maintained branch of CrossOver Wine with ARM64 support. | <https://github.com/Gcenx/winecx> |
| **Wine 11.0** | Base Wine version used by CrossOver 26.x; includes `win32on64` support. | <https://www.winehq.org/announce/2026040301> |
| **Rosetta 2** | Apple’s translation layer for x86_64 → arm64 on Apple Silicon. | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> |
| **win32on64** | CrossOver’s 32‑bit‑on‑64‑bit Wine implementation (required for Endfield). | <https://github.com/Gcenx/wine-on-mac> |

### 2.2 Patched Modules & Patches

| Patch | Description | Location |
|-------|-------------|----------|
| **0F 1F NOP‑skip** | Decodes multi‑byte NOPs (`0F 1F`) and skips them to avoid Rosetta illegal‑instruction faults. | `patches/x64/stage1-macos/0000-nop-skip.patch` |
| **Privileged Instruction Fix** | Detects privileged instructions (`mov cr3`, etc.) and delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. | `patches/x64/stage1-macos/0001-priv-instr-fix.patch` |
| **Int3 Dispatcher Spoof** | Returns a naked `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat ACE’s tpshell probe. | `patches/x64/stage2-dwproton/misc/0009-int3-spoof.patch` |
| **NtDelayExecution QPC** | Replaces relative‑time waits with `NtQueryPerformanceCounter` + busy‑select loop. | `patches/x64/stage2-dwproton/misc/0004-ntdelay-qpc.patch` |
| **ntoskrnl.exe Backports** | 17 kernel function stubs/implementations required by ACE (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`). | `patches/x64/stage2-dwproton/ace-core/` |

> **Note:** All patches are applied to the Wine source tree (`build/wine-src`) and are version‑controlled in the repository.

### 2.2 Graphics & D3D Backends

| Backend | Description | Recommended Use |
|---------|-------------|-----------------|
| **D3DMetal** | Apple’s native D3D11 → Metal translation (bundled with CrossOver 26). | Use for DX11; requires GPTK4 for best performance. |
| **DXMT** | Full native D3D11 → Metal implementation (3Shain/dxmt). | Preferred for DX11; supports DLSS via MetalFX when patched. |
| **DXVK** | D3D11 → Vulkan → MoltenVK. | Works but adds an extra hop; not recommended for Endfield. |
| **MoltenVK** | Vulkan → Metal translation layer (bundled with CrossOver). | Use with Vulkan renderer; requires patched version for stability. |
| **GPTK4** | Apple’s Game Porting Toolkit 4 (D3D12 → Metal 4). | Optional upgrade; improves performance and enables MetalFX DLSS. |

### 2.3 Performance & Memory Management

| Metric | Typical Value (M4 Pro, 24 GB) | Notes |
|--------|------------------------------|-------|
| **RAM Usage** | 8–12 GB (fluctuates) | Unified memory; GPU VRAM shares the same pool. |
| **GPU Utilization** | 55–66 % (DXMT) | GPU is not the bottleneck; CPU is. |
| **CPU Load** | 100 % of a single core (Rosetta JIT) | Main render thread dominates CPU usage. |
| **Swap Pressure** | 2–5 GB swap used under sustained play | Mitigated by closing background apps and capping FPS. |

> **Tip:** Use `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` for the best memory efficiency on 16 GB machines.

---

## 3. Community & Community Resources

| Resource | Description | Link |
|----------|-------------|------|
| **Endfield Discord** | Official community hub for Endfield developers and users. | <https://discord.com/invite/arknights> |
| **r/arknights** (Reddit) | Subreddit with tips, modding guides, and troubleshooting threads. | <https://www.reddit.com/r/arknights/> |
| **PCGamingWiki – Arknights: Endfield** | Comprehensive wiki covering game mechanics, anti‑cheat, and compatibility notes. | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> |
| **AreWeAntiCheatYet** | Community project that tracks anti‑cheat detection across titles. | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet> |
| **GamingOnLinux** | Articles on running Windows games on Linux (relevant for Proton/dw‑proton). | <https://www.gamingonlinux.com/> |

---

## 3. External References

| Category | Reference | Description |
|----------|-----------|-------------|
| **Wine Documentation** | Wine 11.0 Release Notes | <https://www.winehq.org/announce/2026040301> |
| **CodeWeavers Documentation** | CrossOver Advanced Settings & Bottle Configuration | <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26> |
| **Apple Game Porting Toolkit (GPTK)** | Official GPTK documentation and download page. | <https://developer.apple.com/games/game-porting-toolkit/> |
| **3Shain/dxmt** | Open‑source D3D11 → Metal translation layer. | <https://github.com/3Shain/dxmt> |
| **MoltenVK** | Vulkan → Metal translation layer (used by DXVK). | <https://github.com/KhronosGroup/MoltenVK> |
| **LunarG/KosmicKrisp** | Conformance‑tested Vulkan 1.4 driver for Apple Silicon. | <https://www.lunarg.com/products/kosmickrisp/> |
| **Proton (Valve)** | Proton’s handling of anti‑cheat and kernel drivers. | <https://github.com/ValveSoftware/Proton> |
| **dw-proton** | Dawn Winery’s Proton fork with Endfield‑specific patches. | <https://dawn.wine/dawn-winery/dwproton> |

---

## 4. License & Legal Information

| Item | Details |
|------|---------|
| **Project License** | The Endfield_FineWine code is released under the **GNU GPL‑3.0-or-later** license. See `LICENSE` file for details. |
| **Wine License** | Wine is licensed under **LGPL‑2.1-or-later**. The patched modules inherit this license. |
| **CrossOver License** | Proprietary; you must own a licensed copy of CrossOver to use the patched build. |
| **Third‑Party Licenses** | All referenced third‑party tools (e.g., DXMT, MoltenVK, KosmicKrisp) retain their original licenses. See each project's `LICENSE` file. |
| **Export Controls** | The project does **not** redistribute any proprietary binaries (CrossOver, GPTK, etc.). Users must obtain these from their respective vendors. |

---

## 4. Version History

| Version | Date | Changes |
|---------|------|---------|
| **v1.0** | 2026‑07‑14 | Initial release – includes all core documentation, scripts, and first‑stage patches. |
| **v1.1** | 2026‑09‑23 | Added detailed performance tables, updated troubleshooting guide, and expanded community resources. |
| **v1.2** | 2026‑10‑15 | Integrated the **ACE‑CORE regression fix** (issue #43) and added the **device‑IRP path** documentation. |
| **v1.3** | 2026‑11‑12 | Added ARM64 ARM‑Wine 11.21 notes, world‑load crash fix, and updated the **source‑reference** list. |

---

## 4. Contributing Guidelines

1. **Fork the repository** and create a new branch for your feature/bug‑fix.  
2. **Follow the coding style** used in the existing codebase (PEP 8 for Python, consistent indentation for shell scripts).  
3. **Run the test suite** before submitting a pull request:  
   ```bash
   ./scripts/test.sh
```python
4. **Update the `SOURCE_REFERENCES.md`** if you add a new external reference.  
5. **Ensure all scripts are idempotent** and re‑sign the patched CrossOver bundle after modifications.  
6. **Open a Pull Request** with a clear description of the change, relevant issue numbers, and a brief “why” statement.  

> **Note:** All contributions must respect the project’s **code of conduct** and **license** as outlined in the `CODE_OF_CONDUCT.md` and `LICENSE` files.

---

## 5. Troubleshooting Tips

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| **Game crashes immediately after launch** | Missing `-force-d3d11` flag or wrong graphics backend. | Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf` and ensure the launcher uses **Launch with DirectX 11**. |
| **Black screen / white screen** | Incompatible graphics backend (e.g., DXMT without TAAU/FSR3). | Switch to **DXMT** and enable **TAAU** or **AMD FSR3**; avoid DLSS on stock DXMT. |
| **`0x65636157` bug check** | Missing `ntoskrnl` backports or ACE‑CORE driver mismatch. | Apply the latest `patches/x64/stage2-dwproton/ace-core/` patches and ensure `lsass.exe` is present. |
| **Launcher black margin** | Out‑of‑date `winemac.so` or missing `LC_LOAD_DYLIB` for the patched library. | Re‑run the **black‑margin patch** (`patches/x64/stage1-macos/0009`) and rebuild the patched app. |
| **Log files are empty** | `WINEDEBUG` not set or `CX_LOG` not enabled. | Use `CX_LOG=~/endfield-debug/$(date +%Y%m%d-%H%M%S) ./scripts/01-capture-failure.sh` to capture full logs. |

---

## 6. Frequently Asked Questions (FAQ)

**Q: Do I need a licensed copy of CrossOver?**  
A: Yes. The patched Wine binaries are swapped into a copy of your existing CrossOver installation. You must own a valid CrossOver license.

**Q: Can I use the same patched Wine for other games?**  
A: The patch set is Endfield‑specific (ACE anti‑cheat, VMProtect, etc.). Other games may require different patches; always test on a separate bottle.

**Q: Is the project compatible with Apple Silicon (M1/M2) Macs?**  
A: Yes. The DIY build produces an **x8
