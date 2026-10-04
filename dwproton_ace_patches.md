# dw-proton ACE Patches

> **What this covers:** The dw-proton (Dawn Winery) patches that make Arknights: Endfield's ACE anti-cheat run under Wine/CrossOver. This is the "stage 2" patch set ported from Linux to our macOS CrossOver build.
>
> **Prerequisites:** Understanding of the [overall architecture](technical.md) and the [Rosetta 2 fixes](12-stage1-protector-fault.md) that must land first.

## Overview

On Linux, dw-proton solved Endfield's ACE anti-cheat with four patch families. We ported the load-bearing ones to CrossOver's Wine 11.0. The patches address three distinct failure modes:

1. **Kernel API surface** — ACE calls `ntoskrnl.exe` functions Wine doesn't implement
2. **Dispatcher probing** — tpshell (VMProtect/TenProtect) hooks `KiUser*Dispatcher` to detect Wine
3. **Timing sensitivity** — ACE's relative waits must use high-resolution QPC counters

**Important:** These patches only matter *after* the stage-1 protector fault is fixed (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)). On stock CrossOver, the game never reaches ACE — it crashes inside `EndfieldBase.dll` first.

## Patch Inventory

All patches are applied to CrossOver 26.3's Wine 11.0 source tree (`build/wine-src`).

### 1. `ntoskrnl.exe` Em-Backports (17 functions)

**Source:** `patches/stage2-dwproton/ntoskrnl/`  
**Files:** `ntoskrnl.c`, `ntoskrnl.exe.spec`, `_private.h`, `sync.c`  
**Author:** Etaash Mathamsetty

These implement or stub the kernel functions ACE's driver (`ACE-BASE.sys`) expects. Without them, ACE aborts with "unimplemented function ntoskrnl.exe.*".

| # | Function | Status | Purpose |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex |
| 0003 | `PsGetProcessSessionId` | implement | Session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process timing |
| 0005 | `PsGetThreadProcess` | implement | Thread tracking |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Memory mapping |
| 0010 | `PsGetProcessImageFileName` | implement | Process name |
| 0011 | `SeLocateProcessImageName` | implement | Process path |
| 0012 | `PsReferencePrimaryToken` | implement | Token access |
| 0013 | `PsGetContextThread` | implement | Thread context |
| 0014 | `create_process_object` fix | fix | Process creation |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Process path |
| 0016 | `KeCapturePersistentThreadState` | stub | Thread state |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Physical memory |
| 0018 | `PsGetProcessPeb` | implement | PEB access |

**Key detail:** `create_process_object` (0014) is the only process-creation patch and the most likely to conflict with CrossOver's tree.

### 2. `KiUser*Dispatcher` Int3 Spoof

**Source:** `patches/stage2-dwproton/misc/`  
**Files:** `dlls/kernel32/module.c`  
**Author:** Ziia Shi (`mkrsym1@gmail.com`)

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

**Mechanism:** tpshell resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks and probe the environment. The patch returns a naked `int3` (`0xCC`) stub instead of the real address. ACE catches the breakpoint in its SEH handler and continues — the probe is defeated.

**Guard conditions:**
- `#ifdef __x86_64__` — only compiles in x86_64 builds (our Rosetta 2 build satisfies this)
- Process name matches `Endfield.exe` or `EM-Win64-Shipping.exe`
- Or force-enabled via `PROTON_ENABLE_INT3_HACK=1`

⚠️ **Correction vs. older drafts:** The `/* workaround for tpshell */` comment was removed in the current `11.0-7` tree when the gate patch was added. Don't grep for it in live sources.

### 3. `NtDelayExecution` via QPC Timing

**Source:** `patches/stage2-dwproton/ntdll/`  
**Files:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

**Why:** ACE performs timing checks sensitive to sleep granularity. The QPC busy-wait avoids anti-cheat timeouts that would trigger on standard Wine sleeps.

⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge. Monitor for ACE stalls.

### 4. Wintrust Bypass (Removed — Historical Only)

The historical patch `0003-dna/0018` hid `winex11.drv`/`winewayland.drv` from ACE's signature check. It was **removed** in `11.0-7` and is **macOS-irrelevant** anyway (CrossOver uses `winemac.drv`, not `winex11.drv`).

## How They Fit Together

```mermaid
flowchart TD
    Game["Endfield.exe"] --> Protector["EndfieldBase.dll tpshell"]
    Protector -->|0F 1F NOPs| RosettaFix["Rosetta Fix 1: Skip NOP faults"]
    RosettaFix --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|Dispatcher hook| Int3Spoof["KiUser*Dispatcher int3 stub"]
    ACE -->|Kernel calls| Ntoskrnl["ntoskrnl.exe 17 backports"]
    ACE -->|Timing| QPC["NtDelayExecution QPC"]
```html

1. **Stage 1** (Rosetta fixes): The protector runs without crashing
2. **Stage 2** (dw-proton): ACE loads and passes its checks
3. **Stage 3** (Graphics): D3DMetal renders the login screen

## Integration in This Project

### Build Process

The patches are applied automatically by `scripts/build-wine.sh`:

```bash
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches (stage1 + stage2)
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### Module Swap

Only three Wine modules carry the patches into CrossOver:

| Module | Patched Content |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + NtDelayExecution QPC |
| `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backports |

See [05-swapping-into-crossover.md](05-swapping-into-crossover.md) for the deployment details.

## Verification

After applying the patches and launching the game:

1. **ACE passes:** No "driver error 13" in the log
2. **ntoskrnl loads:** `WINEDEBUG=+ntoskrnl` shows the em-backports being called
3. **Dispatcher spoof works:** `WINEDEBUG=+relay` shows `KiUserApcDispatcher`/`KiUserCallbackDispatcher` returning the int3 stub

If ACE still aborts:
- Check that you're running the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver
- Verify the swap paths: `otool -L` on `ntdll.so` should show the `@loader_path/../../../lib64` rpath
- Capture a debug log: `DEBUG=1 ./scripts/launch-endfield.sh`

## Upstream Context

- **dw-proton** (Dawn Winery): The Linux Proton fork that originally developed these patches
- **WineHQ Bug 45083**: Prior art for the VMProtect exception-recursion problem on macOS
- **`Etaash-mathamsetty/wine-ntoskrnl`**: Companion project with additional kernel stubs

## Related Documentation

- **[Technical Architecture](technical.md)** — How the patches fit into the overall solution
- **[Installation](installation.md)** — Building and deploying the patched Wine
- **[Troubleshooting](troubleshooting.md)** — "ACE driver error 13" and other anti-cheat failures
- **[01 — ACE Anti-Cheat Analysis](01-ace-anticheat-and-endfield.md)** — ACE internals and Endfield specifics
- **[02 — dw-proton Patch Inventory](02-dwproton-ace-patches.md)** — Detailed patch-level analysis (upstream focus)
- **[13 — Working Solution](13-working-solution.md)** — The complete working patch set

## License

The dw-proton patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. They are licensed under **LGPL-2.1-or-later** (Wine's license). See [patches/README.md](../patches/README.md) for the full licensing breakdown.
