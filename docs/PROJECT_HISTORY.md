# PadLab Project History

Language: [简体中文](PROJECT_HISTORY.zh-CN.md) | **English**

This document records PadLab's version history since its first public release, including public releases and internal development versions. Changes from internal versions are distributed together in subsequent public releases.

For the project's origins and early technical research, see the [Development Journey](../HISTORY.md).

## 0.1.0 — First Public Release

**2026-11-25 · Public release**

- Support for EasySMX D10 over wired USB and 2.4 GHz wireless connections.
- Six-axis motion steering on PC, center calibration, and 15-pose hardware calibration.
- Button, analog axis, keyboard, mouse, and macro mappings.
- Game profiles, automatic profile switching, and shortcuts.
- Switching between PadLab mode and the official Windows driver mode, driver recovery, and virtual Xbox 360 controller output.
- Device diagnostics, runtime logs, and a standalone Receiver Firmware Patcher.

[Release page](https://github.com/Murphy605/PadLab/releases/tag/v0.1.0)

## 0.1.1 — Localization Improvements

**2026-11-26 · Internal version**

- Improved Chinese and English interfaces, numeric validation, device status messages, and calibration prompts.
- Fixed remaining Chinese application messages in the English interface.
- Improved live language switching.
- Standardized engineering log language while retaining original system diagnostic information.

## 0.1.2 — Internal Maintenance

**2026-11-26 · Internal version**

- Fixed clipped English pose instructions in hardware calibration.
- Reduced the hold duration for M + D-pad shortcuts from 3 seconds to 1.5 seconds.
- Unified the output directory for standard and engineering diagnostics.
- Improved installation, upgrades, and user-state preservation.

## 0.2.0 — Tilt Control

**2026-11-26 to 2026-11-27 · Internal version**

- Expanded the original motion steering into general-purpose Tilt Control.
- Added six single-axis and dual-axis output combinations across the left and right sticks.
- Added independent axis inversion, full-output angle, deadzone, and response curves.
- Added natural holding-position centering, runtime recentering, and vibration feedback.
- Added combination of motion and physical stick input.
- Added live output previews, precise numeric editing, automatic saving, and resetting to defaults.
- Added independent horizontal and vertical axis tuning and linked parameters.

## 0.2.1 — Gyro Mouse

**2026-11-27 · Internal version**

- Added Gyro Mouse, converting controller angular velocity into relative mouse movement.
- Supported multiple motion coordinate spaces and independent axis enabling and inversion.
- Supported always-on, hold-to-enable, and hold-to-pause activation.
- Added button capture, trigger activation thresholds, and physical stick suppression settings.
- Added sensitivity, low-speed ramp-up, acceleration curves, and temporary sensitivity multipliers.
- Added live mouse output previews and independent reset to defaults.
- Improved pause, resume, and related diagnostic logic.

## 0.2.2 — Gyro Stick

**2026-11-27 · Internal version**

- Added Gyro Stick, converting controller angular velocity into virtual stick output.
- Supported left and right stick output targets, with options to preserve or replace physical stick input.
- Shared angular velocity processing with Gyro Mouse.
- Supported independent coordinate spaces, axis tuning, full-output speed, low-speed ramp-up, and center compensation.
- Supported response curves, acceleration, and temporary sensitivity multipliers.
- Added live stick output previews and independent reset to defaults.

## 0.2.3 — Unified Motion Activation and Interface

**2026-11-27 to 2026-11-28 · Internal version**

- Unified activation mechanisms across Tilt Control, Gyro Mouse, and Gyro Stick.
- Supported four activation modes: always on, hold to enable, hold to pause, and toggle.
- Supported two independent activation buttons with separate trigger thresholds.
- Improved motion pause, resume, and status displays.
- Unified activation settings, temporary sensitivity multipliers, and percentage-based sensitivity displays.
- Improved coordinate-space explanations, shared control styles, and device setup interactions.

## 0.2.4 — Motion Bindings

**2026-11-28 · Internal version**

- Added independent Motion Bindings.
- Supported four independent directional tilt thresholds, hysteresis, and simultaneous diagonal activation.
- Supported triggering keyboard, mouse, virtual controller buttons, and macros through tilt gestures.
- Added independent activation settings that do not depend on the current motion output mode.
- Improved motion-triggered macro execution, stopping, and state cleanup.
- Fixed several input recording, macro selection, and interface display issues.

## 0.2.5 — Motion and Physical Stick Composition

**2026-11-28 · Public release**

- Reworked Gyro Stick and physical stick composition, replacing direct addition of stick outputs with velocity-domain composition.
- Supported dual-axis composition, cancellation of opposing inputs, and radial limiting.
- Improved preservation of physical input on inactive axes and when motion contributes zero output.
- The composition approach draws on public mathematical ideas from JoyShockMapper without incorporating its source code or dependencies.

This public release includes all cumulative changes from 0.1.1 through 0.2.4.

[Release page](https://github.com/Murphy605/PadLab/releases/tag/v0.2.5)

## 0.3.0 — Stick Tuning

**2026-11-29 · Internal version**

- Added independent tuning for the left and right physical sticks, with raw passthrough by default.
- Supported inner deadzone, anti-deadzone, full-output position, and maximum output settings.
- Supported response curve presets, custom control points, X/Y scaling, and inversion.
- Supported circular and D10 rounded-square input boundaries.
- Supported preserved input, circular, and full-square output boundaries.
- Added live previews of input, output, and effective travel.
- Supported automatic saving and independent reset to defaults.

## 0.3.1 — Trigger Tuning and Rapid Trigger

**2026-11-29 · Internal version**

- Added independent LT/RT tuning with raw passthrough, continuous analog output, and digital output.
- Supported deadzone, anti-deadzone, full-output position, maximum output, and response curves.
- Added fixed triggering and dynamic Rapid Trigger.
- Supported independent press and release thresholds and dynamic trigger distances.
- Supported retriggering buttons or macros after partial release.
- Added live previews of travel, peaks, valleys, and the next trigger position.
- Fixed a source-axis zeroing issue in cross-stick axis mappings.

Rapid Trigger requires continuous analog trigger input and does not apply to the microswitch setting, which reports only pressed and released states.

## 0.3.2 — Live Preview Improvements

**2026-11-29 · Internal version**

- Increased the target refresh rate of live previews to 60 FPS.
- Improved data reading and drawing for motion, sticks, and triggers.
- Reduced unnecessary refreshes in hidden windows and inactive pages.
- Improved calibration progress, countdowns, and status displays.

Interface refresh rate and device polling rate are independent.

## 0.3.3 — Four-Direction Stick Mapping

**2026-11-30 · Internal version**

- Added independent four-direction keyboard mapping for both physical sticks.
- Supported WASD, arrow keys, and custom key assignments.
- Supported simultaneous diagonal key activation and unbinding individual directions.
- Supported a radial activation threshold of 5%–100%, with a default of 25%.
- Added live direction previews, configuration copying, and reset to defaults.

## 0.3.4 — Macro Editing and Toggle Hold

**2026-11-30 · Internal version**

- Supported deleting individual macro timeline items and editing press and release events.
- Supported individual delay editing, standard delay overrides, and custom waits.
- Added a fifth macro playback mode: Toggle Hold.
- Supported holding the final pressed state after the first activation and releasing it on the next activation.
- Added a dedicated recording mode that captures press events only.
- Added an exit prompt for unsaved macro drafts.
- Improved macro recording, timeline, and editing interactions.

## 0.3.5 — Profile and Macro Sharing

**2026-11-30 · Internal version**

- Added import and export of complete profile files (`.padlabprofile`).
- Added import and export of standalone macro files (`.padlabmacro`).
- Preserved macros and their button binding relationships within profiles.
- Supported duplicate-name handling and standalone macro preview and editing.
- Imported profiles are created as new profiles without overwriting or automatically activating existing ones.

Shared files do not include local application associations, shortcut slots, device calibration baselines, or runtime state.

## 0.4.0 — Branding, Interface, and Distribution Improvements

**2026-11-30 · Public release**

- Introduced the PadLab PL logo and updated application, tray, and installer icons.
- Improved the sidebar, tray menu, close confirmation, and settings popups.
- Added mouse button recording prompts.
- Added an About section and improved copyright, license, and third-party notices.
- Improved bilingual interfaces, installation instructions, and public release package structure.
- Improved public source code and build materials.

This public release includes all cumulative changes from 0.3.0 through 0.3.5.

[Release page](https://github.com/Murphy605/PadLab/releases/tag/v0.4.0)

## 0.4.1 — Light and Dark Themes

**2026-12-01 · Internal version**

- Added a dark theme and a redesigned light theme.
- Supported instant theme switching, automatic saving, and restoration on restart.
- Unified theme styling across the main interface, device setup, tray, popups, and live charts.
- Fixed display issues affecting some text, dropdowns, and advanced settings areas.
- Improved macro playback mode indicators and theme-switching compatibility.

## 0.4.2 — Vibration Tuning, Compatibility, and Stability

**2026-12-02 · Public release**

### Vibration Tuning

- Added a dedicated vibration tuning page.
- Supported enabling and disabling game vibration and adjusting overall strength from 0% to 100%.
- Supported independent motor enabling, response curves, and linked parameters for the left and right motors.
- Supported linear, soft, and enhanced presets and custom curves.
- Supported minimum nonzero output and maximum output settings while preserving the original stop command.
- Supported independent shortcut vibration feedback and strength adjustment from 0% to 200%.
- Added live vibration output previews and left and right motor tests.
- Supported saving and switching vibration parameters with profiles.

Vibration tuning adjusts software output. Actual vibration strength remains limited by the hardware and the controller's own vibration level.

### Wireless Compatibility

- Fixed an issue preventing detection of M, M1, and M2 on some D10 units in wireless mode.
- Unified special-button parsing across two known RF data layouts.
- Fixed the resulting issues with back-button mappings, macro activation, and shortcuts.
- Preserved the existing wireless motion and special-button polling mechanism without requiring the V0.5ae receiver firmware to be reflashed.

Related issue: [Issue #1](https://github.com/Murphy605/PadLab/issues/1).

### Interface, Stability, and Runtime Efficiency

- Unified tuning page styles and improved charts, parameter layouts, and bilingual help.
- Improved preservation of running macro state during ordinary profile edits.
- Improved output switching between game vibration, motor tests, and shortcut feedback.
- Fixed stuck Shift modifiers in certain macro operations.
- Improved backend service stability with multiple client connections.
- Improved device driver recovery, restart detection, and driver switching.
- Fixed issues with excessive application associations and Unicode character truncation during duplicate-name profile and macro imports.
- Reduced temporary allocations during high-frequency input processing.
- Removed unused legacy code and resources to reduce release package size.

This public release includes the cumulative changes from 0.4.1.

## 0.4.3 — Multi-device Architecture and Interface Redesign

**2026-12-09 to 12-10 · Internal version**

- Added physical-device registration, selection, management, vibration identification and independent runtimes, with distinct access paths for D10 and X01.
- Managed profiles, mappings and runtime state independently for registered devices; improved legacy D10 profile migration.
- Updated model selection, physical-device confirmation and model-specific interfaces; hid motion features for X01.
- Separated button, stick and trigger mapping entry points and added discrete trigger mouse-wheel mappings.
- Added draggable curve nodes, profile text icons, colors and custom images; updated profile sharing while retaining support for reading older exports.
- Refined controller artwork, labels, scaling quality and interface layouts.

## 0.4.4 — Reliability, Runtime Performance and Project Naming

**2026-12-10 · Internal version**

- Improved profile saving, device switching and related runtime state handling.
- Optimized multi-device background processing, reducing repeated device observations and unnecessary state construction.
- Refined profile icon, color and name editing.
- Changed the high-frequency X01 input loop to construct snapshots on demand, reducing fixed per-frame allocations.
- Unified project, assembly and generic type naming under PadLab while preserving necessary legacy migration paths.

## 0.4.5 — X01 and Multi-device Support

**2026-12-11 · Public release**

- Added official PadLab support for EasySMX X01 over wired XInput using native xusb22, HidHide and ViGEm takeover; wireless and PadLab motion features are not supported.
- Released the standalone X01 Firmware Patcher V1 for M and M1–M4 data on compatible BR25 firmware, random USB serials, readback backups and restoration of factory functions.
- Supported independent profiles, mappings, automatic switching and virtual outputs per device, along with device state and vibration identification.
- Added manual profile locking. Resume automatic switching through the UI or hold M + D-pad Up (D10) / M + M1 (X01) for one second. Fully exiting PadLab resets the lock.
- Retained the existing D10 motion, tuning, mapping, macro and vibration features and the V0.5ae receiver requirement.
- Updated driver setup guidance, prerequisites, corresponding public source, build materials and third-party notices.

This public release includes the cumulative changes from 0.4.3 through 0.4.5. Compatible firmware does not need to be reflashed for normal updates. Complete acceptance records for final X01 tool restoration, repatching and all multi-device scenarios are still missing; public release does not imply that every hardware scenario has been verified.

[Release page](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5)


## 0.4.6 — Wording adjustments

**2026-12-12 · Internal version**

- Refined keyboard and macro wording; no separate public release.

## 0.5.0 — D10 wireless EP81 1 kHz

**2026-12-13 · Internal version**

- Receiver V0.61 combined ordinary input, motion and M data in 34-byte EP81 reports, measured near 1 kHz at the host; retained V0.5ae.
- Retained AME and motion consumption; host transport is not physical sampling rate.

## 0.5.1 — D10 wired 1 kHz and product refinement

**2026-12-16 product acceptance; 2026-12-17 release-specific acceptance**

- Added controller V0.1 EP81 34-byte 1 kHz support while retaining EP83.
- Independent hardware input and software output shapes, three output shapes, and revised stick/trigger layouts.
- Offline device removal with per-device data cleanup; unified diagnostic exports and retired standalone Feedback collector.
- FT v0.1.0 standalone three-path C# / WPF tool completed technical acceptance; independently versioned.
- Setup installation, uninstallation and state preservation passed; Source rebuilt independently. The FT R4 source rebuild matched the accepted EXE SHA256; the final R5 completed offline regression, Windows build and user acceptance.

[Release page](https://github.com/Murphy605/PadLab/releases/tag/v0.5.1)
