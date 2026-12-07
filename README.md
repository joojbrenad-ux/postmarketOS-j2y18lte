# postmarketOS-j2y18lte
PostMarketOS Port for j2y18lte with Mainline Kernel.

# postmarketOS Port — Samsung Galaxy J2 Pro (j2y18lte)

<p align="center">
  **Unofficial postmarketOS Port for Samsung Galaxy J2 Pro 2018**
</p>

## Device Information

| Component | Specification |
|---|---|
| Device | Samsung Galaxy J2 Pro 2018 |
| Model | SM-J250M |
| Codename | `j2y18lte` |
| SoC | Qualcomm Snapdragon 425 family |
| Platform | Qualcomm MSM8917 |
| Architecture | ARM64 (AArch64) |
| GPU | Qualcomm Adreno |
| Display Panel | Samsung EA8061S |
| Touchscreen | Imagis IST3038H |
| Touchscreen Bus | I²C |
| Touchscreen Address | `0x50` |
| Linux I²C Bus | `i2c-4` |
| Base Distribution | Alpine Linux |
| Mobile Linux Distribution | postmarketOS |

## Project Overview

This project aims to bring **postmarketOS** to the Samsung Galaxy J2 Pro 2018 (`j2y18lte`).

postmarketOS is a Linux distribution based on Alpine Linux, designed for mobile devices.

The port involves adapting the Linux kernel, Device Tree, hardware drivers, boot process and userspace components to the J2 Pro.

The main goal is to provide a functional ARM64 Linux environment on this device.

## Current Development Status

| Component | Status |
|---|---|
| ARM64 kernel | Under development |
| Device Tree | Under development |
| Boot process | Under development |
| Touchscreen | Working |
| Display | Correction under development |
| GPU acceleration | Under investigation |
| Audio | To be tested |
| Wi-Fi | To be tested |
| Bluetooth | To be tested |

## Hardware Support

### Touchscreen — Imagis IST3038H

The device uses an Imagis IST3038H capacitive touchscreen connected through I²C.

Detected hardware:

- Compatible string: `imagis,ist3038h`
- I²C address: `0x50`
- I²C controller: `78b7000.i2c`
- Linux I²C bus: `i2c-4`
- Interrupt GPIO: `65`
- Power GPIO: `91`

Kernel driver:

`drivers/input/touchscreen/imagis.c`

The driver successfully registers the touchscreen as a Linux input device.

After investigation and testing, the touchscreen started working on the J2 Pro.

**Result: Touchscreen working!**

### Display — Samsung EA8061S

The J2 Pro uses a Samsung EA8061S display panel.

During testing, a kernel crash was identified in the panel power-management sequence.

The relevant call trace included:

- `regulator_disable`
- `ea8061s_unprepare`
- `drm_panel_unprepare`
- `panel_bridge_atomic_post_disable`

This identified the panel's regulator shutdown sequence as the area requiring correction.

#### Display correction

The final correction should be documented here:

- **Affected component:** EA8061S panel driver
- **Affected function:** `ea8061s_unprepare()`
- **Root cause:** Regulator handling during panel shutdown
- **Applied patch:** To be documented with the corresponding commit
- **Validation:** To be recorded after testing

## Device Tree

Main Device Tree source:

`arch/arm64/boot/dts/qcom/msm8917-samsung-j2y18lte.dts`

The Device Tree describes the hardware configuration, including:

- I²C controllers
- Touchscreen
- GPIO assignments
- Regulators
- Display panel
- Interrupts
- Hardware peripherals

## Development Environment

Development is performed on Fedora Workstation using an ARM64 cross-compilation toolchain.

Main workspace:

`~/pmOS-j2y18lte`

Kernel source:

`~/pmOS-j2y18lte/kernel-source`

## Testing

Hardware testing is performed directly on the Samsung Galaxy J2 Pro.

The device can be accessed through USB networking using SSH:

```bash
ssh user@172.16.42.1
```

Useful diagnostic commands:

```bash
dmesg
```

```bash
cat /proc/bus/input/devices
```

```bash
ls /sys/bus/i2c/devices/4-0050/
```

## Project Goals

- [x] Detect the Imagis IST3038H touchscreen
- [x] Register the touchscreen as a Linux input device
- [x] Get the touchscreen working
- [ ] Document and validate the display correction
- [ ] Complete kernel hardware support
- [ ] Validate GPU acceleration
- [ ] Validate audio and connectivity
- [ ] Improve overall system stability

## Disclaimer

This is an unofficial community development project.

It is not affiliated with or endorsed by Samsung or the postmarketOS project.

All development and hardware testing are performed at the developers' own risk.

---

**Project:** postmarketOS — `j2y18lte` Port  
**Device:** Samsung Galaxy J2 Pro 2018 (SM-J250M)  
**Architecture:** ARM64  
**Maintainer:** [@joojbrenad-ux](https://github.com/joojbrenad-ux)

# Patch for Display.

Mount your SD's pmos_root partition in any folder and use these Two commands for SystemD to use a TouchScreen Patch:

1.

sudo tee /mnt/pmos/usr/local/sbin/imagis-touchscreen-fix.sh > /dev/null <<'EOF'
#!/bin/sh
set -eu

DEV="4-0050"
DRV="/sys/bus/i2c/drivers/imagis-touchscreen"
DEVICE="/sys/bus/i2c/devices/$DEV"

for i in $(seq 1 30); of
    if [ -e "$DEVICE" ] && [ -e "$DRV/unbind" ] && [ -e "$DRV/bind" ]; then
        break
    fi
    sleep 1
done

if [ ! -e "$DEVICE" ]; then
    echo "Imagis touchscreen device not found"
    exit 1
fi

if [ -L "$DEVICE/driver" ]; then
    echo "$DEV" > "$DRV/unbind"
    sleep 2
fi

echo "$DEV" > "$DRV/bind"

echo "Imagis IST3038H reinitialized successfully"
EOF

sudo chmod 755 /mnt/pmos/usr/local/sbin/imagis-touchscreen-fix.sh

2.

sudo mkdir -p /mnt/pmos/etc/systemd/system

sudo tee /mnt/pmos/etc/systemd/system/imagis-touchscreen-fix.service > /dev/null <<'EOF'
[Unit]
Description=Imagis IST3038H Touchscreen Reinitialization
After=systemd-udev-settle.service
Wants=systemd-udev-settle.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/imagis-touchscreen-fix.sh

[Install]
WantedBy=multi-user.target
EOF

3.

sudo mkdir -p /mnt/pmos/etc/systemd/system/multi-user.target.wants

sudo ln -s ../imagis-touchscreen-fix.service \
/mnt/pmos/etc/systemd/system/multi-user.target.wants/imagis-touchscreen-fix.service

# for Wi-Fi.

It is not working at the moment. We are working on a patch for this.

# Installation and Testing

To install and test postmarketOS, first flash the `u-boot.img` file (from the releases) to the BOOT partition using Heimdall Flash:

sudo heimdall flash --BOOT u-boot.img

Next, unzip `samsung-j2y18lte.zip` to extract `samsung-j2y18lte.img` (the postmarketOS image) and flash it onto an SD card using balenaEtcher. You can insert the SD card into the device now if you wish to proceed with the initial boot.

BUT BEFORE THE FIRST BOOT: Please read the "Patch for Display" section in this README to ensure the touchscreen functions correctly and to avoid issues during use.
