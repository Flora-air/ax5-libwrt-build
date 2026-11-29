# Redmi AX5 LiBwrt build

This repository builds a LiBwrt sysupgrade image for the Redmi AX5 hardware using the upstream `redmi_ax5` device definition. The workflow pins the LiBwrt source to commit `54a6920bd4ac42310290de5c7fa39c590bdfdd48`.

## Device-specific change

The workflow appends `ap-cp03-c1` to the image's `SUPPORTED_DEVICES` metadata. This matches the board identifier reported by this router's current firmware and addresses the metadata rejection from `sysupgrade -T`.

The change is limited to image compatibility metadata. It does not change the device tree, memory map, partition layout, bootloader, or NSS implementation. A passing image check only confirms that the current upgrader accepts the image metadata; it does not guarantee that the firmware will boot or that recovery will be possible.

## Build

Open **Actions → Build Redmi AX5 LiBwrt → Run workflow**. The workflow builds one AX5 sysupgrade image and publishes it as a 30-day Actions artifact together with a SHA-256 checksum. No router backups, credentials, or configuration files belong in this repository.

Before flashing, verify the artifact and review the exact source revision and build logs. Test the image on the router with `sysupgrade -T /tmp/<image>.bin` first. Do not use `sysupgrade -F` to bypass a failed check. A successful test is still not proof against boot failure; retain the existing full partition backups and a separate recovery path.
