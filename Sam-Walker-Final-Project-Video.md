# Overview

This page provides an overview of Sam Walker's contribution to the AESD Final Project: a Raspberry Pi 5 LoRaWAN gateway on a custom Buildroot image. It is an individual project, so all of it is my work. The [Project Overview](Project-Overview) page describes the project, and the [README](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md) describes how to build and use it.

## Video Outline

See: **video link to be added** (the video is not recorded yet; it is due with the in-class demo on Dec 2).

The outline below is planned for about 9 minutes. Each step names the result page that has the measured numbers, so the video only has to show the behaviour.

The video demonstrates:

| # | About | What is shown | Backed by |
|---|---|---|---|
| 1 | 0:00, 45 s | **What it is.** The hardware on the bench (Pi 5, WM1302 HAT, antenna, the SoilData test node) and the block diagram: node, concentrator, Basics Station, gwmon, AWS IoT Core for LoRaWAN. | [Project Overview](Project-Overview) |
| 2 | 0:45, 60 s | **One-script build.** `git clone --recursive`, then `./build.sh`, and the resulting `buildroot/output/images/sdcard.img`. The build takes too long to film, so the video shows the start, then the end of the log of the clean-clone build. | [docs/issue9-final-check.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue9-final-check.md) |
| 3 | 1:45, 75 s | **Flash a card.** `scripts\flash-gateway.ps1 -List`, then `-DiskNumber <n>`. The script writes the image, reads it back, puts a random per-card secret on the boot partition and records only the secret's fingerprint in the allow-list. Nothing secret is printed. | [docs/issue10-provisioning.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue10-provisioning.md), section 1 |
| 4 | 3:00, 75 s | **Zero-touch first boot.** The card goes into the Pi, Ethernet in, power on. Nothing is typed. The AWS console's gateway list shows `gateway-<EUI>` as Connected about 40 s after power-on. Then, over SSH, `grep gateway-provision /var/log/messages` shows what the first boot did. | docs/issue10-provisioning.md, section 3 |
| 5 | 4:15, 60 s | **Gateway health on TCP 9000.** `nc <pi-address> 9000` from the laptop prints one status line: uptime, watchdog state, Station state and restart count, uplink count, time since the last uplink, concentrator temperature. | [docs/issue7-gwmon-v2.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue7-gwmon-v2.md) |
| 6 | 5:15, 60 s | **An uplink reaches AWS.** The test node sends an uplink. The AWS IoT MQTT test client shows the message with this gateway's EUI, RSSI and SNR in its metadata, and `uplinks` in the status line goes up by one. | [docs/issue4-basicstation-aws.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue4-basicstation-aws.md), section 3 |
| 7 | 6:15, 75 s | **gwmon restarts Basics Station.** `kill -9 $(pidof station)` on the Pi. `grep gwmon /var/log/messages` shows the exit and the restart, the status line shows `station_restarts=1`, and Station is connected again a few seconds later. | docs/issue7-gwmon-v2.md, "`kill -9` of Station" |
| 8 | 7:30, 60 s | **The watchdog resets a dead gateway.** `kill -9 $(pidof gwmon)`. About 10 s later the Pi resets by itself, boots, and is Connected again with nobody touching it. | [docs/issue6-gwmon.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue6-gwmon.md) |
| 9 | 8:30, 30 s | **What was not built.** The stretch goals (bench comparison with the commercial gateway, read-only root filesystem, health published to AWS, remote shell, the path into the SoilData API), and the two or three challenges below that cost the most time. | [Project Overview](Project-Overview) |

Notes for recording:

- The in-class demo runs on a phone hotspot, with the Pi on Wi-Fi. [docs/demo-day.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/demo-day.md) has the rehearsal, what may fail on Wi-Fi, the fallbacks and the demo-day checklist.

- The Pi in the demo is already registered in AWS from the issue #10 tests. A freshly flashed card gives the same gateway record a new certificate, so step 4 still shows a first boot that asks the provisioning function, but the gateway's name is already in the console's list before the boot. The video should say so.
- The test node only transmits when it is triggered, and it transmits at 0 dBm because of a fault on that board. Its RSSI is not a range figure.
- No secret, key, certificate, Wi-Fi detail, AWS account number or endpoint host name may be on screen. Station's log and the AWS console both show account-specific endpoint names: crop or blur them.

### Challenges

My most difficult challenges when implementing this project were:

1. **The Pi 5 never started Linux with the stock Buildroot configuration.** The image built, but Linux never started on the board: the root filesystem's mount count stayed 0. My first explanation, the SD card's partition layout, was wrong, and a commit message still says it was the fix. The real cause was found by comparing with a Raspberry Pi OS card that did boot: the firmware on a D-stepping Pi 5 asks for `bcm2712-d-rpi-5-b.dtb`, and `raspberrypi5_defconfig` does not install a file of that name. (Issue #1, README "Buildroot version".)
2. **Resetting the concentrator, and knowing when the reset happens.** Semtech's reset script uses sysfs GPIO numbers, which do not work on the Pi 5, where the 40-pin header is the RP1 chip. The reset had to be rewritten with libgpiod, and with libgpiod 1.6, because the toolchain's kernel headers are too old for 2.x. Semtech's tools also expect `reset_lgw.sh` in the current directory, which needed a patch. The Sprint 1 code review then asked a question I could not answer at once: when does the reset run during boot? Working that out showed that no init script does it; the programs that open the concentrator do, twice per boot. (Issues #2, #3 and #12, README "Boot order".)
3. **Time before TLS.** The Pi has no RTC battery here, so after a cold boot the clock is wrong until NTP sets it, and a TLS connection made before that fails on the server certificate's dates. Basics Station and the provisioning client both have to wait for chronyd, and the wait has to end if the network never comes. Along the way `eth0` turned out to be configured only once at boot, so a pulled cable left the old address and default route in place until `ifplugd` took over. (Issues #4 and #5.)
4. **Packaging Basics Station for Buildroot.** Upstream's makefiles `git clone` their dependencies during the build, which a reproducible Buildroot build must not do. The package downloads Station, its sx1302_hal and Mbed TLS as hash-checked Buildroot downloads, and links them statically, because Station needs its own patched copy of the HAL and the Mbed TLS 2.x API, which Buildroot's Mbed TLS 3.6 no longer has. (Issue #4.)
5. **Supervising Basics Station without hiding failures or looping forever.** Station's `--daemon` mode forks a daemon of its own that restarts its worker, which hides every exit from a supervisor, so it runs in the foreground as gwmon's child. The supervision had to live in the same `ppoll()` loop that feeds the watchdog, or a hung supervisor would never be reset. A gateway with no credentials must not count as a failure, or an unprovisioned gateway would reboot every minute. And a fault that survives a reboot gives a reboot loop, which needed a way out (`gwmon.disable` on the boot partition). (Issues #6 and #7.)
6. **Zero-touch provisioning.** Basics Station has a bootstrap mechanism of its own that looked like the obvious choice. Reading its source showed three problems: it needs a binary reply format, it retries at a fixed interval, and it comes back to its boot credentials after a long outage, so a provisioned gateway would send its secret again. A short first-boot script replaced it. Two more surprises: WSL2 cannot open the PC's card reader, so the flash script had to be PowerShell, and AWS creates a second certificate for a gateway at its first connection, so revoking a gateway takes both. (Issue #10.)

### Lessons Learned

The most important topics I learned from this project were:

1. **How a Pi 5 boots, and how to debug a board that shows nothing.** Which device tree the firmware asks for, what `config.txt` and the overlays do, and that comparing with a known-good card finds the difference faster than guessing. Also: write down which fix was the real one, because the first explanation can be wrong.
2. **Writing Buildroot packages for third-party code.** `.mk`, `Config.in`, `.hash` and patches; replacing a project's own download steps; static linking when a project needs its own versions of its dependencies; and why a script belongs in the package that uses it and not in the rootfs overlay (the Sprint 1 review, issue #12).
3. **The Linux watchdog API and what makes a watchdog meaningful.** Timeout, feeding and the magic close, and that the feed must come from the loop that does the real work. A watchdog fed by a separate thread or timer only proves that the thread is alive.
4. **Process supervision in C.** `fork`/`exec`, SIGCHLD with `ppoll()` and a blocked signal mask so that no exit is missed, `timerfd` for backoff, `PR_SET_PDEATHSIG`, close-on-exec, and deciding what counts as a failure (a short run) and what does not (nothing to run, or the network being down).
5. **Boot ordering is about dependencies, not script numbers.** The init scripts only start daemons; the DHCP lease and the clock arrive later in the background. Anything that needs the network, the time or the concentrator has to wait for it itself and has to cope with it never arriving.
6. **Keeping secrets out by design.** Credentials come from the boot partition or from the provisioning function, never from the image or the repo. The PC keeps only a fingerprint, the function logs only the first characters of it, and committed logs have the account-specific names replaced.
7. **Read the upstream source before building on a feature.** The Basics Station bootstrap decision, the meaning of Station's `RX` log lines that gwmon counts, and the Pi's watchdog driver were all settled by reading the source, not the documentation.
8. **A definition of done should say how it is measured, and the results should say what was not measured.** Several issues were verified by copying files onto a running card instead of flashing the image. Each result page says so, and the clean-clone build and flash were left as a check of their own at the end (issue #9).
