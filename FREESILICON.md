# FreeSilicon Linux Kernel (`freesilicon/linux`)

Clean-room, distro-agnostic mainline Linux (`v7.3`) kernel tree for FreeSilicon open-silicon SoC enablement — PowerVR Volcanic DRM, EdgeTPU, DSP/GXP, memory-fabric OPP, and zero-copy inter-IP DMA-fence bridges across Ubuntu, Debian, Arch, Yocto, and Android targets.

Upstream Linux documentation remains untouched in [`README`](README) so upstream rebases stay clean. Planned out-of-tree DKMS and DTBO overlay packaging will let stock-distro users adopt FreeSilicon drivers without swapping their base kernel.

---

## Branches

| Branch | Base | Scope |
| --- | --- | --- |
| `upstream/7.3` | [`torvalds/linux@a90ee4305c4a`](https://github.com/torvalds/linux/tree/v7.3-rc6) | Untouched mainline Linux `v7.3-rc6` snapshot |
| `main` | `upstream/7.3` | Upstream base + FreeSilicon front-door docs ([`FREESILICON.md`](FREESILICON.md)) |
| `tensor-g5/7.3` | `upstream/7.3` | Google Tensor G5 (`laguna`) clean-room silicon & accelerator enablement |
| `tensor-g6/7.3` | `upstream/7.3` | Google Tensor G6 (`malibu`) clean-room silicon & accelerator enablement |

Newer SoC generations and LTS kernel series follow `<soc>/<kver>`.

---

## Related FreeSilicon Stack

- **[freesilicon/mesa](https://github.com/freesilicon/mesa)** — Clean-room Mesa PowerVR Volcanic (`DXT-48-1536` / `CXTP-48-1536`) Vulkan & 3D driver
- **[freesilicon/freepvr](https://github.com/freesilicon/freepvr)** — Clean-room PowerVR Volcanic `FreeUSC` ISA & `FreeCS` command-stream specs and validators
- **[freesilicon/freetpu](https://github.com/freesilicon/freetpu)** — Clean-room bare-metal EdgeTPU (`/dev/edgetpu-soc`) C11/C++17 runtime and FreeTile VLIW emitter
- **[freesilicon/freesched](https://github.com/freesilicon/freesched)** — Clean-room C11 cross-vendor zero-copy `DMA-BUF`/`AHardwareBuffer` runtime & `ggml` scheduler

---

## License

Linux kernel GPL-2.0-only (see [`COPYING`](COPYING)).
