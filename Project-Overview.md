# Project Overview

This page was updated at the end of Sprint 3 (issue #9) to describe what was built. Where the result differs from the first plan, the text says so.

## Overview

**Raspberry Pi 5 LoRaWAN gateway on a custom Buildroot image.**

This project builds an 8-channel LoRaWAN gateway from a Raspberry Pi 5 and a Seeed WM1302 concentrator module (Semtech SX1302). The gateway runs on a custom Buildroot Linux image. It hears uplinks from LoRaWAN soil-sensor nodes and forwards them to AWS IoT Core for LoRaWAN using LoRa Basics Station. A small C daemon, `gwmon`, keeps it running unattended. It starts and supervises Basics Station, feeds the hardware watchdog, and reports gateway health over a TCP socket. A flashed gateway registers itself in AWS the first time it boots, so the only per-gateway step is flashing a card.

**Motivation.** I work on a LoRaWAN soil-sensing system. Today its nodes report through a commercial outdoor gateway that cost about $880. The same SX1302 radio on a Pi 5 costs about $170 in parts, and we would own the whole software stack. This project tests whether a gateway built that way can run unattended. It also covers what this course teaches: a reproducible Buildroot image, userspace access to SPI, I2C and GPIO hardware, and long-running daemons.

**Goals, and what became of them**

| # | Goal | Result |
|---|---|---|
| 1 | A Buildroot image for the Pi 5 that builds from a clean clone with one script and boots with networking and SSH | Done (issues [#1](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/1), [#5](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/5), [#9](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/9)) |
| 2 | The WM1302 brought up from that image. The Semtech HAL and packet forwarder receive uplinks from a real node on the bench | Done (issues [#2](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/2), [#3](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/3), [#12](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/12)) |
| 3 | LoRa Basics Station connected to AWS IoT Core for LoRaWAN, with node uplinks visible in AWS | Done (issue [#4](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/4)) |
| 4 | `gwmon`, a daemon that restarts the forwarder if it dies, feeds `/dev/watchdog`, and serves a status report (uplink count, time since the last uplink, concentrator temperature, uptime) on TCP port 9000 | Done (issues [#6](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/6), [#7](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/7)) |
| 5 | A bench comparison against the existing commercial gateway: packet counts, RSSI and SNR from the same node over the same period | **Not done.** It became a stretch goal, issue [#8](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/8), which was closed as not planned |
| 6 | Added in Sprint 3, following advice from the Nov 18 code review: zero-touch provisioning. Flash a card, power the gateway on, and it registers itself in AWS and connects | Done (issue [#10](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/10)) |

**Stretch goals: none was built.** They are issues with the `stretch goal` label:

- [#8](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/8) Bench comparison with the reference gateway. Closed as not planned.
- [#11](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/11) Sensor readings reach the SoilData API through this gateway.
- [#13](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/13) Publish gateway health to AWS IoT Core.
- [#14](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/14) Read-only root filesystem with a writable data partition.
- [#15](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/15) Remote shell through AWS IoT secure tunneling.

The first plan also named an LTE modem for sites without a network. That was dropped and has no issue.

### Block diagram

![Hardware and connectivity block diagram](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/block-diagram.svg)

```mermaid
flowchart LR
    node["LoRaWAN soil-sensor node<br/>US915, sub-band 2"]
    ant["915 MHz antenna"]
    subgraph gw["Gateway"]
        direction LR
        wm["Seeed WM1302 on Pi HAT<br/>SX1302 + SX1250<br/>STTS751 temperature sensor"]
        subgraph pi["Raspberry Pi 5 · Buildroot 2026.02.3 image"]
            prov["gateway-provision<br/>(first boot only)"]
            mon["gwmon daemon<br/>status on TCP 9000"]
            bs["LoRa Basics Station 2.0.6<br/>(with its own sx1302_hal)"]
            hal["sx1302_hal tools<br/>util_chip_id, lora_pkt_fwd"]
            wdt["/dev/watchdog"]
        end
    end
    sd["microSD<br/>sdcard.img + per-card secret"]
    laptop["Dev laptop<br/>flash-gateway.ps1, SSH, nc to TCP 9000"]
    net["Ethernet / Wi-Fi<br/>to the Internet"]
    fn["Provisioning function<br/>(AWS Lambda)"]
    al["Allow-list of secret fingerprints<br/>(DynamoDB table, a stand-in)"]
    aws["AWS IoT Core for LoRaWAN<br/>(CUPS and LoRaWAN network server)"]
    mqtt["AWS IoT MQTT test client<br/>(verification)"]
    psu["27 W USB-C PD supply"]

    node -- "LoRa RF" --> ant -- "u.FL" --> wm
    wm -- "SPI0 (spidev0.0)" --> bs
    wm -- "I2C1 (temperature)" --> mon
    pi -- "GPIO17, GPIO5 (reset, via libgpiod)" --> wm
    mon -- "starts, supervises, counts uplinks" --> bs
    mon -- "feeds" --> wdt
    hal -- "reads the EUI" --> wm
    prov -- "HTTPS: EUI + secret" --> net
    bs -- "CUPS over HTTPS, LNS over WebSocket/TLS" --> net
    net --> fn
    net --> aws
    fn -- "consume fingerprint" --> al
    fn -- "register gateway, create certificate" --> aws
    aws --> mqtt
    laptop -- "flashes" --> sd
    laptop -- "record fingerprint" --> al
    laptop -- "SSH / status port" --> pi
    sd --> pi
    psu --> pi
```

The first plan's diagram had a reference commercial gateway hearing the same uplinks. That comparison was not run (issue #8), so it is no longer drawn.

## Target Build System

Buildroot, release `2026.02.3` (the `2026.02.x` long-term support branch), as a git submodule. The README's [Buildroot version](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#buildroot-version) section has the commit.

## Hardware Platform

- **Board:** Raspberry Pi 5, 4 GB, Rev 1.1. The course's supported hardware lists the Raspberry Pi family. The Pi 5 is supported in mainline Buildroot by [`raspberrypi5_defconfig`](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi5_defconfig), with notes in [`board/raspberrypi/readme.txt`](https://github.com/buildroot/buildroot/blob/master/board/raspberrypi/readme.txt). This project starts from that defconfig in a `BR2_EXTERNAL` tree.
- **Concentrator:** [Seeed WM1302 LoRaWAN module, SPI, US915](https://wiki.seeedstudio.com/WM1302_module/) (Semtech SX1302 + SX1250) on the Seeed WM1302 Pi HAT. The HAT also carries a Quectel L76K GNSS receiver with its own antenna. The image does not use the GNSS receiver.
- **Antennas (915 MHz):** an Antenna Company AC61005 flex antenna, and a fiberglass outdoor antenna bought for range tests. All tests were on the bench. No range test was run.
- **Cooling:** the official Raspberry Pi 5 Active Cooler, run open-air (no case).
- **Test devices:** a SoilData V2 (Rev 1.9) LoRaWAN soil-sensor node, US915. The commercial gateway for the comparison was not used (issue #8).
- **Other:** USB-C PD supply, 64 GB microSD, USB microSD reader. Issue #1 was checked on Wi-Fi and on Ethernet. Every later test ran on Ethernet. Wi-Fi still works when a `wpa_supplicant.conf` is copied to the card.
- **Sourcing:** I supplied all hardware myself.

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

Pi 5 details the build had to handle:
- With Buildroot's stock `raspberrypi5_defconfig` our Pi 5 never started Linux. The cause is the FAT boot sector: genimage builds the boot filesystem as a separate file, so `mkfs.fat` leaves its "hidden sectors" field at 0, and the board does not boot from it. `genimage.cfg.in` passes `mkfs.fat -h 16384` and lays the card out like Raspberry Pi OS (issue #1). Issue #1 also added `bcm2712-d-rpi-5-b.dtb` and the firmware overlays, thinking the device tree was the fix; the tests of issue #16 showed that neither is needed to boot ([bring-up guide](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/pi5-buildroot-bringup.md)).
- The Pi 5 doesn't support the old sysfs GPIO numbering that Semtech's reset script uses (the 40-pin header is the RP1 chip, `gpiochip0`, at sysfs base 569). So `/usr/bin/wm1302-reset.sh` pulses GPIO17 and GPIO5 with libgpiod's `gpioset` instead (issue #2).
- The HAL needs SPI and I2C enabled: the SX1302 is on `/dev/spidev0.0`, and the module's temperature sensor is at 0x39 on `/dev/i2c-1`. `board/pi5/config.txt` sets `dtparam=spi=on` and `dtparam=i2c_arm=on` (issue #2).
- Semtech's tools run `./reset_lgw.sh` from the current directory. The `sx1302-hal` package patches them to find it in PATH and installs a `/usr/bin/reset_lgw.sh` that calls `wm1302-reset.sh` (issues #3 and #12).
- The Pi 5 here has no RTC battery, so the clock is wrong after a cold boot and TLS fails until NTP has set it. Basics Station and the provisioning client both wait for chronyd first (issues #4, #5 and #10).
- The watchdog is the SoC's `bcm2835-wdt`, at `/dev/watchdog`. `gwmon` sets a 10 s timeout and feeds it every 2 s (issue #6).

## Open Source Projects Used

- [Buildroot](https://buildroot.org/) 2026.02.3, with the Raspberry Pi kernel (6.12) and firmware it pulls in, and these Buildroot packages in the image: BusyBox (init, `ifplugd`, `udhcpc`), eudev, dropbear, chrony, wpa_supplicant, ca-certificates, OpenSSL, curl, jq, i2c-tools and libgpiod.
- [Semtech sx1302_hal](https://github.com/Lora-net/sx1302_hal) V2.1.0: the concentrator HAL, `lora_pkt_fwd` and `util_chip_id`. Packaged for Buildroot as `base_external/package/sx1302-hal` (issue #3). `lora_pkt_fwd` was the receive test of issue #3 and is not started at boot.
- [LoRa Basics Station](https://github.com/lorabasics/basicstation) v2.0.6: the packet forwarder that AWS IoT Core for LoRaWAN accepts. Packaged for Buildroot as `base_external/package/basicstation`, built for its `corecell` platform and linked statically with Station's own patched copy of sx1302_hal V2.1.0 and with [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) 2.28.10 (issue #4).
- [libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/) 1.6: GPIO character-device access for the concentrator reset. Version 1.6 and not 2.x, because the Bootlin stable toolchain has 5.4 kernel headers and Buildroot's `libgpiod2` needs 5.10.
- [AWS IoT Core for LoRaWAN](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/connect-iot-lorawan.html) is the cloud network server. The provisioning function also uses AWS Lambda, DynamoDB and CloudFormation. These are hosted services, not open source, and not part of the image.

## Previously Discussed Content

- **Buildroot** (Assignment 4 and later): external tree, custom defconfig, rootfs overlay, post-build and post-image scripts, building from a clean clone.
- **Cross-compiling C with Makefiles** (Assignment 2): `gwmon`, plus the HAL and Basics Station packages.
- **aesdsocket** (Assignments 5–6): `gwmon`'s status server reuses its design. That means a TCP server on port 9000, daemon mode, SIGINT/SIGTERM handling, syslog logging, and a pthread per client.
- **Init scripts with start-stop-daemon** (Assignment 5): `S99gwmon` starts and stops `gwmon`. Basics Station has no init script of its own: `gwmon` starts it.
- **Valgrind** (Assignment 3): the `gwmon` host test runs under Valgrind with no leaks, and under the address, undefined-behaviour and thread sanitizers.
- The aesdchar kernel driver isn't reused.

## New Content

**Discussed in class but not used in an assignment**
- Device tree and boot configuration: enabling SPI and I2C on the Pi 5 through `config.txt` dtparams, and finding out which device tree file the Pi 5 firmware asks for.
- Networking on the target: Ethernet with BusyBox `ifplugd`, Wi-Fi with wpa_supplicant, time sync with chrony, and the CA certificates TLS needs.

**Not discussed in class**
- LoRaWAN, and the SX1302 concentrator driven from userspace over SPI (`spidev`) and I2C (`i2c-dev`).
- GPIO through the libgpiod character-device tools.
- LoRa Basics Station, and its CUPS and LNS connections (HTTPS and WebSocket over TLS) to a cloud LoRaWAN network server with certificate authentication.
- The Linux hardware watchdog API (`/dev/watchdog`, `WDIOC_SETTIMEOUT`, the magic close).
- Supervising a child process from one `ppoll()` loop: `fork`/`exec`, SIGCHLD, `waitpid`, `timerfd` for restart backoff, and `PR_SET_PDEATHSIG`.
- Writing Buildroot packages for third-party projects (`.mk`, `Config.in`, `.hash`, a patch).
- Keeping gateway credentials out of the image and the repo: files on the boot partition are installed at first boot and deleted there (issue #5).
- Zero-touch provisioning (issue #10): a PowerShell script that writes the card and a per-card secret, a first-boot client on the gateway (shell, `curl`, `jq`), and an AWS Lambda function in Python, deployed with CloudFormation, that registers the gateway and creates its certificate.

## Shared Material

This gateway is also the starting point for a gateway at my job (BioSensor Solutions, SoilData soil sensors). I use the company's sensor node and AWS account only as test equipment. Bring-up notes I wrote for work, for Raspberry Pi OS, are background reading only. No code from them is reused. Everything specific to this course is new work in this repo during the course: the Buildroot image, the Buildroot packages for sx1302_hal and Basics Station, the libgpiod reset, credential provisioning, `gwmon`, and zero-touch provisioning (the flash script, the first-boot client and the provisioning function). This project isn't used for any other course.

The design of issue #10 puts the allow-list of provisioning secrets in the SoilData API, the company's backend. That part was not built and no SoilData code is used: a DynamoDB table in this repo's CloudFormation template stands in for it behind a two-method interface.

**AI use:** I used Claude to help draft planning documents (this page, the issues and the diagram) and to write code and documentation in the repo. Any code with LLM help carries the course's comment, linking the shared chat sessions. The README's [AI use](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#ai-use) table lists the session for each issue.

## Source Code Organization

All source lives in the individual repo, [cu-ecen-aeld/final-project-sawa9885](https://github.com/cu-ecen-aeld/final-project-sawa9885):
- `buildroot/`: Buildroot as a git submodule.
- `base_external/`: the `BR2_EXTERNAL` tree.
  - `configs/aesd_pi5_defconfig`
  - `package/sx1302-hal`: Semtech's HAL, `lora_pkt_fwd` and `util_chip_id`, `wm1302-reset.sh`, a `reset_lgw.sh` that calls it, and the US915 sub-band 2 `global_conf.json`.
  - `package/basicstation`: Basics Station, its `station.conf` and `station-run.sh`.
  - `package/gwmon`: the Buildroot package for `gwmon` and its init script `S99gwmon`.
  - `board/pi5/`: post-build and post-image scripts, the SD card layout (`genimage.cfg.in`), a BusyBox config fragment, an example `wpa_supplicant.conf`, and `config.txt` (Buildroot's `config_5.txt` plus SPI and I2C).
  - `rootfs_overlay/`: the SSH public key, the dropbear settings (key-only logins), the init scripts `S35provision`, `S41ifplugd`, `S41wifi` and `S45gateway-provision`, the first-boot client `gateway-provision`, the chrony and network settings, and the `i2c-dev` module list.
- `gwmon/`: the gateway monitor daemon (C, Makefile) and its host test.
- `provisioning/`: the provisioning function (Python), its CloudFormation template, `deploy.sh` and host tests.
- `scripts/`: `flash-gateway.ps1`, which writes a card and its secret from Windows, and its test.
- `build.sh`, `clean.sh`, `save_config.sh`: build the image from a clean clone, remove the build output, and save `menuconfig` changes.
- `docs/`: the block diagram, the AWS setup steps, and one results page per issue with its logs under `docs/logs/`.
  - [Bring-up guide: Buildroot on a current Raspberry Pi 5 (D0 stepping)](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/pi5-buildroot-bringup.md) (issue #16, extra credit): why Buildroot's stock `raspberrypi5_defconfig` image did not boot our Rev 1.1 board, what fixed it (the FAT boot sector's hidden-sectors field, proven on the board), how to check a board's stepping and bootloader, and what to change.

The schedule lives in a separate public repo, [final-project-assignment-pi5-lorawan-gateway](https://github.com/sawa9885/final-project-assignment-pi5-lorawan-gateway), which holds only the GitHub Project. Issues are in the individual repo.

No extra repositories are needed.

## Schedule Page

[Project-Schedule (grouped by Sprint)](https://github.com/users/sawa9885/projects/1/views/1?groupedBy%5BcolumnId%5D=435387974)

## Student Video Demos

- [Sam Walker Final Project Video](Sam-Walker-Final-Project-Video): the outline of the demo video, with challenges and lessons learned. The video link goes on that page when it is recorded (due Dec 2).
