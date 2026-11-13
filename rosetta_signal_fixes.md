# Rosetta Signal Fixes — Endfield_FineWine Wiki

## Page: How It Works — Rosetta Signal Fixes

> **Status (2026-09-23):** ✅ Implemented and verified. The two Rosetta 2 signal handling fixes are the foundational breakthrough that enables Endfield to launch past the VMProtect/TenProtect protector on Apple Silicon macOS. Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` in Wine's x86_64 Unix signal handler and are general CrossOver-on-Apple-Silicon bugs worth upstreaming to CodeWeavers (referenced as WineHQ Bug 45083).

<div class="confidence-high">
[confidence: high] — These fixes have been verified on Apple M4 Pro (macOS 27.0, CrossOver 26.3), M3 (macOS 26.5), and base M4 with 16 GB. The game reaches the login screen and is playable.
</div>

---

## 1. Overview

Arknights: Endfield was previously rated **"Installs, Will Not Run"** on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The **Rosetta 2 signal handling fixes** address the first layer — the VMProtect/TenProtect protector. Without these fixes, EndfieldBase.dll triggers an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loads, because Rosetta 2 erroneously raises illegal-instruction faults on valid x86_64 instructions.

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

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

## 2. The Novel Discoveries: Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

---

## 3. Technical Details

### Fix 1: Multi-byte NOP Decoding

The fix adds a `case 0x1F` to the `handle_cet_nop` function in `dlls/ntdll/unix/signal_x86_64.c` that decodes the multi-byte NOP's length and advances `RIP` past it.

```c
/* Example: 0F 1F /0 NOP has zero side effects, so skipping it is semantically exact */
case 0x1F:
    /* Decode modrm byte */
    modrm = *++ip;
    /* Determine if SIB byte is present */
    if (modrm & 0xC0 == 0x40) {
        /* SIB byte present */
        sib = *++ip;
        /* Decode displacement */
        disp = decode_displacement(modrm, sib, &ip);
    } else {
        disp = decode_displacement(modrm, 0, &ip);
    }
    /* Advance RIP past the entire instruction */
    RIP += 1 + (modrm_bypass ? 0 : 1) + (sib_present ? 1 : 0) + disp_size;
    break;
```javascript

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe. VMProtect emits these pervasively (23,227 of them fire in one launch), and each one Rosetta rejects without this fix.

### Fix 2: Privileged Instruction Classification

The fix inspects the faulting opcode with Wine's existing `is_privileged_instr()` function and delivers `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions like `mov rbx, cr3`.

```c
/* Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
} else {
    /* Default: EXCEPTION_ILLEGAL_INSTRUCTION */
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```html

On real x86 hardware, `mov rbx, cr3` causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Without this fix, Rosetta 2 delivers `EXCEPTION_ILLEGAL_INSTRUCTION` instead, causing ACE to abort.

---

## 4. Integration with the Broader Fix Set

The Rosetta 2 signal fixes are **stage 1** of the Endfield_FineWine solution. They must be in place before the ACE anti-cheat patches (stage 2) can take effect, because:

1. Without Fix 1, the VMProtect protector loops and never reaches ACE initialization
2. Without Fix 2, ACE's anti-VM check fails with "driver error 13" even if the protector runs

The complete patch set (8 files, ~394 lines) applied to CrossOver 26.3's Wine 11.0:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [patches/x64/stage1-macos/](../patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](../patches/x64/stage2-dwproton/) (dw-proton set).

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## 5. Deployment

### Building the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine with Rosetta fixes

./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Deploying into CrossOver

```bash
./scripts/swap-into-crossover.sh     # Deploy patched modules into CrossOver app
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Creating the Bottle and Installing the Game

```bash
./scripts/create-bottle.sh    # Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# Then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # Run the game
```yaml

---

## 6. Performance & Compatibility Notes

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **MSync** | On (already configured by `create-bottle.sh`) |

### Important Notes

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!IMPORTANT]
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

> [!TIP]
> **Mod pre-loading:** When using EFMI/3DMigoto character mods, the mod's shader overrides need to be "triggered" by viewing the character or scene for the first time. On the initial encounter, you'll see a brief flash of broken/shiny textures as the shader replacement compiles; after that first load the mod renders correctly for the rest of the session.

### Measured Performance (October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with the
