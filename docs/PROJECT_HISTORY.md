# Project History

Language: [简体中文](PROJECT_HISTORY.zh-CN.md) · **English** · [Back to README](../README.md)

A record of PadLab's version evolution since its first public release. Features listed under internal milestones were shipped in subsequent public releases; this does not imply separate public downloads. For the project's origins, research, technical exploration and personal narrative, see the [Development Journey](../HISTORY.md).

> Draft based on public release notes available as of 2026-12-02. Internal iterations not individually established by those notes are not filled in, and plans are not presented as completed work.

## v0.1.0 · First public release (2026-11-25)

- Wired USB and 2.4 GHz support for EasySMX D10, PC motion control, motion and hardware calibration.
- Button, analog-axis and macro mapping, game profiles and automatic switching.
- PadLab Mode / Windows Official Mode switching, virtual Xbox 360 output, diagnostics and logging.

[Original release notes](https://github.com/Murphy605/PadLab/releases/tag/v0.1.0)

## v0.2.5 · Motion control improvements (2026-11-28, public)

- Improved Tilt Control; introduced Gyro Mouse, Gyro Stick and independent Motion Bindings.
- Independent activation modes, temporary sensitivity multiplier, multiple coordinate spaces and independent axis adjustments.
- Improved gyro and physical stick input combination, response curves, live previews and shortcuts.
- Improved interface, interactions and Chinese/English localization; fixed known issues.

[Original release notes](https://github.com/Murphy605/PadLab/releases/tag/v0.2.5)

## v0.3.0–v0.3.5 · Internal development

The following six milestones are documented by the v0.4.0 public release notes. None was a separate public release.

### v0.3.0 · Stick tuning

Independent left/right tuning; raw passthrough, inner deadzone, anti-deadzone, full-output position and maximum output; response curves, presets and custom points; independent X/Y scaling and inversion; circular and D10 rounded-square input boundaries; preserved, circular and full-square output boundaries; live visualization, automatic saving and independent reset.

### v0.3.1 · Trigger tuning and Rapid Trigger

Independent LT/RT raw passthrough, continuous analog tuning and digital output; deadzones, full-output position, maximum output and response curves; fixed and dynamic Rapid Trigger with independent press/release thresholds and activation distances; reactivation of buttons and macros after partial release; live state, peak/valley and next activation indicators; fixed source-axis clearing in cross-stick remapping. Dynamic Rapid Trigger requires continuous analog input and is not applicable to pressed/released-only microswitch mode.

### v0.3.2 · Global live preview

Raised the live preview target to 60 FPS; improved acquisition and rendering for sticks, triggers, Gyro Mouse, Tilt Control and Gyro Stick; reduced unnecessary hidden-window and inactive-page refreshes; improved calibration progress, countdown and status indicators.

### v0.3.3 · Four-direction stick mapping

Independent four-direction keyboard mapping for both sticks; WASD, arrow keys, custom keys, dual-key diagonals and individual unassigned directions; adjustable radial activation threshold (5%–100%, default 25%), live direction preview, automatic saving, copying and reset.

### v0.3.4 · Macro editing and Toggle Hold

Individual timeline entry deletion (Delete / Backspace), press/release event editing, delay editing, standard-delay overrides and custom waits. Added a fifth macro mode, Toggle Hold: execute and retain final held outputs on first activation, release on next activation; dedicated press-only recording, manual event editing and unsaved draft exit warnings.

### v0.3.5 · Profile and macro sharing

Import/export of `.padlabprofile` and `.padlabmacro`, preserving internal macro references and button bindings; imports create new profiles without overwriting or automatically activating existing ones; name conflict resolution and macro preview/editing. Shared profiles exclude local application associations, shortcut slots, device calibration baselines and runtime state.

## v0.4.0 · Branding, interface and distribution (2026-11-30, public)

- Shipped the v0.3.0–v0.3.5 features.
- Introduced the PL logo; updated app, tray and installer icons; refined sidebar proportions, close confirmation, tray menu, tuning dialogs and mouse recording instructions.
- Added About information; improved copyright, license and third-party provenance documentation and Chinese/English localization.
- Reorganized release packages and bilingual installation/receiver firmware instructions; improved public source and build materials.

[Original release notes](https://github.com/Murphy605/PadLab/releases/tag/v0.4.0) (including the detailed internal milestones above)

## v0.4.1 · Light and dark themes (internal)

Added dark mode and redesigned light theme, instant switching, automatic saving and startup restoration; unified main interface, Device Setup, tray, dialogs and live charts; fixed text visibility and added the missing Toggle Hold indicator. Shipped in v0.4.2.

## v0.4.2 · Vibration tuning and compatibility (2026-12-02, public)

- Game rumble switching and 0%–100% master intensity, independent motor switches, tuning and linked parameters; Linear, Soft and Boost presets and custom curves; minimum nonzero and maximum output, profile storage and raw passthrough default.
- Independent shortcut feedback switching and 0%–200% intensity; live game requests, transmitted commands and output source; individual and dual-motor testing (500 ms each). Physical vibration remains limited by hardware and its internal setting; previews are not physical amplitude measurements.
- Improved tuning pages, charts, bilingual descriptions, macro state preservation and vibration output transitions.
- Fixed wireless M/M1/M2 detection on certain D10 units; unified special-button parsing for the two known RF layouts, with no need to reflash V0.5ae.
- Improved macro Shift release, multi-client service connections, driver recovery and switching, profile association and name conflict handling, runtime allocations and release size.
- Thanks to [@diniskss](https://github.com/diniskss) for hardware testing, raw data and analysis in [Issue #1](https://github.com/Murphy605/PadLab/issues/1).

[Original release notes](https://github.com/Murphy605/PadLab/releases/tag/v0.4.2) (including the v0.4.1 internal milestone)
