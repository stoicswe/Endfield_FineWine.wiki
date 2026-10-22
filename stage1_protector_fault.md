# Stage 1: EndfieldBase.dll Protector Fault (Stage 1)

> **TL;DR** – The game crashes before ACE even loads because the VMProtect/TenProtect “tpshell” anti‑tamper in `EndfieldBase.dll` triggers a Rosetta 2 exception‑handling loop. The loop is caused by Rosetta rejecting a plain NOP (`0F 1F`) and then repeatedly re‑entering its own SEH handler, which leads to a stack overflow. A small patch in Wine’s `signal_x86_64.c` that skips multi‑byte NOPs resolves the issue, allowing ACE to load and the game to launch.

---

<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>

## 1. The problem – why Endfield won’t launch on macOS

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE – Anti‑Cheat Expert**, a rebranded TenProtect (“tpshell”) anti‑cheat. The kernel driver `ACE‑BASE.sys` is required, but **Wine cannot load a real Windows kernel driver**. Endfield therefore cannot launch under stock CrossOver.

The community consensus was that CrossOver + Endfield was impossible. The only way to get past the protector is to **bypass the anti‑tamper code** in `<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>: 0x00000000)