# AMD BSB DSC Fix

Resolves the Display Stream Compression (DSC) block artifacts known as "rainbow static" on the Bigscreen Beyond (BSB) VR headset when driven by AMD GPUs on Linux.

This patch corrects the `max_qp` limits in the `amdgpu` DSC RC parameter tables to match VESA DSC 1.1 Table E-5. It is an AMD-specific port based on the findings from [nvidia-bsb-dsc-fix](https://github.com/triple-groove/nvidia-bsb-dsc-fix).

**Disclaimer:** Use at your own risk.

## Tested Environment
- GPU: AMD Radeon RX 9070 XT
- Driver: amdgpu
- OS: Gentoo Linux / NixOS
- Kernel Version: 6.19.2
- Runtime: monado (steamvr)
- Sink: Bigscreen Beyond 2e

## License
This patch modifies files within the AMD display core (DC) of the Linux Kernel, which are licensed under the MIT License. Therefore, this patch is also provided under the MIT License.
