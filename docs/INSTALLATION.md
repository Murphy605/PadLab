# PadLab Installation and Device Mode Guide

Language: [简体中文](INSTALLATION.zh-CN.md) | **English** | [Back to home](../README.md)

For PadLab 0.4.2, EasySMX D10 and Windows x64. This guide covers installation, receiver firmware preparation, switching device modes, initial motion calibration, and driver recovery. PadLab and the patcher illustrations are reconstructed from their source. The third-party updater illustrations retain the observed English interface. All images are illustrative, not screenshots; actual device IDs, system file dialogs, window sizes and states may differ.

## 1. Download and install

Download the user bundle from the [latest release](https://github.com/Murphy605/PadLab/releases/latest) (`PadLab-0.4.2.zip` for 0.4.2). Extract the entire archive before installing. The source archive is not the normal installation package.

Install the following components in order. Skip prerequisites already installed.

![Release bundle contents](assets/setup/en/27-release-files.svg)

![Prerequisites folder](assets/setup/en/28-prerequisites.svg)

| File | Purpose |
| --- | --- |
| `Prerequisites/PadLab_Download_NET8_Desktop_Runtime.html` | Open Microsoft's download page and install the Windows x64 .NET 8 Desktop Runtime, not the SDK |
| `Prerequisites/ViGEmBus_1.22.0_x64_x86_arm64.exe` | Install ViGEmBus for virtual Xbox 360 controller output |
| `PadLab-v0.4.2-Setup.exe` | Install PadLab |

Before upgrading, fully exit the old PadLab instance, including the system tray, and close Device Setup. Setup does not install these prerequisites or switch device drivers automatically. Launch PadLab from the Start menu or an optional desktop shortcut after installation.

## 2. Choose your connection

- **Wired USB:** Connect the D10 with a data cable. Skip Section 3 and go directly to Section 4. No firmware flashing is required.
- **2.4 GHz:** Use the D10 USB receiver. If it already has supported V0.5ae firmware, skip Section 3. Otherwise, prepare the receiver first.

For first-time setup, keep only the connection you intend to configure whenever possible. The controller itself does not need to be flashed. This installation workflow does not use Bluetooth or Switch mode.

## 3. 2.4 GHz only: prepare the receiver firmware

> **Important:** Firmware updates can damage hardware. This procedure is only for the supported D10 USB receiver, not the controller, other devices or other firmware files. Skip it for wired USB or an already compatible V0.5ae receiver.

### 3.1 Obtain the specified official updater

Open `Receiver Firmware Patcher/D10_Receiver_Firmware_Patcher.exe` in the extracted bundle. Switch the language in the upper-right corner if needed. Click **EasySMX Official Download** and obtain:

`EasySMX D10 Receiver_V10_251022.exe`

PadLab does not bundle the official updater or modified firmware. The patcher accepts only the specified official file after identity verification.

![Patcher folder](assets/setup/en/29-patcher-files.svg)

![Receiver Firmware Patcher startup (interface illustration)](assets/setup/en/30-patcher-start.svg)

### 3.2 Select and verify the official file

Click **Select official firmware...**, select the downloaded file manually, and confirm that the green verification message appears.

![Select the official updater](assets/setup/en/36-patcher-select-file.svg)

![Official updater verified (interface illustration)](assets/setup/en/31-patcher-verified.svg)

If the tool reports `SOURCE_IDENTITY_MISMATCH` or an unsupported source file, stop and select the correct official updater. Do not bypass verification.

![Unsupported source file](assets/setup/en/35-patcher-invalid.svg)

### 3.3 Create and run the V0.5ae updater

Click **Create V0.5ae...** and choose a destination in the Save As dialog. The default filename is `D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`. Wait for creation and verification to succeed. The normal creation workflow does not modify the original official file or overwrite an existing output.

Click **Run updater** after success.

![Save As](assets/setup/en/37-patcher-save-as.svg)

![Creating and verifying](assets/setup/en/32-patcher-creating.svg)

![Creation succeeded](assets/setup/en/34-patcher-success-dialog.svg)

### 3.4 Enter update mode and flash the receiver

Connect the D10 USB receiver. The updater may initially show `OFFLINE`. Keep the receiver connected and hold the **pairing button on the receiver** for about five seconds to enter update mode. Wait for `ONLINE`.

![OFFLINE](assets/setup/en/38-updater-offline.svg) 

![ONLINE](assets/setup/en/39-updater-online.svg) 

Click **Update Firmware** only when the updater is `ONLINE`. Do not disconnect the receiver, close the updater or interrupt power while updating. Wait for `SUCCESS` and `100%`, close the updater, then unplug and reconnect the receiver.

![SUCCESS 100% (interface illustration)](assets/setup/en/40-updater-success.svg)

If the updater does not go online or does not report success, do not treat the operation as complete. Preserve the observed state and report the issue. Compatibility is established by Device Setup's actual protocol verification.

The patcher's [historically published source code](https://github.com/Murphy605/PadLab/releases/download/v0.1.0/D10_Receiver_Firmware_Patcher_V1_Source.zip) is available separately. You do not need to download an older PadLab release to use the patcher.

## 4. First-time switch to PadLab mode

Wired and 2.4 GHz connections share this workflow. For wireless setup, unplug and reconnect the USB receiver, not the controller itself.

### 4.1 Open Device Setup

Launch PadLab. Select **App Settings** at the bottom of the left navigation, scroll down to **Device Setup**, and click **Open Device Setup**. Do not use the Emergency Toolbox for normal switching.

![Lower App Settings section: sidebar and both tool entries (source illustration)](assets/setup/en/44-settings-navigation.svg)

![Device Setup entry (source illustration)](assets/setup/en/01-device-setup-entry.svg)

### 4.2 Start first-time setup

When Device Setup detects a candidate, click **Start first-time setup**. Candidate IDs are examples and do not need to match the illustrations.

![First-time setup (source illustration)](assets/setup/en/02-first-setup.svg)

### 4.3 Unplug and reconnect the same target

When **Waiting for unplug** appears, unplug only the wired D10 data cable or 2.4 GHz receiver you intend to configure. Wait for **Waiting for reconnect**, then reconnect the same device.

![Waiting for unplug (source illustration)](assets/setup/en/03-wait-unplug.svg)

![Waiting for reconnect (source illustration)](assets/setup/en/04-wait-reconnect.svg)

Once the device is detected again, click **Confirm and continue**.

![Confirm reconnection (source illustration)](assets/setup/en/05-confirm-replug.svg)

### 4.4 Switch the driver

After confirming the target, the page shows Windows official mode. Click **Switch to PadLab mode** and approve the Windows administrator request.

![Switch to PadLab mode (source illustration)](assets/setup/en/06-enter-padlab.svg)

Do not unplug the device or forcibly close the tool while the operation is processing.

![Switching (source illustration)](assets/setup/en/18-switching.svg)

### 4.5 Restart Windows if requested

Click **Restart Windows now** only if Device Setup requests a restart. Save other work first; you may also choose Later. After restarting Windows, launch PadLab and reopen Device Setup to continue. First-time unplug/replug confirmation does not need to be repeated.

![Restart if required (source illustration)](assets/setup/en/07-restart.svg)

### 4.6 Confirm success

Wait for device verification to finish. After restarting, the verification and initial setup completion screens may appear only briefly before the ready screen shown below. When **Setup complete** or **PadLab mode is ready** appears and the current mode is **PadLab mode · Ready**, close Device Setup and return to the main application.

![Verified device ready (source illustration)](assets/setup/en/08-ready.svg)

## 5. Initial motion calibration and activation

If you only use button mappings, macros, stick tuning or trigger tuning, you do not need to perform motion calibration for those features. Complete this section when you want to use six-axis motion controls.

### 5.1 Three-axis hardware calibration (15 poses)

Select **Motion Control**, the third item in the left navigation, and find hardware calibration in the left column. If the current connection has no valid hardware calibration, click **Calibrate wired three-axis hardware** or **Calibrate 2.4G three-axis hardware**, as appropriate. Stop motion operation before starting.

![Motion Control left-side crop: navigation, six-axis operation, and hardware calibration (source illustration)](assets/setup/en/45-motion-navigation.svg)

![Hardware calibration entry](assets/setup/en/41-hardware-calibration-entry.svg)

![Hardware calibration introduction (wired example, source illustration)](assets/setup/en/14-hardware-calibration-intro.svg)

Click **Start Calibration**. Follow the on-screen directions for each pose. Keep the controller stable and do not operate buttons or sticks. Angles are guides; the tool advances automatically when stable capture requirements are met.

![First calibration pose (source illustration)](assets/setup/en/15-hardware-calibration-pose.svg)

After all 15 poses succeed and hardware calibration is saved, **fully exit and reopen PadLab**. Choose **Exit application**, not **Minimize application**, in the close confirmation dialog. Valid hardware calibration normally does not need to be repeated each launch; use the calibration status for the current wired or 2.4 GHz connection.

![Hardware calibration saved](assets/setup/en/22-hardware-calibration-saved.svg)

![Exit application confirmation](assets/setup/en/21-exit-confirmation.svg)

### 5.2 Static calibration

Return to Motion Control and confirm that hardware calibration is loaded for the current connection. Click **Static calibration**, place the controller face-up and level on a stable table, confirm, and keep it still until gyro calibration completes.

![Static calibration prompt (source illustration)](assets/setup/en/16-static-calibration.svg)

![Static calibration in progress](assets/setup/en/26-static-calibration-progress.svg)

![Static calibration complete](assets/setup/en/23-static-calibration-complete.svg)

### 5.3 Hold the controller naturally and enable motion

In the current version, motion remains off after static calibration. Hold the controller naturally and click **Enable Motion**, or tap **M + D-pad Up**. Do not use the stationary table pose as your intended holding center.

![Calibrated, motion off](assets/setup/en/24-motion-calibrated.svg)

![Motion running](assets/setup/en/25-motion-running.svg)

## 6. Restore Windows official mode and switch back

### 6.1 Restore official mode

To return to the ordinary Windows driver, open **App Settings → Device Setup → Open Device Setup**. When the target is in PadLab mode, click **Restore Windows official mode**, approve administrator permission, restart if requested and wait for restoration to complete.

![Restore button (source illustration)](assets/setup/en/08-ready.svg)

![Restoring official mode](assets/setup/en/42-restoring.svg)

![Restore completed (source illustration)](assets/setup/en/09-restored.svg)

Closing PadLab, exiting the tray or unplugging the device is not equivalent to restoring the Windows driver. Restoring Windows official mode changes the Windows device driver; it does not automatically revert the receiver firmware.

### 6.2 Switch back to PadLab

Reopen Device Setup. An already verified device normally displays the official mode directly. Click **Switch to PadLab mode** without repeating first-time unplug/replug confirmation.

![Switch an already verified device (source illustration)](assets/setup/en/10-verified-official.svg)

If you change the connection, the USB instance changes or the device is no longer recognized as verified, follow the actual first-time setup prompts. If multiple verified devices are detected, temporarily keep only the one you intend to operate.

## 7. Troubleshooting

Use normal Device Setup first. Do not replace drivers arbitrarily with third-party tools.

| State | What to do |
| --- | --- |
| No candidate device detected | Check the data cable or receiver connection; wait for automatic refresh |
| Unable to uniquely identify the device | Start again and unplug/reconnect only the same target |
| Administrator operation canceled | Check the current state again and retry when needed |
| Restart required | Perform an actual Windows restart and reopen Device Setup; logging out or sleeping is not a restart |
| Unable to automatically confirm Windows restart | Restart manually and use the confirmation button provided by the tool |
| Code 28 | Restore Windows official mode before setting up PadLab |
| PadLab mode setup is not complete | Continue setup or restore Windows official mode as prompted |
| Device verification did not pass | Restore Windows official mode as prompted; check receiver compatibility for wireless use |
| Previous restore operation is not complete | Continue restoration rather than starting a switch for another target |

![Code 28 recovery entry (source illustration)](assets/setup/en/11-code28.svg)

![Incomplete setup (source illustration)](assets/setup/en/12-incomplete.svg)

![Verification failed (source illustration)](assets/setup/en/13-verification-failed.svg)

Only when normal switching cannot resolve a confirmed driver problem, select **App Settings** in the left navigation, scroll down, and click **Open Emergency Toolbox** in the left card (see Section 4.1). Keep only the connection to be recovered, click **Detect Driver Status** and wait for the read-only check. A forced-recovery button becomes available only after a problem is detected for the corresponding connection. Follow the actual recovery prompts. If no recovery action is available, preserve diagnostics and report the issue rather than forcibly changing drivers.

![Emergency Toolbox initial state (source illustration)](assets/setup/en/19-emergency-toolbox.svg)

## 8. Upgrade and uninstall

Before upgrading, fully exit the old application and Device Setup, then run the new Setup. Users with a supported V0.5ae receiver do not need to reflash it for the 0.4.2 wireless button compatibility fix.

To keep using the ordinary Windows controller driver after uninstalling, first restore Windows official mode as described in Section 6 and confirm completion. Fully exit PadLab, then uninstall it through Windows Installed apps. Uninstall preserves user configuration and does not automatically restore the device driver.

For help, report the Windows version, PadLab version, connection type, Device Setup state, reproduction steps and relevant screenshots or diagnostics in [GitHub Issues](https://github.com/Murphy605/PadLab/issues).
