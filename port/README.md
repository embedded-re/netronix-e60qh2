# port/: mainline Linux for the E60QH2

Kernel patches, device tree, the EPDC DRM driver, the Alpine rootfs build, the e-ink desktop and the
helper tools. The write-up, with build and deploy steps, is
[docs/03-mainline-linux.md](../docs/03-mainline-linux.md). The graphical interface is
[docs/04-desktop.md](../docs/04-desktop.md).

| Path | What |
|---|---|
| `fetch.sh`, `kconfig.sh`, `rootfs.sh` | download sources, configure the kernel, build the Alpine image |
| `patches/` | kernel patches (applied by `fetch.sh`) |
| `dts/` | E60QH2 device tree |
| `drivers/mxc-epdc/` | EPDC DRM driver, Kemnade's `kobo/drm-merged-7.1` ported to 7.2 (out of tree) |
| `overlay/` | config files copied into the image |
| `desktop/`, `install-desktop.sh` | e-ink terminal, X desktop, launcher, book reader |
| `tools/` | host and device helpers (serial boot, uImage, touch calibration, waveform tools) |
| `ref/` | upstream reference material: Kemnade's EPDC RFC, 7.1 driver and DT sources, inkwave |

`src/`, `dl/` and `out/` are created by the build and are git-ignored.
