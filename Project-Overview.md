# Project Overview

This page describes what was delivered at the end of the course. Work that was planned but not finished is listed only under [Future Work](#future-work).

## Overview

**Raspberry Pi 5 LoRaWAN gateway on a custom Buildroot image.**

This project builds an 8-channel LoRaWAN gateway from a Raspberry Pi 5 and a Seeed WM1302 concentrator module (Semtech SX1302). The gateway runs a custom Buildroot Linux image. It hears uplinks from LoRaWAN soil-sensor nodes and forwards them to AWS IoT Core for LoRaWAN with LoRa Basics Station. A C daemon, `gwmon`, keeps it running unattended: it starts and supervises Basics Station, feeds the hardware watchdog, reports gateway health on a TCP port and publishes the same report to AWS IoT Core. A flashed card registers the gateway in AWS at its first boot, so the only per-gateway step is flashing a card, and a support engineer can open an SSH session to the gateway through AWS IoT secure tunneling without any open port on its network.

**Motivation.** I work on a LoRaWAN soil-sensing system. Its nodes report through a commercial outdoor gateway that cost about $880. The same SX1302 radio on a Pi 5 costs about $170 in parts, and we would own the whole software stack. This project tests whether a gateway built that way can run unattended. It also covers what this course teaches: a reproducible Buildroot image, userspace access to SPI, I2C and GPIO hardware, and long-running daemons.

### What was delivered

| Feature | Issues |
|---|---|
| A Buildroot image for the Pi 5 that builds from a clean clone with `./build.sh` and boots with Ethernet, Wi-Fi (from a file on the card) and SSH with key-only logins. A fresh clone built in 37 minutes with no download cache | [#1](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/1), [#5](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/5), [#9](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/9) |
| The WM1302 brought up from the image: SPI and I2C, a libgpiod reset for the Pi 5, Semtech's HAL packaged for Buildroot, and node uplinks received with RSSI and SNR | [#2](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/2), [#3](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/3), [#12](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/12) |
| LoRa Basics Station packaged for Buildroot and connected to AWS IoT Core for LoRaWAN; a node's uplink shows in AWS with this gateway in its metadata; reconnects after the Ethernet cable is pulled | [#4](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/4) |
| `gwmon`: TCP status server on port 9000 and hardware watchdog (version 1), then supervision of Basics Station with restart backoff, and gateway health in the status line: uplinks, time since the last uplink, concentrator temperature, restart count (version 2) | [#6](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/6), [#7](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/7) |
| Zero-touch provisioning: `flash-gateway.ps1` writes the card and a per-card secret; at first boot the gateway asks a provisioning function in AWS, which registers it and returns its certificate. Connected about 30 s after power-on, with nothing typed | [#10](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/10) |
| Gateway health published to AWS IoT Core every 5 minutes (gwmon 2.1), with its own certificate; the publish can never delay the watchdog | [#13](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/13) |
| Remote shell through AWS IoT secure tunneling: the AWS IoT Device Client, built for tunneling only, runs with its own certificate; SSH to the gateway worked from a laptop on another network | [#15](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/15) |
| A bring-up guide for Buildroot on a current Pi 5, with each fix reproduced on the board | [#16](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/16) |
| `scripts/register-node.sh`, which registers a LoRaWAN node in AWS (the key from a hidden prompt, never printed), and `scripts/station-log-node.sh`. Tested on the host and against AWS with a throwaway device | [#11](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/11) (closed as not planned: see Future Work) |

The whole delivered set was checked together on 2026-11-21: one image with all of the above, flashed to a card, booted with nothing typed, provisioned itself, connected to AWS, published its health report, connected its tunnel client, and passed one uplink from the test node to AWS ([docs/issue9-final-check.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue9-final-check.md)).

**Read-only root filesystem (issue [#14](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/14)):** not delivered. The issue is closed as not planned, and it is listed under [Future Work](#future-work).

### Block diagram

![Hardware and connectivity block diagram](https://raw.githubusercontent.com/cu-ecen-aeld/final-project-sawa9885/main/docs/block-diagram.svg)

The drawing above and the diagram below show the same delivered gateway: the hardware, Basics Station, gwmon with its health report, zero-touch provisioning and the secure-tunneling client.

```mermaid
flowchart LR
    node["LoRaWAN soil-sensor node<br/>US915, sub-band 2"]
    ant["915 MHz antenna"]
    subgraph gw["Gateway"]
        direction LR
        wm["Seeed WM1302 on Pi HAT<br/>SX1302 + SX1250<br/>STTS751 temperature sensor"]
        subgraph pi["Raspberry Pi 5 · Buildroot 2026.02.3 image"]
            prov["gateway-provision<br/>(first boot only)"]
            mon["gwmon 2.1<br/>status on TCP 9000<br/>health report via mosquitto_pub"]
            bs["LoRa Basics Station 2.0.6<br/>(with its own sx1302_hal)"]
            hal["sx1302_hal tools<br/>util_chip_id, lora_pkt_fwd"]
            tun["AWS IoT Device Client<br/>(secure tunneling only)"]
            wdt["/dev/watchdog"]
        end
    end
    sd["microSD<br/>sdcard.img + per-card secret"]
    laptop["Dev laptop<br/>flash-gateway.ps1, SSH, nc to TCP 9000"]
    net["Ethernet / Wi-Fi<br/>to the Internet"]
    fn["Provisioning function<br/>(AWS Lambda)"]
    al["Allow-list of secret fingerprints<br/>(DynamoDB table)"]
    aws["AWS IoT Core for LoRaWAN<br/>(CUPS and LoRaWAN network server)"]
    iot["AWS IoT Core<br/>(MQTT, secure tunneling)"]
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
    mon -- "health report, MQTT over TLS" --> net
    tun -- "tunnel to SSH, over TLS" --> net
    net --> fn
    net --> aws
    net --> iot
    fn -- "consume fingerprint" --> al
    fn -- "register gateway, create certificate" --> aws
    aws --> mqtt
    iot --> mqtt
    laptop -- "flashes" --> sd
    laptop -- "records fingerprint" --> al
    laptop -- "SSH / status port" --> pi
    sd --> pi
    psu --> pi
```

## Target Build System

Buildroot, release `2026.02.3` (the `2026.02.x` long-term support branch), as a git submodule. The README's [Buildroot version](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#buildroot-version) section has the commit.

## Hardware Platform

- **Board:** Raspberry Pi 5, 4 GB, Rev 1.1. The course's supported hardware lists the Raspberry Pi family. The Pi 5 is supported in mainline Buildroot by [`raspberrypi5_defconfig`](https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi5_defconfig), with notes in [`board/raspberrypi/readme.txt`](https://github.com/buildroot/buildroot/blob/master/board/raspberrypi/readme.txt). This project starts from that defconfig in a `BR2_EXTERNAL` tree.
- **Concentrator:** [Seeed WM1302 LoRaWAN module, SPI, US915](https://wiki.seeedstudio.com/WM1302_module/) (Semtech SX1302 + SX1250) on the Seeed WM1302 Pi HAT. The HAT also carries a GNSS receiver, which the image does not use.
- **Antenna:** a 915 MHz Antenna Company AC61005 flex antenna. All tests were on the bench.
- **Cooling:** the official Raspberry Pi 5 Active Cooler, run open-air (no case).
- **Test device:** a SoilData V2 (Rev 1.9) LoRaWAN soil-sensor node, US915, triggered over its USB serial port.
- **Other:** 27 W USB-C PD supply, 64 GB microSD cards, USB microSD reader. The gateway was tested on Ethernet. Wi-Fi was checked in issues #1 and #5 on a home network, and on 2026-12-01 the gateway ran on Wi-Fi alone on a phone hotspot (see [Future Work](#future-work) for what that check did not cover).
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
- With Buildroot's stock `raspberrypi5_defconfig` our Pi 5 never started Linux. The cause is a missing firmware overlay: this board has the newer D0 chip, which needs `overlays/bcm2712d0.dtbo` on the boot partition, and the stock configuration installs no overlays (Buildroot [issue #59](https://gitlab.com/buildroot.org/buildroot/-/issues/59), still open). I sent the one-line fix to the Buildroot mailing list on 2026-12-02 ([patch](https://lists.buildroot.org/pipermail/buildroot/2026-December/817808.html)); it is not reviewed or merged yet. Our configuration sets `BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS=y`. Issue #1 also changed the card layout and added `bcm2712-d-rpi-5-b.dtb`, and issue #16 wrongly blamed the FAT boot sector's "hidden sectors" field; a retest on 2026-12-02, one change per card, showed that neither the layout, that field nor the extra device tree matters ([bring-up guide](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/pi5-buildroot-bringup.md)).
- The Pi 5 doesn't support the old sysfs GPIO numbering that Semtech's reset script uses (the 40-pin header is the RP1 chip, `gpiochip0`, at sysfs base 569). So `/usr/bin/wm1302-reset.sh` pulses GPIO17 and GPIO5 with libgpiod's `gpioset` instead (issue #2).
- The HAL needs SPI and I2C enabled: the SX1302 is on `/dev/spidev0.0`, and the module's temperature sensor is at 0x39 on `/dev/i2c-1`. `board/pi5/config.txt` sets `dtparam=spi=on` and `dtparam=i2c_arm=on` (issue #2).
- Semtech's tools run `./reset_lgw.sh` from the current directory. The `sx1302-hal` package patches them to find it in PATH and installs a `/usr/bin/reset_lgw.sh` that calls `wm1302-reset.sh` (issues #3 and #12).
- The Pi 5 here has no RTC battery, so the clock is wrong after a cold boot and TLS fails until NTP has set it. Basics Station and the provisioning client both wait for chronyd first (issues #4, #5 and #10).
- The watchdog is the SoC's `bcm2835-wdt`, at `/dev/watchdog`. `gwmon` sets a 10 s timeout and feeds it every 2 s (issue #6).

## Open Source Projects Used

- [Buildroot](https://buildroot.org/) 2026.02.3, with the Raspberry Pi kernel (6.12) and firmware it pulls in, and these Buildroot packages in the image: BusyBox (init, `ifplugd`, `udhcpc`), eudev, dropbear, chrony, wpa_supplicant, ca-certificates, OpenSSL, curl, jq, i2c-tools, libgpiod and the Mosquitto client.
- [Semtech sx1302_hal](https://github.com/Lora-net/sx1302_hal) V2.1.0: the concentrator HAL, `lora_pkt_fwd` and `util_chip_id`. Packaged for Buildroot as `base_external/package/sx1302-hal` (issue #3). `lora_pkt_fwd` was the receive test of issue #3 and is not started at boot.
- [LoRa Basics Station](https://github.com/lorabasics/basicstation) v2.0.6: the packet forwarder that AWS IoT Core for LoRaWAN accepts. Packaged for Buildroot as `base_external/package/basicstation`, built for its `corecell` platform and linked statically with Station's own patched copy of sx1302_hal V2.1.0 and with [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) 2.28.10 (issue #4).
- [libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/) 1.6: GPIO character-device access for the concentrator reset. Version 1.6 and not 2.x, because the Bootlin stable toolchain has 5.4 kernel headers and Buildroot's `libgpiod2` needs 5.10.
- [Eclipse Mosquitto](https://mosquitto.org/) 2.0, only its `mosquitto_pub` client (the broker is turned off): sends gwmon's health report to AWS IoT Core (issue #13).
- [AWS IoT Device Client](https://github.com/awslabs/aws-iot-device-client) v1.10.1 with the [AWS IoT Device SDK for C++ v2](https://github.com/aws/aws-iot-device-sdk-cpp-v2) v1.30.3, built for secure tunneling only and packaged for Buildroot as `base_external/package/aws-iot-device-client` and `aws-iot-device-sdk-cpp-v2` (issue #15). On the laptop side, AWS's [localproxy](https://github.com/aws-samples/aws-iot-securetunneling-localproxy).
- [AWS IoT Core for LoRaWAN](https://docs.aws.amazon.com/iot-wireless/latest/developerguide/connect-iot-lorawan.html) is the cloud network server. The provisioning function also uses AWS Lambda, DynamoDB and CloudFormation; the health report and the remote shell use AWS IoT Core's MQTT broker and secure tunneling. These are hosted services, not open source, and not part of the image.

## Previously Discussed Content

- **Buildroot** (Assignment 4 and later): external tree, custom defconfig, rootfs overlay, post-build and post-image scripts, building from a clean clone.
- **Cross-compiling C with Makefiles** (Assignment 2): `gwmon`, plus the HAL, Basics Station and Device Client packages.
- **aesdsocket** (Assignments 5–6): `gwmon`'s status server reuses its design. That means a TCP server on port 9000, daemon mode, SIGINT/SIGTERM handling, syslog logging, and a pthread per client.
- **Init scripts with start-stop-daemon** (Assignment 5): `S99gwmon` starts and stops `gwmon`, and `S99tunnel` the tunneling client. Basics Station has no init script of its own: `gwmon` starts it.
- **Valgrind** (Assignment 3): the `gwmon` host test runs under Valgrind with no leaks, and under the address, undefined-behaviour and thread sanitizers.
- The aesdchar kernel driver isn't reused.

## New Content

**Discussed in class but not used in an assignment**
- Device tree and boot configuration: enabling SPI and I2C on the Pi 5 through `config.txt` dtparams, and finding out what the Pi 5 firmware needs to boot.
- Networking on the target: Ethernet with BusyBox `ifplugd`, Wi-Fi with wpa_supplicant, time sync with chrony, and the CA certificates TLS needs.

**Not discussed in class**
- LoRaWAN, and the SX1302 concentrator driven from userspace over SPI (`spidev`) and I2C (`i2c-dev`).
- GPIO through the libgpiod character-device tools.
- LoRa Basics Station, and its CUPS and LNS connections (HTTPS and WebSocket over TLS) to a cloud LoRaWAN network server with certificate authentication.
- The Linux hardware watchdog API (`/dev/watchdog`, `WDIOC_SETTIMEOUT`, the magic close).
- Supervising child processes from one `ppoll()` loop: `fork`/`exec`, SIGCHLD, `waitpid`, `timerfd` for restart backoff, `PR_SET_PDEATHSIG`, and a time limit on the health publisher so it can never delay the watchdog feed.
- Writing Buildroot packages for third-party projects (`.mk`, `Config.in`, `.hash`, patches), including a C++ project with its SDK.
- Keeping credentials out of the image and the repo: files on the boot partition are installed at first boot and deleted there (issue #5).
- Zero-touch provisioning (issue #10): a PowerShell script that writes the card and a per-card secret, a first-boot client on the gateway (shell, `curl`, `jq`), and an AWS Lambda function in Python, deployed with CloudFormation, that registers the gateway and creates its certificate.
- MQTT over TLS with a client certificate per function (issue #13), and remote access without an open port through AWS IoT secure tunneling (issue #15).

## Shared Material

This gateway is also the starting point for a gateway at my job (BioSensor Solutions, SoilData soil sensors). I use the company's sensor node and AWS account only as test equipment. Bring-up notes I wrote for work, for Raspberry Pi OS, are background reading only. No code from them is reused. Everything specific to this course is new work in this repo during the course: the Buildroot image and its packages, the libgpiod reset, credential provisioning, `gwmon`, zero-touch provisioning, the health report, the tunneling client package and the scripts. This project isn't used for any other course.

Two parts of the design point at the company's existing, private software, and neither uses any of its code: the allow-list of provisioning secrets is a DynamoDB table in this repo standing in for the company backend (issue #10), and issue #11's node registration script prepares a node for that backend without sending anything to it.

**AI use:** I used Claude to help draft planning documents (this page, the issues and the diagram) and to write code and documentation in the repo. Any code with LLM help carries the course's comment, linking the shared chat sessions. The README's [AI use](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md#ai-use) table lists the session for each issue.

## Source Code Organization

All source lives in the individual repo, [cu-ecen-aeld/final-project-sawa9885](https://github.com/cu-ecen-aeld/final-project-sawa9885):
- `buildroot/`: Buildroot as a git submodule.
- `base_external/`: the `BR2_EXTERNAL` tree.
  - `configs/aesd_pi5_defconfig`
  - `package/sx1302-hal`: Semtech's HAL, `lora_pkt_fwd` and `util_chip_id`, `wm1302-reset.sh`, a `reset_lgw.sh` that calls it, and the US915 sub-band 2 `global_conf.json`.
  - `package/basicstation`: Basics Station, its `station.conf` and `station-run.sh`.
  - `package/gwmon`: the Buildroot package for `gwmon`, its init script `S99gwmon` and the health publisher `gwmon-publish.sh`.
  - `package/aws-iot-device-client`, `package/aws-iot-device-sdk-cpp-v2`: the secure-tunneling client, its init script `S99tunnel` and `tunnel-run.sh`.
  - `board/pi5/`: post-build and post-image scripts, the SD card layout (`genimage.cfg.in`), a BusyBox config fragment, an example `wpa_supplicant.conf`, and `config.txt` (Buildroot's `config_5.txt` plus SPI and I2C).
  - `rootfs_overlay/`: the SSH public key, the dropbear settings (key-only logins), the init scripts `S35provision`, `S41ifplugd`, `S41wifi` and `S45gateway-provision`, the first-boot client `gateway-provision`, the chrony and network settings, and the `i2c-dev` module list.
- `gwmon/`: the gateway monitor daemon (C, Makefile) and its host tests.
- `provisioning/`: the provisioning function (Python), its CloudFormation template, `deploy.sh` and host tests.
- `scripts/`: `flash-gateway.ps1`, which writes a card and its secret from Windows; `create-health-thing.sh`, the health publisher's AWS identity; `register-node.sh` and `station-log-node.sh` (issue #11); `demo/`, to find the gateway on a network and trigger the test node; `pi5-bringup/` (issue #16); and their tests under `scripts/test/`.
- `build.sh`, `clean.sh`, `save_config.sh`: build the image from a clean clone, remove the build output, and save `menuconfig` changes.
- `docs/`: the block diagram, the AWS setup steps, the [Pi 5 bring-up guide](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/pi5-buildroot-bringup.md) (issue #16), the [demo-day checklist](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/demo-day.md), and one results page per issue with its logs under `docs/logs/`.

The schedule lives in a separate public repo, [final-project-assignment-pi5-lorawan-gateway](https://github.com/sawa9885/final-project-assignment-pi5-lorawan-gateway), which holds only the GitHub Project. Issues are in the individual repo.

No extra repositories are needed.

## Future Work

Planned or started, and not part of what was delivered:

- **Bench comparison with the commercial gateway** ([#8](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/8), closed as not planned): packet counts, RSSI and SNR from the same nodes over 24 hours. No reference gateway was available.
- **Readings into the company's backend** ([#11](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/11), closed as not planned): a node registered with `register-node.sh` sending a reading that ends up in the company's dashboard through this gateway. The script is delivered; the delivery into the backend was not done, because it would have meant changing production software for a course test.
- **Read-only root filesystem with a writable data partition** ([#14](https://github.com/cu-ecen-aeld/final-project-sawa9885/issues/14), closed as not planned): started, but never flashed and tested, so it is not in the delivered image.
- **More testing on a phone hotspot.** The demo rehearsal on 2026-12-01 ran the gateway on Wi-Fi alone on a phone hotspot: it connected to AWS about 35 s after boot, passed one uplink, and recovered from `kill -9` of Basics Station and of gwmon. That was one session on one phone. The secure tunnel was not tried on the hotspot, and no long run was made. [docs/demo-day.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/demo-day.md) lists what may fail and the fixes to try.
- **More than one node, and range.** Every test used one node on the bench, transmitting at 0 dBm because of a fault on that board. No range test and no test with many nodes was run.
- **The GNSS receiver** on the HAT is not used; the gateway has no GPS time or position.
- **An LTE modem** for sites without a network, named in the first plan, was dropped early.

## Schedule Page

[Project-Schedule (grouped by Sprint)](https://github.com/users/sawa9885/projects/1/views/1?groupedBy%5BcolumnId%5D=435387974)

## Student Video Demos

- [Sam Walker Final Project Video](Sam-Walker-Final-Project-Video): the outline of the demo video, with challenges and lessons learned. Video: [Google Drive](https://drive.google.com/file/d/1vPYsMbhy14OLlNjyHbjxTDFK4jeH1ogs/view) (CU sign-in).
