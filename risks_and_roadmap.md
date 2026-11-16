# Endfield_FineWine — Arknights: Endfield on Apple Silicon  
**Risks & Roadmap**

---

## 1. Project Overview

Arknights: **Endfield** runs on Apple Silicon macOS via a custom‑patched **CrossOver Wine**.  
The goal is to make the game feel “near‑native” – past the VMProtect/TenProtect *tpshell* guard, past the **ACE Anti‑Cheat**, and running cleanly through Apple’s **D3DMetal** graphics translation layer.

> ⚠️ This project provides **compatibility patches** only. It does **not** bypass anti‑cheat or circumvent DRM. Running an unsupported configuration may violate the game’s Terms of Service – take your own risks.

**Key sources:**  
- Patches: `patches/x64/stage1-macos/…`, `patches/x64/stage2-dwproton/…`  
- Scripts: `scripts/build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh`  
- Documentation: [installation.md](installation.md), [graphics-performance.md](graphics-performance.md), [13-working-solution.md](13-working-solution.md), [10-milestone-1-results.md](10-milestone-1-results.md)

---

## 2. Major Risks Identified

### 2.1 Anti‑Cheat (ACE) Blocker – Kernel Driver Wall

- **Problem**: ACE’s kernel driver `ACE‑BASE.sys` (CVE‑2024‑22830) probes system APIs and calls functions like `PsGetProcessExitStatus`. Stock Wine cannot load a real Windows kernel driver.
- **MacOS twist**: A late‑2026 update switched `ACE‑BASE.sys` to **`ACE‑CORE*.sys`** (e.g., `ACE‑CORE1024303.sys`). These new drivers perform **additional integrity checks** (`KeBugCheckEx 0x65636154` = “Tace”, `MmGetVirtualForPhysical`, IDT entries, etc.) **before** returning from `DriverEntry`.
- **Result**: Game aborts immediately with exit code `1067` (“ERROR_PROCESS_ABORTED”) – **before any ACE user‑mode component even loads**.
- **Why unfixable?** No public fix exists yet. It looks like a *deliberate* “Neac” generation check.  
- **Evidence**: Captured trace shows `KeBugCheckEx 0x65636157` (the original “Wace” wall) and the newer `KeBugCheckEx 0x65636154` (“Tace”).  
- **Downstream fork**: `mary-ext/crossover-wine-endfield` already ported the fix (see §11).

### 2.2 Rosetta 2 Translation Issues

- CrossOver Wine is built as **x86_64** and translated by **Rosetta 2** onto Apple Silicon.  
- Known bugs fixed in `dlls/ntdll/unix/signal_x86_64.c`:  
  - Skip multi‑byte `0F 1F` NOP instructions (`handle_cet_nop`).  
  - Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`.  
- **Risk**: If CrossOver moves to **native arm64** (expected before macOS 28, 2027), these fixes **won’t compile** because they’re guarded by `#ifdef __x86_64__`.

### 2.3 Build‑Toolchain Unavailability

- Building `win32on64` (32‑bit guest code inside a 64‑bit process) requires **CodeWeavers’ patched clang/LLVM**.  
- Homebrew’s `bison` is 2.3 (needs ≥3.0); `mingw-w64`, `meson` missing.  
- **Issue #51** (GabLeRoux): `cx-llvm` bottle removed from tap.  

### 2.4 GPU Backend Selection & Rendering

- Endfield defaults to **Vulkan** (via MoltenVK). CrossOver 26.3’s bundled MoltenVK 1.2.10 causes a **black window after an FPS change** (`KhronosGroup/MoltenVK#2722`).  
- **Recommended backend**: `CX_GRAPHICS_BACKEND=dxmt` with `-force-d3d11` (DirectX 11 → Metal).  
- **DLSS**: Works via MetalFX when the **NGX resource‑parameter fix** (`3Shain/dxmt#235`) is present; otherwise fall back to TAAU/FSR3.  
- **D3DMetal** is heavier (CPU sync overhead) and can cause crashes if mixed with wrong DLLs (see §18).  
- **Vulkan path**: Uses patched MoltenVK 1.4.2; still has known issues (stale cache, sampler attribute out‑of‑bounds).  

### 2.5 Memory Pressure Freeze on 16 GB Macs

- When **free memory drops below ~150 MB** while ~9 GB sits in the compressor, macOS constantly compresses/pages → **game freezes while sound keeps playing**.  
- **Root causes**:  
  - Shader compilation stutter (main thread at ~100% CPU).  
  - High unified memory contention (GPU VRAM shares pool with OS).  
  - Low texture quality increases draw calls (main thread bottleneck).  
- **Mitigations**: Cap frame rate (60 FPS), lower resolution/texture quality, close background apps, disable MSync, prefer DXMT over D3DMetal.  

### 2.6 Launcher Crash (QtWebEngine Process.exe)

- **Symptom**: GRYPHLINK launcher starts Chromium/QtWebEngine → crashes with OOM fatal `0xe0000008` (Chromium’s “out of memory” fatal) right after starting the compositor tile workers.  
- **Workaround**: Run `Launcher.exe` **directly** via `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of clicking **Start** in the GUI.  
- Instrumented Wine