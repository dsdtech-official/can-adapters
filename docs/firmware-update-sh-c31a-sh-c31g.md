<!-- SPDX-FileCopyrightText: 2026 DongGuan DESHIDE TECHNOLOGY CO., LTD (DSD TECH) -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# Updating SH-C31A and SH-C31G firmware on Windows

This guide covers **SH-C31A and SH-C31G** over USB with **dfu-util 0.11**.
Both models use the same firmware files, whose names start with `SH-C31A`.

- **Confirmed original upstream canable2 build or earlier DSD TECH firmware:** Start at
  [step 1](#1-check-your-computer-and-your-current-firmware) and follow steps 1–7 to install **v1.5**.
- **DSD TECH v1.5:** Follow [Upgrade from v1.5 to v1.5.1](#upgrade-from-v15-to-v151).

These upgrade procedures do not cover SH-C31B, SH-C30-series adapters,
SH-C32A, or changing from
ElmueSoft or other third-party firmware. If Windows shows a COM port, or the
installed firmware is unknown, do not select a procedure from the table below
based only on the enclosure or circuit-board marking.

## Before you start

- You need one SH-C31A or SH-C31G, a Windows computer and a stable USB connection.
  SH-C31A has a USB-A plug; SH-C31G needs a USB cable with a Type-B connector
  at the adapter end. Any cable used must carry data.
- Disconnect the CAN terminal wiring and any attached external equipment before
  updating. Close diCAN and other programs that could open the adapter.
- Connect only the one adapter you intend to update. Disconnect other CAN
  adapters and STM32 DFU devices so the commands cannot select the wrong unit.
- Firmware programming is done over USB. You do not need another CAN device.
- Use only one programming tool at a time. If STM32CubeProgrammer is
  Connected, click Disconnect before using dfu-util; do not leave its USB
  connection open in the background.
- Do not unplug the adapter or shut down the computer while programming.
- A USB device driver and a USB application are different things. Installing or
  starting dfu-util does not by itself bind the correct driver to the device.

## 1. Check your computer and your current firmware

### Computer

Open **Settings → System → About** and record the Windows version and
**System type**. Identify whether the processor is x64 or ARM64.

| Computer | Tool and driver | Validation boundary |
|---|---|---|
| Windows x64 | `win64` dfu-util executable and its accompanying DLL; use normal Windows device recognition, no manual binding step | Recognition confirmed by product owner; full guide walkthrough pending |
| Windows 11 ARM64 | The same x64 executable under Windows emulation, with its accompanying x64 DLL; manual WinUSB binding only in ROM DFU, no Zadig | Manual selection of the built-in WinUsb Device is owner-confirmed; exact Windows build and full walkthrough transcript pending |
| Windows 10 ARM64 / Windows x86 | Not covered by the selected `win64` route | Do not follow this route; request a separately verified procedure |

Windows 11 can emulate x64 applications. This does **not** emulate x64 kernel
drivers: device drivers must support the actual ARM64 operating system.
See [Microsoft's explanation of Windows on Arm emulation](https://learn.microsoft.com/en-us/windows/arm/apps-on-arm-x86-emulation).

### Adapter

1. Leave the BOOT switch in its normal running position and connect the adapter.
2. Open **Device Manager** (right-click Start → Device Manager).
3. Find the device added when you connect it. It may appear under USB devices;
   its category/name can differ when the driver is missing.
4. Open **Properties → Details → Hardware Ids**. Record the full ID and the
   device name. Look for the VID, PID and revision below.

| What you see | Meaning | Upgrade path |
|---|---|---|
| `VID_1D50&PID_606F`, DSD TECH / `SH-C31x`, `REV_0217` | Our v1.5.1 | Already running v1.5.1 |
| `VID_1D50&PID_606F`, DSD TECH / `SH-C31x`, `REV_0215` | Our v1.5 | [Upgrade from v1.5 to v1.5.1](#upgrade-from-v15-to-v151) |
| `VID_1D50&PID_606F`, `DSD TECH`, `REV_0200` | Earlier DSD TECH firmware. v1.0–v1.4 share this revision. | Confirm the adapter model, then use the old-firmware path in steps 1–7 |
| Confirmed original upstream firmware | Older supported starting point | Use step 5A |
| `VID_0483&PID_DF11` | STM32 ROM bootloader / DFU mode | Application version cannot be identified in this mode; see troubleshooting |
| COM port, a different firmware, or uncertain identification | Outside the identified starting paths | Stop and request identification help |

The IDs distinguish running firmware from the ROM bootloader. Confirm the
physical model separately. An unfamiliar USB name or revision requires
identification before using these steps.

## 2. Download and prepare dfu-util

1. Download [dfu-util 0.11 binaries from the official project](https://dfu-util.sourceforge.net/releases/dfu-util-0.11-binaries.tar.xz).
2. Extract the archive fully. If Windows does not offer extraction for
   `.tar.xz`, use an archive tool that supports it. Some tools require two
   extraction steps: `.xz` to `.tar`, then `.tar` to the actual folders.
3. Create a folder called `SH-C31-update` inside your Windows **Downloads** folder.
4. From the extracted `dfu-util-0.11-binaries/win64` folder, copy
   **`dfu-util.exe` and `libusb-1.0.dll` together** into `SH-C31-update`.
   Keep the supplied x64 DLL with the x64 executable, including on ARM64.
   Do not copy it into Windows system folders or substitute an ARM64 DLL.
5. Open `SH-C31-update` in File Explorer. Type `powershell` in the address bar
   and press Enter. Use that PowerShell window for the following commands.

```powershell
.\dfu-util.exe --version
```

**Expected:** dfu-util reports version `0.11`. If the program does not start,
or reports a missing DLL, stop here. Check the extraction and that both files
are in this folder. A working version command proves only that the tool can
start; it does not test the USB driver or the adapter.

## 3. Download the firmware and check the file

This step is for the older-firmware path that installs v1.5. If the adapter
already runs v1.5, use the [v1.5.1 upgrade section](#upgrade-from-v15-to-v151).

Download these three files into the same `SH-C31-update` folder:

- [SH-C31A_canable2_v1.5.bin](https://github.com/dsdtech-official/can-adapters/releases/download/SH-C31A/fw-v1.5/SH-C31A_canable2_v1.5.bin)
- [SHA256SUMS.txt](https://github.com/dsdtech-official/can-adapters/releases/download/SH-C31A/fw-v1.5/SHA256SUMS.txt)
- [THIRD-PARTY-NOTICES.md](https://github.com/dsdtech-official/can-adapters/releases/download/SH-C31A/fw-v1.5/THIRD-PARTY-NOTICES.md)

The [v1.5 Release page](https://github.com/dsdtech-official/can-adapters/releases/tag/SH-C31A/fw-v1.5)
also has `.dfu` and `.hex` files. This guide deliberately uses **only `.bin`**
with the existing documented write command. Do not replace the filename with
`.dfu` while keeping the raw binary address option.

Your working folder should now contain:

```text
SH-C31-update/
  dfu-util.exe
  libusb-1.0.dll
  SH-C31A_canable2_v1.5.bin
  SHA256SUMS.txt
  THIRD-PARTY-NOTICES.md
```

In PowerShell, run:

```powershell
Get-FileHash .\SH-C31A_canable2_v1.5.bin -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Compare the 64-character hash with the line for **exactly
`SH-C31A_canable2_v1.5.bin`**. Uppercase/lowercase does not matter; every digit
must match. If it does not match, do not flash. Download again from the official
Release and check again. Keep the licence notice with the firmware if you
redistribute or mirror it.

## 4. Identify the BOOT switch before disconnecting anything

**BOOT** selects firmware-update startup. The **120 Ω termination** switch
controls CAN wiring termination and is a different function.

### SH-C31A: DFU switch position

![SH-C31A BOOT switch direction and example DFU device](images/sh-c31a-boot-switch-dfu.png)

With the **USB plug at the top and the green CAN connector at the bottom**, as
shown in this supplied picture, move the **BOOT lever indicated by the red
arrow down, toward the CAN connector**, to select DFU startup. Do not move the
other lever to perform this step. The lower part of the supplied picture shows
an example device name, **STM Device in DFU Mode**. Still verify `0483:DF11`;
this lower screenshot is a general identification example, not the ARM64
before-binding screen. Use the dedicated ARM64 images in section 5C.

**On v1.5 this switch setting alone is insufficient:** first unlock while the
firmware is running, then disconnect USB, move the lever and reconnect as in
the [v1.5.1 upgrade section](#upgrade-from-v15-to-v151).
From earlier DSD TECH firmware or the confirmed original upstream build, follow step 5A.
The photograph's “Move down” note does not remove the unlock requirement.

### SH-C31G: DFU switch position

![SH-C31G BOOT lever: move down toward the CAN terminal as shown](images/sh-c31g-boot-switch-dfu.png)

Use the orientation shown in this supplied SH-C31G picture: the USB connector
is above the green CAN terminal. Move the **BOOT lever indicated by the yellow
arrow down, toward the terminal**, to select DFU startup. Do not move the
other lever as part of this operation. The picture also contains a general
Windows **STM Device in DFU Mode** example; the dedicated ARM64 screenshots
below show its separate driver states.

An adapter already running v1.5 still needs the
[unlock step](#unlock-v15-and-enter-rom-dfu) before the switch can select DFU.

For **both models, in the orientations shown above**, BOOT **down** selects
DFU and BOOT **up** (the opposite direction) is the **normal running position**.
Move only the indicated BOOT lever, with USB power disconnected. Return it
up after writing, before reconnecting USB for normal operation.

## 5. Enter DFU mode

**Main path: earlier DSD TECH firmware or a confirmed original upstream build → v1.5.**
If step 1 identified v1.5, use the
[v1.5.1 upgrade section](#upgrade-from-v15-to-v151) instead of step 5A.

<a id="5a-starting-from-our-v14-or-a-confirmed-original-upstream-build"></a>

### 5A. Starting from earlier DSD TECH firmware or a confirmed original upstream build

1. Close CAN applications and disconnect USB.
2. Move BOOT to the DFU position.
3. Reconnect USB. No v1.5 unlock command is required for these starting builds.
4. Continue with **5B**.

### 5B. Confirm ROM DFU in Windows and choose the driver route

In Device Manager, locate the adapter and inspect **Properties → Details →
Hardware Ids**. Confirm **`VID_0483&PID_DF11`**. The running application's
`1D50:606F` ID is not ROM DFU. If it remains, recheck step 5A for older
firmware or the [unlock step](#unlock-v15-and-enter-rom-dfu) for v1.5.

- **Windows x64:** Windows recognizes ROM DFU normally in the product owner's
  tested setup. No manual binding is required; skip 5C and continue to **5D**.
- **Windows 11 ARM64:** before binding, the supplied screenshot shows
  **Other devices → DFU in FS Mode** with a warning icon. Continue to **5C**
  to select WinUsb Device, then **5D**. If this DFU device already has a working
  WinUSB binding, leave it unchanged and proceed directly to 5D.

Being visible in Device Manager confirms presence, not dfu-util access.
Do not start writing at this point.

### 5C. Windows ARM64: bind the ROM DFU driver

The product owner's testing confirms that **only Windows ARM64 in ROM DFU
mode needs manual WinUSB binding in this procedure**. Windows x64 recognizes
the device normally. Do not add a manual driver-installation step to normal
operation, and do not use Zadig on ARM64.

| Computer and USB state | Hardware ID | Driver route |
|---|---|---|
| Windows x64, normal operation or ROM DFU | `1D50:606F` or `0483:DF11` | Allow Windows to recognize the device normally; no manual binding step. Verify access using the appropriate dfu-util listing. |
| Windows ARM64, normal operation / runtime interface | `1D50:606F` | No manual binding is required by this procedure. If access fails, collect the error and ask for help instead of changing the working application interfaces. |
| Windows ARM64, ROM DFU | `0483:DF11` | Manually bind WinUSB for this DFU device, then verify it is accessible. Do not use Zadig. Select the built-in WinUsb Device using the steps below; no additional INF is needed. |

**To inspect:** Device Manager → the matching device/interface → Properties →
Details → Service, and Driver → Driver Details. A WinUSB binding normally shows
service `WinUSB` and the system `winusb.sys` driver. Record any error code.
Device presence alone is not proof that dfu-util can open it.

#### Select the built-in WinUsb Device

**This step applies only to Windows ARM64 after the adapter has entered ROM
DFU mode.** The product owner has tested and confirmed manual selection of
**WinUsb Device** in Device Manager, with **no additional INF file**. Do not
use Zadig or download a separate driver package for this procedure. Windows
x64 users skip this subsection.

1. After step 5B has identified the adapter in ROM DFU mode, open **Device Manager**.
   Expand **Other devices** and look for **DFU in FS Mode**, shown with
   a warning icon in the supplied ARM64 screenshot below. This is the
   before-binding state; a name alone is not enough to identify the device.
2. Right-click that device → **Properties → Details → Hardware Ids**.
   Confirm **`VID_0483&PID_DF11`**. If it shows `1D50:606F`, it is still
   running the application. Return to step 5A for older firmware or the
   [unlock step](#unlock-v15-and-enter-rom-dfu) for v1.5.
3. Close Properties. Right-click the confirmed DFU device → **Update driver**.
4. Choose **Browse my computer for drivers**, then **Let me pick from a list
   of available drivers on my computer**. These choices select a driver
   already available in Windows; you are not browsing for a downloaded INF.
5. If Windows first asks for a device class, select **Universal Serial Bus
   devices**. If it goes directly to the model list shown below, continue
   there. In the two-column selection screen, choose **WinUsb Device** in
   the left **Manufacturer** column, then **WinUsb Device** in the right
   **Model** column. Do not select ADB Device or Billboard Device.
6. Choose **Next** and allow Windows to complete installation, then close
   the dialog. **Do not choose Have Disk...** No external INF file is needed.
7. After the installation dialog completes, continue to **step 5D** to verify
   that dfu-util can access the DFU device. Driver selection alone is not the
   final success check.

**Before binding on Windows ARM64:**

![Windows ARM64 before binding: Other devices, DFU in FS Mode with a warning icon](images/arm64-dfu-before-binding.png)

**Manual driver selection for that DFU device:**

![Update Drivers - DFU in FS Mode: select WinUsb Device in both Manufacturer and Model columns](images/arm64-winusb-selection.png)

The preceding two screenshots were supplied for this ARM64 DFU procedure. The selection
window title is **Update Drivers - DFU in FS Mode**, matching the before-binding
device name. They do not display hardware IDs or the completed installation;
verify `0483:DF11` in driver step 2 and dfu-util access in section 5D.

**After successful binding on Windows 11 ARM64:**

![Windows 11 ARM64 after WinUSB binding: DFU in FS Mode under Universal Serial Bus devices, without the previous warning icon](images/arm64-dfu-after-binding.png)

The product owner supplied this as the successful WinUSB-binding result:
**DFU in FS Mode** now appears under **Universal Serial Bus devices**, without
the earlier warning icon. The display name remains **DFU in FS Mode**; a name
change is not required. Verify dfu-util access in section 5D before writing.
The picture does not display the hardware ID, driver service or a firmware
write result, and does not replace that access check.

If **WinUsb Device** or the expected device class is missing, or Windows reports
an installation error, stop and record the Windows version/build, hardware ID
and complete error. Do not choose an unrelated model, force an incompatible
driver, load a random INF, edit the registry or disable signature enforcement.
The confirmed built-in-driver route is the only ARM64 binding route covered
here. A device that already has a working WinUSB binding need not be rebound.

The installed kernel driver on ARM64 must be ARM64-compatible even when
dfu-util runs under emulation. Do not substitute an x64-only kernel driver,
use Zadig on ARM64, or disable driver-signature enforcement.

### 5D. Verify DFU access before writing

```powershell
.\dfu-util.exe -l -d 0483:df11
```

**Expected:** a DFU device with USB ID `[0483:df11]`, including alternate setting
`alt=0` for internal flash starting at `0x08000000`. The flash size can differ
between fitted MCU variants. Multiple alternate-setting lines for one device
are not by themselves multiple adapters.

Do not proceed unless the **internal flash** target is identified. Do not
select an Option Bytes target. If Windows ARM64 lists `0483:DF11` but dfu-util cannot
open it, check the binding in section 5C. On x64, retain the error and driver
details for support; this guide does not prescribe a replacement driver. If the device remains `1D50:606F`, it has not
entered ROM DFU; recheck the selected starting path and switch.

## 6. Write v1.5

Proceed only after the firmware hash matches and step 5D identifies the one
intended device's internal flash target.

```powershell
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000 -D .\SH-C31A_canable2_v1.5.bin
```

Keep USB connected and wait for the command to finish. Do not change the
address, alternate setting or file type. This command writes the binary to
application flash; it is not an instruction to program Option Bytes.

**Expected:** erase/download progress completes with `Download done.` and
`File downloaded successfully`. Do not call the update successful based on
an exit code or percentage alone.

In our SH-C31A test on Windows 11 ARM64 with dfu-util 0.11 and this raw `.bin`,
the tool also printed `Warning: Invalid DFU suffix signature` and a warning
about future versions. This specific run still wrote successfully and its
21,876-byte flash readback matched the published file exactly. This observation
does not make other errors harmless or guarantee the same behavior in a
future tool version. Retain the full output if it differs.

For an independent check of the programmed bytes, while still in DFU and with
only this adapter connected, upload the same region to a new local file:

```powershell
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000:21876 -U .\after-readback.bin
Get-FileHash .\after-readback.bin -Algorithm SHA256
```

The readback must be **21,876 bytes** and its SHA256 must equal that of the
published BIN checked in step 3. Choose a new output filename if one already
exists. A mismatch means verification has not passed; keep the logs and stop.
This check validates that flash region, not the entire device or CAN function.

### STM32CubeProgrammer: supplied picture reference

The product owner has verified this alternative tool route. The two supplied
pictures are provided here as a visual reference; follow the same model,
firmware-file and BOOT-position requirements above. Use one programming tool
at a time and close/disconnect it before switching tools.

**USB selection before connection:** USB interface, port USB1 and target IDs
VID `0x0483` / PID `0xDF11`; this picture shows **Not connected**.

![STM32CubeProgrammer USB selection before connection, target 0483:DF11](images/cubeprogrammer-usb-before-connect.png)

**Connected with the v1.5 BIN file open:** the status is **Connected** and the
file tab is `SH-C31A_canable2_v1.5.bin`.

![STM32CubeProgrammer connected with SH-C31A_canable2_v1.5.bin open](images/cubeprogrammer-connected-bin.png)

The file-view address `0x0` is a binary file offset, not the flash programming
address. This firmware's programming address is **`0x08000000`**. The pictures
show connection/file selection, not a programming-complete result. After the
verified programming procedure, continue with step 7 below.

## 7. Return to normal operation and confirm the version

1. After successful completion, disconnect USB.
2. Return BOOT **up**, the normal position opposite to DFU in the supplied
   pictures, and reconnect USB.
3. Allow Windows to finish setting up the device. The changed revision may
   cause it to configure the adapter again.
4. In Device Manager, confirm `VID_1D50&PID_606F`, product `SH-C31x`, and
   **`REV_0215`**. A device still shown as `0483:DF11` is still in DFU mode.
5. Open your CAN application and confirm that it can find and open the adapter.
   Actual CAN communication requires a correctly configured and connected bus;
   USB recognition alone does not test CAN communication.

v1.5 normally disables BOOT again about two seconds after USB enumeration with
the CAN channel closed. Future updates from v1.5 require the unlock step again.

If the adapter stays in DFU after the switch is returned and USB is reconnected,
stop and request help. Do not add undocumented `leave`, erase, protection or
Option Bytes commands to make it boot.

Once the adapter reports `REV_0215`, follow the [v1.5.1 upgrade steps](#upgrade-from-v15-to-v151)
to install the current recommended release.

## Upgrade from v1.5 to v1.5.1

Use this path if Device Manager shows `VID_1D50&PID_606F`, product
`SH-C31x` and `REV_0215` while the adapter is running.

### Download and check the v1.5.1 BIN

Follow [step 2](#2-download-and-prepare-dfu-util) to prepare dfu-util 0.11.
From the [v1.5.1 Release assets](https://github.com/dsdtech-official/can-adapters/releases/tag/SH-C31A/fw-v1.5.1),
download `SH-C31A_canable2_v1.5.1.bin` and its `SHA256SUMS.txt`. Put both
beside `dfu-util.exe` and its matching `libusb-1.0.dll`. If you previously
downloaded v1.5, use a separate working folder with the v1.5.1 files and a
copy of the two tool files. Open PowerShell in that folder.

```powershell
Get-FileHash -LiteralPath .\SH-C31A_canable2_v1.5.1.bin -Algorithm SHA256
Get-Content -LiteralPath .\SHA256SUMS.txt
```

Compare the hash with the line for `SH-C31A_canable2_v1.5.1.bin`. If the line
is missing or the hash differs, stop and download the v1.5.1 files again.

### Unlock v1.5 and enter ROM DFU

1. Leave BOOT in the normal running position and keep the adapter powered.
   Close CAN applications and programming tools. Disconnect all other CAN
   adapters and STM32 DFU devices.
2. List the running adapter's DFU interface:

   ```powershell
   .\dfu-util.exe -l -d 1d50:606f
   ```

   Confirm that the intended adapter has an accessible runtime DFU interface
   before sending the unlock request:

   ```powershell
   .\dfu-util.exe -e -d 1d50:606f
   ```

   The request returns immediately. The device can still show `1D50:606F`
   until the next step. If either command fails, stop and keep the full output.
3. Unplug USB, move BOOT to the [illustrated DFU position](#4-identify-the-boot-switch-before-disconnecting-anything),
   then reconnect USB. The unlock applies to the next power-up. If you power
   up in the normal position, repeat the unlock before trying DFU again.

### Check the ROM DFU target

Follow [step 5B](#5b-confirm-rom-dfu-in-windows-and-choose-the-driver-route)
to confirm `VID_0483&PID_DF11` and select the Windows driver route. Keep a
working DFU driver. If Windows 11 ARM64 sees the ROM DFU device but dfu-util
cannot open it, close other tools first. Apply the
[built-in WinUsb Device steps](#5c-windows-arm64-bind-the-rom-dfu-driver) only
to the ROM DFU device if needed. On Windows x64, use normal device recognition.

```powershell
.\dfu-util.exe -l -d 0483:df11
```

Proceed only when the intended adapter is the sole DFU device and dfu-util
lists `alt=0` for **Internal Flash** starting at `0x08000000`. A single device
can list several alternate settings. Use the internal flash target only.

### Write v1.5.1

```powershell
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000 -D .\SH-C31A_canable2_v1.5.1.bin
```

Keep USB connected until the write completes. Look for `Download done.` and
`File downloaded successfully`. This command takes the raw v1.5.1 BIN file.

For an independent check, stay in DFU and read back **21,876 bytes** into a new
file. Choose a different output name if the example file already exists.

```powershell
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000:21876 -U .\SH-C31A-v1.5.1-readback.bin
Get-FileHash -LiteralPath .\SH-C31A-v1.5.1-readback.bin -Algorithm SHA256
```

The readback hash must match the verified v1.5.1 BIN. If the write fails or
the hashes differ, stop and keep the command output for troubleshooting.

### Return to normal operation and confirm v1.5.1

1. Unplug USB, return BOOT to the normal running position and reconnect USB.
2. Wait for Windows to finish setting up the adapter. In Device Manager,
   confirm `VID_1D50&PID_606F`, product `SH-C31x` and **`REV_0217`**. If
   Windows still shows `0483:DF11`, check the BOOT position and power-cycle
   once in the normal position. If it stays in DFU, keep the hardware ID
   and command output for support.
3. After Windows enumerates the adapter, keep the CAN channel closed for at
   least **3 seconds** so the firmware can restore its normal BOOT lock.
   Then open your CAN application and check that it can open the adapter.
   Future upgrades also require a runtime unlock before moving BOOT to DFU.

## If something does not match

| Symptom | Check / next step |
|---|---|
| `dfu-util.exe` not found | Open PowerShell in the extracted working folder and include the leading `.\` in commands. |
| Missing DLL / program cannot run | Keep the matching `win64` executable and DLL together; check Windows architecture. Stop before USB operations if `--version` fails. |
| Firmware file not found | Check the actual filename and extension; look for duplicate-download suffixes such as `(1)`. Do not substitute another model's file. |
| Hash mismatch | Stop, download again from the official Release and recheck. |
| Unlock cannot open the device | Close CAN applications; inspect the normal device's runtime interface/driver. Save the error; do not blindly replace its driver. |
| BOOT switch alone does nothing on v1.5 | [Unlock while v1.5 is running](#unlock-v15-and-enter-rom-dfu), then disconnect USB, set BOOT to DFU and reconnect. |
| Windows sees DFU, dfu-util cannot open it | First disconnect other tools, especially a Connected CubeProgrammer; our LIBUSB_ERROR_ACCESS disappeared after releasing that connection. Then check ID and section 5C on ARM64 if still needed. Do not replace a working driver blindly. |
| Several devices match | Disconnect other adapters/DFU devices, then list again. Do not guess which one will be programmed. |
| Already in DFU at the start | Confirm the physical device and the intended version. If an update was interrupted, resume at [step 5B](#5b-confirm-rom-dfu-in-windows-and-choose-the-driver-route) for v1.5 or [Check the ROM DFU target](#check-the-rom-dfu-target) for v1.5.1. Recheck the downloaded hash before writing. If the device or intended version is uncertain, ask for help. |
| Write fails or USB disconnects | Retain output. A fresh DFU listing is required before retrying. Recovery is not guaranteed merely because the bootloader is in ROM; do not improvise erase/Option Bytes commands. |
| Flashing completes but normal application does not return | Check the normal switch position and replug once; record the resulting ID and ask for help if it remains DFU. |
| Application cannot find the updated adapter | Check revision and driver/interface details. Do not repeatedly reflash as a driver troubleshooting step. |

When asking for help, include the model, Windows version and architecture,
starting firmware if known, hardware IDs, driver/service and any Device Manager
error, tool version, full command/output and the step where the result differs.
Do not include unrelated personal information in screenshots.

## Validation limits

The product owner has confirmed x64 recognition and the Windows 11 ARM64 ROM
DFU route: select WinUsb Device in Device Manager, without an external INF or
Zadig. Both models' downward BOOT directions and the three ARM64 driver-state
images (before binding, selection, after binding) are now supplied/confirmed.
The normal position is now also owner-confirmed as up, opposite to DFU.
STM32CubeProgrammer operation is product-owner-verified; its two supplied
images are included as a reference, without asking for another verification.
These are not missing items.

Still outstanding for a fully tested beginner walkthrough:

- Exact tested Windows builds and complete clean-install records on x64 and
  Windows 11 ARM64 using the selected dfu-util 0.11 package.
- Remaining menu screenshots, successful ROM DFU access, write output/exit
  status, post-update revision and application-access records for the main
  older-build-to-v1.5 path; the final appendix's unlock/different-firmware path
  has not been newly retested in this session.
- A recorded first-time user's complete walkthrough of the final instructions.

Expected command outputs are guidance, not new transcripts. The successful
binding screenshot is owner-confirmed, but it does not prove dfu-util access,
firmware write success, exact flash contents or CAN communication. Download
completion and REV_0215 are not independent byte-for-byte flash readback.
On 2026-10-27, we tested dfu-util 0.11 on one SH-C31A already in ROM DFU on
Windows 11 ARM64 build 26200: a 128 KiB backup, reprogramming the published
v1.5 BIN, and a byte-for-byte matching 21,876-byte readback succeeded. The
pre-write region already matched v1.5, so this was a same-version reflash.
It did not test the complete older-build upgrade, v1.5 unlock, subsequent
normal startup, SH-C31G, clean Windows x64, or CAN communication. No driver
change, Option Bytes write, recovery interruption or new CAN test was done. Windows 10 ARM64 and Windows x86 remain
outside the selected tool route; no native ARM64 dfu-util package is selected.

The v1.5.1 path draws on the existing v1.5 unlock check, v1.5.1 ROM DFU and
startup checks, and a v1.5.1 flash readback. A complete `REV_0215` to
`REV_0217` walkthrough on one adapter has yet to be recorded.

## Reference documents

- [dfu-util project and Windows driver note](https://dfu-util.sourceforge.net/)
- [dfu-util command manual](https://dfu-util.sourceforge.net/dfu-util.1.html)
- [Microsoft: selecting the built-in WinUSB device class](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/winusb-installation)
- [Microsoft: automatic WinUSB installation](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/automatic-installation-of-winusb)
- [libusb: Windows driver access](https://github.com/libusb/libusb/wiki/Windows)

Tool capabilities described by these projects do not constitute a completed
SH-C31A/SH-C31G upgrade test on a particular Windows machine.

## Appendix: starting from v1.5 to change to another firmware

**Optional — read this only when deliberately changing an adapter already
running DSD TECH v1.5.** This section prepares
ROM DFU access before a different firmware, for example ElmueSoft Slcan 2.5.
It does not provide a new untested third-party write command.

v1.5 normally disables the BOOT pin. Moving the switch alone will not enter
DFU mode. Unlock it while the adapter is still running its firmware:

1. Keep BOOT in the normal position, connect USB, and close all CAN applications.
2. In the prepared PowerShell window, list the running device:

   ```powershell
   .\dfu-util.exe -l -d 1d50:606f
   ```

   **Expected:** an accessible runtime DFU interface belonging to the one
   connected adapter. It is normal that this is not yet `0483:DF11`.
   If the runtime interface cannot be opened, close other CAN software and
   collect the error for support. Do not apply the ROM DFU driver-binding
   steps to this runtime interface or call the unlock successful.
3. Send the unlock request:

   ```powershell
   .\dfu-util.exe -e -d 1d50:606f
   ```

   The existing firmware instructions say this returns immediately. It does
   not by itself prove that the adapter is now in DFU mode. If an error is
   reported, stop and retain the output.
4. Disconnect USB. Move BOOT to the DFU position. Reconnect USB.
5. Confirm `VID_0483&PID_DF11` in Device Manager. Apply the architecture-specific
   driver handling in sections 5B–5D if needed, then follow the instructions
   for the firmware you actually chose. Do not automatically run this guide's
   step 6: that command writes DSD TECH v1.5, not the other firmware.

The unlock is for the next power-up. If you reconnect in the normal position
and let v1.5 run, it locks again. Repeat the unlock before trying DFU again.

For ElmueSoft Slcan 2.5, first read the existing
[third-party download, licence and flashing information](https://github.com/dsdtech-official/can-adapters/blob/main/docs/other-firmware.md)
and [Slcan 2.5 details](https://github.com/dsdtech-official/can-adapters/blob/main/docs/elmue-slcan-2.5.md).
Use the file and format appropriate to that firmware. In particular, do not
substitute an Elmue `.dfu` filename into this guide's `.bin` command with
`-s 0x08000000`. The other firmware can also change USB identity, host driver,
application compatibility and the next update procedure; do not use REV_0215
or this guide's post-update check as its success criterion.
