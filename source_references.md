# Source References

This page provides a comprehensive, categorized index of all source code references, patch origins, technical documentation, and research materials used throughout the Endfield_FineWine project. Each entry includes the upstream location, the specific commit or file referenced, and how it relates to the project.

---

## Table of Contents

- [Wine Source Code & Patches](#wine-source-code--patches)
- [CrossOver-Specific Sources](#crossover-specific-sources)
- [dw-proton / Dawn Winery Patches](#dw-proton--dawn-winery-patches)
- [Graphics Translation Layers](#graphics-translation-layers)
- [Anti-Cheat Research](#anti-cheat-research)
- [Rosetta 2 & macOS Internals](#rosetta-2--macos-internals)
- [Build Tooling & Infrastructure](#build-tooling--infrastructure)
- [Mod Injection Research](#mod-injection-research)
- [Performance & Benchmarking](#performance--benchmarking)
- [Accessing Blocked Sources](#accessing-blocked-sources)

---

## Wine Source Code & Patches

### Upstream Wine Repository

| Component | Location | Purpose |
|-----------|----------|---------|
| **Wine Main Repository** | <https://gitlab.winehq.org/wine/wine> | Primary upstream source; all Wine patches are diffs against this |
| **Wine GitHub Mirror** | <https://github.com/wine-mirror/wine> | Read-only mirror; used for fetching commit patches via `.patch` URLs |
| **Wine 11.0 Release** | <https://gitlab.winehq.org/wine/wine/-/releases/wine-11.0> | Base version for CrossOver 26.3 / FineWine patches |
| **Wine 11.21 Release** | <https://gitlab.winehq.org/wine/wine/-/releases/wine-11.21> | Base version for CrossOver ARM preview 20261111 |

### Key Wine Source Files Modified

| File | Upstream Path | FineWine Patch | Description |
|------|---------------|----------------|-------------|
| `signal_x86_64.c` | `dlls/ntdll/unix/signal_x86_64.c` | `stage1-macos/0001` | Rosetta 2 NOP-skip (`0F 1F`) + privileged instruction fix (`mov cr3`) |
| `module.c` | `dlls/kernel32/module.c` | `stage2-dwproton/misc/0002` | `KiUser*Dispatcher` int3 spoof for tpshell/ACE |
| `sync.c` | `dlls/ntdll/unix/sync.c` | `stage2-dwproton/misc/0004` | `NtDelayExecution` QPC busy-wait replacement |
| `ntoskrnl.c` | `dlls/ntoskrnl.exe/ntoskrnl.c` | `stage2-dwproton/em-backports/*` | 17 kernel function implementations/stubs |
| `ntoskrnl.exe.spec` | `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | `stage2-dwproton/em-backports/*` | Export table additions for ACE-CORE imports |
| `loader.c` | `dlls/ntdll/loader.c` | — | DLL load order logic (referenced in mod-injection research) |
| `loadorder.c` | `dlls/ntdll/unix/loadorder.c` | — | Wine 11.6 `prefer_native_heuristics` (upstream fix) |
| `wintrust_main.c` | `dlls/wintrust/wintrust_main.c` | — | Historical wintrust bypass (removed from dw-proton) |
| `version.c` | `dlls/ntdll/version.c` | — | `RtlGetVersion` / OS version spoofing |
| `virtual.c` | `dlls/ntdll/unix/virtual.c` | — | `virtual_setup_exception` stack overflow handler |

### Wine Staging Patches Referenced

| Patch | Repository | Purpose |
|-------|------------|---------|
| `ntdll-Hide_Wine_Exports` | <https://github.com/wine-staging/wine-staging/tree/master/patches/ntdll-Hide_Wine_Exports> | Hide `wine_get_version` et al. from `LdrGetProcedureAddress` |
| `ntoskrnl-Stubs` | <https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs> | Stub implementations for missing ntoskrnl exports |

---

## CrossOver-Specific Sources

### CodeWeavers CrossOver

| Resource | Location | Notes |
|----------|----------|-------|
| **CrossOver Source Tarballs** | <https://media.codeweavers.com/pub/crossover/source/> | Directory listing returns 403 to automated fetches; use browser |
| **CrossOver 26.3.0 Source** | `crossover-sources-26.3.0.tar.gz` | ~142 MB; contains `sources/wine` (Wine 11.0), no `clang`/`llvm` |
| **CrossOver Source Page** | <https://www.codeweavers.com/crossover/source> | Human-accessible download page |
| **CrossOver 27 Blog Post** | <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27> | Announces ARM64 transition, win32on64 retirement, Intel drop |
| **CrossOver ARM64 Preview** | <https://www.codeweavers.com/blog/mjohnson/2026/7/31/crossover-preview-the-right-to-bear-arm64-on-mac> | Preview 20261111 = Wine 11.21 base |

### Community CrossOver Wine Forks

| Fork | Location | Branch | Purpose |
|------|----------|--------|---------|
| **Gcenx/winecx** | <https://github.com/Gcenx/winecx> | `crossover-wine` | Active community build fork; used for CrossOver Wine source reference |
| **Gcenx/wine-on-mac** | <https://github.com/Gcenx/wine-on-mac> | — | Build scripts, macOS-specific Wine patches |
| **tbodt/crossover-wine** | <https://github.com/tbodt/crossover-wine> | — | Git mirror of CrossOver Wine source |
| **Gcenx/CrossOver-fixes** | <https://github.com/Gcenx/CrossOver-fixes> | — | Binary swap examples (e.g., `wine64-preloader` Sonoma fix) |

### CXPatcher / Procyon

| Tool | Location | Purpose |
|------|----------|---------|
| **CXPatcher** | <https://github.com/italomandara/CXPatcher> | Drag-and-drop CrossOver graphics payload upgrader (DXVK, D3DMetal, MoltenVK) |
| **CXPatcher Discussion #239** | <https://github.com/italomandara/CXPatcher/discussions/239> | Confirms no supported path for low-level component injection (ntsync) |
| **Procyon** | <https://github.com/italomandara/Procyon> | CXPatcher successor; GPTK4 support moved here |

---

## dw-proton / Dawn Winery Patches

> **Critical Note:** dw-proton deleted its `patches/wine/` folder between releases `11.0-1` and `11.0-2`. All Wine patches now live as commits in a **submodule Wine fork**. Do not look for `patches/wine/` — diff the fork instead.

### Repositories

| Repository | Location | Access Notes |
|------------|----------|--------------|
| **dw-proton Main** | <https://dawn.wine/dawn-winery/dwproton> | Gitea instance; behind Anubis proof-of-work wall |
| **dw-proton GitHub Mirror** | <https://github.com/dawn-winery/dwproton-mirror> | Accessible mirror |
| **wine-dwproton (Wine Fork)** | <https://dawn.wine/dawn-winery/wine-dwproton> | **Primary patch source**; branch `base` |
| **wine-dwproton Proxy Mirror** | <https://github.com/NelloKudo/wine-dwproton> | Accessible mirror of the Wine fork |
| **Historical patches/wine/** | <https://github.com/TomerGamerTV/dwproton> | Snapshot from `10.0-26` era (last with file-based layout) |

### Key dw-proton Commits

| Commit | Author | Date | Description |
|--------|--------|------|-------------|
| `b816be489049a10453b470c6a12dcf552ea41773` | NelloKudo | 2026-01-26 | "add more timing compatibility patches, re-organize folders" — the 4-patch fix set |
| `09a9cb034e50048e3ebeef6faf92ada4fe6c21ef` | mkrsym1 | 2026-09-17 | `DriverInit` return-address kernel bits (fixes `0x65636157`) |
| `593daa15ba` | — | — | `MmCopyMemory` stub |
| `4acd1acf8a` | — | — | `DriverExtension->ServiceKeyName` fix |
| `84407729bf` | — | — | Keep section views mapped while locked MDL uses them |
| `dac7007ad0` | — | — | `PsGetContextThread` thunk |

### dw-proton Patch Families (Verbatim from 11.0-7)

#### em-backports (ntoskrnl.exe implementations)
All by **Etaash Mathamsetty**, portable C, no arch guards:

| # | Function | Type |
|---|----------|------|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

#### misc-dw (HACKs)

| # | Patch | Author | Arch Guard |
|---|-------|--------|------------|
| 0001 | `mmdevapi` allow winealsa under env | dw | portable |
| 0002 | **int3-stub spoof** `KiUserApcDispatcher`/`KiUserCallbackDispatcher` | Ziia Shi | ⚠️ `#ifdef __x86_64__` |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | ⚠️ `#ifdef __x86_64__` |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | portable |
| 0010 | HACK `kernelbase` delay return for `VersionService.exe` | dw | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | portable (X11-only) |

#### ace-core (ACE-CORE regression fixes, ported from mary-ext)

| # | Ported As | Downstream ID | Purpose |
|---|-----------|---------------|---------|
| 1 | `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | `DriverInit` return-address kernel bits (fixes `0x65636157`) |
| 2 | `ace-core/0007` | `macos/0007` | `lsass.exe` stub + start from `wineboot` |
| 3 | `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` bare name |
| 3 | `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export + `MM_COPY_ADDRESS` |
| 5 | `ace-core/0002` | `upstream/0006` | Driver security cookie after relocation |
| 5 | `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` |
| 4 | `ace-core/0010` | `dwproton/0007` (`84407729bf`) | Keep section views mapped (MDL fix) |
| 4 | `ace-core/0014` | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` thunk |
| — | `ace-core/0008` | `upstream/0024` + `0002` | Token + Directory kernel objects (wineserver) |
| — | `ace-core/0017` | — | Process/thread notify routines (experimental) |
| — | `ace-core/0015` | — | Real `ObRegisterCallbacks` dispatch |
| — | `ace-core/0016` | — | `IoThreadToProcess` |
| — | `ace-core/0018` | — | Cross-process Ob callbacks (wineserver `IRP_CALL_OB`) |
| — | `ace-core/0019` | — | Cross-process load-image notify (wineserver `IRP_CALL_IMG`) |

### Related Projects

| Project | Location | Relevance |
|---------|----------|-----------|
| **Etaash-mathamsetty/wine-ntoskrnl** | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> | Superset of ntoskrnl implementations (sync barriers, `KeIpiGenericCall`, instruction emulation) |
| **Valve Proton #9331** | <https://github.com/ValveSoftware/Proton/issues/9331> | ACE `KeTryToAcquireGuardedMutex` family; cherry-picks "not enough" |
| **Wine MR 2044** |