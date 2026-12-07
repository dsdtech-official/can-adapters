<!-- SPDX-FileCopyrightText: 2026 DongGuan DESHIDE TECHNOLOGY CO., LTD (DSD TECH) -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# SH-C31G — Firmware

## Same firmware as the SH-C31A

**The SH-C31G uses the same firmware image as the
[SH-C31A](../../SH-C31A/firmware/).** We recommend **[v1.5.1](#download)**.

That page is the full story — measured bit rates, how the host behaves under load, how to
flash, licensing. Everything below is the short form.

## What this board ships with

**Our own gs_usb build.** The adapter presents itself as a raw USB device: the
kernel `gs_usb` driver on Linux, WinUSB on Windows. On Linux that means a standard SocketCAN
interface with nothing to install.

After v1.5.1 is released, we will begin installing it on newly manufactured units.
Units shipped from existing inventory at Amazon or other overseas warehouses may
still have an earlier firmware version. To check your installed version and find
the right update steps, see the
[Windows firmware upgrade guide](https://github.com/dsdtech-official/can-adapters/blob/main/docs/firmware-update-sh-c31a-sh-c31g.md).

The original upstream canable2 build has three limitations:

- 🔴 **It reports `listen-only` support and does not honour it.** Ask it to stay silent and
  it still transmits and still acknowledges, with no error and no warning. If you need a
  guaranteed passive node, that build cannot give you one.
- 🔴 **It has no CAN FD at all** — it does not report the capability, so the kernel
  refuses to open FD on it.
- ⚠️ **Its echoes are not trustworthy**: ten frames pushed while the channel was closed
  produced ten echoes and zero frames on the wire.

Use [Flashing](#flashing) to select the steps for the firmware already on your
adapter. The original upstream build and v1.4 also differ in what happens to
queued frames when you close the channel: v1.4 does **not** discard them. Drain before you close.

<a id="can-fd-works-out-of-the-box"></a>

## CAN FD with DSD TECH firmware

DSD TECH CAN FD firmware carries CAN FD and classic CAN over the same gs_usb
interface.

On SH-C31A running DSD TECH v1.4, we verified CAN FD at 1, 2, 2.5, 3.4 and
5 Mbit/s with 64-byte payloads. A separate 75-minute bidirectional run on
SH-C31A v1.4 at 5 Mbit/s recorded zero frame loss and zero bus errors.
See the [SH-C31A rate table](../../SH-C31A/firmware/#can-fd-with-dsd-tech-firmware).

**The SH-C31G is rated for the same data rates**, up to 5 Mbit/s. It is the same
microcontroller running the same image, and every part in the signal path is rated for it: the
digital isolator between the USB and CAN sides is a 10 Mbit/s part, and the **TJA1051T/3**
transceiver has its CAN FD fast-phase timing guaranteed to 5 Mbit/s. **5 Mbit/s is the top of
that transceiver's guaranteed range, so treat it as the ceiling rather than a starting point.**

**On provenance:** the per-rate sweep above was run on an SH-C31A. What has been run on the
SH-C31G itself is CAN FD with the isolation in circuit, including an extended soak. We will
publish a sweep taken on this board when we have one.

**To check which build you have**, inspect the USB product string and device revision —
Device Manager on Windows, or `lsusb -v` on Linux. DSD TECH v1.5 and v1.5.1 have
distinct revisions. Several earlier DSD TECH builds share `0x0200`. See the
[version table on the SH-C31A firmware page](../../SH-C31A/firmware/#which-firmware-do-i-have).

## Download

**[Shared firmware v1.5.1](https://github.com/dsdtech-official/can-adapters/releases/tag/SH-C31A/fw-v1.5.1)**
improves CAN FD compatibility. The Release includes BIN, DFU, HEX and
`SHA256SUMS.txt`. The Release and filenames use `SH-C31A` for the shared build.

See [What changed in v1.5.1](../../SH-C31A/firmware/README.md#what-changed-in-v151).

Previous releases: [v1.5](https://github.com/dsdtech-official/can-adapters/releases/tag/SH-C31A/fw-v1.5) ·
[v1.4](https://github.com/dsdtech-official/can-adapters/releases/tag/SH-C31A/fw-v1.4).

Before flashing, compare the SHA-256 of the file you downloaded with its
entry in `SHA256SUMS.txt`.

## Other firmware you can run instead

These boards will also run **ElmueSoft's CANable 2.5**, a separate project by a different
author, in either of two forms — a gs_usb build like ours, or one that turns the adapter
into a plain **serial port**. Both are published here with our thanks to Elmue, and neither
is required: → [`docs/other-firmware.md`](../../docs/other-firmware.md)

## Flashing

- **Already running v1.5:** Follow the
  [Windows steps to upgrade to v1.5.1](../../docs/firmware-update-sh-c31a-sh-c31g.md#upgrade-from-v15-to-v151).
- **Running earlier DSD TECH firmware or the confirmed original upstream build:** Follow the
  [Windows upgrade guide](../../docs/firmware-update-sh-c31a-sh-c31g.md) to install v1.5,
  then follow the v1.5.1 steps.

> Reflashing is not required for normal use.

## Licence and attribution

Built from **[`candleLight_fw_canable_v2_fd`](https://github.com/tymmothy/candleLight_fw_canable_v2_fd)**
by **Tymm Zerr**, the MIT-licensed CAN FD fork of candleLight for STM32G4 boards.
The v1.5.1 release includes the upstream MIT notice and the licence terms for bundled
components. See the
[v1.5.1 third-party notices](https://github.com/dsdtech-official/can-adapters/releases/download/SH-C31A/fw-v1.5.1/THIRD-PARTY-NOTICES.md).
If you redistribute a firmware image, include the notice from that release.
