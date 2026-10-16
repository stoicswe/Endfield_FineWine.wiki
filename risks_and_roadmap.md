# Risks & Roadmap

> **Project History — Endfield_FineWine**
>
> This document consolidates the project's risk register and roadmap into a single reference. It covers the risks identified during the research and implementation phases, the milestone plan that guided development, open questions that remain, and contradictions found between sources during research.
>
> **Status (2026-09-23): ✅ Working.** The game runs on Apple Silicon macOS at up to 120 FPS on max settings. This page records the path taken to get here.

---

## Table of Contents

1. [Current Status](#current-status)
2. [Risk Register](#risk-register)
  - [Active Risks](#active-risks)
  - [Resolved Risks](#resolved-risks)
  - [Risk Matrix](#risk-matrix)
3. [Roadmap](#roadmap)
  - [Completed Milestones](#completed-milestones)
  - [Current Phase](#current-phase)
  - [Future Plans](#future-plans)
4. [Open Questions](#open-questions)
5. [Contradictions Between Sources](#contradictions-between-sources)
6. [Dependency Graph](#dependency-graph)
7. [Sources](#sources)

---

## Current Status

| Attribute | Value |
|---|---|
| **Project Status** | ✅ Working — game launches, passes ACE, renders at up to 120 FPS |
| **Tested Hardware** | Apple M4 Pro (24 GB), M3, base M4 (16 GB) |
| **Tested macOS** | 27.0, 26.5 |
| **CrossOver Version** | 26.3 (patched) |
| **Wine Base** | Wine 11.0 (x86_64 under Rosetta 2) |
| **Graphics Backend** | DXMT (`-force-d3d11`) — recommended; D3DMetal fallback |
| **Known Issues** | ACE-CORE "Tace" bug check (cosmetic, gameplay unaffected); Gryphline launcher QtWebEngine crash (workaround available) |

---

## Risk Register

### Active Risks

| # | Risk | Likelihood | Impact | Mitigation | Status |
|---|---|---|---|---|---|
| R1 | **ACE-CORE "Tace" watchdog** — The kernel driver deliberately `KeBugCheckEx 0x65636154` ("Tace") ~1 second after init. The kernel component is non-functional, but any check that later requires a live CORE driver would fail. | Medium | Medium | `0015`/`0016`/`0017`/`0018`/`0019` patches deliver every Wine-side kernel callback family; none satisfy the watchdog. Watchdog is VMProtect-virtualized and cannot be observed by in-process single-stepping. Game remains playable via user-mode ACE path. | ⚠️ Open |
| R2 | **Gryphline launcher QtWebEngine crash** — The launcher's Chromium renderer (`QtWebEngineProcess.exe`) dies with `0xe0000008` (OOM) when started via the CrossOver GUI's Start button. | High | Low | Workaround: use `scripts/launch-endfield.sh` for direct game launch, or the double-clickable `Arknights Endfield.app` alias that uses the direct wine path. Instrumented Wine syscalls show **no failing call** — not a targeted patch target. | ⚠️ Workaround in place |
| R3 | **Game update resets graphics renderer** — A game update can reset the renderer from DirectX 11 back to Vulkan/DX12, causing a white/blank screen. | High | Low | Re-select "Launch with DirectX 11" in the Gryphline launcher after each update, or use `-force-d3d11` flag. | ⚠️ Recurring |
| R4 | **MacBook Air thermal throttling** — MacBook Airs have no active cooling; sustained Rosetta translation causes severe thermal throttling. | High | High | **MacBook Air is OFF-LIMITS.** Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) required. | ⚠️ Documented |
| R5 | **16 GB memory pressure** — On 16 GB Macs, the game's GPU allocations compete with system RAM. Memory-pressure freeze possible. | High | Medium | See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). Lower texture quality first; close background apps; expect ~45-60 FPS on Low settings. | ⚠️ Documented |
| R6 | **CrossOver version drift** — The patched modules must match the installed CrossOver's Wine ABI (currently 26.3 / Wine 11.0). Future CrossOver versions may break compatibility. | Medium | Medium | Pin to CrossOver 26.3. The patcher app and build scripts are version-specific. | ⚠️ Future-facing |
| R7 | **Rosetta 2 removal** — Apple may remove Rosetta 2 with ~macOS 28 (2027). CrossOver is moving toward native arm64, which would lose the `#ifdef __x86_64__` int3 dispatcher spoof. | Medium | High | Pin to an x86_64 CrossOver base while Rosetta 2 exists. A native arm64 port would need a `brk #0`-style ARM equivalent of the int3 spoof written from scratch. | ⚠️ Future-facing |

### Resolved Risks

| # | Risk | Resolution |
|---|---|---|
| R8 | **VMProtect/TenProtect `0F 1F` NOP fault** — Rosetta 2 raised illegal-instruction faults on multi-byte NOPs emitted by VMProtect, causing infinite SEH recursive fault loops and stack overflow. | ✅ **Fixed** by adding a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the multi-byte NOP length and advances `RIP` past it. |
| R9 | **Rosetta mis-classifies privileged `mov cr3`** — ACE's kernel driver reads `CR3` as an anti-VM probe. Under Rosetta 2, this generated an invalid-opcode fault instead of `#GP`, causing Wine to report `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. ACE aborted with "driver error 13". | ✅ **Fixed** by inspecting the faulting opcode with `is_privileged_instr()` in `segv_handler` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`. |
| R10 | **`ntdll.so` rpath → `cxcompatdb.so` load failure** — After a clean rebuild, the game failed with `80004005` (DirectX device creation failure) because `cxcompatdb.so` couldn't load due to a missing `@rpath/libgnutls.30.dylib` dependency. | ✅ **Fixed** by adding `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` via `install_name_tool`. |
| R11 | **ACE-CORE `0x65636157` ("Wace") bug check** — A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that bugchecked during `DriverEntry`. | ✅ **Fixed** by porting `dwproton/0004` (`09a9cb034e`) which sets bits 48-63 of the `DriverInit` return address so ACE's kernel-vs-user check passes, plus `macos/0007` which adds a stub `lsass.exe`. |
| R12 | **MDL/section-view NULL dereference** — ACE-CORE called `MmMapLockedPagesSpecifyCache` which returned NULL in stock CrossOver, causing an unhandled write fault. | ✅ **Fixed** by porting `upstream/0037,0039,0040,0042` (MDL implementations) + `dwproton/0007` (keep section views mapped while a locked MDL uses them). |
| R13 | **Token/directory kernel object creation failure** — `wineserver` refused to create kernel objects for process tokens. | ✅ **Fixed** by porting `upstream/0024` + `0002` (`get_kernel_obj_list` instead of `no_kernel_obj_list`) and shipping `wineserver`. |
| R14 | **Build toolchain availability** — `cx-llvm` (the prebuilt patched CrossOver clang bottle) was reported unavailable (GabLeRoux issue #51, May 2025). | ✅ **Resolved** by building a 64-bit-only Wine with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), sidestepping the need for `win32on64`/`cx-llvm` since Endfield is 64-bit only. |
| R15 | **CXPatcher insufficient for anti-cheat fixes** — CXPatcher does not replace the Wine binary or inject custom low-level components. | ✅ **Resolved** by building a custom Wine and surgically swapping only 3 core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into CrossOver. |

### Risk Matrix

```text
                    Impact
                Low     Medium      High
              ┌───────┬──────────┬──────────┐
  High        │  R2   │  R3,R4,R5 │   R7     │
              │       │           │          │
  Likelihood  ├───────┼──────────┼──────────┤
  Medium      │  R1   │    R6     │          │
              │       │           │          │
              ├───────┼──────────┼──────────┤
  Low         │       │           │          │
              └───────┴──────────┴──────────┘
```text

---

## Roadmap

### Completed Milestones

| # | Milestone | Date | Outcome | Reference |
|---|---|---|---|---|
| M0 | **Environment inventory** | 2026-07-14 | Established Apple M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta 2 Wine architecture. | [10](10-milestone-1-results.md) |
| M1 | **Capture the real failure signature** | 2026-07-14 | Identified the stage-1 protector fault: `EndfieldBase.dll` execute-fault at `0x6CD268` → collided unwind loop → stack overflow. Confirmed this is a user-space-fixable class, not a kernel wall. | [10](10-milestone-1-results.md) |
| M1b | **Launcher path capture** | 2026-07-14 | Confirmed the launcher itself runs fine; only the game child crashes in the identical protector loop. | [10](10-milestone-1-results.md) |
| M2 | **Free user-space spoofs** | 2026-07-14 | Applied `ProductName = Windows 11 Pro` spoof. Tested `HideWineExports`. | [07](07-rosetta-and-windows-spoofing.md) |
| M3 | **Linux baseline + patch bisect** | 2026-07-14 | Confirmed dw-proton makes Endfield launch on Linux. Identified the load-bearing patch set: int3 dispatcher spoof, ntoskrnl em-backports, NtDelayExecution QPC. | [02](02-dwproton-ace-patches.md) |
| M4 | **Toolchain + swap + sign pipeline proof** | 2026-07-14 | Built custom 64-bit-only Wine with stock toolchain. Established the module swap + re-seal pipeline. | [04](04-building-crossover-wine.md), [05](05-swapping-into-crossover.md) |
| M5 | **Graphics payload integration** | 2026-07-14 | Integrated GPTK4/D3DMetal 4.0b1 into the patched CrossOver copy. | [06](06-graphics-and-gptk.md) |
| M6 | **Port the minimal patch subset** | 2026-07-14 | Ported dw-proton patches (int3 spoof, em-backports, QPC timing) + novel Rosetta 2 fixes. Game reached login screen. | [13](13-working-solution.md) |
| M7 | **Graphics + timing tuning** | 2026-09-23 | Established DXMT + `-force-d3d11` as the optimal configuration. Achieved 120 FPS on M4 Pro max settings. | [performance.md](performance.md) |
| M8 | **ACE-CORE regression fix** | 2026-10-15 | Ported downstream fork's fix for the `0x65636157` ("Wace") bug check, MDL implementations, token/directory kernel objects, and `lsass.exe` stub. | [14](14-ace-core-regression.md) |
| M9 | **Mod injection research** | 2026-09-21 | Completed research on XXMI Launcher / EFMI mod loading. Documented the `[System] proxy_d3d11` chain-load solution. Implemented mod-chain support in patcher tooling. | [mod-injection/08](mod-injection/08-patcher-integration-plan.md) |

### Current Phase

**Phase: Maintenance & Hardening**

The core goal — making Arknights: Endfield launch and be playable on Apple Silicon macOS — is achieved. Current work focuses on:

1. **Cosmetic ACE-CORE "Tace" bug check** — Investigating whether the kernel-component watchdog can be satisfied. Currently negative on all attempted approaches. Game remains playable.
2. **Gryphline launcher crash** — The QtWebEngine renderer crash (`0xe0000008`) remains unresolved. Workaround (`launch-endfield.sh`) is documented and functional.
3. **Vulkan renderer experimental support** — Patched MoltenVK targets remaining issues. DX11 remains the recommended path.
4. **16 GB Mac optimization** — Documented settings and workarounds for memory-constrained machines.

### Future Plans

| Priority | Plan | Depends On |
|---|---|---|
| P1 | Upstream the two Rosetta 2 signal fixes to CodeWeavers (with Bug 45083 as reference) | CodeWeavers acceptance |
| P2 | Distributable CXPatcher-style overlay for CrossOver 26.3 | Build infrastructure |
| P3 | Testing on more chips/macOS versions | Community testing |
| P4 | `PsGetProcessExitStatus` em-backport stub to silence residual ACE-thread abort | Low priority |
| P5 | Native arm64 CrossOver port (if Rosetta 2 is removed) | Would need `brk #0` ARM equivalent of int3 spoof |
| P6 | Fix Gryphline launcher QtWebEngine crash | Chromium OOM investigation |

---

## Open Questions

### ACE / Anti-Cheat

| # | Question | Status |
|---|---|---|
| Q1 | What does the "Tace" (`0x65636154
