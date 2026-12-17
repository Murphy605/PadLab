# PadLab Installation and Device Setup Guide

Language: **English** | [简体中文](INSTALLATION.zh-CN.md) | [Firmware Guide](FIRMWARE.md) | [Back to README](../../README.md)

For PadLab v0.5.1, EasySMX D10, X01 and Windows x64. This guide covers installation, device registration, driver switching or software takeover, and optional D10 motion calibration. Firmware operations are covered in the separate Firmware Guide. Images are illustrations; actual device IDs, window dimensions and runtime states may differ.

## 1. Download and install

Download the user bundle `PadLab-0.5.1.zip` from the [v0.5.1 release](https://github.com/Murphy605/PadLab/releases/tag/v0.5.1) and extract it completely before installation. The source archive is not an installer. The root contains Setup and the standalone FT. The four HTML files in `01_使用教程 - Guides` open the online guides for this release. FT does not require PadLab installation.

![Extracted release bundle](../assets/setup/en/27-release-files.svg)

Open `02_运行依赖 - Prerequisites` and install the prerequisites you do not already have. Skip compatible prerequisites already installed, and restart Windows if requested by an installer.

![Prerequisites folder](../assets/setup/en/28-prerequisites.svg)

| File | Purpose |
| --- | --- |
| `01_下载NET8 - Download NET8.html` | All users: opens Microsoft's official download page for .NET 8 Desktop Runtime x64 (the desktop runtime, not the SDK) |
| `ViGEmBus_1.22.0_x64_x86_arm64.exe` | All users: installs ViGEmBus for the virtual Xbox 360 controller |
| `HidHide_1.5.230_x64.exe` | Required for X01 takeover: run the included installer |
| `02_X01官方备用下载 - HidHide Official Download.html` | Official fallback download for HidHide; no separate download is needed if using the included EXE |

Do not manually hide D10 in HidHide. PadLab handles device isolation during X01 takeover.

Return to the bundle root and run `PadLab-v0.5.1-Setup.exe`. Setup checks for the .NET desktop runtime, but does not install external dependencies, flash firmware or switch drivers. Launch PadLab from the Start menu or the optional desktop shortcut after installation. If upgrading from an older release, see Section 9 first.

## 2. Prepare your controller

Prepare the appropriate connection and firmware before following the setup section for your controller.

| Controller | Requirements | Setup section |
| --- | --- | --- |
| D10 wired USB | USB data cable; compatible legacy EP83 firmware (500 Hz) or controller V0.1 (EP81 1 kHz); no receiver update required | Section 4 |
| D10 2.4 GHz | USB receiver must have compatible V0.61 (recommended, 1 kHz) or V0.5ae (legacy) firmware | Section 4 |
| X01 wired XInput | Keep the native Windows xusb22 driver; full M and M1–M4 support is verified with compatible BR25 modified firmware (FT V0.1 / original R1) | Section 5 |

If the D10 controller, D10 receiver or X01 controller needs modification, read the appropriate section of the [Firmware Guide](FIRMWARE.md) before running `PadLab_Firmware_Tool_v0.1.0.exe` from the bundle root. Follow the path for your connection, then return here. Do not reflash firmware that is already compatible. X01 wireless operation and other firmware revisions are outside the verified support scope; D10 Bluetooth and Switch modes are not covered by this setup workflow.

D10 uses Device Setup to switch to WinUSB. X01 retains its native driver and uses HidHide and ViGEm for software takeover. **Do not use the D10 driver-switching workflow on X01.**

## 3. Add a device

On first launch with no current registered device, PadLab opens the Add device page automatically. Select the controller model you actually use.

![Controller selection on first launch](../assets/setup/en/58-controller-selection.svg)

If a controller is already registered, open the device selector at the upper left and choose **+ Add device**. The same menu provides **Manage devices**.

![Expanded device selector](../assets/setup/en/59-device-selector.svg)

You select the model; physical confirmation identifies which physical device to register. The candidate list is not automatic identification of controller product models. For initial registration, keeping only the intended controller or receiver connected is recommended. Do not unplug or reconnect other devices during confirmation.

## 4. D10: connect to PadLab

### 4.1 Choose PadLab mode

After selecting D10, choose between two modes. **Windows official mode** keeps the native driver without PadLab enhancements. To use mapping, macros, motion and other enhancements, choose **PadLab mode → Start Device Setup**.

![D10 device mode selection](../assets/setup/en/60-d10-mode-selection.svg)

The main application exits and launches the separate Device Setup tool. Do not use Emergency Toolbox for normal driver switching.

### 4.2 Confirm the physical device

Connect the wired D10 or the prepared 2.4 GHz receiver. Once Device Setup detects a candidate, click **Start first-time setup**. Candidate IDs need not match the example.

![Start D10 first-time setup](../assets/setup/en/02-first-setup.svg)

When the tool shows “Waiting for unplug”, unplug only the target wired D10 data cable or the **USB receiver** for the wireless connection (not the controller itself). Wait for “Waiting for reconnect”, then reconnect the same device. Once the device is detected again, click **Confirm and continue**.

![Confirm and continue](../assets/setup/en/05-confirm-replug.svg)

A previously verified device may proceed directly to the next page without repeating first-time physical confirmation. If no candidates appear, see Section 8.

### 4.3 Switch the driver

After confirming the target, click **Switch to PadLab mode** on the Windows official mode page and approve the administrator request. Do not unplug the device or forcibly close Device Setup while it is processing.

![Switch to PadLab mode](../assets/setup/en/06-enter-padlab.svg)

### 4.4 Restart Windows if requested

Click **Restart Windows now** only if Device Setup requests a restart. Save your other work first; you may choose to restart later. After restarting Windows, launch PadLab using its existing shortcut. If a driver operation is pending, PadLab automatically opens Device Setup to resume it. Do not add the device again or repeat the initial unplug/reconnect confirmation.

![Device Setup requests a restart](../assets/setup/en/07-restart.svg)

### 4.5 Confirm completion

Wait for protocol verification. When the tool shows “Setup complete” or “PadLab mode is ready”, with the current mode shown as “PadLab mode · Ready”, the device has passed verification.

If the first-time registration completion page has a **Done** button, click it to close Device Setup. If you reach the ordinary ready page instead, close the tool normally.

![First-time registration completed](../assets/setup/en/08-registration-complete.svg)

![Ordinary ready state](../assets/setup/en/08-ready.svg)

When integrated Device Setup closes with no pending driver operation, it attempts to reopen PadLab automatically to complete registration. If the main application does not reopen, launch it manually. Confirm that the D10 is registered and managed normally before using enhancements. If verification fails, see Section 8.

## 5. X01: connect to PadLab

### 5.1 Prepare the wired connection

Connect X01 using a USB data cable and select XInput mode. Keep the healthy native Windows xusb22 driver. Install HidHide and ViGEmBus as described in Section 1. See Section 2 for compatible firmware preparation.

Before enabling takeover, follow the controller manufacturer's instructions to clear onboard M1–M4 assignments, preventing native actions and PadLab software mappings from firing together.

### 5.2 Confirm and register the physical controller

Select X01, wait for a candidate device, and click **Start confirmation**.

![Start X01 physical confirmation](../assets/setup/en/62-x01-confirm-start.svg)

Follow the prompts to unplug the target controller and reconnect the same X01. When the target reappears, click **Confirm and add**. If the wrong device is unplugged or the candidate set changes, repeat confirmation as prompted.

![Confirm and add X01](../assets/setup/en/63-x01-confirm-add.svg)

After registration, PadLab opens the device's content page. X01 is initially not managed; registration alone does not enable virtual controller output.

### 5.3 Enable takeover

Click **Enable takeover** in the sidebar for the selected X01, or open **device selector → Manage devices** and click **Enable takeover** on the appropriate X01 card.

![Device management: D10 and X01 controllers in different takeover states](../assets/setup/en/61-device-management.svg)

Read the compatibility and dependency prompt, confirm the native extra-button assignments have been cleared, and click **Continue**.

![Confirm X01 takeover](../assets/setup/en/64-x01-takeover-confirm.svg)

The current dialog still calls the compatible modification “BR25 R1”; FT V0.1 retains that patch behavior.

Wait for takeover to start, then verify that the X01 shows **Managed** in device management. The presence of a “Stop takeover” button alone does not establish that the virtual controller is connected. If the state is Starting takeover or Faulted, see Section 8. The takeover prompt is not firmware identity verification and does not establish compatibility with unverified firmware.

X01 does not support PadLab's D10 motion features; skip Section 6.

## 6. D10: initial motion calibration and activation (optional)

Complete this section only if you want to use six-axis motion. Ordinary button mapping, macros, stick and trigger tuning do not require motion calibration.

### 6.1 Three-axis hardware calibration (15 poses)

Select the managed D10 and open **Motion Control** in the left navigation. Stop motion operation. If the current connection has no valid hardware calibration, click **Calibrate wired three-axis hardware** or **Calibrate 2.4G three-axis hardware**, as appropriate, in the left column. Use the actual calibration status of the wired or 2.4 GHz connection.

![Motion Control and hardware calibration entry](../assets/setup/en/45-motion-navigation.svg)

Click **Start Calibration** and follow the instructions to place or hold the controller in each pose.

![15-pose hardware calibration](../assets/setup/en/14-hardware-calibration-intro.svg)

Keep each pose stable and do not operate buttons or sticks. Angles are guides; the tool advances automatically when stable-capture requirements are met, without manual confirmation of each pose.

![Hardware calibration pose example](../assets/setup/en/15-hardware-calibration-pose.svg)

After all 15 poses are captured successfully and calibration is saved, **fully exit and reopen PadLab**. Choose “Exit application”, not “Minimize application”, in the close confirmation dialog. The current session does not automatically load newly saved hardware calibration; valid calibration normally does not need to be repeated on every launch.

![Hardware calibration saved](../assets/setup/en/22-hardware-calibration-saved.svg)

### 6.2 Static calibration

Reopen PadLab, return to Motion Control, and confirm that hardware calibration is loaded for the current connection. Click **Static calibration**, place the controller face up on a stable, level table, confirm and keep it still until gyro calibration completes.

![Static calibration prompt](../assets/setup/en/16-static-calibration.svg)

### 6.3 Hold the controller naturally and enable motion

Motion remains off after static calibration. Hold the controller naturally and click **Enable Motion**, or briefly press **M + D-pad Up** to enable it. Do not use the stationary table pose as your holding center. The recenter shortcut is user-assigned; M + D-pad Right in the illustration is an example, not a default assignment.

![Calibrated, motion not enabled](../assets/setup/en/24-motion-calibrated.svg)

## 7. Device management and restoration

Switch controllers using the upper-left selector or open **Manage devices** (see the device management image in Section 5.3). Each registered device has independent profiles. Use the Serial / ID to distinguish multiple controllers of the same model. When a controller is online and its vibration path is available, click **Identify device** to make it vibrate.

Manual profile selection locks the profile for the current device. Resume automatic switching from the profile selector, or hold **M + D-pad Up** on D10 / **M + M1** on X01 for one second. Resuming automatic switching does not necessarily return to Desktop; fully exiting PadLab resets the manual lock. The D10 short press of M + D-pad Up is a different operation from this long press.

### 7.1 D10: restore the official driver or switch back

Open **Manage devices → target D10 → Device setup**. In Device Setup, click **Restore Windows official mode**, approve administrator permission, restart if requested and wait for restoration to complete.

![D10 Windows official mode restored](../assets/setup/en/09-restored.svg)

Closing PadLab or unplugging a controller does not automatically restore the official driver. Restoring the driver does not revert receiver firmware.

To use PadLab again, reopen Device Setup from the same entry. An already verified device normally displays the official mode directly; click “Switch to PadLab mode”. If the connection or USB instance changes and the device is no longer recognized as verified, follow the actual confirmation prompts.

### 7.2 X01: stop takeover

Click **Stop takeover** in the selected X01's sidebar or on its device management card. Wait for the operation to finish and confirm native input has returned. Normal takeover shutdown releases the device hiding responsibility held by PadLab; it does not change the native Windows driver or restore firmware. If problems persist, see Section 8.

To remove the firmware patch, see X01 factory function restoration in the [Firmware Guide](FIRMWARE.md).

### 7.3 Remove a registered device

In Manage devices, choose the appropriate device and click **Remove**. This permanently deletes this device’s local profiles, calibration and cache. Export profiles you wish to retain first. Adding it again starts with defaults. An online D10 must restore its official driver first; an offline D10 can be removed without changing its Windows driver binding. PadLab handles stopping X01 takeover and restoring native input. Other devices and external exports are retained. Multiple X01 controllers need distinct USB serials; restoration and repatching can change device identity.

## 8. Troubleshooting

| Situation | What to do |
| --- | --- |
| No D10 candidate detected | Check the USB data cable or receiver connection, device mode and compatible firmware; wait for detection to refresh |
| Wired D10 still missing | Check VID/PID with USBTreeView. `11C0:5506` is a known early identity outside the current setup path; see D10 wired controller V0.1 in the Firmware Guide. Do not use a receiver updater on the controller |
| Unable to uniquely confirm the target | Start again and unplug/reconnect only the same target |
| Administrator operation canceled | Check the current state before retrying |
| Restart required or not confirmed | Perform an actual Windows restart (not logout or sleep), open PadLab to resume, and use the manual confirmation entry if required |
| Code 28 | Restore the official Windows driver as prompted by Device Setup, then set up again |
| Previous switch or restoration incomplete | Complete the current operation or restore as prompted before switching another target |
| D10 verification failed | Restore the official driver as prompted; check the actual model and connection. For wireless use, check V0.61 or V0.5ae receiver firmware; for wired use check the model and controller firmware |
| X01 takeover unavailable | Check wired XInput, native driver, HidHide, ViGEmBus and the current runtime state |
| X01 duplicate actions | Confirm that native M1–M4 assignments have been cleared |
| Multiple X01 identity conflict | Check that USB serials differ; keep only the target connected if needed |

![D10 verification failure example](../assets/setup/en/13-verification-failed.svg)

### 8.1 Emergency Toolbox

If normal Device Setup or stopping takeover cannot resolve a problem, select the affected controller, open **App Settings**, scroll down, and click **Open Emergency Toolbox**.

![D10 tool entries in App Settings](../assets/setup/en/01-device-setup-entry.svg)

**D10:** Keep only the connection to be recovered, click **Detect Driver Status**, and wait for the read-only result. Proceed with recovery only if the relevant recovery button is available. The toolbox uses Device Setup to restore the target's official Windows driver, may require a restart, and does not modify firmware.

![D10 Emergency Toolbox](../assets/setup/en/19-emergency-toolbox.svg)

**X01:** Open Emergency Toolbox in App Settings for the selected X01 and click **Check Takeover Status**. If recovery is available, click **Force Stop Takeover** and confirm. This stops takeover for the target and releases PadLab's device hiding responsibility without switching the driver. If recovery remains incomplete, check the background service and detect again.

![X01 Emergency Toolbox](../assets/setup/en/19-emergency-toolbox-x01.svg)

If no recovery entry is available, preserve diagnostic details and report the problem rather than arbitrarily replacing drivers with third-party tools.

## 9. Upgrade and uninstall

Before upgrading, fully exit the previous PadLab version (including the tray) and Device Setup, then run the new Setup over the existing installation. Compatible firmware does not require reflashing for a software update.

If no new device registry exists and exactly one previously verified D10 is recorded, PadLab can automatically register it and inherit the legacy configuration. When adding D10 manually, an inheritance prompt may appear if legacy configuration is still available. Declining inheritance does not delete the existing configuration. Newer configuration formats are not guaranteed to work with older releases.

Before uninstalling, restore Windows official mode for D10 devices you want to keep using natively, stop X01 takeover, and confirm completion. Fully exit PadLab and uninstall it through Windows Installed apps. Uninstall does not automatically restore D10 drivers, restore firmware or remove third-party dependencies; user configuration is retained. Uninstalling is different from removing a registered device in Manage devices.

For help, report problems on [GitHub Issues](https://github.com/Murphy605/PadLab/issues) with your Windows version, PadLab version, controller model, connection type, actual device state, reproduction steps and relevant screenshots or diagnostic details.

PadLab is independent and unofficial, not affiliated with or endorsed by EasySMX.
