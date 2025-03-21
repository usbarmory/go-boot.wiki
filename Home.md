Hardware Compatibility List
===========================

The following platforms have been successfully tested with native booting of a
[go-boot](https://github.com/usbarmory/go-boot) unikernel.

| Brand  | Model                     | P/N           | BIOS            | UEFI Firmware |`IMAGE_BASE`|
|--------|---------------------------|---------------|-----------------|---------------|------------|
| Lenovo | ThinkPad X1 Carbon Gen 9  | 20XWCT01WW    | N32ET92W (1.68) | v2.70  0x1680 | `00100000` |
| Lenovo | ThinkPad X1 Carbon Gen 9  | 20XWCT01WW    | N32ET80W (1.56) | v2.70  0x1560 | `00100000` |
| Lenovo | ThinkPad X13 Gen 1        | 20T3S2WA00    | N2YET43W (1.32) | v2.70  0x1320 | `00100000` |
|   Dell | Latitude 7410             | P119G001      |          1.24.0 | v2.70 0x50011 | `00100000` |
|   Dell | Latitude 7480             | P73G001       |          1.38.0 | v2.60 0x5000b | `00100000` |
|   QEMU | Standard PC i440FX + PIIX | pc-i440fx-9.2 |          EDK II | v2.70 0x10000 | `40000000` |

As UEFI aims to provide a consistent environment, the unikernel should theoretically run under all UEFI
environments, with the exception of `IMAGE_BASE` which might need adjustment.
