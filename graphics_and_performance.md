# Graphics & Performance

Optimizing the graphics performance of Arknights: Endfield on Apple Silicon requires understanding the available rendering backends, configuring them properly, and tuning settings for your specific hardware. This guide covers everything you need to know to achieve the best possible visual experience while maintaining playable frame rates.

## Graphics Backend Overview

Endfield can render through several graphics backends when running through the patched CrossOver Wine. Each has different characteristics, performance profiles, and compatibility considerations.

### Direct Backends (Recommended)

These backends translate DirectX calls directly to Metal with minimal overhead:

| Backend | Description | Best For | Notes |
|---------|-------------|----------|-------|
| **D3DMetal** | Apple's Game Porting Toolkit translation layer | Most users, especially those wanting DLSS | Direct DX11/DX12 → Metal translation. With GPTK4, enables DX12 → Metal 4 with MetalFX frame generation. |
| **DXMT** | 3Shain's open-source D3D11→Metal implementation | Users wanting maximum performance without GPTK4 | Full native implementation, good DLSS/MetalFX support via NVEXT extension. |

### Indirect Backends

These backends add an extra translation layer (Vulkan → Metal):

| Backend | Description | Best For | Notes |
|---------|-------------|----------|-------|
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | Experimental setups, troubleshooting | Adds Vulkan hop; no DLSS support; higher overhead than direct paths. |
| **MoltenVK**