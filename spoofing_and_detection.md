# Spoofing & Detection

> **Engineering Reference** — Source area: `rosetta-spoofing` (research + adversarial verify). Overall reliability: **high**.
>
> **Framing:** two distinct problem layers — do not conflate them. **(A)** Rosetta 2's fingerprint surface (mostly a non-issue, but real). **(B)** Wine-environment fingerprints and OS spoofing (the levers you can pull *for free*, no rebuild). The *actual* wall is Wine's missing `ntoskrnl.exe` surface ([02](02-dwproton-ace-patches.md)) — but the spoofs here are the cheap first thing to try (roadmap milestone 2).

---

## Layer A — Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells ACE *could* use: `[confidence: high]`

### 1. CPUID Brand String — `VirtualApple`
- **CPUID leaves** `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → "VirtualApple @ 2.50GHz"
- **The single strongest Rosetta tell** an x86 process can self-detect.
- ⚠️ **VERIFIER CAUTION:** Much readily-available primary write