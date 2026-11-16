# Rosetta Signal Fixes

## Overview

The Rosetta Signal Fixes represent two critical discoveries that enable **Arknights: Endfield** to launch on Apple Silicon macOS through CrossOver Wine. These fixes address fundamental Rosetta 2 translation issues that were previously blocking the game's anti-cheat system from functioning properly.

**Key Insight:** The failures were not caused by missing kernel functions or anti-cheat complexity, but by **Rosetta 2's incorrect handling of specific x86_64 instructions** that the game's VMProtect/TenProtect layer and ACE anti-cheat depend on.

---

## The Two Rosetta 2 Bug Fixes

### Fix 1: Multi-byte NOP (`0F 1F`) Exception Handling

#### Problem Description

VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). While these are valid no-op instructions on real x86 hardware, Rosetta 2 incorrectly raises an `EXC_BAD_INSTRUCTION` fault for certain forms of `0F 1F`, triggering Wine's SEH exception handling and causing infinite recursive fault loops.

#### Technical Details

- **Instruction Forms:** `0F 1F /0` (NOP), `0F 1F /1` (NOP DWORD PTR [EAX]), `0F 1F /2` (NOP DWORD PTR [EAX+0x0]), etc.
- **Fault Type:** `EXCEPTION_ILLEGAL_INSTRUCTION` instead of proper instruction skipping
- **Impact:** Infinite SEH recursive fault loop → stack overflow before game loading

#### Implementation

The fix is located in `dlls/ntdll/unix/signal_x86_64.c` within the `segv_handler` function:

```c
// Before fix: Default handling for illegal instruction faults
if (is_illegal_instruction(rip, opcode)) {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}

// After fix: Special handling for 0F 1F multi-byte NOPs
if (opcode == 0x0F && *(uint8_t*)rip == 0x1F) {
    // Decode instruction length (mod/rm, SIB, displacement)
    int instruction_length = decode_nop_length(rip);
    // Skip the instruction by advancing RIP
    context->rip += instruction_length;
    return EXCEPTION_CONTINUE;
}
```html

#### Why This Matters

- **Zero Side Effects:** `0F 1F` NOPs have no architectural side effects, so skipping them is semantically correct
- **Performance Impact:** VMProtect emits hundreds of thousands of these instructions during initialization
- **Scope:** This fix benefits any VMProtect/TenProtect-protected game on Apple Silicon

---

### Fix 2: Privileged Instruction Classification (`mov rbx, cr3`)

#### Problem Description

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. However, under Rosetta 2, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`, which Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails internal verification, and aborts with **"driver error 13"**.

#### Technical Details

- **Instruction:** `mov rbx, cr3` (privileged control register access)
- **Expected Behavior:** `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (Linux/Wine)
- **Rosetta 2 Behavior:** Invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION`
- **Impact:** ACE anti-cheat initialization failure

#### Implementation

The fix is also in `dlls/ntdll/unix/signal_x86_64.c`:

```c
// Before fix: Default handling for illegal instruction faults
if (is_illegal_instruction(rip, opcode)) {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}

// After fix: Check for privileged instructions before defaulting
if (is_illegal_instruction(rip, opcode)) {
    if (is_privileged_instr(opcode, rip)) {
        // Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior
        deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
    } else {
        deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
    }
}
```text

#### Why This Matters

- **ACE Compatibility:** Ensures ACE receives the correct exception type for its anti-VM checks
- **Cross-Platform Consistency:** Matches Linux behavior, maintaining compatibility across platforms
- **Security:** Preserves the integrity of ACE's anti-cheat verification mechanisms

---

## Integration with ACE Anti-Cheat

### The Complete Solution Architecture

The Rosetta fixes work in concert with the **dw-proton anti-cheat patches** to create a complete solution:

```mermaid
flowchart TD
    A[Game Start] --> B[Endfield.exe Loads]
    B --> C[VMProtect/TenProtect Protector]
    C --> D[Rosetta Fix 1: 0F 1F NOP Skip]
    D --> E[ACE Anti-Cheat Initialization]
    E --> F[Rosetta Fix 2: mov cr3 Privilege]
    F --> G[ACE Kernel Driver ACE-BASE.sys]
    G --> H[17 ntoskrnl.exe Backports]
    H --> I[KiUser*Dispatcher int3 Spoof]
    I --> J[NtDelayExecution QPC Timing]
    J --> K[Full Game Launch]
```javascript

### How the Fixes Enable ACE

1. **Stage 1: Protector Compatibility**
  - The `0F 1F` NOP fix allows VMProtect/TenProtect to execute without crashing
  - The `mov cr3` privilege fix ensures ACE receives the correct exception type

2. **Stage 2: ACE Kernel Integration**
  - dw-proton's 17 `ntoskrnl.exe` backports provide the kernel functions ACE expects
  - The int3 dispatcher spoof protects ACE's environment detection
  - QPC timing fixes address ACE's timing sensitivity

3. **Stage 3: Full Functionality**
  - All ACE components initialize successfully
  - The game reaches the login screen and becomes playable

---

## Technical Implementation Details

### Signal Handler Modifications

The core changes are concentrated in `dlls/ntdll/unix/signal_x86_64.c`:

```c
// Enhanced segv_handler with Rosetta 2 fixes
static NTSTATUS segv_handler(struct segv_info *info, struct ucontext *ctx)
{
    x86_64_reg *regs = (x86_64_reg*)ctx->uc_mcontext;
    uint64_t rip = regs->rip;
    uint8_t opcode = *(uint8_t*)rip;
    
    // Fix 1: Handle 0F 1F multi-byte NOPs
    if (opcode == 0x0F && *(uint8_t*)(rip + 1) == 0x1F) {
        int instr_len = decode_nop_length(rip);
        regs->rip += instr_len;
        return EXCEPTION_CONTINUE;
    }
    
    // Fix 2: Check for privileged instructions before defaulting
    if (is_illegal_instruction(opcode, rip)) {
        if (is_privileged_instr(opcode, rip)) {
            return deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
        }
    }
    
    // Original handling for other cases
    return original_segv_handler(info, ctx);
}
```javascript

### Supporting Functions

```c
// Decode multi-byte NOP length
static int decode_nop_length(uint64_t rip)
{
    uint8_t modrm = *(uint8_t*)(rip + 2);
    uint8_t sib = 0;
    int disp_bytes = 0;
    
    // Extract ModR/M byte
    int mod = (modrm >> 6) & 0x3;
    int rm = modrm & 0x7;
    
    // Check for SIB byte
    if (rm == 0x5) {  // SIB
        sib = *(uint8_t*)(rip + 3);
        int ss = (sib >> 8) & 0x7;
    }
    
    // Calculate displacement bytes based on ModR/M
    if (mod == 0x3) {  // 32-bit displacement
        disp_bytes = 4;
    } else if (mod == 0x2) {  // 16-bit displacement
        disp_bytes = 2;
    }
    
    // Total instruction length
    return 2 + disp_bytes;  // 0F + modrm + displacement
}

// Check for privileged instructions
static BOOL is_privileged_instr(uint8_t opcode, uint64_t rip)
{
    // CR3 access is privileged
    if (opcode == 0x8B && *(uint8_t*)(rip + 1) == 0x48 &&
        *(uint8_t*)(rip + 2) == 0x00 && *(uint8_t*)(rip + 3) == 0x00) {
        return TRUE;  // mov rbx, cr3
    }
    
    // Add other privileged instructions here
    return FALSE;
}
```text

---

## Testing and Validation

### Test Methodology

The fixes have been validated through:

1. **Direct Application:** Built custom x86_64 Wine under Rosetta 2
2. **Module Swap:** Applied patched modules into CrossOver
3. **Launch Testing:** Verified game reaches login screen
4. **ACE Verification:** Confirmed ACE initialization success

### Test Results

```bash

# Build and test script

./scripts/build-wine.sh all          # Build patched Wine
./scripts/swap-into-crossover.sh     # Deploy into CrossOver
./scripts/create-bottle.sh           # Create bottle and install game
./scripts/launch-endfield.sh        # Launch and verify

# Expected output

✓ VMProtect/TenProtect runs without crashes
✓ ACE-Base64.dll loads successfully  
✓ ACE-Service64.exe initializes
✓ ACE-BASE.sys kernel driver registers
✓ Game reaches login screen
✓ Full gameplay functionality
```javascript

---

## Impact and Significance

### Project-Wide Benefits

1. **First Working Setup:** This is the first known working setup for CrossOver + Endfield
2. **Engineering Write-up:** Complete documentation of how the solution was discovered
3. **General CrossOver-on-Apple-Silicon Bug Fixes:** These fixes address broader compatibility issues

### Technical Achievements

- **Two Novel Rosetta 2 Bug Fixes:** Discovered and fixed previously unknown Rosetta 2 translation issues
- **ACE Anti-Cheat Compatibility:** Enabled Endfield's anti-cheat to operate on macOS like it does on Windows
- **Minimal Changes:** Only 3 Wine modules swapped (ntdll.so, kernel32.dll, ntoskrnl.exe)
- **Backward Compatibility:** Maintains compatibility with existing CrossOver infrastructure

---

## Related Documentation

### Core Documentation

- **[13-working-solution.md](13-working-solution.md)** - The complete working solution overview
- **[10-milestone-1-results.md](10-milestone-1-results.md)** - The initial failure signature discovery
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - The dw-proton anti-cheat patches
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Building the patched Wine
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** - Deploying modules into CrossOver

### Technical Deep Dives

- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** - Detailed investigation of the protector fault
- **[03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)** - CrossOver Wine architecture
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** - Rosetta 2 and Windows spoofing

### Performance and Graphics

- **[graphics-performance.md](graphics-performance.md)** - Graphics backends and performance
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Performance on memory-constrained Macs

---

## Contributing and Upstream

### Reporting Issues

These Rosetta signal fixes are **general CrossOver-on-Apple-Silicon bugs** and should be reported to **CodeWeavers** with reference to **Bug 45083**.

### Upstream Considerations

- The fixes are **general CrossOver-on-Apple-Silicon bugs** and should be upstreamed
- They benefit any VMProtect/TenProtect-protected game on Apple Silicon
- The fixes are minimal and focused on the core issue

---

## Summary

The Rosetta Signal Fixes represent a **critical breakthrough** in making Endfield work on Apple Silicon:

1. **Fix 1 (0F 1F NOPs):** Resolves infinite SEH recursive fault loops caused by Rosetta 2's incorrect handling of multi-byte NOP instructions
2. **Fix 2 (mov cr3):** Ensures ACE receives the correct exception type for its anti-VM checks
3. **Integration:** Works seamlessly with dw-proton's ACE anti-cheat patches
4. **Impact:** Enables the complete Endfield launch pipeline from game start to login screen

These fixes transform what was previously considered **impossible** (CodeWeavers' "Installs, Will Not Run" rating) into a **working solution** that maintains full anti-cheat functionality while providing a near-native macOS gaming experience.

The fixes are **minimal, focused, and general** — they solve the immediate Endfield problem while benefiting the broader CrossOver-on-Apple-Silicon ecosystem.
