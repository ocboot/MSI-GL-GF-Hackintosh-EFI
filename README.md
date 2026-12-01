# MSI GL GF — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **MSI GL GF** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **MSI GF63 8RC MS-16R1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GF63-8RC-MS-16R1-EFI.7z) · [Details](https://ocboot.com/msi-gf63-8rc-ms-16r1-efi/) |
| **MSI GF65 thin 9sd GF65-Thin-10SDR MS-16W1** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GF65-thin-9sd-GF65-Thin-10SDR-MS-16W1-EFI.7z) · [Details](https://ocboot.com/msi-gf65-thin-9sd-10sdr-ms-16w1-efi/) |
| **MSI GF75 Thin 10UEK MS-17F5** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GF75-Thin-10UEK-MS-17F5-EFI.7z) · [Details](https://ocboot.com/msi-gf75-thin-10uek-ms-17f5-efi/) |
| **MSI GL62M 7REX MS-16J9** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GL62M-7REX-MS-16J9-EFI.7z) · [Details](https://ocboot.com/msi-gl62m-7rex-ms-16j9-efi/) |
| **MSI GL72 7RDX GL72M 7REX GP72 GP72M GV72 PE72 MS-1799** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GL72-7RDX-GL72M-7REX-GP72-GP72M-GV72-PE72-MS-1799-EFI.7z) · [Details](https://ocboot.com/msi-gl72-7rdx-gl72m-7rex-gp72-gp72m-gv72-pe72-ms-1799-efi/) |
| **MSI GL73-8SE MS-17C7** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases/download/latest/MSI-GL73-8SE-MS-17C7-EFI.7z) · [Details](https://ocboot.com/msi-gl73-8se-ms-17c7-efi/) |

## Model Notes & BIOS Settings

### MSI GF63 8RC MS-16R1

8th Gen entry-level gaming laptop with standard hardware. Hackintosh support is fairly mature with no special caveats.

### MSI GF75 Thin 10UEK MS-17F5

MSI 10th Gen laptop.

### MSI GL62M 7REX MS-16J9

The 128GB SSD is a bit tight, and you need to unlock hidden BIOS options and modify the required values before installing. It supports Ventura 13, though Monterey 12 is the best fit—smooth, responsive, and highly compatible.

### MSI GL72 7RDX GL72M 7REX GP72 GP72M GV72 PE72 MS-1799

Supports external display output and is interchangeable with the GL72M 7RDX; pay attention to BIOS settings. Trackpad and battery percentage readout work properly, and most other features work well.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/MSI-GL-GF-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
