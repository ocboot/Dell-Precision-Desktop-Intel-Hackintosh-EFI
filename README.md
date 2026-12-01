# Dell Precision Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell Precision Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell Precision 3240 Compact** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Precision-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Dell-Precision-3240-Compact-EFI.7z) · [Details](https://ocboot.com/dell-precision-3240-compact-efi/) |
| **Dell Precision 3650** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Precision-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Dell-Precision-3650-EFI.7z) · [Details](https://ocboot.com/dell-precision-3650-efi/) |
| **Dell Precision 3660** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Precision-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Dell-Precision-3660-EFI.7z) · [Details](https://ocboot.com/dell-precision-3660-efi/) |
| **Dell Precision Tower 3620** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Precision-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Dell-Precision-Tower-3620-EFI.7z) · [Details](https://ocboot.com/dell-precision-tower-3620-efi/) |

## Model Notes & BIOS Settings

### Dell Precision 3240 Compact

Info: Installed using iGPU via HDMI cable.

Notes: For displays above 1080p, DVMT must be modified or macOS will fail to boot; 1080p may not require it.

### Dell Precision 3650

Notes: This motherboard is a 500-series board, which does not support iGPU output on Hackintosh and requires a dGPU. This build uses an R9 270X, which supports Monterey but has no H264 hardware acceleration; the dGPU may only output via HDMI.

CFG Lock, Variable: 0x43 0x0

setup_var_3 0x43 0x0

DVMT Pre-Allocated, Variable: 0xCD 0x4 128MB

setup_var_3 0xCD 0x4

DVMT Total Gfx Mem, Variable: 0xCE 0x3 MAX

setup_var_3 0xCE 0x3

Known Issues: As a 500-series motherboard, iGPU output is not supported under macOS, so a dGPU is required. Additionally, the dGPU may only work over HDMI output. This setup uses an R9 270X supporting Monterey, without H264 hardware acceleration.

### Dell Precision 3660

Info: RX550 dGPU requires a spoofed ID. Notes: If a 13th-Gen CPU is installed, this EFI cannot be used.

The dGPU is an RX550 and needs to be spoofed.

### Dell Precision Tower 3620

Special Note:

In BIOS, set SATA mode to AHCI and disable Secure Boot.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-Precision-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
