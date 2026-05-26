# GPUDog

**Real-time WGSL shader playground for After Effects, powered by WebGPU**

[![Buy on aescripts](https://img.shields.io/badge/Buy%20on-aescripts.com-blue)](https://aescripts.com/gpudog/)

---

## Compatibility

| Platform | Status |
|----------|--------|
| macOS 11+ (Apple Silicon) | Available |
| Windows 10+ (DirectX 12 GPU) | Available |

**After Effects**: 2022 and later

---

## What is GPUDog?

GPUDog is a host for tiny GPU shader effects called GPUppies. Browse a growing library of effects, apply them in one click, or write your own shaders live inside After Effects with full editor access. Every gpuppy in the library ships with its source code visible and tweakable.

Key features:
- **Real-time WGSL shader editor** inside After Effects. Edit parameters, edit shader code, see results live on the comp
- **Growing library of GPUppies** delivered via the gpudog.dev catalog with automatic updates
- **WebGPU pipeline** under the hood. Metal on macOS, D3D12 on Windows
- **Project portability**. Custom gpuppies travel with the project file
- **Auto-update** of the gpuppy library, no plugin reinstall needed

---

## How it works

Apply GPUDog to any layer and open the Kennel panel to browse the catalog. Click a GPUppy and the effect lands on your layer. Want something custom? Open the editor, write WGSL, expose your own parameters, and watch the result update live as you type.

Each gpuppy is a single-pass fragment shader. The constraints are intentional: GPUDog is a shader playground for learning, experimenting, and creating, not a black-box production tool. Multi-pass effects like depth-of-field or recursive feedback need different technology.

---

## System Requirements

- **macOS** 11+ on Apple Silicon
- **Windows** 10+ with a DirectX 12 GPU
- **After Effects** 2022 and later
- WebGPU-capable GPU (Metal on macOS, D3D12 on Windows)

---

## Support

### Reporting Issues

This repository is for **bug reports** and **feature requests**. Please use the issue templates provided.

Before creating an issue:
- Check [existing issues](../../issues) to avoid duplicates
- Include your After Effects version and OS
- Provide steps to reproduce bugs
- Attach screenshots, videos, or logs if possible

### Purchase & Licensing

For purchase and licensing questions, please contact [aescripts + aeplugins support](https://aescripts.com/contact/).

---

## Privacy

GPUDog collects anonymous diagnostics to catch crashes and improve stability. You can opt out at any time. See the full [Privacy Policy](PRIVACY.md).

---

## Links

- [Buy GPUDog](https://aescripts.com/gpudog/)
- [Product site](https://gpudog.dev)
- [GPUppy catalog](https://kennel.gpudog.dev)

---

## Author

Developed by **Tim Constantinov** / [Towards Inner Momentum](https://timomentum.com)

---

*GPUDog is distributed through aescripts + aeplugins. This repository is for issue tracking and community feedback only.*
