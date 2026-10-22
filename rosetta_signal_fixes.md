# Rosetta Signal Fixes — How It Works

> **Status:** ✅ Solved (2026-07-14). Both fixes are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect/kernel-anti-cheat title under Rosetta 2. Worth reporting upstream to CodeWeavers with [Bug 45083](https://github.com/wineHQ/bugs/issues/45083) as reference.

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

This page documents the **two novel Rosetta 2 signal-handling fixes** that cleared stage 1 of the blocker — the protector fault — and enabled ACE to load. Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler), alongside CrossOver's existing `handle_cet_nop` / `emulate_xgetbv` hacks.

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
```javascript

---

## Fix 1: Rosetta Faults on Multi-Byte NOPs (`0F 1F`)

### The Problem

VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Evidence:** Before the `0x6CD268` execute-fault, the first exception is an `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)` inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM). The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

### The Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In segv_handler() (TRAP_x86_PRIVINFLT case), add a case for 0x1F:
case 0x1F: {
    // Decode multi-byte NOP length:
    // 0F 1F /0 modrm + optional SIB + displacement
    unsigned char *instr = (unsigned char *)faulting_address;
    unsigned char modrm = instr[1];
    int len = 2; // at least 2 bytes (0F 1F)
    if ((modrm & 0xC0) == 0xC0) {
        len += 1; // no SIB, no displacement
    } else if ((modrm & 0xC0) == 0x40) {
        len += 1; // SIB byte present
        if ((modrm & 0x07) == 5) {
            len += 4; // disp32 present
        }
    } else if ((modrm & 0xC0) == 0x80) {
        len += 4; // disp32 present
    }
    RIP += len; // advance past the NOP
    return;
}
```text

### Why This Is Safe

A `0F 1F /0` NOP has **zero side effects**. Skipping it is semantically exact and safe — the instruction does nothing, so advancing `RIP` past it produces identical behavior to executing it.

### Result

- `c000001d` = 0 (no illegal instruction fault)
- `0x6CD268` = 0 (no unmapped execute target)
- Stack overflow = 0
- VMProtect executes smoothly without crashing
- **Stage 1 cleared — ACE fully loads** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` registering `\Device\ACE-BASE`)

### Prior Art

This is a known class of bug. WineHQ Bug 45083 reports a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." STATUS **NEW**, empty "Fixed by" field; analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*

---

## Fix 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler(), TRAP_x86_PRIVINFLT case:
if (is_privileged_instr(faulting_address)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION like Linux does
    // This matches the behavior of real x86 hardware where #GP occurs
    return EXCEPTION_PRIV_INSTRUCTION;
}
// Fall through to default handling
```python

### Why This Matters

This fix is **arch-specific**: it only applies to the x86_64-under-Rosetta build. A native arm64 CrossOver Wine would not include it because `#ifdef __x86_64__` guards the entire patch set. See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) for the architecture-portability analysis.

### Result

ACE's anti-VM check passes completely. The driver no longer aborts with "driver error 13."

---

## Integration with the Anti-Cheat Port

Both Rosetta fixes are part of the **stage 1** patch set (`patches/stage1-macos/`), applied to `dlls/ntdll/unix/signal_x86_64.c`:

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |

These fixes are applied **alongside** CrossOver's existing `handle_cet_nop` / `emulate_xgetbv` hacks in the same file. The `signal_x64.c` patch also contains an optional `CWC-ILLEGIAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

### Why These Two Fixes Were Necessary

The dw-proton int3 `KiUser*Dispatcher` spoof (`patches/stage2-dwproton/misc/0009+0010`) targets tpshell's dispatcher-hook detection. But without the Rosetta fixes, the game never reaches that stage — it crashes in `EndfieldBase.dll`'s VMProtect VM before ACE even loads. The two Rosetta fixes are the **prerequisite** for the dw-proton patches to be load-bearing.

See [12-stage1-protector-fault.md](12-stage1-protector-fault.md) for the full investigation record, including the AVX-512 hypothesis (disproved) and the experiment plan.

---

## Deployment

### Automated (Recommended)

The swap script handles both fixes automatically:

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (including the Rosetta fixes in `ntdll.so`), re-seals the bundle, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual

If you prefer to audit the swap manually:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86-64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Verification

After swapping, verify the fixes are active:

```bash

# Check that the patched ntdll.so contains the Rosetta fixes

strings "$CXR/lib/wine/x86_64-unix/ntdll.so" | grep -i "handle_cet_nop\|0x1F\|privileged"

# Launch the game and confirm login screen renders

./scripts/launch-endfield.sh
```javascript

---

## Architecture Details

### Where the Fixes Live

Both fixes are in `dlls/ntdll/unix/signal_x86_64.c`, specifically in the `segv_handler()` function within the `TRAP_x86_PRIVINFLT` case. This is Wine's signal handler for x86_64 Unix signals — the same handler that processes illegal instruction faults, general protection faults, and other CPU exceptions.

### Interaction with Existing CrossOver Hacks

CrossOver already has hacks in this file:

| Hack | Location | Purpose | Our Addition |
|---|---|---|---|
| `handle_cet_nop` | `signal_x86_64.c` | Skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on | Adds `case 0x1F` for multi-byte NOPs |
| `emulate_xgetbv` | `signal_x86_64.c` | Handles AVX-512 over-advertising | Unchanged (the AVX-512 hypothesis was disproved) |

Our fixes extend the existing hack infrastructure rather than replacing it.

### Why This File, Not Another

The signal handler is the single point where all x86_64 CPU exceptions are delivered to Wine. Any Rosetta fault that reaches this handler must be fixed here — there is no alternative interception point for illegal-instruction or privilege-violation faults.

---

## Open Questions

1. **Upstream reporting:** Both fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (with Bug 45083 as reference). PRs to improve the build/deploy scripts and testing on more chips/macOS versions are welcome ([CONTRIBUTING.md](../CONTRIBUTING.md)).

2. **Native arm64 port:** The fixes are `#ifdef __x86_64__`-guarded. A native arm64 CrossOver would lose them entirely — the int3 dispatcher spoof would also vanish. See [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) risk #2.

3. **Future ACE stages:** After stage 1 is cleared, later ACE stages may reveal additional Rosetta issues. See [14-ace-core-regression.md](14-ace-core-regression.md) for the Oct-2026 regression and subsequent investigation.

---

## Related Documentation

| Document | What it covers |
|---|---|
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Full investigation record: hypotheses, experiments, root cause, prior art |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock Cross
