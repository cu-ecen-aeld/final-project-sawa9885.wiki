# Project Overview

## Overview

**Raspberry Pi 5 LoRaWAN gateway on a custom Buildroot image.**

This project builds an 8-channel LoRaWAN gateway from a Raspberry Pi 5 and a Seeed WM1302 concentrator module (Semtech SX1302). The gateway runs on a custom Buildroot Linux image. It hears uplinks from LoRaWAN soil-sensor nodes and forwards them to AWS IoT Core for LoRaWAN using LoRa Basics Station. A small C daemon, `gwmon`, keeps it running unattended. It supervises the packet forwarder, feeds the hardware watchdog, and reports gateway health over a TCP socket.

**Motivation.** I work on a LoRaWAN soil-sensing system. Today its nodes report through a commercial outdoor gateway that cost about $880. The same SX1302 radio on a Pi 5 costs about $170 in parts, and we would own the whole software stack. This project tests whether a gateway built that way is reliable enough to use. It also covers what this course teaches: a reproducible Buildroot image, userspace access to SPI, I2C and GPIO hardware, and long-running daemons.

**Goals**
1. A Buildroot image for the Pi 5 that builds from a clean clone with one script and boots with networking and SSH.
2. The WM1302 brought up from that image. The Semtech HAL and packet forwarder receive uplinks from a real node on the bench.
3. LoRa Basics Station connected to AWS IoT Core for LoRaWAN, with node uplinks visible in AWS.
4. `gwmon`, a daemon that restarts the forwarder if it dies, feeds `/dev/watchdog`, and serves a status report (uplink count, last packet time, concentrator temperature, uptime) on TCP port 9000.
5. A bench comparison against the existing commercial gateway: packet counts, RSSI and SNR from the same node over the same period.

**Stretch goals** (only if time allows): a read-only root filesystem, and an LTE modem for sites without a network.

### Block diagram

![Hardware and connectivity block diagram](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/block-diagram.svg)

```mermaid
flowchart LR
    node["LoRaWAN soil-sensor node(s)<br/>US915, sub-band 2"]
    ant["915 MHz antenna<br/>5.8 dBi"]
    subgraph gw["Gateway under test"]
        direction LR
        wm["Seeed WM1302 on Pi HAT<br/>SX1302 + SX1250<br/>temperature sensor"]
        subgraph pi["Raspberry Pi 5 · Buildroot Linux"]
            hal["sx1302_hal"]
            bs["LoRa Basics Station"]
            mon["gwmon daemon"]
            wdt["/dev/watchdog"]
        end
    end
    ref["Reference commercial gateway<br/>(for comparison)"]
    net["Ethernet / Wi-Fi<br/>to Internet"]
    aws["AWS IoT Core for LoRaWAN<br/>(LoRaWAN network server)"]
    mqtt["AWS IoT MQTT test client<br/>(verification)"]
    laptop["Dev laptop<br/>SSH, nc to TCP 9000"]
    psu["27 W USB-C PD supply"]
    sd["microSD<br/>(Buildroot sdcard.img)"]

    node -- "LoRa RF" --> ant -- "u.FL" --> wm
    node -. "LoRa RF" .-> ref
    wm -- "SPI0 (spidev0.0)" --> hal
    wm -- "I2C1 (temp sensor)" --> hal
    pi -- "GPIO17, GPIO5 (reset, via libgpiod)" --> wm
    hal --> bs
    mon -- "supervises" --> bs
    mon -- "feeds" --> wdt
    bs -- "WebSocket over TLS" --> net --> aws --> mqtt
    ref --> net
    laptop -- "SSH / status port" --> pi
    psu --> pi
    sd --> pi
```

## Target Build System

Buildroot.

## Hardware Platform

- **Board:** Raspberry Pi 5, 4 GB. The course's supported hardware lists the Raspberry Pi family. The Pi 5 is supported in mainline Buildroot by [`raspberrypi5_defconfig`](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi5_defconfig), with notes in [`board/raspberrypi/readme.txt`](https://github.com/buildroot/buildroot/blob/master/board/raspberrypi/readme.txt). This project starts from that defconfig in a `BR2_EXTERNAL` tree.
- **Concentrator:** [Seeed WM1302 LoRaWAN module, SPI, US915](https://wiki.seeedstudio.com/WM1302_module/) (Semtech SX1302 + SX1250) on the Seeed WM1302 Pi HAT. The HAT also carries a Quectel L76K GNSS receiver with its own antenna.
- **Antennas (915 MHz):** an Antenna Company AC61005 flex antenna for portable development and debugging, and a fiberglass outdoor antenna for range tests and the bench comparison.
- **Cooling:** the official Raspberry Pi 5 Active Cooler, run open-air (no case).
- **Test devices:** a SoilData V2 (Rev 1.9) LoRaWAN soil-sensor node, US915, with PHBV and PMMA sensor probes, and an existing commercial gateway for comparison.
- **Other:** USB-C PD supply (27 W official or a laptop charger), 64 GB PNY microSD, USB microSD reader. Networking is Wi-Fi first (I test while traveling), with a short Ethernet cable as backup. Issue #1's network check was done over Wi-Fi.
- **Sourcing:** I'm supplying all hardware myself. I don't need any boards from the department.

### Hardware on hand

| Gateway: Pi 5 + WM1302 Pi HAT, AC61005 antenna, GNSS antenna | Gateway side view: Active Cooler under the HAT |
|---|---|
| ![Gateway top](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/gateway-top.jpg) | ![Gateway side](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/gateway-side.jpg) |

| SoilData V2 test node, closed | Node electronics (Rev 1.9) | Probe end that goes in the soil |
|---|---|---|
| ![Node closed](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/node-closed.jpg) | ![Node open](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/node-open.jpg) | ![Node side](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/node-side.jpg) |

| SoilData V2 node CAD: enclosure with board | Cross-section (mm): lid, body and board |
|---|---|
| ![V2 CAD isometric](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/node-v2-cad-iso.png) | ![V2 CAD section](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/hardware/node-v2-cad-section.png) |

Four Pi 5 details the build has to handle:
- Current Pi 5 firmware loads `bcm2712-d-rpi-5-b.dtb` on D-stepping boards. Buildroot's `raspberrypi5_defconfig` doesn't install it, and without it our Pi 5 never started Linux, so `aesd_pi5_defconfig` adds it (issue #1).
- The Pi 5 doesn't support the old sysfs GPIO numbering that Semtech's reset script uses (the 40-pin header is the RP1 chip, `gpiochip0`, at sysfs base 569). So `/usr/bin/wm1302-reset.sh` pulses GPIO17 and GPIO5 with libgpiod's `gpioset` instead (issue #2).
- The HAL needs SPI and I2C enabled: the SX1302 is on `/dev/spidev0.0`, and the module's temperature sensor is at 0x39 on `/dev/i2c-1`. `board/pi5/config.txt` sets `dtparam=spi=on` and `dtparam=i2c_arm=on` (issue #2).
- Semtech's tools run `./reset_lgw.sh` from the current directory. The `sx1302-hal` package patches them to find it in PATH and installs a `/usr/bin/reset_lgw.sh` that calls `wm1302-reset.sh` (issue #3).

## Open Source Projects Used

- [Buildroot](https://buildroot.org/), with the Raspberry Pi kernel and firmware it pulls in.
- [Semtech sx1302_hal](https://github.com/Lora-net/sx1302_hal): concentrator HAL, `lora_pkt_fwd` and test utilities. Packaged for Buildroot as `base_external/package/sx1302-hal`, pinned to V2.1.0 (issue #3).
- [LoRa Basics Station](https://github.com/lorabasics/basicstation): the packet forwarder AWS IoT Core for LoRaWAN uses. Its `corecell` platform builds against sx1302_hal. I'll package it for Buildroot.
- [libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/): GPIO character-device access for the concentrator reset. It's already in Buildroot. The image uses libgpiod 1.6, because the Bootlin stable toolchain has 5.4 kernel headers and Buildroot's `libgpiod2` needs 5.10.
- [AWS IoT Core for LoRaWAN](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/connect-iot-lorawan.html) is the cloud network server. It's a hosted service, not open source, and not part of the image.

## Previously Discussed Content

- **Buildroot** (Assignment 4 and later): external tree, custom defconfig, rootfs overlay, post-build script, building from a clean clone.
- **Cross-compiling C with Makefiles** (Assignment 2): `gwmon`, plus the HAL and Basics Station packages.
- **aesdsocket** (Assignments 5–6): `gwmon`'s status server reuses its design. That means a TCP server on port 9000, daemon mode, SIGINT/SIGTERM handling, syslog logging, and a pthread per client.
- **Init scripts with start-stop-daemon** (Assignment 5): start and stop the forwarder and `gwmon` at boot.
- **Valgrind** (Assignment 3): check `gwmon` for leaks.
- The aesdchar kernel driver isn't reused.

## New Content

**Discussed in class but not used in an assignment**
- Device tree and boot configuration: enabling SPI and I2C on the Pi 5 through `config.txt` and dtparams or overlays.
- Networking on the target: Ethernet and Wi-Fi bring-up, time sync, and the CA certificates TLS needs.

**Not discussed in class**
- LoRaWAN, and the SX1302 concentrator driven from userspace over SPI (`spidev`) and I2C (`i2c-dev`).
- GPIO through the libgpiod character-device API.
- LoRa Basics Station, and a TLS WebSocket connection to a cloud LoRaWAN network server with certificate authentication.
- The Linux hardware watchdog API (`/dev/watchdog`).
- Writing Buildroot packages for third-party projects (`.mk` and `Config.in`).
- Keeping gateway credentials out of the image and repo, by provisioning them from the boot partition at first boot.

## Shared Material

This gateway is also the starting point for a gateway at my job (BioSensor Solutions, SoilData soil sensors). I use the company's sensor nodes and AWS account only as test equipment. Bring-up notes I wrote for work, for Raspberry Pi OS, are background reading only. No code from them is reused. Everything specific to this course is new work in this repo during the course: the Buildroot image, the Buildroot packages for sx1302_hal and Basics Station, the libgpiod reset, credential provisioning, `gwmon`, and the comparison tests. This project isn't used for any other course.

**AI use:** I used Claude to help draft planning documents: this page, the issues and the diagram. Any code with LLM help carries the course's comment, linking the shared claude.ai chat sessions. Issue #1 (Buildroot base image): https://claude.ai/code/cshk_01CSAPnyaYmJc1hcbrUg8bScPJ4y3B8gaWrv83AucuEYdA. Issue #2 (SPI, I2C and WM1302 reset): https://claude.ai/code/cshk_01CSAPnvczn7U1rhz8Wn7mvALHP1X5aHUucnKHJGvS8E1v. Issue #3 (sx1302_hal package and `lora_pkt_fwd`): https://claude.ai/code/cshk_01CSAPnwU8kGpRLfK6nchbsXUG2a95em6aXdDoBJsXAhS9. The README's AI use table lists them all.

## Source Code Organization

All source lives in the individual repo, [cu-ecen-aeld/final-project-sawa9885](https://github.com/cu-ecen-aeld/final-project-sawa9885):
- `buildroot/`: Buildroot as a git submodule.
- `base_external/`: the `BR2_EXTERNAL` tree.
  - `configs/aesd_pi5_defconfig`
  - `package/sx1302-hal`: Semtech's HAL, `lora_pkt_fwd` and `util_chip_id`, a `reset_lgw.sh` that calls `wm1302-reset.sh`, and the US915 sub-band 2 `global_conf.json` (issue #3).
  - `package/basicstation`, `package/gwmon` (added in later issues)
  - `board/pi5/`: post-build and post-image scripts, the SD card layout (`genimage.cfg.in`), an example `wpa_supplicant.conf`, and `config.txt` (Buildroot's `config_5.txt` plus SPI and I2C).
  - `rootfs_overlay/`: the SSH public key, the dropbear settings (key-only logins) and init scripts such as `S41wifi`, the `i2c-dev` module list and `wm1302-reset.sh`.
- `gwmon/`: the gateway monitor daemon (C, Makefile).
- `build.sh`, `clean.sh`, `save_config.sh`: build the image from a clean clone, remove the build output, and save `menuconfig` changes.
- `docs/`: the block diagram and test results, such as `docs/issue3-rx-test.md` (concentrator receive test, with RSSI and SNR).

The schedule lives in a separate public repo, [final-project-assignment-pi5-lorawan-gateway](https://github.com/sawa9885/final-project-assignment-pi5-lorawan-gateway), which holds only the GitHub Project. Issues are in the individual repo.

No extra repositories are needed.

## Schedule Page

[Project-Schedule (grouped by Sprint)](https://github.com/users/sawa9885/projects/1/views/1?groupedBy%5BcolumnId%5D=435387974)

## Student Video Demos

TBD (due Dec 2).
