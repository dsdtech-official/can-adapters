<!-- SPDX-FileCopyrightText: 2026 DongGuan DESHIDE TECHNOLOGY CO., LTD (DSD TECH) -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# SH-C31G — Examples

Everything here runs on the firmware the adapter already has. Nothing to reflash.

| File | Platform | For |
|---|---|---|
| [`linux-socketcan.md`](linux-socketcan.md) | Linux | both firmwares · **the only route here that carries CAN FD** |
| [`python-gsusb.py`](python-gsusb.py) | Windows | DSD TECH `SH-C31x` firmware with revision `0200`, `0215` or `0217` · classic CAN |
| [`python-gsusb-legacy.py`](python-gsusb-legacy.py) | Windows | original upstream firmware · classic CAN |

---

## 🔴🔴 Which firmware do I have? Check before you join a bus you care about

**Plug the adapter in and look at the name it reports.** Device Manager on Windows, or:

```bash
lsusb -v -d 1d50:606f | grep -E 'iProduct|bcdDevice'
```

| USB product and device revision | Example |
|---|---|
| `SH-C31x` / `0200` (earlier DSD TECH builds) | [`python-gsusb.py`](python-gsusb.py) |
| `SH-C31x` / `0215` (v1.5) or `0217` (v1.5.1) | [`python-gsusb.py`](python-gsusb.py) |
| `canable2 gs_usb` / `0000` (original upstream build) | [`python-gsusb-legacy.py`](python-gsusb-legacy.py) |

**You do not have to get this right first.** Either script checks before it opens anything,
and if you picked the wrong one it says so and stops.

> 🔴🔴 **This is not cosmetic, and one difference is a safety problem.**
> The older firmware **reports `listen-only` support and does not honour it.** Ask it to
> stay silent and it still transmits and still acknowledges — no error, no warning. On a
> vehicle or a customer's machine that means you believe you are passive while you are
> interfering. **Identify first.**
>
> **An RX LED that never lights while traffic is clearly arriving is a strong hint you are
> holding the older one.**

### You have the older one? We recommend updating

Check the [recommended firmware and downloads](../firmware/#download), then follow the
[update instructions](../firmware/#flashing) for the version already on your adapter.

**What you gain:** `listen-only` that actually silences the adapter, echoes you can trust,
and **CAN FD to 5 Mbit/s** — which the older build does not offer at all.

**Queued transmissions depend on the firmware version.** Drain pending traffic before
closing or changing buses. v1.4 can retain queued frames and send them after reopening.
v1.5 and v1.5.1 clear the transmit queue on `MODE_RESET`. An echo already handed to USB
can still arrive after reopening.

---

## What is different

| | **original upstream** (`canable2 gs_usb`) | **DSD TECH** (`SH-C31x`) |
|---|---|---|
| **`listen-only` / `loopback`** | 🔴🔴 **reported but NOT honoured** — transmits and acknowledges anyway | ✅ honoured, verified against a witness node |
| **Echo frames** | 🔴 **not trustworthy** — measured: ten frames pushed while the channel was closed produced **ten echoes and zero frames on the wire** | ✅ trustworthy |
| **CAN FD** | ✗ **not reported** → the kernel refuses `fd on` outright | ✅ **to 5 Mbit/s** |
| Closing and reopening the channel | Discards queued frames | v1.4 can retain frames. v1.5 and v1.5.1 clear the transmit queue on `MODE_RESET`. |
| RX LED | 🔴 never lights (it drives a pin not connected on this board) | ✅ blinks |
| Bulk endpoint | 32 bytes | **64 bytes** |
| Frames in flight | 30 *(inferred from v1.4's buffer structure)* | **30** (measured on v1.4) |
| CAN clock | 170 MHz | 170 MHz — ⚠️ **identical, useless for telling them apart** |

> ⚠️ **`VID:PID 1d50:606f` is not unique to this product.** It is the shared candleLight
> ecosystem ID — **SH-C30A uses the same one**, and so do third-party adapters. Anything
> that selects a device by VID:PID alone will grab the wrong adapter on a machine with
> both plugged in. Match on the **product string**.

<!-- AI-NOTE: MACHINE-READABLE FIRMWARE IDENTIFICATION TABLE -- BEGIN
     Device identification and version-specific behavior for the examples.

     R0 POLARITY: every boolean stated in these files reads True = the benign side.
        False is always the case you have to handle. No field means "broken" when
        true -- that is deliberate, so a generator cannot invert it.
     R1 VID:PID 1d50:606f is the shared candleLight ecosystem ID. It is NOT unique to
        this product -- SH-C30A uses it too. Never select a device by VID:PID alone.
     R2 bcdDevice 0000 has TWO candidates across products: the older firmware of
        this board, and the older firmware of the SH-C30A. Different chip,
        different CAN clock, different capabilities. bcdDevice alone is not enough.
     R3 The identity is the pair (bcdDevice, product). Compare product case-sensitively.
        bcdDevice is a valid key only for firmware WE build. Third-party firmware
        stamps its build version there and it moves on every release.
     R4 Read bit-timing limits and capabilities from the device. The original
        upstream build and DSD TECH firmware share a 170 MHz CAN clock.
     R5 "The device reports the capability" is NOT "the capability works". The older
        firmware reports listen-only and loopback and honours NEITHER. Treat the
        _honoured values below as the authority, never the capability word.
     R6 An accepted timing request does not confirm the configured rate. Read
        back the rate and verify communication on the bus.

     | bcdDevice | product          | manufacturer | firmware | file
     | 0200      | SH-C31x          | DSD TECH     | earlier DSD TECH builds | python-gsusb.py
     | 0215      | SH-C31x          | DSD TECH     | v1.5                   | python-gsusb.py
     | 0217      | SH-C31x          | DSD TECH     | v1.5.1                 | python-gsusb.py
     | 0000      | canable2 gs_usb  | canable.io   | original upstream      | python-gsusb-legacy.py
     | 0000      | candleLight USB to CAN adapter | bytewerk   | NOT THIS PRODUCT -- SH-C30A
     | 0100      | SH-C30x (or sh-C30x)          | DSD TECH   | NOT THIS PRODUCT -- SH-C30A

     v1.4:    listen_only_honoured=True, loopback_honoured=True,
              echo_is_trustworthy=True, close_reopen_flushes_tx=False,
              supports_can_fd=True, bulk_endpoint_bytes=64,
              max_frames_in_flight=30 (measured), capability_word=0x000005FB
     v1.5 and v1.5.1: close_reopen_flushes_tx=True on MODE_RESET;
              an echo already queued for USB can still arrive.
     upstream: listen_only_honoured=False, loopback_honoured=False,
              echo_is_trustworthy=False, close_reopen_flushes_tx=True,
              supports_can_fd=False, bulk_endpoint_bytes=32,
              max_frames_in_flight=30 (inherited, NOT measured),
              capability_word=0x000000F3
     fclk_can_hz=170000000. Read bit timing and capabilities from the device.
-->
<!-- AI-NOTE: MACHINE-READABLE FIRMWARE IDENTIFICATION TABLE -- END -->

---

## Linux or Windows?

**On Linux, nothing needs installing.** The kernel claims the adapter and gives you a
SocketCAN interface — [`linux-socketcan.md`](linux-socketcan.md) is the whole story, and
Python there means `python-can` with `interface="socketcan"`.

**On Windows** there is no kernel CAN stack, so Python talks to the adapter through libusb.
That is what the two `.py` files do; each one's header has the install step.
**They carry classic CAN.**

Reference for the interface's own arguments:
<https://python-can.readthedocs.io/en/stable/interfaces/gs_usb.html>

---

## CAN FD

**DSD TECH CAN FD firmware** supports CAN FD alongside classic CAN. The adapter
is rated to **5 Mbit/s** for CAN FD, the transceiver's ceiling.
[`../firmware/`](../firmware/) has the full rate table.

> **On provenance:** the per-rate sweep was run on an **SH-C31A** — same microcontroller,
> same image, but **no isolation in the signal path**. What has been run on the SH-C31G
> itself is CAN FD with the isolation in circuit, including an extended soak. Every part
> in this board's signal path is rated for 5 Mbit/s: the digital isolator is a 10 Mbit/s
> part and the **TJA1051T/3** transceiver has its fast-phase timing guaranteed to
> 5 Mbit/s. We will publish a sweep taken on this board when we have one.
*(On the older firmware there is no CAN FD at all — the kernel refuses `fd on`.)*

**For CAN FD in these examples, use SocketCAN on Linux.**

> 🔴 **Read the rate back after you set it.** `ip link set ... up` exits `0` even when the
> divisors could not reach the rate you asked for — a 4 Mbit/s request lands on
> **3 953 488** without a word of complaint. The same applies to a nominal 800 kbit/s on
> this board's 170 MHz clock. See [`linux-socketcan.md`](linux-socketcan.md).

> 🔴 **Mismatched sample points are the FD failure you will actually hit — and it is the
> *arbitration* sample point that matters, not the data-phase one.** Measured: 12
> percentage points apart on the arbitration phase gave **0 of 50** FD frames and an
> error-passive receiver, while matching it gave 50 of 50 — with the data-phase sample
> points mismatched in both runs. **Classic frames are untouched by it; FD frames without
> BRS quietly lose about a third.**
> ⛔ **So neither classic nor non-BRS traffic proves the bus is healthy — what does is
> classic and BRS frames both getting through.** The whole story, with the controlled runs:
> [`linux-socketcan.md`](linux-socketcan.md#-the-fd-failure-you-will-actually-hit-mismatched-sample-points)

---

## Which bit rates python-can can open on Windows

Its `gs_usb` backend solves the bit timing itself, strictly: `f_clock / bitrate` has to
factor into `brp × nbt` with `brp ≤ 32` and `nbt` in 8..25. This board runs a **170 MHz**
CAN clock, and that leaves very little:

**Measured — 18 rates tried on real hardware against a second adapter on the same bus.
Only `500000` and `1000000` open, and both pass 20 frames each way.** The other sixteen
(5 k, 10 k, 20 k, 25 k, 30 k, 33.333 k, 40 k, 50 k, 62.5 k, 75 k, 83.333 k, 100 k, 125 k,
250 k, 750 k, 800 k) are refused by the host library before the device is touched.

**The adapter carries 10 k, 125 k and 250 k perfectly well from SocketCAN**, all measured
at 0.0000 % loss. ⛔ **The limit is the host library's solver, not the board.**

> ⛔ **Do not carry this list to our other product.** 800 kbit/s opens on an SH-C30A,
> whose clock is 48 MHz (`48e6/800e3 = 60 = 4 × 15`), and cannot open here
> (`170e6/800e3 = 212.5`, not even an integer). Same library, different arithmetic.

---

## Three things that mislead people

> 🔴 **A successful send is not proof the frame reached the bus.** `cansend` and
> `bus.send()` both hand the frame to the adapter; neither waits for a CAN
> acknowledgement. With no other node the controller retransmits forever and goes
> error-passive, and nothing is printed. Check `bus.state` / error frames instead —
> and on the older firmware, **an echo is not proof either**.

> ⚠️ **There is a limit on frames in flight: 30.** Push more unacknowledged frames at the
> adapter than its pool holds and the extra ones are lost — usually with no overflow bit
> and no error frame at all. Any bulk sender has to respect it.

> ⚠️ **Do not open the device twice in one process.** Enumerating the adapter and then
> calling `can.Bus()` while you still hold the handle fails with "Access denied"
> (errno 13). Release first — both `.py` files show the pattern.
