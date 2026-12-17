# PadLab Firmware Tool — Firmware Guide

Language: **English** | [简体中文](FIRMWARE.zh-CN.md) | [Installation and Device Setup](INSTALLATION.md) | [Back to README](../../README.md)

For **PadLab Firmware Tool v0.1.0 (FT)** and **PadLab v0.5.1**. This guide covers firmware preparation and restoration. For Windows driver switching, device registration and PadLab takeover, use the installation guide.

The illustrations are vector reconstructions based on FT's actual interface and source code. Serials, backup paths, hardware information and progress are examples; follow the values shown by your tool. The official receiver updater retains its English interface.

## 1. Before you begin

Download and fully extract `PadLab-0.5.1.zip` from the [v0.5.1 release](https://github.com/Murphy605/PadLab/releases/tag/v0.5.1). Run `PadLab_Firmware_Tool_v0.1.0.exe` from the bundle root and approve the administrator prompt. The same EXE can also be run separately.

FT runs on Windows x64 and requires **.NET 8 Desktop Runtime x64** (the official download shortcut is in `02_运行依赖 - Prerequisites`). PadLab, ViGEmBus, HidHide and Python are not required. There is no need to switch the controller to WinUSB before using FT.

### 1.1 Choose the correct firmware path

| Controller and connection | Firmware | PadLab v0.5.1 support |
| --- | --- | --- |
| D10 wired USB | Compatible legacy EP83 firmware | 500Hz transport; still supported |
| D10 wired USB | Controller V0.1 (based on 260610) | EP81 1kHz transport |
| D10 2.4 GHz | Receiver V0.61 (recommended) | EP81 1kHz transport |
| D10 2.4 GHz | Receiver V0.5ae | Legacy compatibility transport; still supported |
| X01 wired XInput | M-button extension V0.1 / compatible BR25 R1 modified firmware | M, M1–M4 and independent USB serial; no motion control |

Already compatible firmware does not need to be reflashed to update PadLab. The D10 controller and receiver are separate firmware targets; wired use does not require a receiver update. 1kHz refers to host report transport frequency, not necessarily the wireless air-interface rate or the IMU's independent fresh-sample rate. X01 wireless, D10 Bluetooth and Switch modes are outside this guide's support scope.

> Firmware modification can damage hardware. Work only on the intended target. Fully exit PadLab (including the tray), Device Setup and other configuration utilities using the target device. Keep the device connected and powered, and do not close the tool during flashing.

Use `[中 / EN]` in the title bar to change the language if needed, then choose the actual controller model.

![FT device selection](../assets/firmware/en/01-device.svg)

## 2. D10 wired: controller firmware V0.1

This section modifies the controller itself, not the receiver. V0.1 is based on 260610 and has been verified on relevant old and new hardware samples. This path may be relevant to early `11C0:5506` devices and IMU initialization problems on some newer revisions; compatibility with every unseen hardware revision is not guaranteed. On December 17, 2026, the [Issue #2 reporter](https://github.com/Murphy605/PadLab/issues/2#issuecomment-7804166359) confirmed that V0.1 restored motion calibration and activation over both wired USB and 2.4 GHz, with receiver V0.5ae and V0.61 both working. In-game testing had not yet been performed.

### 2.1 Connect and enter download mode

Select **EasySMX D10 → Wired USB**.

![D10 connection selection](../assets/firmware/en/02-d10-connection.svg)

Connect only the intended D10 using a USB data cable. Hold **X + Y + HOME** to enter firmware download mode (UBOOT). Follow the preparation instructions, then click **Next**.

![D10 wired preparation](../assets/firmware/en/04-d10-wired-prepare.svg)

### 2.2 Read, identify and back up

Click **Connect and read device**. Wait for the tool to read the original program region, save a backup and check the actual hardware and firmware layout.

![Connect and read D10](../assets/firmware/en/07-d10-wired-waiting.svg)

When the green **Device recognized** status appears, confirm the selected model and keep the original program-region backup. This status means supported hardware and layout were recognized; it does not identify a particular factory firmware version or establish that V0.1 is not already installed. No particular prior factory update is required. If identification fails, do not force a write; see Section 6.

![D10 recognized and backed up](../assets/firmware/en/08-d10-wired-recognized.svg)

### 2.3 Confirm and flash

Click **Flash V0.1**, read the confirmation dialog, then click **Flash** if you wish to proceed. No Flash erase or write occurs before confirmation.

![Confirm D10 V0.1 flashing](../assets/firmware/en/34-confirm-flash.svg)

Keep USB connected and powered while erasing, writing and verifying. V0.1 replaces only the program region `0x00000–0x5EFFF` (380 KiB, or 389,120 bytes), leaving the device-private region beyond it unchanged.

### 2.4 Finish and check functionality

Wait for **Write and readback complete**. When readback matches the target, restart the controller normally and check its connection, input and functions. Use **Open backup folder** to keep the relevant files. To use PadLab, return to the [installation guide](INSTALLATION.md).

![D10 write and readback complete](../assets/firmware/en/14-d10-wired-finish.svg)

Matching readback establishes successful writing and verification of the target program region, not successful boot or functional validation. Do not judge success by the progress bar alone. See Section 5.1 for factory 260610 restoration.

## 3. D10 2.4 GHz: receiver firmware V0.61 / V0.5ae

This section modifies the USB receiver, not the controller itself. Skip it if the receiver already has compatible firmware and you do not need to change versions. FT generates a modified updater; the actual receiver update is performed by running that generated program yourself.

### 3.1 Obtain the specified official updater

In FT, select **EasySMX D10 → 2.4G wireless**. Close other utilities using the target device. Click **Official firmware download** ([official download link](https://u.pcloud.link/publink/show?code=XZCout5ZM7bGAQvCTYuI8dXn48abyHWuvccX)) to obtain `EasySMX D10 Receiver_V10_251022.exe`, then click **Next**.

![D10 receiver preparation](../assets/firmware/en/05-d10-wireless-prepare.svg)

V0.61 and V0.5ae use the same official source. Neither the official updater nor a pre-generated modified updater is included in the bundle; obtain the official source yourself.

### 3.2 Select the target and verify the source

**V0.61 · EP81 1000Hz** is selected by default; choose **V0.5ae · Legacy** for legacy compatibility transport. Click **Browse** and select the downloaded official EXE.

![Receiver target and official file selection](../assets/firmware/en/16-receiver-0.61-waiting.svg)

Wait for the green **Official source recognized** message. **Generate updater** becomes available. FT verifies the source file size and SHA256, not just the filename. Renaming a different version does not make it compatible.

![Official source recognized](../assets/firmware/en/17-receiver-0.61-recognized.svg)

### 3.3 Generate the modified updater

Click **Generate updater** and choose a new output file in the Save dialog (the desktop is the default location). The default names are:

- V0.61: `D10_Receiver_V10_251022_0.61_UNOFFICIAL.exe`
- V0.5ae: `D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`

FT does not overwrite the original source or an existing output file. Wait for generation and verification to finish and for **Updater generated** to appear.

![Receiver updater generated](../assets/firmware/en/22-receiver-061-finish.svg)

**FT has not flashed the receiver at this point.** Click **Open output folder**, find and run the newly generated EXE, not the original official source. FT does not run it automatically.

### 3.4 Run the generated updater and flash the receiver

Connect only the intended D10 USB receiver. The updater may initially show `OFFLINE`. Keep the receiver connected and hold the **pairing button on the receiver itself** for about five seconds to enter update mode. Wait for `ONLINE`, then click **Update Firmware**.

![Official updater ONLINE example](../assets/firmware/en/39-updater-online.svg)

Do not unplug the receiver or interrupt power during updating. Wait for `SUCCESS` and `100%`, close the updater, unplug and reconnect the receiver, then verify compatibility using Device Setup.

![Official updater SUCCESS example](../assets/firmware/en/40-updater-success.svg)

These two illustrations are retained official-updater examples from the earlier V0.5ae guide. V0.61 uses the same official updater interface; the images are not new V0.61 test records. Updater success does not establish that PadLab has verified the connection.

Return to the [installation guide](INSTALLATION.md) afterwards. See Section 5.2 if you need to switch back to V0.5ae.

## 4. X01 wired: M-button extension V0.1

This section applies only to the verified EasySMX X01 BR25 firmware layout. V0.1 retains the earlier BR25 R1 modification behavior, supporting M and M1–M4 and assigning a random eight-digit USB serial during initial modification. Already compatible modified firmware does not require reflashing.

### 4.1 Connect and enter download mode

If the device is managed, stop its takeover in PadLab first, then fully exit PadLab. Select **EasySMX X01 → Wired USB**.

![X01 connection selection](../assets/firmware/en/03-x01-connection.svg)

Connect only the target X01 using a USB data cable. Hold **X + Y + HOME** to enter UBOOT. Follow the preparation instructions and click **Next**.

![X01 wired preparation](../assets/firmware/en/06-x01-prepare.svg)

### 4.2 Read the full firmware and identify its state

Click **Connect and read device**. Wait for the full Flash (512 KiB) read, backup and identification. FT prepares a patch or restoration target according to the existing M-button patch state. Reading and preparation do not erase or write Flash.

![Connect and read X01](../assets/firmware/en/24-x01-waiting.svg)

If **Device recognized** and **M-button extension not enabled** appear, review the current and target serials and keep the backup.

![X01 factory state recognized](../assets/firmware/en/25-x01-factory.svg)

If **M-button extension enabled (V0.1)** appears, close the tool to continue using the existing firmware. The restoration target serial displayed at this stage only describes a prepared target; restoration has not occurred. Follow Section 5.3 only if you want to remove the patch.

### 4.3 Confirm and flash

For factory firmware, click **Flash V0.1**, read the prompt and click **Flash** to confirm. Keep the connection and power uninterrupted while the changed sectors are written and verified by readback.

![Confirm X01 V0.1 flashing](../assets/firmware/en/53-x01-confirm-flash.svg)

### 4.4 Finish and check functionality

When **Write and readback complete** appears, restart the controller normally and check its functions. Keep the backup and target serial. Use wired XInput and the native Windows driver. Clear the controller's native M1–M4 assignments according to the manufacturer's instructions to avoid simultaneous onboard and software actions, then follow the [installation guide](INSTALLATION.md) to register the device and enable takeover.

![X01 write and readback complete](../assets/firmware/en/32-x01-finish.svg)

Matching readback does not establish successful boot or functional validation.

**Why change the serial?** In earlier two-controller testing, Windows could not distinguish two X01 units sharing a factory USB serial; separate serials allowed independent registration and management. The random eight-digit value excludes the current serial and the fixed reference value, but there is no global collision check. Confirm that serials differ when using multiple X01 controllers.

## 5. Firmware restoration and legacy compatibility (optional)

Firmware restoration is different from Windows driver restoration, and it does not restore a complete personal Flash backup. FT does not provide arbitrary BIN flashing or automatic unbricking.

### 5.1 D10 controller: restore factory 260610

Enter UBOOT and read the controller again as described in Sections 2.1–2.2. Once **Device recognized** appears, click **Restore factory 260610**, read the prompt and click **Restore**.

![Confirm D10 controller restoration](../assets/firmware/en/35-confirm-d10-restore.svg)

Wait for **Write and readback complete**, then restart the controller normally and check its functions.

![D10 controller restoration complete](../assets/firmware/en/15-d10-wired-restore-finish.svg)

This writes the bundled factory 260610 program region, preserving the device-private region beyond it and removing extended EP81 functionality. It does not restore your personal backup or an arbitrary historical factory version. It does not automatically change the Windows driver binding.

### 5.2 D10 receiver: switch to V0.5ae legacy compatibility

If you need V0.5ae, follow Section 3, select **V0.5ae · Legacy**, use the same official source to generate a new modified updater, then run it yourself and update the receiver using the same procedure.

![V0.5ae legacy target selected](../assets/firmware/en/19-receiver-0.5ae-recognized.svg)

V0.5ae is modified firmware, not factory restoration. This guide does not provide an unverified original receiver firmware restoration procedure. For genuine factory restoration, ask the manufacturer for the appropriate official updater and instructions. Do not use the D10 controller restoration button on the receiver.

### 5.3 X01: restore factory functions

Export any PadLab profiles you wish to keep, stop takeover of the target X01, and fully exit PadLab. Enter UBOOT and read the device again as described in Sections 4.1–4.2. Modified firmware shows **M-button extension enabled (V0.1)** and offers **Restore factory functions**.

![X01 modified state and restore entry](../assets/firmware/en/26-x01-patched.svg)

Click **Restore factory functions**, review the prompt and click **Restore**. Keep the connection and power uninterrupted until verification finishes.

![Confirm X01 restoration](../assets/firmware/en/36-confirm-x01-restore.svg)

![X01 restoration complete](../assets/firmware/en/33-x01-restore-finish.svg)

This removes the M patch and restores the fixed reference serial `32869681`, leaving unmodified firmware regions unchanged. It does not restore a personal full Flash backup. Once readback matches, restart the controller normally and check its functions.

Patching again generates a new random serial. PadLab is not guaranteed to automatically reuse profiles associated with the previous device identity. Do not restore and repatch just to keep using already compatible modified firmware.

## 6. Backups and troubleshooting

### 6.1 Keep the original backup

Controller firmware backups are stored in `%LOCALAPPDATA%\PadLab Firmware Tool\Backups`, in timestamped subfolders under `D10` or `X01`. Click **Open backup folder** when available after identification or completion.

| D10 controller | X01 controller |
| --- | --- |
| `program_read.bin`: original program region | `factory_read.bin` / `r1_read.bin`: original full Flash (`unknown_read.bin` may remain if identification fails) |
| `program_target.bin`: flash target | `r1_target.bin` / `factory_target.bin`: prepared patch or restoration target |
| `program_readback.bin`: program-region readback record after verification | Readback verifies the changed sectors |
| `result.json`: successful result record | `result.json`: successful result record |

An `error.txt` file may be generated on failure. The actual files depend on the completed stage and whether local saving succeeded; not every operation creates all files. Keep the original backup, and do not publicly upload complete vendor firmware or personal device backups. For the receiver path, keep the official source and generated updater.

### 6.2 Common problems

| Actual state | What to do |
| --- | --- |
| Unable to connect or read the device | Check the USB data cable, target model and UBOOT state; keep only the intended device connected and re-enter download mode before reading as prompted |
| Unsupported device firmware or layout | Stop; preserve available backups and technical details. Do not force a write |
| Unsupported official source / unable to read the official updater | Obtain the specified official EXE again; do not simply rename the file or bypass verification |
| Output exists, or the official file cannot be overwritten | Choose a new filename or path and keep the original |
| Updater generation failed | Keep the official source and investigate the technical details |
| Official updater shows OFFLINE | Check the receiver connection and official driver state, then enter update mode as described in Section 3.4 |
| Official updater does not show SUCCESS / 100% | Do not treat the update as complete; preserve the state and report the error |
| Update succeeds but PadLab verification fails | See troubleshooting in the [installation guide](INSTALLATION.md); do not blindly reflash |

Unsupported source example: an identical filename does not guarantee matching contents. Generation is unavailable in this state. The specified source for both profiles is `EasySMX D10 Receiver_V10_251022.exe` (12,957,295 bytes).

![Unsupported official source](../assets/firmware/en/20-receiver-mismatch.svg)

Wired identification failure example: even if the read completes and a backup is saved, the layout check may fail. No erase or write command has been issued in this case.

![Unsupported firmware layout](../assets/firmware/en/41-error-identity.svg)

### 6.3 Distinguish three different failure stages

**Preparation failed before any erase command:** Target preparation failed; this does not mean Flash has been erased or written. Preserve technical details, address the cause, then re-enter UBOOT and read again as prompted.

![Preparation failure before erase](../assets/firmware/en/46-error-before-erase.svg)

**Flashing did not complete:** Keep the device connected and powered. Do not restart or retry flashing. Preserve the backup, interrupted stage and technical details, and investigate first. Closing the window does not reset the controller. Zero progress does not prove that no modification occurred; reading back all bytes with a verification mismatch is not success either.

![Flashing or readback failure](../assets/firmware/en/47-error-flash.svg)

**Readback matched, but some local records could not be saved:** Successful readback still stands. No reflash is needed for this reason. Keep the warning and restart normally to check functionality.

![Readback matched with local record warning](../assets/firmware/en/49-finish-record-warning.svg)

## 7. Finish firmware preparation

After confirming normal boot, connection and basic functions, continue with the [Installation and Device Setup guide](INSTALLATION.md) if you intend to use PadLab. For D10, use Device Setup to verify the corresponding transport. For X01, use wired XInput and follow the installation guide to enable takeover.

Firmware restoration, Windows official driver restoration, stopping takeover, removing a registered device and uninstalling PadLab are different operations. For assistance, report issues on [GitHub Issues](https://github.com/Murphy605/PadLab/issues) with your Windows version, PL / FT versions, controller model, connection type, actual operation stage, technical details and relevant screenshots.

PadLab and FT are independent, unofficial community tools, not affiliated with or endorsed by EasySMX.
