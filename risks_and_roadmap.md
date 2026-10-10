# Risks and Roadmap — Project History

> **Status:** This document captures the risk assessment and roadmap evolution throughout the project's lifecycle. For the current working solution, see [13-working-solution.md](13-working-solution.md). For the original executive summary, see [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md).

---

## Executive Risk Summary (Retrospective)

| Risk Category | Original Assessment | Resolution Status | Current State |
|---|---|---|---|
| **ACE Kernel Driver Wall** | Existential — ACE might hard-require kernel driver | **DOWNGRADED** by Milestone 1 | ACE runs in user-mode-capable path; kernel driver not loaded |
| **Linux Fixes Don't Port** | High — `win32on64` fork, arch guards, rebase conflicts | **MITIGATED** | x86_64 build under Rosetta 2 satisfies `#ifdef __x86_64__`; patches apply cleanly |
| **Build Toolchain Unavailable** | High — `cx-llvm` bottle gone, LLVM sources trimmed | **RESOLVED** | 64-bit-only build uses stock toolchain; no `win32on64` compiler needed |
| **Code Signing / SIP Blocks** | Medium — swapped binaries may not load | **RESOLVED** | Outer-bundle re-seal with `--preserve-metadata=entitlements` works on macOS 27 |
| **Rosetta Timing Divergence** | Medium — QPC busy-wait validated only on Linux | **MONITORED** | No timing-related ACE trips observed in playtesting |
| **Graphics Playability** | Low — downstream of launch | **RESOLVED** | DXMT + `-force-d3d11` + GPTK4 delivers 120 FPS on M4 Pro |

---

## Phase 1: Research & De-risking (2026-07)

### Milestone 0 — Environment Inventory ✅

**Goal:** Establish baseline hardware, CrossOver version, Wine architecture.
**Result:** Apple M3, macOS 26.5, CrossOver 26.3/27 Preview, **x86_64 Wine under Rosetta 2** confirmed.

### Milestone 1 — Capture Real Failure Signature ✅

**Goal:** Observe actual failure on stock CrossOver (no patches).
**Critical Finding:** The blocker was **not** a missing `ntoskrnl.exe` function or categorical ACE force-quit. It was a **VMProtect/TenProtect (`EndfieldBase.dll`) exception-dispatch loop**:
- Execute fault at constant address `0x6CD268` → `EXCEPTION_ACCESS_VIOLATION (c0000005)`
- Protector's SEH handler at `EndfieldBase.dll+0x4b02d0` re-enters itself
- `unwind_exception_handler detected collided unwind` ×273 → `virtual_setup_exception stack overflow`
- Process relaunches, loops indefinitely
- **No ACE modules loaded** — failure precedes ACE entirely

**Impact:** Downgraded existential risk #1. Confirmed user-space-fixable problem class.

### Milestone 1b — Launcher Path Verification ✅

**Goal:** Confirm faithful launcher path exhibits same failure.
**Result:** Identical `EndfieldBase.dll` loop at `0x6CD268`, 4 retries, 1092 execute faults. Launcher itself runs fine (Qt/CEF stack loads).

### Milestone 2 — Free User-Space Spoofs (Deferred)

**Goal:** Test `HideWineExports`, Windows version spoof without rebuild.
**Status:** Deferred — bottle already spoofed to Windows 11; OS spoofing not the blocker.

### Milestone 3 — Linux Baseline & Patch Bisect (Deferred)

**Goal:** Identify minimal load-bearing patch subset on known-working platform.
**Status:** Deferred — no Linux test machine available. Relied on dw-proton commit `b816be489` analysis instead.

---

## Phase 2: Root Cause Analysis (2026-07 to 2026-09)

### The Two-Stage Model

```bash
STAGE 1 — Protector Self-Check (EndfieldBase.dll / tpshell / VMProtect)
  ├─ Linux:  PASSES — relocated protector executes exception-based control flow correctly
  └─ macOS:  FAILS — Rosetta 2 faults on multi-byte 0F 1F NOPs; collided unwind → stack overflow

STAGE 2 — ACE Initialization (ace-base.sys shim + KiUser* detection + timing)
  ├─ Linux:  FAILS on stock Wine → FIXED by dw-proton b816be489 (em-backports + int3 hack + QPC)
  └─ macOS:  UNREACHED until Stage 1 clears
```text

### Stage 1 Root Cause: Rosetta 2 NOP Handling Bug

**Discovery:** Instrumented `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` to log faulting bytes.

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```json

**Mechanism:** VMProtect emits `0F 1F` multi-byte NOPs pervasively (~23,000 per launch). CrossOver's existing `handle_cet_nop` only handled `0F 1E` (CET RDSSP). Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on `0F 1F`, which Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION`. The protector's SEH handler processes it, mis-computes a recovery address (`0x6CD268`), and the collided unwind loop ensues.

**Fix:** Extended `handle_cet_nop` in `signal_x86_64.c` to decode `0F 1F` instruction length (modrm + optional SIB + displacement) and advance `RIP` past it. Zero side effects — semantically exact.

### Stage 2 Root Cause: ACE Kernel API Surface

**Discovery:** After Stage 1 fix, game reaches ACE initialization and aborts on missing `ntoskrnl.exe` exports — exactly the Linux failure mode.

**Fix:** Ported dw-proton's 17 `ntoskrnl.exe` em-backports, `KiUser*Dispatcher` int3 spoof, and `NtDelayExecution` QPC timing loop.

---

## Phase 3: Implementation & Integration (2026-09)

### Build System: 64-bit-Only Strategy

**Key Insight:** Endfield is **64-bit only** (`Endfield.exe` loads at `0x140000000`). No `win32on64` / 32-bit support needed.

| Traditional Approach | This Project |
|---|---|
| Build `wine64` + `wine32on64` | Build **`wine64` only** |
| Requires `cx-llvm` (patched Clang) | Uses **stock Homebrew clang + mingw-w64** |
| Multi-hour LLVM compile | ~10 min build on M4 Pro |
| Complex thunk marshaling | Standard x86_64 → Rosetta 2 |

**Result:** Sidestepped the `cx-llvm` availability crisis (GabLeRoux issue #51) entirely.

### Surgical Module Swap Architecture

Instead of replacing all of CrossOver's Wine, swap only **three patched modules**:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta NOP skip, `mov cr3` privilege fix, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

**Critical Dependency:** `ntdll.so` must load CrossOver's `cxcompatdb.so` (for graphics backend selection), which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Fixed by injecting `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` via `install_name_tool`.

### Code Signing & Bundle Integrity

**Challenge:** Modifying binaries inside a signed `.app` breaks the bundle seal. macOS 27 + `com.apple.provenance` xattr causes `SIGKILL` (exit 137) on every binary if seal is stripped.

**Solution:** Re-seal **only the outer bundle** ad-hoc, preserving nested CodeWeavers signatures:

```bash
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```bash

- Nested binaries keep CodeWeavers Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation` → load ad-hoc-signed `ntdll.so`
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` retain Apple signatures via `ditto --noextattr`

---

## Phase 4: Graphics Optimization (2026-09)

### Backend Selection History

| Backend | Status | Notes |
|---|---|---|
| **D3DMetal (stock CX 26.3)** | Works | Baseline; ~60 FPS medium settings |
| **DXMT + `-force-d3d11`** | **Recommended** | 120 FPS max settings; ~50% RAM reduction |
| **DXMT + GPTK4** | **Optimal** | Metal 4 pipeline; DLSS via MetalFX |
| **Vulkan + MoltenVK 1.4.2** | Experimental | Smoother frame pacing; half GPU memory; no DLSS |
| **DXVK** | Not recommended | Shader compilation stutter; EFMI mods fail |

### Critical Graphics Constraints

1. **Game MUST run in DirectX 11** (`-force-d3d11` or launcher "Launch with DirectX 11")
  - DX12 → `vkd3d` fails: `Cannot load DXIL conversion library`
  - Vulkan needs newer MoltenVK than CrossOver ships
  - Game updates reset renderer to Vulkan/DX12 → white screen returns

2. **DO NOT enable NVIDIA DLSS** in-game → black screen under DXMT
  - Use **TAAU** or **AMD FSR3** instead

3. **GPTK4 highly recommended** for 120 FPS / 8–12 GB RAM
  - Without GPTK4: severe stuttering, shader translation bottlenecks
  - Install via mounted "Evaluation environment for Windows games" DMG

---

## Risk Register: Final Assessment

### Resolved Risks ✅

| ID | Risk | Resolution |
|---|---|---|
| R1 | ACE kernel driver hard-requirement | Game uses user-mode-capable ACE path; driver not loaded |
| R2 | `win32on64` compiler unavailable | 64-bit-only build eliminates need for `cx-llvm` |
| R3 | Patch rebase conflicts on `winecx` fork | Patches apply cleanly to CrossOver 26.3 Wine 11.0 source |
| R4 | Code signing / library validation blocks swapped modules | Outer-bundle re-seal with `--preserve-metadata=entitlements` works |
| R5 | Rosetta 2 breaks VMProtect exception handling | Two novel fixes in `signal_x86_64.c` (NOP skip + `mov cr3` classification) |
| R6 | Graphics translation non-functional | DXMT + GPTK4 delivers near-native performance |

### Monitored Risks 👁️

| ID | Risk | Current Status | Mitigation |
|---|---|---|---|
| M1 | **Native arm64 CrossOver transition** | CrossOver 27 drops 32-bit/Intel; arm64 native in progress | Pin to x86_64 CrossOver 26.3; upstream Rosetta fixes to CodeWeavers |
| M2 | **Game update breaks renderer setting** | Observed 2026-07-15; game reset to Vulkan/DX12 | Documented workaround: re-select DirectX 11 in launcher |
| M3 | **ACE timing sensitivity under Rosetta** | No trips observed in playtesting | QPC busy-wait in `NtDelayExecution`; MSync enabled |
| M4 | **16 GB Mac memory pressure** | Measured: swap >6 GB → freeze risk | Close background apps; Texture Quality Medium; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| M5 | **Vulkan renderer instability** | Black screen on swapchain recreate (MoltenVK 1.2.10); GPU hang in Snowy Forest | Use DX11; patched MoltenVK 1.4.2+ available experimentally |

### Accepted Risks ⚠️

| ID | Risk | Rationale |
|---|---|---|
| A1 | **Terms of Service violation** | Running in unsupported config may violate ToS; user assumes risk (see LICENSE) |
| A2 | **Anti-cheat detection future-proofing** | ACE may add macOS-specific checks; no guarantee of permanence |
| A3 | **No official support** | CodeWeavers rates "Installs, Will Not Run"; community-driven compatibility layer |

---

## Roadmap: Completed Milestones

| Milestone | Target | Status | Deliverable |
|---|---|---|---|
| M0 | Environment inventory | ✅ Done | Hardware/OS/CrossOver baseline documented |
| M1 | Capture failure signature | ✅ Done | `EndfieldBase.dll` collided unwind loop identified |
| M1b | Launcher path verification | ✅ Done | Same failure mode confirmed |
| M2 | Free spoofs test | ⏭️ Deferred | Not needed — bottle already Windows 11 |
| M3 | Linux patch bisect | ⏭️ Deferred | Used dw-proton commit analysis instead |
| M4 | Build/swap/sign pipeline proof | ✅ Done | 64-bit-only build + surgical swap + re-seal working |
| M5 | Stage 1 protector fix | ✅ Done | Two Rosetta NOP/privilege fixes in `signal_x86_64.c` |
| M6 | Stage 2 ACE patches port | ✅ Done | 17 em-backports + int3 spoof + QPC timing |
| M7 | Graphics optimization | ✅ Done | DXMT + GPTK4 + `-force-d3d11` = 120 FPS |
| M8 | Packaging & distribution | ✅ Done | `FineWine Patcher.app` + release workflow |
| M9 | Documentation & wiki | ✅ Done | Complete docs/ + auto-generated wiki |

---

## Roadmap: Future Considerations

### Near Term (Next Game Update Cycle)

- [ ] **Validate against next Endfield patch** — game updates may reset renderer or update ACE
- [ ] **Test CrossOver 27 compatibility** — when released, verify patch set applies or adapt
- [ ] **Automate GPTK4 detection/install** — improve `swap-into-crossover.sh` UX
- [ ] **Add `PsGetProcessExitStatus` stub** — silences residual ACE thread abort (non-fatal)

### Medium Term (CrossOver 27 / macOS 27+)

- [ ] **Upstream Rosetta fixes to CodeWeavers** — reference WineHQ Bug 45083
  - `0F 1F` NOP skip in `handle_cet_nop`
  - `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` classification
- [
