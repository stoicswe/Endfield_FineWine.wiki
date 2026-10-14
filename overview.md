# Endfield_FineWine — Arknights: Endfield on Apple Silicon

Endfield_FineWine provides the necessary patches and tools to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine implementation.

## What This Project Does

This project enables Arknights: Endfield to run on Apple Silicon Macs by:
- Applying patches to CrossOver's Wine implementation to bypass anti-cheat protections
- Providing scripts to build and deploy these patches
- Creating documentation for installation and troubleshooting
- Optimizing performance through Apple's Game Porting Toolkit (GPTK4)

## Key Features

- ✅ **Anti-cheat compatibility**: Patches allow Endfield's ACE anti-cheat to function properly on macOS
- ✅ **Performance optimization**: Achieves up to 120 FPS on max settings with GPTK4
- ✅ **Apple Silicon support**: Specifically designed for M-series chips (M1, M2, M3, M4 families)
- ✅ **Open source**: MIT-licensed scripts and documentation, LGPL-licensed Wine patches
- ✅ **Community-driven**: First known working setup for Endfield on macOS

## Important Notes

⚠️ **These patches are provided as-is**. While they enable the Endfield anti-cheat to operate on macOS like it does on Windows, usage carries inherent risks. You take full responsibility for any consequences, including potential violations of the game's Terms of Service.

⚠️ **MacBook Air is NOT supported** due to lack of active cooling, which leads to thermal throttling during extended gameplay.

## Getting Started

1. **Obtain the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Ensure you have the prerequisites**:
   - Apple Silicon Mac (M-series)
   - macOS 15 (Sequoia) or newer
   - Licensed CrossOver 26.3
   - Rosetta 2 installed
   - Licensed copy of Arknights: Endfield
3. **Run the patcher** to create a custom CrossOver build
4. **Launch the game** through the patched CrossOver application

## Performance Highlights

- Tested on M4 Pro MacBook Pro (24 GB RAM): **120 FPS on max settings**
- With GPTK4: ~50% RAM reduction (8-12 GB vs 16 GB without)
- Requires active cooling (MacBook Pro, Mac Studio, Mac mini recommended)
- **Do NOT enable NVIDIA DLSS** - causes black screen; use TAAU or AMD FSR3 instead

## Documentation

For detailed instructions, refer to:
- [Installation Guide](installation.md) - Step-by-step setup instructions
- [Performance Guide](performance.md) - Hardware specs and optimization tips
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Details](technical.md) - Under-the-hood explanation of how it works

## License

- Scripts and documentation: [MIT License](LICENSE)
- Wine patches: [LGPL-2.1-or-later](LICENSE) (inherited from Wine's license)

---

*Endfield_FineWine is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. This project provides compatibility patches only - you must provide your own licensed copies of CrossOver, Apple's Game Porting Toolkit, and Arknights: Endfield.*