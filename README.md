# postmarketOS — Samsung Galaxy J2 Pro (j2y18lte)

**Unofficial postmarketOS port for the Samsung Galaxy J2 Pro 2018.**

> **Development status: Experimental**
>
> This port is under active development. Some hardware components are working, while others still require investigation and testing.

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

The port involves adapting the Linux kernel, Device Tree, hardware drivers, boot process, and userspace components to the J2 Pro.

The main goal is to provide a functional ARM64 Linux environment on this device.

## Current Development Status

| Component | Status |
|---|---|
| ARM64 kernel | Under development |
| Device Tree | Under development |
| Boot process | Under development |
| Touchscreen | Working |
| Display | Under investigation |
| GPU acceleration | Under investigation |
| Audio | To be tested |
| Wi-Fi | Not working — under investigation |
| Bluetooth | To be tested |

## Hardware Support

### Touchscreen — Imagis IST3038H

The J2 Pro uses an Imagis IST3038H capacitive touchscreen connected through I²C.

**Detected hardware:**

- Compatible string: `imagis,ist3038h`
- I²C address: `0x50`
- I²C controller: `78b7000.i2c`
- Linux I²C bus: `i2c-4`
- Interrupt GPIO: `65`
- Power GPIO: `91`

**Kernel driver:**

`drivers/input/touchscreen/imagis.c`

The driver successfully registers the touchscreen as a Linux input device.

After investigation and testing, the touchscreen started working on the J2 Pro.

**Result: Touchscreen working!**

### Touchscreen Initialization Fix

A systemd service is provided to reinitialize the Imagis touchscreen during startup.

This workaround was necessary because the touchscreen driver required a manual unbind/bind sequence to initialize correctly.

#### 1. Create the initialization script

Mount the `pmOS_root` partition of your microSD card on `/mnt/pmos`.

Run:

```bash
sudo mkdir -p /mnt/pmos/usr/local/sbin
```

Create the script:

```bash
sudo tee /mnt/pmos/usr/local/sbin/imagis-touchscreen-fix.sh > /dev/null <<'EOF'
#!/bin/sh
set -eu

DEV="4-0050"
DRV="/sys/bus/i2c/drivers/imagis-touchscreen"
DEVICE="/sys/bus/i2c/devices/$DEV"

for i in $(seq 1 30); do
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
```

#### 2. Create the systemd service

```bash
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
```

#### 3. Enable the service

```bash
sudo mkdir -p /mnt/pmos/etc/systemd/system/multi-user.target.wants

sudo ln -s ../imagis-touchscreen-fix.service \
    /mnt/pmos/etc/systemd/system/multi-user.target.wants/imagis-touchscreen-fix.service
```

This workaround has been tested on the J2 Pro.

### Display — Samsung EA8061S

The J2 Pro uses a Samsung EA8061S display panel.

During development, a kernel crash was identified in the panel power-management sequence.

The relevant call trace included:

- `regulator_disable`
- `ea8061s_unprepare`
- `drm_panel_unprepare`
- `panel_bridge_atomic_post_disable`

The panel's regulator shutdown sequence was identified as the area requiring correction.

**Display correction status:**

- Affected component: EA8061S panel driver
- Affected function: `ea8061s_unprepare()`
- Investigation area: Regulator handling during panel shutdown
- Applied patch: To be documented with its corresponding commit
- Validation: Pending documentation

### Wi-Fi — Qualcomm WCNSS

Wi-Fi is currently not working.

The WCNSS remote processor is detected by the kernel, but firmware initialization fails.

Current investigation areas:

- WCNSS firmware loading
- Firmware segment compatibility
- Qualcomm WCNSS regulator configuration
- Device Tree configuration
- Remote processor communication

The firmware files currently being investigated include:

- `wcnss.mdt`
- `wcnss.bXX`
- `WCNSS_cfg.dat`
- `WCNSS_qcom_cfg.ini`
- `WCNSS_qcom_wlan_nv.bin`

A working Wi-Fi configuration has not yet been achieved.

**Status: Under development.**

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
- Qualcomm remote processors

## Development Environment

Development is performed on Fedora Workstation using an ARM64 cross-compilation toolchain.

**Main workspace:**

`~/pmOS-j2y18lte`

**Kernel source:**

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
cat /proc/bus/input/devices
ls /sys/bus/i2c/devices/4-0050/
```

## Installation and Testing

### Requirements

- Samsung Galaxy J2 Pro 2018 (SM-J250M / `j2y18lte`)
- microSD card
- `u-boot.img`
- `samsung-j2y18lte.zip`
- Heimdall Flash
- balenaEtcher

### 1. Flash U-Boot

Flash the `u-boot.img` file from the project releases to the device's BOOT partition using Heimdall:

```bash
sudo heimdall flash --BOOT u-boot.img
```

Make sure the BOOT partition name matches the partition layout of your device.

### 2. Prepare the microSD card

Extract the image:

```bash
unzip samsung-j2y18lte.zip
```

This should produce:

`samsung-j2y18lte.img`

Use balenaEtcher to flash `samsung-j2y18lte.img` onto the microSD card.

### 3. Prepare the touchscreen fix

Before the first boot, mount the microSD card's `pmOS_root` partition and follow the **Touchscreen Initialization Fix** instructions above.

### 4. Boot the device

Insert the microSD card into the Samsung Galaxy J2 Pro and proceed with testing.

Hardware support is still experimental. Not all components are expected to work.

## Project Goals

- [x] Detect the Imagis IST3038H touchscreen
- [x] Register the touchscreen as a Linux input device
- [x] Get the touchscreen working
- [x] Implement a touchscreen initialization workaround
- [ ] Document and validate the display correction
- [ ] Complete kernel hardware support
- [ ] Validate GPU acceleration
- [ ] Enable Wi-Fi
- [ ] Validate Bluetooth and audio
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

# Contributing

Hey everyone, if you’d like to contribute to the port, feel free to do so! It would be a huge help—for instance, you could help fix the Wi-Fi, Bluetooth, and more. Spoiler: it’s completely optional!
