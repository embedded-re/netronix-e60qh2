# Hardware: Netronix E60QH2 (DIBUK Saga)

| | |
|---|---|
| Product | **DIBUK Saga** e-reader (Slovak Telekom), made by Netronix as the **E60QH2** |
| PCB | `37NB-E60QH0+4A1` |
| SoC | NXP/Freescale **i.MX6 SoloLite** (Cortex-A9, 792 MHz) |
| Memory | 512 MB DDR, 4 GB eMMC (Samsung SEM04G) |
| Display | 6″ E Ink, 1448 × 1072, driven by the i.MX EPDC with a TPS65185 EPD PMIC |
| Touch / pen | zForce IR touchscreen, Waltop I2C pen |
| Wi-Fi | CyberTAN WC121 module (Broadcom BCM43362) |
| Power | Ricoh RC5T619 PMIC, 3.7 V 1500 mAh battery |
| Debug | four labelled UART headers; console at 115200 8N1 |
| Stock firmware | U-Boot 2009, Android 4 (engineering build) |

The full map (buses, GPIOs, PMIC rails, eMMC layout, boot chain, display, and how each part maps to
mainline Linux) is [chapter 2](../docs/02-hardware-map.md).

## Raw probe output

[`hwmap_raw/`](hwmap_raw/) holds the raw output collected from the live device (stock kernel config,
GPIO and IOMUX dumps, EPDC register comparisons). The chapters cite it.
