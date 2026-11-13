# Linux vs macOS Comparison — Endfield_FineWine Wiki

## Overview

This page provides a comprehensive comparison between Linux and macOS implementations of **Arknights: Endfield** using the **Endfield_FineWine** compatibility layer. It documents the key differences in failure points, required patches, and the two-stage model that emerged from the project's research.

**Status (2026-09-23):** ✅ Working on macOS (M-series Macs with CrossOver 26.3/27.0), but through a different code path than Linux. The dw-proton patches are necessary but not sufficient for macOS.

---

## Key Distinction: Two-Stage Model

The critical insight from this comparison is that **Endfield's failure occurs in two distinct stages**, and the macOS vs. Linux difference is stage-dependent.

```mermaid
flowchart TD
    STAGE1["STAGE 1 — Protector Self-Check\n(tpshell / EndfieldBase.dll)"]
    STAGE2["STAGE 2 — ACE Init\n(ace-base.sys + KiUser* dispatcher)"]
    
    STAGE1 -->|Linux: PASSES| STAGE2
    STAGE1 -->|macOS: FAILS HERE| STUCK1["STUCK — Execute-fault at 0x6CD268\n→ collided-unwind loop → stack overflow"]
    
    STAGE2 -->|Linux: fails on stock Wine| FIXED2["FIXED by dw-proton b816be489"]
    STAGE2 -->|macOS: UNREACHED| STUCK2["STUCK — never gets here"]
```

### Stage 1 — Protector Self-Check (tpshell / EndfieldBase.dll)

| Platform | Outcome | Details |
|----------|---------|---------|
| **Linux** | ✅ PASSES | The relocated protector executes its exception-based control flow correctly and proceeds to ACE init. |
| **macOS** | ❌ FAILS HERE | Execute-fault at constant `0x6CD268` → collided-unwind loop ×273 → `virtual_setup_exception stack overflow`. **We are stuck here.** Not fixed by dw-proton. |

### Stage 2 — ACE Init (ace-base.sys