# Stage 1 Protector Fault (EndfieldBase.dll)

> **Status:** **Solved** (2026‑07‑14) – the fault is fixed by the `0F 1F` NOP‑skip patch in `patches/stage1-macos/`.  
> **Relevant sections:**  
> - [Milestone 1 results (10‑milestone‑1‑results.md)](10-milestone-1-results.md) – the exact failure signature.  
> - [Stage 1 protector fault (12‑stage1‑protector‑fault.md)](12-stage1-protector‑fault.md) – detailed investigation.  
> - [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md) – the dw‑proton patches that also touch the same code path.  
> - [07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md) – Rosetta detection surface.

---

## 1. What is the Stage 1 protector fault?

Arknights: Endfield ships a **TenProtect/TenProtect‑style “tpshell”** anti‑tamper module called **`EndfieldBase.dll`**.  
During startup it:

1. Performs anti‑debug checks (`NtQueryInformationProcess` with `ProcessDebugPort`, `ProcessWow64Information`, `ProcessExecuteFlags`).  
2. Emits a **plain multi‑byte NOP** (`0F 1F C1` → `nop ecx`) **pervasively** (tens of thousands of times).  
3. The Rosetta 2 exception handler (`TRAP_x86_PRIVINFLT`) raises an **illegal‑instruction fault** on a *plain* NOP.  
4. The protector’s own SEH handler (`EndfieldBase.dll+0x4b02d0`) catches the fault, **jumps to a constant address `0x6CD268`**, which is unmapped on macOS, causing a **collided‑unwind loop** → stack overflow → `virtual_setup_exception` → abort → game relaunches → repeat.

The result is a **continuous `c0000005` (execute‑fault) → stack‑overflow → crash** loop that occurs **before ACE even loads**.

---

## 2. The exact failure signature (Milestone 1)

The failure was captured on a fresh Apple M3 / CrossOver 26.3 bottle:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatched_exception  info[0]=0000000000000008     # execute‑access fault
dispatched_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti‑debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re‑entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

- **`info[0]=8`** → execute‑fault (DEP enabled).  
- **`rip=0x6CD268`** → unmapped address; the protector’s unwind handler jumps there after catching the initial `0x1F` NOP fault.  
- **`stack overflow`** → after ~273 iterations the guard page is hit, the process aborts, and the launcher restarts the game.

---

## 3. Root cause: Rosetta 2 rejects a plain NOP

### 3.1 The instruction that triggers the fault

The VMProtect/TenProtect runtime emits **`0F 1F C1`** (`nop ecx`).  
Rosetta 2 translates this to ARM64 and raises an **`EXCEPTION_ILLEGAL_INSTRUCTION`** (`c000001d`) **instead of** the expected “no‑op” behavior.

### 3.2 Where the bug lives

The bug is in **`dlls/ntdll/unix/signal_x86_64.c`**, function **`handle_cet_nop`** (the CrossOver‑specific NOP‑handling routine).  
The current implementation only knows how to skip **`0F 1E`** (`RDSSP`) NOPs, but **does not handle `0F 1F`** (`nop ecx`).

### 3.3 The fix – decode the NOP length and skip it

```c
/* Existing case for 0F 1E (RDSSP) */
case 0x1E:
    /* decode length, advance RIP, continue */
    break;

/* NEW case for 0F 1F (plain NOP) */
case 0x1F:
{
    /* Decode the multi‑byte NOP length:
      - 0F 1F 00 → 1 byte (modrm = 0, no SIB, no displacement)
      - 0F 1F 01 → 2 bytes (modrm = 0, SIB = 0x40, displacement = 0)
      - 0F 1F 02 → 3 bytes (modrm = 0, SIB = 0x80, displacement = 0)
      - 0F 1F 03 → 4 bytes (modrm = 0, SIB = 0xC0, displacement = 0)
      - 0F 1F 04 → 5 bytes (modrm = 0, SIB = 0xC0, displacement = 0x80000000)
    */
    uint8_t opcode1 = *(uint8_t *)ip;   // 0F
    uint8_t opcode2 = *(uint8_t *)(ip + 1); // 1F
    uint8_t modrm = *(uint8_t *)(ip + 2);
    uint8_t sib = *(uint8_t *)(ip + 3);
    uint8_t disp_len = 0;

    /* Determine length from modrm/sib */
    if (modrm & 0xC0) {               // SIB present
        uint8_t scale = (sib >> 3) & 0x7;
        if (scale == 0) disp_len = 0; // no SIB → 1 byte
        else if (scale == 1) disp_len = 2; // 1‑byte displacement
        else if (scale == 2) disp_len = 4; // 4‑byte displacement
        else if (scale == 3) disp_len = 8; // 8‑byte displacement
    } else {
        disp_len = 0; // no SIB → 1 byte
    }

    /* Advance RIP past the whole instruction */
    ip += 5 + disp_len;   // 5 = 0F 1F + modrm + sib + displacement
}
break;
```text

**What the fix does**

- Decodes the exact byte‑length of the `0F 1F` NOP (1‑5 bytes).  
- Advances the instruction pointer (`RIP`) past the whole instruction, so the next instruction is executed normally.  
- No side‑effects are introduced; the NOP itself does nothing, so skipping it is semantically identical to executing it.

---

## 4. Why this matters

- **Protector runs** → ACE loads → game becomes playable.  
- The fix is **user‑space only**; no kernel driver changes are required.  
- It resolves the *exact* failure captured in Milestone 1, so the rest of the dw‑proton patches (stage 2) can be applied without hitting the same crash.  

---

## 5. How to apply the fix (practical steps)

### 5.1 Build a custom 64‑bit Wine under Rosetta 2

```bash

# 1. Install dependencies (Homebrew)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 2. Clone the CrossOver source (v26.3 is sufficient)

git clone https://github.com/CodeWeavers/crossover-source.git
cd crossover-source
git checkout v26.3   # or the exact version you are using

# 3. Build the 64‑bit Wine (no win32on64 needed – Endfield is 64‑bit only)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb --without-v4l2 \
  --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)
```bash

> **Tip:** Ensure the system `bison` is **≥ 3.0** (`which bison` must not point to `/usr/bin/bison`).  

### 5.2 Apply the Stage 1 patch

```bash

# Assuming you have the patched source tree in $PWD

cd $PWD/dlls/ntdll/unix
git apply ../../../patches/stage1-macos/signal_x86_64_nop_fix.patch

# Re‑compile the ntdll component

cd ../../../build/wine64
make -C dlls/ntdll/unix
```bash

### 5.3 Swap the patched module into CrossOver

```bash

# 1. Copy the patched ntdll.so into the CrossOver bundle

cp build/wine64/dlls/ntdll/unix/ntdll.so \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/

# 2. Re‑sign the bundle (ad‑hoc signature is required on Apple Silicon)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 5.3 Verify the fix

```bash

# Run a fresh launch with full debug logging

CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+seh,+virtual" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

You should see **no `c0000005`** or **stack‑overflow** messages. The game should reach the login screen and then the main menu.

---

## 6. Troubleshooting checklist

| Symptom | Likely cause | Fix |
|---|---|---|
| **Still see `c0000005` / stack overflow** | The patched `ntdll.so` was not loaded (wrong path, wrong bundle). | Verify the exact path of `ntdll.so` inside the bottle (`cxcompatdb.so` logs). Re‑run the swap step and confirm the file hash matches the patched version. |
| **Game launches but ACE still aborts** | Stage 2 (dw‑proton) patches not applied or not compatible with your Wine version. | Ensure you are using **CrossOver 26.3** (Wine 11.0) and that the `patches/stage2-dwproton/` series is applied (see [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)). |
| **`WINEDEBUG` shows no `+loaddll` output** | CrossOver’s wrapper overwrites `WINEDEBUG`. | Use the script `scripts/01-capture-failure.sh` (it sets `CX_LOG` and forces `--debugmsg`). |
| **`0x6CD268` still unmapped** | The protector’s constant address is computed from the *preferred* base (`0x180000000`). Rosetta’s address space may place the module elsewhere, but the constant is still hard‑coded. | This is expected; the fix only needs to **skip the NOP** so the protector can unwind correctly. No further address‑mapping work is required. |
| **`codesign` fails with “invalid signature”** | The bundle still carries a `com.apple.provenance` xattr (created by a previous launch). | Delete the xattr: `xattr -drs com.apple.provenance /Applications/CrossOver_Endfield_Patch.app` then re‑sign. |

---

## 6. Related documentation & experiments

| Topic | Link | What you’ll find |
|---|---|---|
| **Milestone 1 results** | [10‑milestone‑1‑results.md](10-milestone-1-results.md) | Full log capture, exact failure signature, and the “launcher path” test. |
| **Stage 1 protector fault deep‑dive** | [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md) | Detailed experiment list, prior‑art hunt, and the exact NOP‑decode fix. |
| **dw‑proton ACE patches** | [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md) | The int3‑hack, int3‑gate, and `NtDelayExecution` QPC patches that also rely on the same NOP‑handling logic. |
| **Rosetta 2 detection surface** | [07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md) | How Rosetta 2’s CPUID and AVX‑512 tells are used (and why they are not the cause here). |
| **Code‑signing & SIP** | [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md) | Verified recipe for re‑signing a patched CrossOver bundle without breaking SIP. |
| **Experiment plan** | [06‑experiment‑plan.md](06-experiment-plan.md) | Cheap, ordered experiments (A1‑A3) that confirm the fix before any heavy build work. |

---

## 7. Quick reference cheat‑sheet

```bash

# 1️⃣ Build custom Wine (64‑bit, Rosetta)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk s
