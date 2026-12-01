# Known Issues — Troubleshooting

This page tracks known issues, limitations, and workarounds for **Endfield_FineWine** — both **FineWine (standalone)** and **FineWine Patcher** (patched CrossOver). It is part of the Troubleshooting section of the wiki.

> **Scope:** This page covers issues with running **Arknights: Endfield** (and other Windows games via FineWine standalone) on Apple Silicon macOS. It does **not** cover issues with the game itself on native Windows.

---

## How to Use This Page

| If you are… | Start with… |
|---|---|
| The game won't launch at all | [Critical Issues](#critical-issues-game-wont-launch) |
| The game launches but graphics are wrong | [Graphics & Display Issues](#graphics--display-issues) |
| The game is slow, stutters, or freezes | [Performance Issues](#performance-issues) |
| The Gryphline launcher misbehaves | [Launcher Issues](#launcher-issues) |
| You see ACE / anti-cheat errors | [ACE / Anti-Cheat Issues](#ace--anti-cheat-issues) |
| Setup, bottles, or code-signing fail | [Installation & Deployment Issues](#installation--deployment-issues) |

Each issue entry includes:
- **Symptoms** — what you observe
- **Cause** — why it happens (where known)
- **Workaround / Fix** — what to do
- **Status** — open, fixed, or mitigated
- **Links** — related documentation and upstream issues

---

## Issue Status Legend

| Badge | Meaning |
|-------|---------|
| 🔴 **Open** | No fix yet; workaround may exist |
| 🟡 **Mitigated** | Workaround available; root cause not fully resolved |
| 🟢 **Fixed** | Resolved in a released build; may require re-patching or updating |
| 🟣 **Experimental** | Fix exists but is opt-in or untested with real games |

---

# Critical Issues — Game Won't Launch

## 1. ACE-CORE Driver Regression (`KeBugCheckEx 0x65636157` / `0x65636154`)

🔴 **Open** (mitigated in later builds)

### Symptoms

- Game stops launching after a late-2026 Endfield update.
- Log ends with `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` or `65636154`.
- Both `ACE-CORE*.sys` services report `STOPPED` with exit code `1067` (`ERROR_PROCESS_ABORTED`).
- The game previously worked; broke after an update replaced `ACE-BASE.sys` with a new `ACE-CORE<build>.sys` driver.

### Cause

A new "Neac"-generation ACE kernel driver validates the kernel image itself (anti-emulator / anti-hook integrity checks). Wine's `ntoskrnl.exe` does not satisfy these checks, so the driver deliberately aborts during `DriverEntry`.

### Workaround / Fix

- Apply the `ace-core` patch series (`patches/x64/stage2-dwproton/ace-core/`), which includes:
  - `0003` — sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes (fixes `0x65636157`).
  - `0007` — adds a stub `lsass.exe` started from `wineboot` (ACE-CORE scans for `lsass.exe` and fails without it).
  - `0010` — MDL / section-view implementations (`MmMapLockedPagesSpecifyCache`, etc.).
- Rebuild Wine, re-run `scripts/swap-into-crossover.sh`, and redeploy.
- **Note:** Even with the fix, `ACE-CORE` may still self-terminate ~1 second after start (`0x65636154`, "Tace") from a background watchdog. This is **cosmetic for gameplay** — the user-mode ACE path stays connected and the game plays normally.

### Related

- [docs/14-ace-core-regression.md](../project-information/14-ace-core-regression.md)
- [patches/README.md](../patches/README.md)
- Issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

## 2. VMProtect / TenProtect Protector Fault (`0x6CD268`)

🟢 **Fixed** (Rosetta 2 NOP-skip patch)

### Symptoms

- `Endfield.exe` or the launcher starts, then dies in a loop.
- Log shows repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` at constant address `0x6CD268`, followed by `unwind_exception_handler detected collided unwind` and `virtual_setup_exception stack overflow`.
- No ACE module ever loads; failure precedes ACE bootstrap.

### Cause

VMProtect/TenProtect ("tpshell") in `EndfieldBase.dll` emits multi-byte `0F 1F` NOP instructions. Rosetta 2 erroneously raises an illegal-instruction fault on them, and CrossOver's `handle_cet_nop` had no case for `0F 1F`. The protector's SEH handler collides and loops until stack overflow.

### Fix

Apply `patches/x64/stage1-macos/` — adds a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the NOP length and advances `RIP` past it.

### Related

- [docs/12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md)
- [docs/10-milestone-1-results.md](../project-information/10-milestone-1-results.md)
- WineHQ Bug 45083 (analogous, unfixed upstream)

---

## 3. DirectX 12 White / Blank Screen After Game Update

🟡 **Mitigated** (workaround: force DirectX 11)

### Symptoms

- Game shows a white or blank screen immediately after launching.
- Log shows `vkd3d` errors such as `Cannot load DXIL conversion library`.
- Started working before a game update; broke after the update.

### Cause

Endfield defaults to Vulkan/DirectX 12. A game update can reset the renderer to DirectX 12, which does not work under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders.

### Workaround

1. Start the game from the **Gryphline launcher**.
2. Click the dropdown next to **Start** and choose **Launch with DirectX 11** (passes `-force-d3d11`).
3. Alternatively, launch `Endfield.exe` with `-force-d3d11` (unsupported direct launch; may black-screen on recent builds).

> **Do not** fix this by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` (D3DMetal) copies. That makes `unityplayer.dll` fail to initialize with **Windows error 1114**. Those DLLs are only meant to load through CrossOver's own D3DMetal backend mechanism.

### Related

- [docs/troubleshooting.md → White / blank screen](../docs/troubleshooting.md#in-game-graphics)
- [docs/graphics-performance.md → The Vulkan renderer](../docs/graphics-performance.md#the-vulkan-renderer)

---

## 4. Gryphline Launcher Crashes Immediately (QtWebEngine Renderer)

🔴 **Open** (workaround: direct `wine` launch)

### Symptoms

- Clicking the launcher in CrossOver opens a window that closes within 1–2 seconds.
- Log shows `wine: Unhandled exception 0xe0000008` in `QtWebEngineProcess.exe` threads (`CompositorTileWorker1..4`).
- `Launcher.exe` itself is only a bootstrap; `Games.exe` (the real QtWebEngine/Chromium UI) is what dies.

### Cause

Chromium's renderer process raises its fatal/OOM code `0xe0000008` under Wine. Instrumented Wine syscalls show **no failing kernel-side call** — the "OOM" is decided inside Chromium, likely around its first paint / compositor tile allocation. No targeted Wine patch is available.

### Workaround

Launch the launcher directly through `wine`, bypassing the CrossOver GUI **Start** button:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This path has been verified to stay up while the GUI path crashes.

### Related

- [docs/15-launcher-qtwebengine-crash.md](../project-information/15-launcher-qtwebengine-crash.md)
- [docs/installation.md → Run the game](../docs/installation.md#5-run-the-game)

---

## 5. D3DMetal 4.0b3 Over CrossOver 3.0 DLLs (CN Launcher Crash)

🟢 **Fixed** (patcher detects and refuses/repairs the mismatch)

### Symptoms

- CN Gryphline launcher (`Hypergryph Launcher\1.6.0\Games.exe`) never shows a window with D3DMetal.
- Works with DXMT.
- Main thread faults inside `d3d11.dll`'s `DllMain` while `Qt5Gui.dll` is still loading, causing a loader-lock hang and stack overflow.

### Cause

The patched app mixed D3DMetal 4.0b3's framework with CrossOver 26.3's D3DMetal 3.0 Windows-side DLLs. From 4.0b3 on, Apple's DLLs reach the framework through a jump table; the 3.0 DLLs use `__wine_unix_call` and call the wrong functions with garbage arguments.

### Fix

The FineWine Patcher and `scripts/swap-into-crossover.sh` now:
- Install the matching D3DMetal DLLs from the GPTK DMG's `redist/lib/wine/` (or CrossOver 27's `apple_gptk/wine/`).
- **Refuse** a 4.0b3+ framework without matching DLLs.
- Offer **Repair D3DMetal** for existing mixed copies.

### Related

- [docs/18-d3dmetal-glue-mismatch.md](../project-information/18-d3dmetal-glue-mismatch.md)
- [docs/troubleshooting.md → D3DMetal glue mismatch](../docs/troubleshooting.md#setup--deployment)

---

# Graphics & Display Issues

## 6. DXMT: Enabling DLSS Turns the Scene Black

🟡 **Mitigated** (use TAAU or FSR3; fixed DXMT build required for DLSS)

### Symptoms

- Enabling DLSS in-game turns the scene black.
- Log shows `NGX: missing evaluation parameter Color`.

### Cause

CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as `ID3D11Resource *`. The missing conversion in `castable()` makes the lookup fail.

### Workaround

- Use **TAAU** or **AMD FSR3** with stock DXMT 0.80.
- For DLSS, use a DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) and enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`).

### Related

- [docs/troubleshooting.md → DXMT DLSS black screen](../docs/troubleshooting.md#in-game-graphics)
- [docs/graphics-performance.md → DLSS under DXMT](../docs/graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds)

---

## 7. DXMT Turns White After Changing Resolution / V-Sync / Focus Loss

🟡 **Mitigated** (Wine backport patch available)

### Symptoms

- Screen turns white/blank after changing resolution, display mode, V-Sync, or returning from window focus loss.
- Wine 11.0 can leave an older macOS client surface behind when Endfield recreates its Vulkan/DXGI swapchain.

### Workaround

- Use **Fullscreen Window** mode and avoid changing V-Sync.
- Apply `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch`, rebuild, and reapply patched Wine modules.
- If the setting was saved in the broken state, restore V-Sync via registry:

```bash
wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash

### Related

- [docs/troubleshooting.md → DXMT white after resize](../docs/troubleshooting.md#in-game-graphics)

---

## 8. Vulkan Mode: GPU Hang / Logout When Teleporting to Snowy Forest

🟢 **Fixed** (patched Mol
