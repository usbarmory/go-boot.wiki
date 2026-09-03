Hardware Compatibility List
===========================

The following platforms have been successfully tested with native booting of a
[go-boot](https://github.com/usbarmory/go-boot) unikernel.

As UEFI aims to provide a consistent environment, the unikernel should
theoretically run under all UEFI environments, with the exception of
`IMAGE_BASE` which might need adjustment.

Laptops
-------

| Brand  | Model                     | P/N           | BIOS            | UEFI Firmware |`IMAGE_BASE`|
|--------|---------------------------|---------------|-----------------|---------------|------------|
| Lenovo | ThinkPad T14 Gen 6 (AMD)  | 21QKS29600    | R2XET39W (1.19) | v2.70  0x1190 | `10000000` |
| Lenovo | ThinkPad X1 Carbon Gen 9  | 20XWCTO1WW    | N32ET99W (1.75) | v2.70  0x1750 | `10000000` |
| Lenovo | ThinkPad X13 Gen 1        | 20T3S2WA00    | N2YET43W (1.32) | v2.70  0x1320 | `10000000` |
| Lenovo | ThinkPad X13 Gen 5        | 21LUCTO1WW    | N45ET19W (1.09) | v2.70  0x1090 | `10000000` |
|   Dell | Latitude 7410             | P119G001      |          1.24.0 | v2.70 0x50011 | `00100000` |
|   Dell | Latitude 7480             | P73G001       |          1.38.0 | v2.60 0x5000b | `00100000` |
|   QEMU | Standard PC i440FX + PIIX | pc-i440fx-9.2 |          EDK II | v2.70 0x10000 | `10000000` |

Desktops
--------

| CPU               | Mainboard                | BIOS                        | UEFI Firmware |`IMAGE_BASE`|
|-------------------|--------------------------|-----------------------------|---------------|------------|
| AMD Ryzen 5 4500  | Asus TUF B550-PLUS       | American Megatrends 3636    | v.270 0x50011 | `10000000` |
| AMD Ryzen 5 2600X | Asus PRIME A320M-K       | American Megatrends 5409    | v2.60 0x5000d | `10000000` |
| Intel i5-8500T    | Dell OptiPlex 7060 Micro | Dell 1.32.0                 | v2.70 0x5000d | `10000000` |

Cloud Deployments
=================

The following sections provide helpers for execution of tamago/amd64 UEFI unikernels
on cloud VM environments:

* [Google Compute Engine](https://github.com/usbarmory/go-boot/wiki/Google-Compute-Engine)
* [Google Compute Engine - Confidential VM (AMD SEV-SNP)](https://github.com/usbarmory/go-boot/wiki/Google-Compute-Engine-(AMD-SEV%E2%80%90SNP))
