# Overview

This page provides an overview of Sam Walker's contribution to the AESD Final Project: a Raspberry Pi 5 LoRaWAN gateway on a custom Buildroot image. It is an individual project, so all of it is my work. The [Project Overview](Project-Overview) page describes the project, and the [README](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/README.md) describes how to build and use it.

## Video Outline

See: **[Final project video on Google Drive](https://drive.google.com/file/d/1vPYsMbhy14OLlNjyHbjxTDFK4jeH1ogs/view)** (about 5 minutes; sign in with a CU account to watch).

The video is about 5 minutes. Each step names the result page that has the measured numbers, so the video only has to show the behaviour.

The video demonstrates:

| # | Starts at | What is shown | Backed by |
|---|---|---|---|
| 1 | 0:00 | **What it is.** The hardware: the Pi 5, the WM1302 HAT with its antenna, and the SoilData node used as the test transmitter. The Pi runs a Buildroot image and is connected only to a phone hotspot. | [Project Overview](Project-Overview) |
| 2 | 0:44 | **How it fits together.** The block diagram: node, concentrator, Basics Station, AWS IoT Core for LoRaWAN, and gwmon, which supervises Basics Station, feeds the hardware watchdog and reports health on TCP port 9000. | [Project Overview](Project-Overview) |
| 3 | 1:07 | **One-script build.** `git clone --recursive`, then `./build.sh`, gives one SD card image. The clean-clone build with no cache downloaded 49 packages and took 37 minutes. | [docs/issue9-final-check.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue9-final-check.md) |
| 4 | 1:24 | **Flashing and zero-touch first boot.** `scripts\flash-gateway.ps1` writes the image, reads it back and puts a random per-card secret on the boot partition. On first boot the gateway sends that secret once and gets its own certificate. Nothing is typed on the Pi, and no credentials are in the image or the repository. | [docs/issue10-provisioning.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue10-provisioning.md) |
| 5 | 1:44 | **The test setup.** The phone hotspot, the Pi with its antenna, and the node on the laptop's USB port. | [docs/demo-day.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/demo-day.md) |
| 6 | 2:45 | **Gateway health on TCP 9000.** `scripts\demo\find-gateway.ps1` scans the hotspot and prints gwmon's status line: uptime, watchdog active, Station running with no restarts, no uplinks yet. | [docs/issue7-gwmon-v2.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue7-gwmon-v2.md) |
| 7 | 3:02 | **An uplink reaches AWS.** The node is told to send one uplink. The AWS IoT MQTT test client shows the message with this gateway's EUI, RSSI and SNR, and `uplinks` in the status line goes from 0 to 1. | [docs/issue4-basicstation-aws.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue4-basicstation-aws.md), section 3 |
| 8 | 3:32 | **gwmon restarts Basics Station.** `kill -9 $(pidof station)` on the Pi. gwmon's log shows the exit and the restart one second later, and the status line shows `station_restarts=1`. | docs/issue7-gwmon-v2.md, "`kill -9` of Station" |
| 9 | 3:51 | **The watchdog resets a dead gateway.** `kill -9 $(pidof gwmon)`. The board resets itself about 10 s later. The scan finds nothing while it reboots, then the gateway answers again with an uptime of 42 s, with nobody touching it. | [docs/issue6-gwmon.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue6-gwmon.md) |
| 10 | 4:13 | **The health report in AWS.** The report gwmon published right after that reboot, in the MQTT test client: uptime 43 s, watchdog active, Station running. | [docs/issue13-health.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue13-health.md) |
| 11 | 4:27 | **Also built, not built, and the two hardest problems.** Built but not shown: a remote shell through an AWS secure tunnel (issue #15). Not built: readings into the company backend and a read-only root filesystem. Then challenges 1 and 3 below. | [Project Overview](Project-Overview), [docs/issue15-secure-tunnel.md](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/issue15-secure-tunnel.md) |

Notes on how the video was made:

- Steps 6 to 10 are one live run on 2026-12-02, with the Pi on Wi-Fi alone on a phone hotspot. The video shows screenshots from the screen recordings of that run, with the narration recorded afterwards.
- About a minute of waiting is cut in step 9, between the reset and the gateway answering again. The narration says so.
- In step 7 the first attempt to reach the node failed because its USB serial port was not connected. The video shows the second attempt.
- The test node only transmits when it is triggered, and it transmits at 0 dBm because of a fault on that board. Its RSSI is not a range figure.
- No key, certificate, AWS account number or endpoint host name is on screen.

### Challenges

My most difficult challenges when implementing this project were:

1. **The Pi 5 never started Linux with the stock Buildroot configuration.** The image built, but Linux never started on the board: the root filesystem's mount count stayed 0. Comparing with a Raspberry Pi OS card that did boot led to three changes in issue #1 at once: a Pi OS-style card layout, an extra D0 device tree, and the firmware overlays. At the time I took the device tree for the fix. Taking each change out again, in issue #16, showed otherwise: the board boots without the extra device tree and without the overlays, and fails only when the FAT boot sector's "hidden sectors" field is 0, which genimage leaves it at unless `mkfs.fat` is given `-h`. ([Bring-up guide](https://github.com/cu-ecen-aeld/final-project-sawa9885/blob/main/docs/pi5-buildroot-bringup.md), README "Buildroot version".)
2. **Resetting the concentrator, and knowing when the reset happens.** Semtech's reset script uses sysfs GPIO numbers, which do not work on the Pi 5, where the 40-pin header is the RP1 chip. The reset had to be rewritten with libgpiod, and with libgpiod 1.6, because the toolchain's kernel headers are too old for 2.x. Semtech's tools also expect `reset_lgw.sh` in the current directory, which needed a patch. The Sprint 1 code review then asked a question I could not answer at once: when does the reset run during boot? Working that out showed that no init script does it; the programs that open the concentrator do, twice per boot. (Issues #2, #3 and #12, README "Boot order".)
3. **Time before TLS.** The Pi has no RTC battery here, so after a cold boot the clock is wrong until NTP sets it, and a TLS connection made before that fails on the server certificate's dates. Basics Station and the provisioning client both have to wait for chronyd, and the wait has to end if the network never comes. Along the way `eth0` turned out to be configured only once at boot, so a pulled cable left the old address and default route in place until `ifplugd` took over. (Issues #4 and #5.)
4. **Packaging Basics Station for Buildroot.** Upstream's makefiles `git clone` their dependencies during the build, which a reproducible Buildroot build must not do. The package downloads Station, its sx1302_hal and Mbed TLS as hash-checked Buildroot downloads, and links them statically, because Station needs its own patched copy of the HAL and the Mbed TLS 2.x API, which Buildroot's Mbed TLS 3.6 no longer has. (Issue #4.)
5. **Supervising Basics Station without hiding failures or looping forever.** Station's `--daemon` mode forks a daemon of its own that restarts its worker, which hides every exit from a supervisor, so it runs in the foreground as gwmon's child. The supervision had to live in the same `ppoll()` loop that feeds the watchdog, or a hung supervisor would never be reset. A gateway with no credentials must not count as a failure, or an unprovisioned gateway would reboot every minute. And a fault that survives a reboot gives a reboot loop, which needed a way out (`gwmon.disable` on the boot partition). (Issues #6 and #7.)
6. **Zero-touch provisioning.** Basics Station has a bootstrap mechanism of its own that looked like the obvious choice. Reading its source showed three problems: it needs a binary reply format, it retries at a fixed interval, and it comes back to its boot credentials after a long outage, so a provisioned gateway would send its secret again. A short first-boot script replaced it. Two more surprises: WSL2 cannot open the PC's card reader, so the flash script had to be PowerShell, and AWS creates a second certificate for a gateway at its first connection, so revoking a gateway takes both. (Issue #10.)

### Lessons Learned

The most important topics I learned from this project were:

1. **How a Pi 5 boots, and how to debug a board that shows nothing.** Which device tree the firmware asks for, what `config.txt` and the overlays do, and that comparing with a known-good card finds the difference faster than guessing. Also: when several changes fix a problem at once, take them out one at a time before writing down which one was the fix. I named the wrong one in issue #1 and found out only in issue #16.
2. **Writing Buildroot packages for third-party code.** `.mk`, `Config.in`, `.hash` and patches; replacing a project's own download steps; static linking when a project needs its own versions of its dependencies; and why a script belongs in the package that uses it and not in the rootfs overlay (the Sprint 1 review, issue #12).
3. **The Linux watchdog API and what makes a watchdog meaningful.** Timeout, feeding and the magic close, and that the feed must come from the loop that does the real work. A watchdog fed by a separate thread or timer only proves that the thread is alive.
4. **Process supervision in C.** `fork`/`exec`, SIGCHLD with `ppoll()` and a blocked signal mask so that no exit is missed, `timerfd` for backoff, `PR_SET_PDEATHSIG`, close-on-exec, and deciding what counts as a failure (a short run) and what does not (nothing to run, or the network being down).
5. **Boot ordering is about dependencies, not script numbers.** The init scripts only start daemons; the DHCP lease and the clock arrive later in the background. Anything that needs the network, the time or the concentrator has to wait for it itself and has to cope with it never arriving.
6. **Keeping secrets out by design.** Credentials come from the boot partition or from the provisioning function, never from the image or the repo. The PC keeps only a fingerprint, the function logs only the first characters of it, and committed logs have the account-specific names replaced.
7. **Read the upstream source before building on a feature.** The Basics Station bootstrap decision, the meaning of Station's `RX` log lines that gwmon counts, and the Pi's watchdog driver were all settled by reading the source, not the documentation.
8. **A definition of done should say how it is measured, and the results should say what was not measured.** Several issues were verified by copying files onto a running card instead of flashing the image. Each result page says so, and the clean-clone build and flash were left as a check of their own at the end (issue #9).
