> **DRAFT for review.** Not yet ready for the course wiki.
>
> **Sam to review**
> - [ ] Read once and confirm it matches what you did.

# Booting Buildroot on a Raspberry Pi 5

If you build Buildroot's stock `raspberrypi5_defconfig` and your Pi 5 never starts Linux, check this first. It was the first problem in my [final project](Project-Overview). I explained it wrongly twice before I found that the fix is one line.

## The problem

Raspberry Pi sells the Pi 5 with two versions of its main chip: the original BCM2712 (stepping C1) and the newer BCM2712 **D0**. The 2 GB boards have the D0 chip, and as far as I can tell so do the newer 4 GB and 8 GB boards (hardware revision 1.1). Mine is a 4 GB Rev 1.1, revision code `c04171`.

On a D0 board the firmware needs one extra file on the boot partition: `overlays/bcm2712d0.dtbo`. Buildroot's `raspberrypi5_defconfig` turns the overlays off:

```
# BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS is not set
```

So the card has no `overlays` folder, and a D0 board does not boot from it. An older Pi 5 boots the same card without trouble, which is why this is easy to miss.

## The fix

In `make menuconfig`: Target packages, Hardware handling, Firmware, rpi-firmware, **Install DTB overlays**. Or put this in your defconfig:

```
BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS=y
```

Rebuild and flash. Nothing else needs to change.

## How I know

I got this wrong twice before I got it right, so here is the evidence.

My first fix (issue #1) changed three things at once: the card layout, an extra device tree, and the overlays. The card booted and I credited the device tree. Later I took the changes out again and blamed a field in the FAT boot sector. Both conclusions were wrong, because I had not changed one thing at a time on images that were otherwise the same.

On 2026-12-02 I did it properly. I made eleven cards from one build, each different in one way, booted each for about two minutes on the same board (one run was shorter, under 90 seconds), and read the card back on my PC. "Booted" means the root filesystem's mount count went from 0 to 1.

| Card layout | Files on the boot partition | Booted |
|---|---|---|
| Stock Buildroot | no overlays | no |
| Stock, FAT "hidden sectors" field set | no overlays | no |
| Three other layouts, including Raspberry Pi OS style | no overlays | no |
| Stock | all overlays | **yes** |
| Stock, FAT field set | all overlays | **yes** |
| Stock | all overlays, extra device tree removed | **yes** |
| Stock | only `overlay_map.dtb` and `bcm2712d0.dtbo` | **yes** |
| Stock | only `overlay_map.dtb` | no |
| Stock, `config.txt` without `dtparam` lines | no overlays | no |

The board boots if and only if `bcm2712d0.dtbo` is there. The layout, the FAT field and the extra device tree made no difference.

Other people have hit the same thing: Buildroot [issue #59](https://gitlab.com/buildroot.org/buildroot/-/issues/59) has been open since October 2024, with reports from 2 GB and 8 GB boards and the same one-line fix in a comment. Buildroot's own config for the Compute Module 5, which also has the D0 chip, already installs the overlays.

## Check your own board

On a running Pi (Raspberry Pi OS is fine):

```
cat /proc/cpuinfo | grep Revision
```

On my reading, codes ending in `170` (Rev 1.0) have the older chip, and codes ending in `171` (Rev 1.1), which includes every 2 GB board, have D0. The [revision code table](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-revision-codes) explains the rest of the code.

To check a card without a board, look at the boot partition on your PC. If there is no `overlays` folder with `bcm2712d0.dtbo` in it, a D0 board will not boot from that card.

## The patch for Buildroot

I sent this patch to the Buildroot mailing list on 2026-12-02, with the three maintainers listed for these files in copy: [[PATCH RESEND] configs/raspberrypi5: install the DTB overlays](https://lists.buildroot.org/pipermail/buildroot/2026-December/817808.html). It has not been reviewed or merged yet. (My first copy was rejected automatically because the list only accepts mail from subscribers, so subscribe before you send; the confirmation email went to my spam folder.)

This is the change, prepared against Buildroot `master` (commit `a3529b60eb`, 2026-12-02). The option defaults to `y`, so removing the line that turns it off is the whole change, and `make savedefconfig` gives the same file. The patch also adds one sentence to `board/raspberrypi/readme.txt`, which lists the boards that install overlays.

```diff
--- a/configs/raspberrypi5_defconfig
+++ b/configs/raspberrypi5_defconfig
@@ -20,7 +20,6 @@ BR2_PACKAGE_XZ=y
 BR2_PACKAGE_RPI_FIRMWARE=y
 BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE="board/raspberrypi5/config_5.txt"
 BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE="board/raspberrypi5/cmdline_5.txt"
-# BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS is not set
 BR2_PACKAGE_KMOD=y
 BR2_PACKAGE_KMOD_TOOLS=y
 BR2_TARGET_ROOTFS_EXT2=y
```

Buildroot takes patches by email to its mailing list, not as merge requests. I made the patch with `git format-patch`, found the people to copy with Buildroot's `utils/get-developers`, and sent it with `git send-email` through Gmail (which needs 2-Step Verification and an app password). Each patch needs a `Signed-off-by` line. The manual's chapter "Contributing to Buildroot" covers all of it.

**What is tested and what is not.** The cards in the table were repacked from one build, not built one by one. I also built the stock `raspberrypi5_defconfig` of Buildroot 2026.02.3 from scratch with only this change: the build finished, the boot partition has `overlays/` with `bcm2712d0.dtbo` (362 overlay files, under 1 MB, with 7.6 MB still free in the 32 MB partition). I flashed that image and it booted on my board on the first try: the green LED showed activity and the root filesystem's mount count went from 0 to 1. So the stock config with this one change boots a D0 board. I have no older Pi 5 to confirm that the change does no harm there.

## What I'd tell another student

- Change one thing at a time, on images that are otherwise identical. My first fix changed three things, and it took two more rounds of testing to find out which one mattered.
- When a board does not boot, compare the boot partition with one from an image that does boot, file by file.
- Search the project's issue tracker for your board before debugging. Issue #59 had my answer the whole time.
