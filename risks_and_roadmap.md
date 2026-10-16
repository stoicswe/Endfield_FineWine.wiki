# Risks and Roadmap

This document outlines the key risks, unknowns, and contradictions identified during the research phase of the Endfield_FineWine project. It serves as a register for future implementers to review before committing effort at each milestone, based on cross-area gap analysis across all verified areas.

## Risk Ranking (Most Likely to Kill the Project First)

### 1. ACE runs a macOS check no user-space Wine patch can satisfy.  
[the existential risk — DOWNGRADED by milestone 1]

The live build may hard-require kernel-driver telemetry, or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and — unlike the (unproven) Steam Deck case — **not** tolerate it. CodeWeavers observed ACE **force-quitting** Endfield on CrossOver 25.1.1 after one launcher frame.

- ✅ **Milestone 1 evidence ([docs/10](10-milestone-1-results.md)) downgrades this.** The actual failure captured on M3/CrossOver 26/27 is **not** a categorical force-quit and **not** a missing-function abort — it's an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005`