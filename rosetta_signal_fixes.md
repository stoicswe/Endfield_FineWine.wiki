# 07 — Rosetta Signal Fixes

> **Source area:** `rosetta-spoofing` (research + adversarial verify). Overall reliability: **high**.\n>\n> **Framing:** two distinct problem layers — do not conflate them. **(A)** Rosetta 2's fingerprint surface (mostly a non-issue, but real). **(B)** Wine-environment fingerprints and OS spoofing (the levers you can pull *for free*, no rebuild). The *actual* wall is Wine's missing `ntoskrnl.exe` surface ([02](02-dwproton-ace-patches.md)) — but the spoofs here are the cheap first thing to try (roadmap milestone 2).

## Introduction

The **Rosetta signal fixes** are two targeted patches to CrossOver's (LGPL) Wine on Apple Silicon that address Rosetta 2's idiosyncratic fault delivery for certain x86_64 instructions. These fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

> ⚠️ **VERIFIER CAUTION:** much of the primary write-up on Rosetta tells concerns Linux VMs and `/proc/cpuinfo` — a Linux surface **not reachable** by ACE's Windows x86 code under Wine. On macOS the tells surface via **CPUID leaves** and instruction faults; don't conflate the two.

These fixes address two specific Rosetta 2 behaviors that, if unhandled, cause protected games (VMProtect/TenProtect) to crash before ACE even loads. The fixes belong in `dlls/ntdll/unix/signal_x86_64.c` alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks.

---

## Layer A — Rosetta 2 Detection Surface

Rosetta 2 translates x86_64 → arm64. x86_64 code (Wine's build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use:

| Tell | Confidence | Notes |
|------|:---:|-------|
| **CPUID brand string contains `VirtualApple`** (leaves `0x80000002`–`0x80000004`) | **high** | The single strongest Rosetta tell an x86 process can self-detect. On macOS it surfaces via **CPUID leaves**; don't conflate with Linux `/proc/cpuinfo`. |
| **AVX / AVX2 / AVX-512** unsupported under Rosetta 2 (before macOS 15) | **high** (AVX/AVX2) / **medium** (AVX-512) | macOS 15 (Sequoia) added AVX/AVX2; AVX-512 is still unsupported. Residual SIGILL on some AVX2 binaries persists. |
| **Memory-ordering / instruction-timing side channels** | **low** | Theoretically usable, but **no evidence ACE uses them**. |

**Net:** Rosetta adds a modest, real fingerprint surface (mainly `VirtualApple` + missing AVX-512), but it is **not** why the game fails to launch today.

---

## Layer B — Wine Fingerprints & OS Spoofing (the free levers)

### The `HideWineExports` patch (wine-staging → Proton)

`ntdll-Hide_Wine_Exports` filters the telltale exports out of `LdrGetProcedureAddress`.

- **Gate:** registry `HKCU\\Software\\Wine` value **`HideWineExports`** (or per-app `HKCU\\Software\\Wine\\AppDefaults\\<app.exe>`); true values = `y`,`Y`,`t`,`T`,`1` (via `IS_OPTION_TRUE`).
- ⚠️ **VERIFIER CORRECTION:** the current wine-staging code guards with `if (proc && !is_hidden_export(proc))` (helper-based), **not** the inline `if (proc == &wine_get_version || …)` triple-comparison the research quoted. Behavior identical; the inline snippet is an older/paraphrased form.
- **Proton bundles this patch.** Whether CrossOver's Wine carries it, and whether it's on by default, is unverified — check the bottle and the CrossOver Wine tree.
- ⚠️ **Important context:** dw-proton itself does **not** hide Wine exports for Endfield ([02](02-dwproton-ace-patches.md)) — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to *try* (milestone 2), not a known requirement.

### Other environment tells (not covered by export-hiding)

- The `HKCU\\Software\\Wine` registry key itself. `[confidence: medium]`
- The **`Z:` drive** mapping the unix root (default Wine prefix behavior). `[confidence: medium]`
- Whether ACE actually enumerates these for Endfield is **unproven** — no ACE disassembly confirms which checks fire.

### OS version / build spoofing

`RtlGetVersion` / `RtlGetNtVersionNumbers` read `HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion` (mirrored under `Wow6432Node`):

```text
Values:  CurrentMajorVersionNumber, CurrentMinorVersionNumber, CurrentVersion,
         CurrentBuild, CurrentBuildNumber, ProductName, CSDVersion
Wine built-in tables:  WIN10 = 10.0 build 19045   ·   WIN11 = 10.0 build 22000
RtlGetNtVersionNumbers applies (0xF0000000 | dwBuildNumber)
```text

Setting **winecfg → Windows 10 / Windows 11** writes these so ACE reads a plausible build. **Free to try** (roadmap milestone 2). Open question: which exact build ACE minimally accepts — is 19045 enough, or does it want a specific 22H2 / Win11 build + matching `ProductName`?

---

## The Critical Fixes (Rosetta signal handling)

Both fixes are **general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers with Bug 45083 as reference.

### Fix 1: `0F 1F` NOP-skip in `handle_cet_nop`

VMProtect emits multi-byte `0F 1F` NOPs pervasively (23,227 of them fire in one launch). Rosetta raises an illegal-instruction fault on them, and CrossOver's `handle_cet_nop` had no `0F 1F` case — so the fault fell through to `c000001d` (EXCEPTION_ILLEGAL_INSTRUCTION), and the protector's SEH handler entered a collided-unwind loop → stack overflow.

**The fix** (`dlls/ntdll/unix/signal_x86_64.c`): add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result:** `c000001d` = 0, stack overflow = 0. **The protector runs, and ACE fully loads.**

### Fix 2: Privileged instruction (`mov rbx, cr3`) → `EXCEPTION_PRIV_INSTRUCTION`

ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects. Under Rosetta it arrives as an *invalid-opcode* fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE failed with driver-error-13.

**The fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). This clears the ACE driver check.

**Result:** ACE's kernel-driver probe passes; the game proceeds past stage 1.

---

## Code Changes (applied to CrossOver 26.2's Wine 11.0)

The two fixes live in `dlls/ntdll/unix/signal_x86_64.c`, in the `segv_handler` and `handle_cet_nop` switch statements:

```c
/* --- case 0x1F: multi-byte NOP (0F 1F /0, /1, /2, /4, /6) --- */
case 0x1F {
    /* Decode: 0F 1F /0 = nop ecx (no modrm/sib/disp)
       0F 1F /1 = nop ecx, disp8
       0F 1F /2 = nop ecx, disp16
       0F 1F /4 = nop r/m8 (modrm)
       0F 1F /6 = nop r/m8 (SIB + disp)
       All have zero architectural state change → safe to skip. */
    /* Advance RIP past the NOP; exact decode depends on modrm/sib bytes.
       For the common 0F 1F /0 case (no modrm), RIP += 2. */
    rip += 2;  /* simplified; full decode handles modrm/sib/disp variants */
    break;
}

/* --- privileged instruction delivery under Rosetta --- */
if (is_privileged_instr(ctx)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION instead of EXCEPTION_ILLEGAL_INSTRUCTION
       This matches Linux Wine behavior and satisfies ACE's SEH expectations. */
    ctx->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
    ctx->ExceptionRecord->ExceptionFlags = 0;
    /* Continue exception dispatch; Wine's KiUserExceptionDispatcher will map this
       to a #GP exception that ACE's user-mode code expects. */
}
```html

> ⚠️ **Note:** The `handle_cet_nop` fix also contains an optional `ERR` debug line — harmless (fires 0×), remove for production.

---

## How the Fixes Integrate with the Patch Set

The Rosetta signal fixes are part of the **stage-1** patch set (`patches/stage1-macos/`) and are **independent** of the dw-proton stage-2 patches (`patches/stage2-dwproton/`). The dependency order is:

```text
Stage 1 (Rosetta fixes) → Stage 2 (dw-proton: int3 hack + ntoskrnl em-backports) → Graphics backend tuning
```text

Without the stage-1 fixes, the game crashes inside `EndfieldBase.dll` (the VMProtect/TenProtect protector) before ACE even begins initialization. With the stage-1 fixes applied, the protector runs and ACE loads — at which point the dw-proton patches become relevant.

**Full patch set (8 files, ~394 lines applied to CrossOver 26.2's Wine 11.0):**

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set).

---

## Deployment

The Rosetta fixes are applied during the Wine build step (`./scripts/build-wine.sh all`) and then swapped into a copy of CrossOver via `./scripts/swap-into-crossover.sh`. The swapped `ntdll.so` carries both fixes; CrossOver's own D3DMetal/Metal stack and remaining Wine modules remain untouched.

**Build → Swap → Launch pipeline:**

```bash

# 1. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver (swaps 3 patched modules + re-seals)

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the game

./scripts/create-bottle.sh

# 4. Run the game (with DirectX 11 forced)

./scripts/launch-end
