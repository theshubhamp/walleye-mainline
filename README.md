# Google Pixel 2 · Walleye

**Tested kernel: [Linux 7.4](https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.4.tar.xz)**

A kernel patch series for the Google Pixel 2 (`walleye`, Qualcomm MSM8998).
The [patch index](patches/README.md) covers display, graphics, touch,
audio, Wi-Fi, memory management and the board device tree.

## Apply

Start with a clean Linux Git checkout at `v7.4`. From its root, with
this repository in the adjacent directory, run

```sh
git am ../walleye-mainline/patches/*.patch
```

## Build the device tree

With an arm64 toolchain configured, run

```sh
make ARCH=arm64 defconfig
make ARCH=arm64 qcom/msm8998-google-walleye.dtb
```

The kernel writes the DTB to
`arch/arm64/boot/dts/qcom/msm8998-google-walleye.dtb`.
For a kernel build, enable `CONFIG_DRM_PANEL_SAMSUNG_S6E3FA5`,
`CONFIG_RMI4_I2C`, `CONFIG_RMI4_F12` and `CONFIG_SND_SOC_MSM8996`
alongside the relevant Qualcomm platform drivers.

## Firmware

The Pixel 2 uses proprietary firmware for graphics, audio and wireless
connectivity. The firmware used for boot testing comes from
[Google’s Pixel 2 (`walleye`) factory image](https://developers.google.com/android/images#walleye)
for Android 11 build `RP1A.201005.004.A1`. Extract the files directly
from the archive without flashing the phone.

### Extract the firmware

Most files are in `vendor.img`, inside `image-walleye-*.zip`. Unpack
`vendor.img` and convert it to a raw ext4 image with `simg2img`.

```sh
simg2img vendor.img vendor.raw
```

Open `vendor.raw` with `debugfs` or mount it read-only. The `/firmware/`
directory contains the GPU, audio, Bluetooth and Wi-Fi files.

The modem firmware is in `radio-walleye-*.img` at the top level of the
factory archive. Extract the `modem` partition and copy the modem files
from the `image/` directory on its FAT filesystem.

### Install the firmware

Build the kernel with `CONFIG_FW_LOADER=y` and copy the files to the
directories below on the Pixel’s root filesystem. If a driver loads
before the root filesystem is mounted, include its firmware at the same
path in the initramfs. The [kernel firmware loader](https://docs.kernel.org/driver-api/firmware/fw_search_path.html)
looks in `/lib/firmware/` by default, so no boot arguments are needed.

| Component | Files | Destination |
| --- | --- | --- |
| Adreno 540 | `a530_pfp.fw`, `a530_pm4.fw`, `a540_gpmu.fw2`, `a540_zap.mdt`, `a540_zap.b00`–`a540_zap.b02` | `/lib/firmware/qcom/` |
| Audio DSP | `adsp.mdt` and all accompanying `adsp.bNN` segments | `/lib/firmware/adsp/` |
| Bluetooth | `crbtfw21.tlv`, `crnv21.bin` | `/lib/firmware/qca/` |
| Wi-Fi DSP | `wlanmdsp.mbn` | `/lib/firmware/` |
| Modem | `mba.mbn`, `modem.mdt` and all accompanying `modem.bNN` segments | `/lib/firmware/` |

### Additional Wi-Fi files

The ath10k driver also needs two files in
`/lib/firmware/ath10k/WCN3990/hw1.0/`.

- Copy `firmware-5.bin` from `ath10k/WCN3990/hw1.0/` in `linux-firmware`.
- Build `board-2.bin` from `/firmware/bdwlan.b80` in the vendor image.
  Package it as an ath10k API 2 board entry with the name
  `bus=snoc,qmi-board-id=80,qmi-chip-id=30214`.

For regulatory data, copy `regulatory.db` and `regulatory.db.p7s` from
`wireless-regdb` to `/lib/firmware/`.

## License

[GPL-2.0-only](LICENSE). Individual kernel files retain their SPDX terms.
