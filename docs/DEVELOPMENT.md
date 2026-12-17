# PadLab Development Notes

[简体中文](DEVELOPMENT.zh-CN.md) · [Project home](../README.md)

## 1. About the project

PadLab is an independent, open-source Windows controller customization tool created and maintained by Murphy605. Starting with experiments in D10 motion controls on PC, v0.5.1 now supports EasySMX D10 over wired USB and a compatible 2.4 GHz receiver, and EasySMX X01 over wired XInput. The two models use different device-access paths and are managed independently in a shared interface.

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

PadLab mode uses WinUSB. Compatible legacy wired EP83 transports motion and special buttons at up to 500 Hz. Receiver V0.5ae uses EP81 ordinary input and C0/5A and C0/5C motion/special-button data with a shared request budget around 330 Hz. Controller V0.1 and receiver V0.61 use extended EP81 34-byte reports (20 ordinary input bytes, 12 motion bytes, M byte and counter/reserved byte), around 1 kHz host transport. 5D negotiates capabilities; 5E controls extended transport. Wired and wireless identities remain distinct. AME and the existing motion-processing path remain in use. Transport rate does not establish physical sampling or RF fresh-sample rate. Device Setup switches and restores the native driver.

### X01

The native Windows xusb22 driver remains installed. The runtime reads reports from the selected physical XUSB device directly, without keeping USBPcap running. Takeover creates a virtual controller and uses HidHide to isolate physical input; stopping takeover releases its output, mappings and the isolation owned by PadLab. Compatible BR25 modified firmware (FT V0.1 / historical R1) exposes M and M1–M4 data; mappings and shortcuts depend on device capabilities. X01 does not provide D10 motion controls.

### Independent devices

`MultiDeviceService` creates a runtime, application instance, profile repository and mapping repository for each registered physical device. Identity is based on the physical InstanceId, not the XInput player number. Registry and device data are stored under `%LOCALAPPDATA%\PadLab`, with per-device directories under `devices/` keyed by the SHA256 of the InstanceId. The background process still shares device observation, keyboard/mouse output ownership and HidHide management; it does not launch a full separate backend for every controller.

Processed controller input is sent to virtual Xbox 360 controllers via ViGEm, or emitted as keyboard and mouse events according to mappings. Game vibration returns through the corresponding virtual feedback, tuning and physical motor path. Disconnecting releases the virtual output. Concurrent device capacity depends on the system, drivers and device state.

## 5. Core technologies

- **AME (Adaptive Motion Engine):** PadLab's original motion preprocessing implementation covers sample timing, trajectory evidence, optional motor interference cancellation and motion-aware vibration suppression. It does not itself map motion to stick or mouse output; subsequent tilt, gyro mouse and gyro stick logic interpret the processed data. AI describes the development approach, not an online AI model invoked by AME at runtime.
- **Tuning and input mapping:** apply deadzones, response curves and output processing to sticks and triggers, convert physical input into virtual controller, keyboard/mouse or macro events, and manage output ownership and release.
- **Macros:** execute sequences of press, release and delay events, with once-on-press, while-held, toggle-loop, segmented and toggle-hold modes.
- **Profiles:** independently stored profiles and mappings, application associations, import/export and macro sharing. A manual profile selection locks that device's profile until automatic switching is resumed; fully exiting PadLab resets the lock.
- **Vibration and diagnostics:** convert game vibration requests into device commands, with independent motor tuning, testing and previews. Diagnostics record input, output, runtime state and logs. Software output is not a direct measurement of physical motor amplitude.

## 6. Firmware research and technical sources

PadLab Firmware Tool v0.1.0 is a standalone C# / WPF EXE unifying three paths: D10 wired V0.1 (260610-based 380 KiB program region, retaining the private tail), D10 receiver V0.61/V0.5ae (user obtains the specific official EXE and generates an updater), and X01 wired M-button extension V0.1 (full backup, local patch and serial modification). D10 factory 260610 restoration and X01 reference-serial restoration are not personal backup restores. FT requires neither PadLab nor Python and is not embedded in Setup. PL core Setup contains no vendor firmware. FT embeds D10 program regions and BR23/BR25 loaders. Its original PC-side code, including Receiver Core, is GPL-3.0-only; see [FT copyright and notices](../licenses/FT_COPYRIGHT_AND_NOTICES.txt) for firmware provenance and third-party licenses.

Thanks to [Andrey Grigoryev (kagaimiq)](https://github.com/kagaimiq) for [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool), whose protocol research, communication implementation and loader resources supported X01 research, and to JieLi Technology for publishing the [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK). The loader's specific provenance and licensing are documented with the corresponding FT source.

The main application uses established technologies including WinUSB, ViGEmBus, Nefarius.ViGEm.Client, HidHide, Microsoft Fluent System Icons and Inno Setup. Third-party components retain their own licenses; see [third-party licenses](../licenses/) and the provenance records in the corresponding public source archive.

## 7. Development, validation and building

Development starts from an accepted version. We research problems against actual data and source code before choosing an implementation, then carry out the appropriate builds, automated checks and Windows/hardware testing. I decide when the actual behavior is ready for release. The real-device evidence and analysis supplied by diniskss in [Issue #1](https://github.com/Murphy605/PadLab/issues/1) helped resolve D10 wireless special-button compatibility, an example of valuable community research.

Public source is distributed through [GitHub Releases](https://github.com/Murphy605/PadLab/releases), not the automatically generated repository Source code ZIP. The v0.5.1 archive `PadLab-v0.5.1-Source.zip` contains all six projects, solution, build configuration, the required DLL and release scripts.

Building requires 64-bit Windows and a .NET 8 SDK compatible with `global.json`; running requires .NET 8 Desktop Runtime x64. Rebuilding the installer requires Inno Setup 7 x64. After extracting the source, follow its `README.md` or use `release/Build_Setup_From_Source.ps1` to rebuild Setup. A rebuilt installer need not be byte-identical to the official Setup.

The FT source is `PadLab-Firmware-Tool-v0.1.0-Source.zip`. Build on Windows x64 using .NET 8 SDK and `01_Build_EXE.cmd`; output is a framework-dependent single EXE requiring .NET 8 Desktop Runtime x64. The old patcher releases remain historical.

## 8. Participation and licensing

Official PadLab releases are free of charge. Testing, feedback and research are welcome; see [Participation Guidelines](../CONTRIBUTING.md) for mainline maintenance. Original material the author has the right to license is GPL-3.0-only, and lawful GPL-compliant commercial redistribution remains permitted. Commercial products, proprietary software or OEM integrations seeking different terms may discuss separate licensing for material the author has the right to license.

[Development Journey](../HISTORY.md) · [Project History](PROJECT_HISTORY.md) · [LICENSE](../LICENSE) · [Copyright notice](../COPYRIGHT.txt) · [Third-party licenses](../licenses/)
