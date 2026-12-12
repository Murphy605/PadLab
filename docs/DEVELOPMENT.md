# PadLab Development Notes

[简体中文](DEVELOPMENT.zh-CN.md) · [Project home](../README.md)

## 1. About the project

PadLab is an independent, open-source Windows controller customization tool created and maintained by Murphy605. Starting with experiments in D10 motion controls on PC, v0.4.5 now supports EasySMX D10 over wired USB and a compatible 2.4 GHz receiver, and EasySMX X01 over wired XInput. The two models use different device-access paths and are managed independently in a shared interface.

PadLab is not official EasySMX software. Thanks to EasySMX for providing X01 test hardware free of charge. See the [Installation Guide](INSTALLATION.md) and [Firmware Guide](FIRMWARE.md) for compatibility and setup instructions.

## 2. Development approach and responsibilities

PadLab uses **AI-assisted engineering** with OpenAI ChatGPT. AI is deeply involved in research, design and implementation, not just code completion or editing documentation. I do not come from a traditional software engineering background; most code writing, modifications and test-tool implementation are done by AI.

| My responsibilities (Murphy605) | ChatGPT's main responsibilities |
| --- | --- |
| Practical needs, project direction, features and interface decisions | Technical research and analysis of protocols, firmware, source code and logs |
| Research choices, technical trade-offs and authorization of changes | Architecture, motion processing, input logic, interface design and implementation |
| Local Windows builds and runs, hands-on hardware tests, captures, diagnostics and gaming experience | Build, test and diagnostic tooling, simulation and automated checks in available environments, analysis of returned evidence |
| Correcting behavior, accepting candidates, publishing and community maintenance | Source review, version differences, engineering handovers, documentation, translation and assets |

The project is neither autonomously developed, accepted and published by AI, nor entirely handwritten by me. I decide which solutions and candidates to accept and when to release them. This does not imply that every line of code has undergone independent manual review.

## 3. Runtime architecture

The main application uses C#, .NET 8 and WPF. The public source contains six projects:

| Project | Responsibility |
| --- | --- |
| `PadLab.Control` | Main interface, profile editing, live previews and device management |
| `PadLab.Service` | Background runtime, device lifecycles and IPC |
| `PadLab.Core` | Hardware communication, motion processing, tuning, mapping, macros, vibration and profiles |
| `PadLab.Protocol` | Data contracts, profile formats, IPC and device identity |
| `PadLab.DeviceSetup` | Standalone D10 setup interface |
| `PadLab.DeviceSetup.Core` | Device observation, compatibility checks, driver switching and recovery |

```text
PadLab.exe (WPF interface)
  ├─ Launches PadLab.DeviceSetup.exe when needed (D10 driver setup)
  └─ Named Pipe IPC ↔ PadLab.Service.exe (background process)
                         └─ MultiDeviceService
                              ├─ D10 Runtime (WinUSB)
                              └─ X01 Runtime (XUSB + HidHide)
```

`PadLab.Service.exe` is a background process launched by the main application, not a system service registered with the Windows Service Control Manager. The interface sends configuration and control commands and reads state over named pipes; high-frequency physical input is processed in the background independently of UI refresh. Device Setup handles D10 driver transitions separately and returns to the main application on completion.

## 4. Device access and multi-device runtime

### D10

PadLab mode communicates directly through WinUSB. Wired EP83 carries motion and special-button data. With compatible V0.5ae 2.4 GHz receiver firmware, EP81 carries ordinary input, `C0/5A` provides motion data, `C0/5C` provides RF data used for special buttons, and EP02 carries vibration commands. Motion data passes through AME and the relevant motion mode. Device Setup handles switching and restoring the native driver.

### X01

The native Windows xusb22 driver remains installed. The runtime reads reports from the selected physical XUSB device directly, without keeping USBPcap running. Takeover creates a virtual controller and uses HidHide to isolate physical input; stopping takeover releases its output, mappings and the isolation owned by PadLab. Compatible BR25 R1 modified firmware exposes M and M1–M4 data; mappings and shortcuts depend on device capabilities. X01 does not provide D10 motion controls.

### Independent devices

`MultiDeviceService` creates a runtime, application instance, profile repository and mapping repository for each registered physical device. Identity is based on the physical InstanceId, not the XInput player number. Registry and device data are stored under `%LOCALAPPDATA%\PadLab`, with per-device directories under `devices/` keyed by the SHA256 of the InstanceId. The background process still shares device observation, keyboard/mouse output ownership and HidHide management; it does not launch a full separate backend for every controller.

Processed controller input is sent to virtual Xbox 360 controllers via ViGEm, or emitted as keyboard and mouse events according to mappings. Game vibration returns through the corresponding virtual feedback, tuning and physical motor path. Disconnecting releases the virtual output. Concurrent device capacity depends on the system, drivers and device state.

## 5. Core technologies

- **AME (Adaptive Motion Engine):** PadLab's original motion preprocessing implementation covers sample timing, trajectory evidence, optional motor interference cancellation and motion-aware vibration suppression. It does not itself map motion to stick or mouse output; subsequent tilt, gyro mouse and gyro stick logic interpret the processed data. AI describes the development approach, not an online AI model invoked by AME at runtime.
- **Tuning and input mapping:** apply deadzones, response curves and output processing to sticks and triggers, convert physical input into virtual controller, keyboard/mouse or macro events, and manage output ownership and release.
- **Macros:** execute sequences of press, release and delay events, with once-on-press, while-held, toggle-loop, segmented and toggle-hold modes.
- **Profiles:** independently stored profiles and mappings, application associations, import/export and macro sharing. In v0.4.5 a manual profile selection locks that device's profile until automatic switching is resumed; fully exiting PadLab resets the lock.
- **Vibration and diagnostics:** convert game vibration requests into device commands, with independent motor tuning, testing and previews. Diagnostics record input, output, runtime state and logs. Software output is not a direct measurement of physical motor amplitude.

## 6. Firmware research and technical sources

D10 Receiver Firmware Patcher and X01 Firmware Patcher are separate tools. The D10 tool processes a specified official receiver updater obtained by the user to generate the V0.5ae modification; it does not flash the controller itself. The X01 tool reads and backs up known compatible BR25 firmware, identifies its state, and after confirmation modifies special-button handling and USB serial, verifying each changed sector by readback. Restoring factory functions removes the patch and restores the reference serial; it is not arbitrary BIN flashing or a byte-for-byte restoration of a personal backup. PadLab does not distribute complete vendor firmware in its bundle.

Thanks to [Andrey Grigoryev (kagaimiq)](https://github.com/kagaimiq) for [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool), whose protocol research, communication implementation and loader resources supported X01 research, and to JieLi Technology for publishing the [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK). The loader's specific provenance and licensing are documented with the corresponding X01 tool source.

The main application uses established technologies including WinUSB, ViGEmBus, Nefarius.ViGEm.Client, HidHide, Microsoft Fluent System Icons and Inno Setup. Third-party components retain their own licenses; see [third-party licenses](../licenses/) and the provenance records in the corresponding public source archive.

## 7. Development, validation and building

Development starts from an accepted version. We research problems against actual data and source code before choosing an implementation, then carry out the appropriate builds, automated checks and Windows/hardware testing. I decide when the actual behavior is ready for release. Automated checks and hardware tests cover different layers; public release does not mean every hardware revision or game has been tested. The real-device evidence and analysis supplied by diniskss in [Issue #1](https://github.com/Murphy605/PadLab/issues/1) helped resolve D10 wireless special-button compatibility, an example of valuable community research.

Public source is distributed through [GitHub Releases](https://github.com/Murphy605/PadLab/releases), not the automatically generated repository Source code ZIP. The v0.4.5 archive `PadLab-v0.4.5-Source.zip` contains all six projects, solution, build configuration, the required DLL and release scripts.

Building requires 64-bit Windows and a .NET 8 SDK compatible with `global.json`; running requires .NET 8 Desktop Runtime x64. Rebuilding the installer requires Inno Setup 7 x64. After extracting the source, follow its `README.md` or use `release/Build_Setup_From_Source.ps1` to rebuild Setup. Internal research handovers are not required. A rebuilt installer need not be byte-identical to the official Setup.

The separate X01 tool source is `X01_Firmware_Patcher_V1_Source.zip` (Python/Tkinter, PyInstaller onedir packaged into one EXE using Inno Setup); follow its own README. The D10 tool retains its [historical standalone source](https://github.com/Murphy605/PadLab/releases/download/v0.1.0/D10_Receiver_Firmware_Patcher_V1_Source.zip).

## 8. Participation and licensing

Official PadLab releases are free of charge. Testing, feedback and research are welcome; see [Participation Guidelines](../CONTRIBUTING.md) for mainline maintenance. Original material the author has the right to license is GPL-3.0-only, and lawful GPL-compliant commercial redistribution remains permitted. Commercial products, proprietary software or OEM integrations seeking different terms may discuss separate licensing for material the author has the right to license.

[Development Journey](../HISTORY.md) · [Project History](PROJECT_HISTORY.md) · [LICENSE](../LICENSE) · [Copyright notice](../COPYRIGHT.txt) · [Third-party licenses](../licenses/)
