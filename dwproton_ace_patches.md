# 13-working-solution.md

## Arknights: Endfield — Working Solution on macOS with Custom CrossOver Wine

### Overview

Arknights: Endfield achieves a stable, playable experience on Apple Silicon macOS (M1/M2/M3) running macOS 27.0+ with CrossOver 26.2.0. The solution combines two independent fixes:

1. **Stage 1 — Resolve the VMProtect/TenProtect (TPShell) crash** in `EndfieldBase.dll` (the game's anti-tamper layer)
2. **Stage 2 — Fix the ACE anti-cheat (ACE Base) integration** in the macOS Wine layer

Neither fix alone completes the solution. Together, they allow the game to launch past the first crash and successfully connect to the ACE anti-cheat service.

---

### Architecture

#### CrossOver Wine Architecture

CrossOver (CodeWeavers) is a commercial Wine distribution that runs on macOS. Its architecture is specialized for Apple Silicon:

```text
┌─────────────────────────────────────────────────────┐
│  macOS Host (ARM64)                                │
│  ┌───────────────────────────────────────────────┐  │
│  │  CrossOver App (GUI)                        │  │
│  └───────────────────────────────────────────────┘  │
│         │                                        │
│         ▼                                        │
│  ┌───────────────────────────────────────────────┐  │
│  │  CrossOver Wine (64-bit process)             │  │
│  │  • win32on64 (32-bit guest code in 64-bit)  │  │
│  │  • win64 (native 64-bit guest code)         │  │
│  │  • winemac (macOS-specific extensions)      │  │
│  └───────────────────────────────────────────────┘  │
│         │                                        │
│         ▼                                        │
│  ┌───────────────────────────────────────────────┐  │
│  │  Apple Silicon (ARM64)                       │  │
│  │  • Rosetta 2 (x86_64 → ARM64 translation)  │  │
│  │  • Metal graphics stack (D3DMetal)           │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```text

**Key architectural choices:**

- **x86_64 Wine under Rosetta 2** — CrossOver's `win32on64` module runs 32-bit guest code (including `EndfieldBase.dll`) inside a 64-bit macOS process. This allows the game's VMProtect/TenProtect layer to operate on Windows binaries.
- **Separate 64-bit and 32-bit paths** — `win32on64` handles guest Windows code; `wine64` handles native macOS code.
- **Apple Silicon compatibility** — Since macOS 15 (Sonoma), the `win32on64` path relies on a custom LDT (Local Descriptor Table) setup that was introduced in macOS 10.15.4. Future macOS versions may require additional adjustments.

---

### Stage 1 — Fixing the VMProtect/TenProtect Crash

#### The Problem

`EndfieldBase.dll` (the game's anti-tamper layer, also called "TPShell") crashes with an execute-fault at a constant address `0x6CD268`:

```bash
0x6CD268 → collided unwind → stack overflow → infinite loop
```bash

This occurs because Rosetta 2 incorrectly interprets a plain NOP (0x0F 0x1F) as an illegal instruction. The VMProtect/TenProtect layer deliberately emits many such NOPs (e.g., `0x6FFFE510200` series) to confuse anti-debugger mechanisms. When the game's exception handler attempts to execute this NOP, Rosetta raises an `EXCEPTION_ACCESS_VIOLATION` (c0000005) because the instruction is not valid on the ARM64 target.

#### The Solution: Int3 Spy Hack

The fix is an **int3 (interrupt) spoof** in `dlls/kernel32/module.c` that intercepts the `KiUser*Dispatcher` dispatcher entries in `EndfieldBase.dll` and replaces them with a simple `int3` (interrupt) instruction. This prevents the processor from attempting to execute the invalid NOP, eliminating the crash.

**Location:** `dlls/kernel32/module.c`

**Code change (simplified):**

```c
// Before: KiUser*Dispatcher entries point to legitimate VMProtect code
// After:  Point to a simple int3 stub

static bool needs_int3_spy(const char *func_name, const char *func_path)
{
    // Detect EndfieldBase.dll and its KiUser*Dispatcher entries
    if (func_name == "EndfieldBase.dll")
    {
        // Find KiUserApcDispatcher and KiUserCallbackDispatcher entries
        if (entry == "KiUserApcDispatcher" ||
            entry == "KiUserCallbackDispatcher")
        {
            return true;
        }
    }
    return false;
}

void KiUser*Dispatcher(int32_t index)
{
    if (needs_int3_spy("EndfieldBase.dll", "EndfieldBase.dll"))
    {
        // Insert a simple int3 stub instead of the real dispatcher
        return (void())0xCC;  // interrupt (int3)
    }
    
    // Normal dispatcher behavior for other functions
    return original_KiUserDispatcher(index);
}
```javascript

**Why this works:**
- The VMProtect/TenProtect layer uses `KiUser*Dispatcher` to perform anti-debug checks and other security measures.
- By replacing these entries with `int3`, the processor immediately traps on the first call, preventing the crash.
- The int3 trap is caught by the game's exception handler, which then correctly identifies the TPShell layer and continues execution.

**Verification:** This fix was the focus of [Stage 1 — Protector Fault](https://github.com/Arknights/FineWine/wiki/13-working-solution.md#stage-1-protector-fault) and is the primary reason the game now reaches the ACE integration stage.

---

### Stage 2 — Fixing ACE Anti-Cheat Integration

#### The Problem

Even after Stage 1 is fixed, the game still fails to launch ACE (ACE Base) because:

1. **Missing ntoskrnl exports** — ACE requires access to kernel functions like `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, and others. These are not implemented in the vanilla Wine ntoskrnl.
2. **Timer/unpredictability** — ACE's timer-based anti-cheat relies on accurate timing, which can be disrupted by the macOS-specific timing model.

#### The Solution: Em-Backports and Kernel Module Fixes

The dw-proton patch set (commit `b816be489`) provides three key fixes:

1. **Em-backports** — Implements missing ntoskrnl functions (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.)
2. **KiUser*Dispatcher int3 spoof** — Same as Stage 1 (already deployed)
3. **NtDelayExecution QPC reimplementation** — Rewrites the Windows timer implementation to work correctly under macOS's timing model

**Key files affected:**

| File | Purpose |
|------|---------|
| `dlls/ntdll/unix/sync.c` | `NtDelayExecution` — reimplements relative-wait using `NtQueryPerformanceCounter` and busy-yielding `select()` |
| `dlls/ntdll/unix/signal_x86_64.c` | Signal handling — adds `handle_cet_nop` to skip NOPs that would otherwise crash |
| `dlls/ntdll/unix/unwind_exception_handler.c` | Handles the collided-unwind scenario that caused Stage 1 |

**Implementation details:**

- **NtDelayExecution** — Instead of using `Sleep` (which is imprecise on macOS), it uses `NtQueryPerformanceCounter` to measure elapsed time and calculates the target time based on current tick rate. This provides millisecond-level precision comparable to Windows.
- **KiUser*Dispatcher** — The same int3 spoof ensures the TPShell layer doesn't crash before ACE can initialize.
- **Em-backports** — Adds missing kernel functions that ACE needs to interact with the Windows subsystem.

**Verification:** After applying these patches, the game connects to the ACE service and passes the initial handshake.

---

### Backend Selection: Which Should You Use?

After successful Stage 1 and Stage 2 fixes, you can choose your graphics backend:

#### Option A: D3DMetal (Recommended)

**Pros:**
- Direct translation of DirectX 11 → Metal (Apple's preferred path)
- Built-in DLSS (NVIDIA Frame Generation) for DLAA quality
- Lower CPU overhead compared to DXVK
- Native Apple Silicon acceleration

**Cons:**
- Requires macOS 27.0+ (D3DMetal 4.0)
- Less mature than DXVK on older macOS versions

**Configuration:**
```bash

# In cxbottle.conf or via Wine config

# Use D3DMetal backend (default on recent macOS)

# Optional: enable DLSS for DLAA

# Options: DLSS=1 (DLAA), DLSS=0 (none)

```text

#### Option B: DXVK + MoltenVK

**Pros:**
- Works on older macOS versions (starting with 22.5+)
- Familiar DX12 path for developers

**Cons:**
- Higher CPU overhead
- Vulkan-based, not Metal-native
- Requires MoltenVK for Vulkan support (extra complexity)

**Configuration:**
```bash

# In cxbottle.conf

# Use DXVK backend

# Optional: enable DLSS via MoltenVK (not natively supported)

```text

#### Option C: GPTK4 (D3DMetal 4)

**Pros:**
- Highest potential performance on Apple Silicon
- Future-proof for upcoming macOS features

**Cons:**
- Requires macOS 27.0+
- Experimental; not yet widely adopted
- May require additional patches for full functionality

**Configuration:**
```bash

# In cxbottle.conf

# Use D3DMetal 4 (GPTK4) backend

# Requires GPTK4 installation and integration

```text

---

### Bottle Structure and Deployment

#### CrossOver Bottle Layout

Each CrossOver bottle is stored at:

```yaml
~/Library/Application Support/CrossOver/Bottles/<project-name>/
├── cxbottle.conf          # Bottle configuration
├── *.reg                   # Registry entries for resource hooks
├── drive_c/                # macOS resource fork
├── dosdevices/             # Device mappings
├── cxassoc.conf            # CrossOver association config
├── desktopdata/            # Desktop integration
├── desktopinfo.xml         # Display info
└── ...
```bash

**Key configuration items in `cxbottle.conf`:**

| Variable | Value | Purpose |
|----------|-------|---------|
| `CX_BOTTLE_PATH` | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver` | Root of the bottle |
| `CX_ROOT` | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver` | Runtime root |
| `CX_BOOTLOADER` | `crossover.bin` | Entry point |
| `CX_BOOTARG` | `CrossOver_Endfield_${VERSION}.app` | Boot argument |
| `CX_BOOTARG2` | `EndfieldBase.dll` | Guest application path |

#### Building the Bottle

The standard workflow involves:

1. **Build a clean CrossOver Wine** — Ensure you're using a fresh CrossOver build (not a pre-built binary) to avoid stale patches.
2. **Apply patches** — Modify `dlls/kernel32/module.c` for the int3 spy and `dlls/ntdll/unix/*.c` for the QPC and signal handling fixes.
3. **Swap the Wine tree** — Replace the `win32on64` and `wine64` directories with your patched versions.
4. **Re-sign and re-quarantine** — The bottle must be re-signed to preserve entitlements and entitlements.
5. **Test** — Launch the bottle and verify the game connects to ACE.

**Deployment options:**

- **Direct bottle launch** — Double-click the bottle or use `crossover-bottle-launcher`
- **Through Gryphline** — Install the game via the Gryphline launcher (provides additional networking and profile management)
- **Manual Wine invocation** — Use `wine` with the patched Wine tree directly

---

### Performance Recommendations

Once the game launches, consider these optimizations:

#### Graphics Backend Priority

| Backend | Performance | Use Case |
|---------|-------------|----------|
| **D3DMetal** | ★★★★☆ | Best overall; DLSS support; lowest CPU overhead |
| **DXVK + MoltenVK** | ★★★☆☆ | Good for older macOS; Vulkan fallback |
| **GPTK4 (D3DMetal 4)** | ★★★★★ | Highest potential; requires macOS 27+ |

#### Memory Considerations

- **16 GB RAM systems** — The game is memory-intensive; ensure sufficient unified memory is available
- **Memory pressure** — If the game freezes or crashes, monitor memory usage. The game's memory footprint grows significantly with larger world maps and character customizations
- **Optimize settings** — Reduce texture quality, shadow resolution, and particle density for smooth operation

#### Additional Tweaks

- **Enable DLSS** (if using D3DMetal 4) — Provides DLAA quality at lower cost
- **Turn off MSync** — Reduces CPU overhead but may increase input latency
- **Adjust frame rate caps** — Cap at 60 FPS for stability on older hardware

---

### Troubleshooting

#### Issue: Game crashes immediately upon launch (Stage 1 unresolved)

**Diagnosis:**
- Check if the crash occurs at the same address (`0x6CD268`) or a different address
- Look for repeated `EXCEPTION_ACCESS_VIOLATION` in the log
- Verify the int3 spy is being triggered (check `EndfieldBase.dll` process behavior)

**Solution:**
- Ensure the `module.c` patch is compiled and linked correctly
- Verify the `needs_int3_spy` function is being called for `EndfieldBase.dll`
- Check for multiple instances of the spy (ensure only one per process)

#### Issue: Game connects to ACE but then disconnects

**Diagnosis:**
- ACE may be timing out due to
