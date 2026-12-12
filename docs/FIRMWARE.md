# PadLab Firmware Guide

Language: **English** | [简体中文](FIRMWARE.zh-CN.md) | [Installation and Device Setup](INSTALLATION.md) | [Back to README](../README.md)

For PadLab v0.4.5, EasySMX D10 and X01. This guide covers firmware preparation and restoration, not Windows driver switching or PadLab takeover. Images are illustrations; actual serials, backup paths and window appearance may differ. The third-party D10 updater retains its original English interface.

## 1. Before you begin

Download `PadLab-0.4.5.zip` from the [v0.4.5 release](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5) and extract it completely. The firmware utilities run independently; PadLab does not need to be installed first.

| Controller and connection | Firmware preparation |
| --- | --- |
| D10 wired USB | Use compatible controller firmware; no receiver update is needed |
| D10 2.4 GHz | Requires compatible V0.5ae receiver firmware; skip if already compatible |
| X01 wired XInput | Full M and M1–M4 support is verified with compatible BR25 R1 modified firmware; skip if already using compatible modified firmware |

Updating PadLab itself does not require reflashing compatible firmware. X01 wireless operation and other firmware revisions are outside the verified support scope.

> Firmware modification can damage hardware. The D10 tool modifies the **USB receiver**; the X01 tool modifies the **controller itself**. Do not interchange them. Keep the device connected and powered, and do not close the utility during flashing. Fully exit PadLab (including the tray) and Device Setup before starting.

## 2. D10: prepare the 2.4 GHz receiver

Skip this section if you use wired USB or already have a compatible V0.5ae receiver.

### 2.1 Obtain the specified official firmware

Open `02_D10接收器固件 - D10 Receiver Firmware` and run `D10_Receiver_Firmware_Patcher.exe`. Change the language if needed. Click **EasySMX Official Download** to obtain the specified official updater: `EasySMX D10 Receiver_V10_251022.exe`.

![D10 firmware utility folder](assets/setup/en/29-patcher-files.svg)

![D10 Patcher start screen](assets/setup/en/30-patcher-start.svg)

Neither the official updater nor the generated modified updater is distributed in the PadLab bundle. The patcher accepts only the specified official file after identity verification.

### 2.2 Verify and create the modified updater

Click **Select official firmware…**, manually choose the downloaded file, and confirm the green verification-success message. See Section 3 if the file is rejected.

![Official file verified](assets/setup/en/31-patcher-verified.svg)

Click **Create V0.5ae…** and select a location in the Save As dialog. The default filename is `D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`. Wait for creation and verification to succeed. The normal workflow does not modify the original input or overwrite an existing target file. Click **Run updater** when finished.

![Modified updater created successfully](assets/setup/en/34-patcher-success-dialog.svg)

### 2.3 Flash the receiver

Connect the D10 USB receiver. The updater may initially show `OFFLINE`. Keep the receiver connected and hold the **pairing button on the receiver** for about five seconds to enter update mode. Wait for `ONLINE`, then click **Update Firmware**.

![Receiver ONLINE](assets/setup/en/39-updater-online.svg)

Wait for `SUCCESS` and `100%`, close the updater, then unplug and reconnect the receiver. The updater has reported success; actual PadLab compatibility is determined by protocol verification in Device Setup.

![Receiver update successful](assets/setup/en/40-updater-success.svg)

The D10 patcher's [previously published standalone source](https://github.com/Murphy605/PadLab/releases/download/v0.1.0/D10_Receiver_Firmware_Patcher_V1_Source.zip) remains available separately. You do not need an older PadLab release to use the utility.

## 3. D10: troubleshooting

| State | What to do |
| --- | --- |
| `SOURCE_IDENTITY_MISMATCH` or unsupported source file | Obtain the specified official updater again; do not bypass verification |
| Updater shows `OFFLINE` | Check the receiver connection and enter update mode as described in Section 2.3 |
| Update does not show `SUCCESS / 100%` | Do not treat the update as complete; preserve the state and report the error |
| Update succeeds but PadLab verification fails | See Troubleshooting in the [Installation and Device Setup guide](INSTALLATION.md) |

![Unsupported official file example](assets/setup/en/35-patcher-invalid.svg)

This guide does not provide an unverified procedure for restoring the original D10 receiver firmware. Restoring Windows official mode in PadLab restores the Windows driver, not the receiver firmware.

## 4. X01: modify the controller firmware

Only for the verified EasySMX X01 BR25 firmware layout. The utility enables support for M and M1–M4 and assigns a random eight-digit USB serial during initial modification.

**Why change the USB serial?** In two-controller testing, two X01 units with the same factory USB serial appeared as only one corresponding USB root device in Windows. With different serials, the two controllers could be identified independently. Changing the serial allows Windows and PadLab to identify and manage multiple X01 controllers separately.

### 4.1 Start the utility and enter download mode

Fully exit PadLab and connect only the X01 you intend to modify, using a USB data cable. Open `03_X01手柄固件 - X01 Firmware`, run `X01_Firmware_Patcher.exe`, and approve the administrator prompt. No separate Python installation is required.

![X01 firmware utility folder](assets/setup/en/46-x01-patcher-files.svg)

![X01 Patcher start screen](assets/setup/en/48-x01-patcher-start.svg)

Hold **X + Y + HOME** to enter download mode, then click **Refresh connection**. Continue when the utility shows “BR25 download-mode device detected · Firmware not yet identified”. Detecting the download interface does not establish firmware compatibility.

### 4.2 Identify, back up and prepare the patch

Click **Identify and patch**. Wait while the utility reads the firmware, saves a backup and identifies the firmware. Confirm that it shows “Factory firmware recognized · Patch prepared”, review the current and target serials, and keep the original BIN file in the backup folder.

![Factory firmware recognized and patch prepared](assets/setup/en/50-x01-patcher-prepared.svg)

No Flash erase or write occurs before flash confirmation. If the utility shows “Modified firmware recognized · Restore prepared”, it has recognized an already modified controller. To keep using the modified firmware, simply close the utility; there is no need to restore and patch it again.

### 4.3 Confirm and flash

Click **Flash modified firmware**, read the confirmation prompt, and choose Yes to proceed. Wait for writing and readback verification to finish.

![Confirm flashing modified firmware](assets/setup/en/51-x01-patcher-confirm.svg)

When the utility shows “All written sectors verified. Reconnect the controller and test its functions.”, reconnect the controller and check its functions. A full progress bar alone does not indicate success.

![Flashing successful](assets/setup/en/52-x01-patcher-success.svg)

Use wired XInput afterwards. Clear the controller's native M1–M4 assignments before enabling PadLab takeover. See the [Installation and Device Setup guide](INSTALLATION.md) for registration and takeover.

## 5. X01: restore factory functions (optional)

To remove the extra-button patch, stop X01 takeover and fully exit PadLab. Enter download mode as described in Section 4.1, refresh the connection, and click **Identify and patch**. When the modified firmware is recognized, the third button becomes **Restore factory functions**.

![Factory function restoration prepared](assets/setup/en/53-x01-patcher-restore.svg)

Click the restore button, review the prompt and confirm. Wait for all written sectors to be verified, then reconnect the controller and test its functions.

![Confirm restoration of factory functions](assets/setup/en/57-x01-patcher-restore-confirm.svg)

Restoration removes the M patch and restores the fixed reference serial `32869681`, leaving firmware regions outside the modification unchanged. It is **not a byte-for-byte reflash of your controller's original full backup**. Arbitrary BIN flashing and automatic unbricking are not supported.

Patching again assigns a new random eight-digit serial. PadLab does not automatically reuse the configuration associated with the previous device identity. The random value excludes the current serial and fixed reference value, but there is no global collision check. Confirm that USB serials differ when using multiple X01 controllers.

## 6. X01: troubleshooting and backups

Use the current status message in the main window to determine what to do. The text area at the bottom shows the underlying error details.

| Main window status | What to do |
| --- | --- |
| No download-mode device detected | Check the data cable and download mode; refresh the connection |
| Multiple download-mode devices detected | Keep only the target controller connected, then refresh |
| Connection check failed | Review the details, check the connection and refresh |
| Identification or preparation failed; no Flash erase/write | Investigate the failure, keep any backup, and do not force unsupported firmware |
| Flash not completed | Keep the controller connected and powered; do not restart or flash again; preserve the state and report the problem |

### 6.1 Identification failure

`Unsupported hardware`, `Unsupported firmware / unknown firmware state` or `Firmware CRC mismatch` indicates that the hardware or firmware failed the utility's checks. Identification or preparation failure does not erase or write Flash. If reading and backup completed successfully, the original BIN remains available; an incomplete read or failed save may leave no complete backup. The progress bar may already be full, but this does not mean modification succeeded.

![Unsupported firmware example](assets/setup/en/55-x01-patcher-unsupported.svg)

### 6.2 Flashing failure

`Readback mismatch` means that the contents read back from a written sector do not match the target. Communication errors such as `Transfer failed` and `SCSI status` may occur during identification or flashing; use the current main window status to distinguish the two.

**Once flashing has failed, even zero progress does not mean Flash is unchanged.** Keep the controller connected, do not restart or retry, and preserve the window and error details for reporting.

![Flash readback failure example](assets/setup/en/56-x01-patcher-write-failed.svg)

### 6.3 Keep backups and report problems

The default backup location is `%LOCALAPPDATA%\X01 Firmware Patcher\Backups`. Each preparation uses a separate timestamped folder. Click **Open backup folder** to view the files for the current operation, if saved. Keep the original BIN and any prepared target file. An unsupported firmware image that was fully read and saved is normally retained as `unknown_read.bin`.

The detail area accumulates text in the window; it does not automatically create a separate log file. When reporting a problem, copy the latest error details or save a full window screenshot, and describe the steps and device state. If a full manufacturer firmware backup is requested, share it privately rather than uploading it to a public issue.

## 7. Continue to PadLab setup

Return to the [Installation and Device Setup guide](INSTALLATION.md) and register the appropriate controller. Successful flashing does not mean PadLab takeover has been completed.

The X01 Patcher's corresponding source is provided separately as `X01_Firmware_Patcher_V1_Source.zip` on the [v0.4.5 release page](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5). Report issues on [GitHub Issues](https://github.com/Murphy605/PadLab/issues).

PadLab and its firmware modification tools are independent and unofficial, not affiliated with or endorsed by EasySMX.
