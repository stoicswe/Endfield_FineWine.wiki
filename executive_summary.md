# Executive Summary — Endfield_FineWine Wiki

## Project Overview

**Endfield_FineWine** is a community-driven compatibility project that enables **Arknights: Endfield** (Gryphline/Tencent) to run on Apple Silicon macOS through a custom-patched CrossOver Wine. What was previously rated *"Installs, Will Not Run"* by CodeWeavers is now fully playable, with verified performance up to **120 FPS on Max settings** using the DXMT + `-force-d3d11` backend on Apple M4 Pro hardware.

The project solves three independent compatibility layers:

1. **VMProtect/TenProtect ("tpshell") protector** (`EndfieldBase.dll`) — defeated via Rosetta 2 signal-handling fixes
2. **ACE (Anti-Cheat Expert) anti-cheat** — ported from dw-proton (Dawn Winery) with kernel emulation and dispatcher spoofing
3. **Graphics translation pipeline** — D3DMetal/DXMT/Vulkan→Metal translation with optional GPTK4 upgrade

> **⚠️ Important:** This project does **not** bypass anti-cheat. It adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted. Ownership of the game is required, and usage carries risk per the [LICENSE](LICENSE).

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Key Achievements (2026)

| Milestone | Status | Date |
|-----------|--------|------|
| ✅ VMProtect/TenProtect protector cracked | Stage 1 complete | 2026-07-14 |
| ✅ ACE anti-cheat fully passes | Stage 2 complete | 2026-07-14 |
| ✅ Unity engine loads and initializes | Full integration | 2026-07-14 |
| ✅ Graphics via Apple D3DMetal | Rendering operational | 2026-07-14 |
| ✅ Login screen renders | Playable to account login | 2026-07-14 |
| ✅ 120 FPS on M4 Pro (Max settings) | Verified performance | 2026-09-23 |
| ✅ GPTK4/D3DMetal 4 optional upgrade | Performance enhancement | 2026-09-23 |
| ✅ CrossOver ARM port (experimental) | Vulkan rendering working | 2026-11-12 |

**Status (2026-09-23):** ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Technical Approach

### Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```

### Two Novel Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

1. **NOP-skip fix:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on these, causing infinite SEH recursive fault loops. The fix decodes the instruction length and advances `RIP` past it.

2. **Privileged-instruction fix:** ACE's kernel driver reads `mov rbx, cr3` as an anti-VM probe. Under Rosetta 2, this generates an *invalid opcode* fault instead of the expected `#GP`. The fix calls Wine's `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### Anti-Cheat Port (from dw-proton)

Ported 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, and `NtDelayExecution` QPC reimplementation from the Linux dw-proton (Dawn Winery) project. See [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) for full patch inventory.

### Graphics Translation Pipeline

**Recommended Configuration (October 2026):**

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

> **⚠️ GPTK4 (Game Porting Toolkit v4) is highly recommended.** Performance gains (120 FPS, ~50% RAM reduction) were achieved with GPTK4 installed. Without it, performance may be significantly worse.

**Backend Comparison:**

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but