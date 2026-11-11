# DIBUK Saga (Netronix E60QH2) — reverse engineering and mainline Linux

The Netronix E60QH2 is a 6″ e-ink reader that Slovak Telekom sold under its
own brand. It has an i.MX6 SoloLite, a 1448×1072 E Ink panel, a zForce IR
touchscreen, BCM43362 WiFi and Android 4 on a 4 GB eMMC. This repository
documents the hardware and the stock firmware, and ports mainline Linux to it.
The port uses Linux 7.2 and Alpine 3.24 from the microSD, and leaves the eMMC
with stock Android untouched.

![DIBUK Saga e-reader on its retail boxes](images/dibuk-saga.png)

It was sold as the **DIBUK Saga**, an e-reader paired with the DIBUK e-book
store and "powered by" Telekom. The
[product page from LB Studio](https://www.lbstudio.sk/dibuk) shows what it was
meant to be.

## Status

Working on the hardware (2026-10-18): boot from the stock U-Boot, eMMC and
microSD, WiFi, battery and charger, RTC, backlight, buttons, suspend and
resume. Also working:

- **Display:** the out-of-tree EPDC DRM driver, with waveform modes and
  ghosting control.
- **Touch:** a kernel patch fixes the zForce touch release, and the measured
  accuracy is 9.7 px mean.

There is no audio or Bluetooth hardware. Details are in
[chapter 3](docs/03-mainline-linux.md).

At boot the reader opens a full-screen e-ink terminal with an on-screen
keyboard, without X. `gui` starts an Xorg desktop with a touch launcher and a
PDF/EPUB book reader. See [chapter 4](docs/04-desktop.md).

## The story in short

1. **[The stock firmware](docs/01-stock-android.md).** A labelled UART header gave a root shell with
   no password, and ADB ran as root too. That was enough to copy the whole eMMC and to draw on the
   e-ink panel from Android.
2. **[A hardware map for a new OS](docs/02-hardware-map.md).** Every bus, GPIO, PMIC rail and
   partition, read from the live device and the eMMC copy, and matched to mainline Linux drivers.
3. **[Mainline Linux](docs/03-mainline-linux.md).** Linux 7.2 and Alpine on the microSD, booted from
   the stock U-Boot. The display needed an out-of-tree EPDC driver, and touch needed a kernel patch.
4. **[The graphical interface](docs/04-desktop.md).** An e-ink terminal with an on-screen keyboard
   at boot, and an Xorg desktop with a touch launcher and a book reader.

## Security as shipped

This reader reached customers with every layer of protection open. You need
physical access and a USB-UART adapter, and nothing else: no exploit and no
password.

| Layer | As shipped | Effect |
|---|---|---|
| Debug UART | Four UART headers, **clearly labeled on the silkscreen at the top of the PCB**. The console header runs at 115200 8N1 | Easy to find and connect |
| Bootloader | U-Boot 2009 with `bootdelay=1` and no password. **Ctrl+C** (or any key) at boot stops it at the `eBR-1A #` prompt, which has `fatload`, `bootm`, `loady` and `saveenv` | Boot any kernel from microSD or serial, and change the boot environment |
| Android build | **Engineering build** (`ro.build.type=eng`, fingerprint `…/eng.hudy.20161221…:eng/V2.1.2.ST.rev.`) with debug tools, `gdbserver` and `strace` | Debug build shipped to customers |
| Shell | The UART console opens a **root shell** (`root@android:/ #`) at boot, with no login | Full root over serial |
| ADB | Enabled, with `adbd` **running as root** | Root over USB as well; `adb pull /dev/block/mmcblk0` copies the whole eMMC |
| Secure boot | OTP boot fuses and SRK hash read as zero, so HAB is not provisioned **[inferred]** | Unsigned images run; the i.MX USB serial downloader works for recovery |

This made the port possible without opening any exploit path. It also means
that anyone who held the device for a few minutes could read or replace
everything on it. Details: [docs/01-stock-android.md](docs/01-stock-android.md)
(UART, root, ADB, eMMC dump) and [docs/02-hardware-map.md](docs/02-hardware-map.md)
(U-Boot, fuses).

## Repo layout

| Path | What |
|---|---|
| [`docs/`](docs/) | the write-up (start here) |
| [`hardware/`](hardware/) | hardware summary and raw probe output from the live device |
| [`port/`](port/) | the Linux port: kernel patches, device tree, EPDC driver, rootfs build, desktop and terminal, tools |
| [`logs/`](logs/) | stock boot log and the first mainline boot logs |
| [`extras/stock/`](extras/stock/) | scripts for the stock Android system |
| [`images/`](images/) | photos |

## Not in this repository

Some files stay in a git-ignored `local/` folder, because they are
proprietary, specific to one unit, or too large:

- the full eMMC dump
- the stock `/system`
- APKs and books

The build reads the WiFi `nvram.txt` from the stock `/system` and the EPD
waveform from the eMMC dump. Both come from your own device; see
[chapter 3](docs/03-mainline-linux.md#build). `port/fetch.sh` downloads the kernel
and Alpine sources, verifies their checksums, and applies the patches.

## License

Open source. This guide and its code are under the [MIT License](LICENSE),
except for these parts, which keep their upstream licenses:

- Kernel patches, the device tree and `port/drivers/mxc-epdc` are GPL-2.0,
  as derived from Linux and Andreas Kemnade's EPDC driver.
- `port/desktop/usr/local/lib/e60/pyte` is pyte 0.8.2 (LGPL-3.0, license
  included).
- `port/ref/` holds upstream reference material under its original licenses.
