# PadLab Technology and Development

[简体中文](TECHNOLOGY.zh-CN.md) · [Project home](../../README.md)

## 1. About the project

PadLab is an independent, open-source Windows controller customization tool created and maintained by Murphy605. Starting with experiments in D10 motion controls on PC, v0.5.1 now supports EasySMX D10 over wired USB and a compatible 2.4 GHz receiver, and EasySMX X01 over wired XInput. The two models use different device-access paths and are managed independently in a shared interface.

PadLab is not official EasySMX software. Thanks to EasySMX for providing X01 test hardware free of charge. See the [Installation Guide](../guides/INSTALLATION.md) and [Firmware Guide](../guides/FIRMWARE.md) for compatibility and setup instructions.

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

![Software architecture](../assets/technology/01-software-architecture.svg)

## 4. Device access and multi-device runtime

### D10

PadLab mode uses WinUSB. Compatible legacy wired EP83 transports motion and special buttons at up to 500 Hz. Receiver V0.5ae uses EP81 ordinary input and C0/5A and C0/5C motion/special-button data with a shared request budget around 330 Hz. Controller V0.1 and receiver V0.61 use extended EP81 34-byte reports (20 ordinary input bytes, 12 motion bytes, M byte and counter/reserved byte), around 1 kHz host transport. 5D negotiates capabilities; 5E controls extended transport. Wired and wireless identities remain distinct. The existing motion-processing path remains in use. Transport rate does not establish physical sampling or RF fresh-sample rate. Device Setup switches and restores the native driver.

#### On-demand extended reports and compatibility paths

The default EP81 ordinary input report is 20 bytes. Only the runtime owner reads the 14-byte capability response via `C0/5D`, then requests extension via `C0/5E` (`wValue=1`) and checks the one-byte acknowledgement `01`. The extended path is selected after a valid 34B input report is received. Closing transport sends `wValue=0` and checks acknowledgement `00` and ordinary 20B input. A report of the preceding format may still be pending during the transition. Enumeration does not change transport. 5E controls USB report format, not AME activation or authentication.

| EP81 byte offset (zero-based) | Content |
| --- | --- |
| 0–19 | Original ordinary input, header `00 14` |
| 20–31 | Gx, Gy, Gz, Ax, Ay, Az as signed little-endian 16-bit integers |
| 32 | M buttons (M: `0x60`; M1/M2: bits 0/1) |
| 33 | Wireless rolling counter; reserved as 0 on wired V0.1 |

Separate 3B status reports are unchanged. Compatible legacy wired EP83 and wireless 5A/5C paths remain available; failure of the 5D probe alone does not identify a firmware version. The shared legacy wireless EP0 request budget and the new EP81 transport are different paths, neither of which establishes the physical IMU sampling rate.

Early wired `11C0:5506` firmware has EP83 but did not deliver valid motion/M data in testing. Some newer 2026 units encountered IMU initialization problems after flashing 251027, although older units worked. V0.1 uses the 260610 base to unify wired transport on verified samples while retaining legacy compatibility paths. See the firmware guide for flashing and compatibility boundaries.

![D10 USB report transport](../assets/technology/03-d10-transport.svg)

### X01

The native Windows xusb22 driver remains installed. The runtime reads reports from the selected physical XUSB device directly, without keeping USBPcap running. Takeover creates a virtual controller and uses HidHide to isolate physical input; stopping takeover releases its output, mappings and the isolation owned by PadLab. Compatible BR25 modified firmware (FT V0.1 / historical R1) exposes M and M1–M4 data; mappings and shortcuts depend on device capabilities. X01 does not provide D10 motion controls.

`X01InputReport` parses the native `GET_STATE` response into ordinary XInput buttons, triggers and sticks, plus a separate extension byte (offset 23, M at bit 6, M1–M4 in the low four bits). HidHide isolates physical input rather than replacing xusb22; PadLab reads the physical device before establishing its virtual output and isolation.

![X01 native driver takeover](../assets/technology/04-x01-native.svg)

### Independent devices

`MultiDeviceService` creates a runtime, application instance, profile repository and mapping repository for each registered physical device. Identity is based on the physical InstanceId, not the XInput player number. Registry and device data are stored under `%LOCALAPPDATA%\PadLab`, with per-device directories under `devices/` keyed by the SHA256 of the InstanceId. The background process still shares device observation, keyboard/mouse output ownership and HidHide management; it does not launch a full separate backend for every controller.

Processed controller input is sent to virtual Xbox 360 controllers via ViGEm, or emitted as keyboard and mouse events according to mappings. Game vibration returns through the corresponding virtual feedback, tuning and physical motor path. Disconnecting releases the virtual output. Concurrent device capacity depends on the system, drivers and device state.

![Multi-device input and output](../assets/technology/02-multi-device.svg)

## 5. Core technologies

- **AME (Adaptive Motion Engine):** PadLab's original motion preprocessing implementation covers sample timing, trajectory evidence, optional motor interference cancellation and motion-aware vibration suppression. It does not itself map motion to stick or mouse output. In the current version, tilt control uses `SteeringFusionEngine`, which calls AME; gyro mouse and gyro stick rate modes use `MouseMotionMath` rather than all passing through AME. AI describes the development approach, not an online AI model invoked by AME at runtime.
- **Tuning and input mapping:** apply deadzones, response curves and output processing to sticks and triggers, convert physical input into virtual controller, keyboard/mouse or macro events, and manage output ownership and release.
- **Macros:** execute sequences of press, release and delay events, with once-on-press, while-held, toggle-loop, segmented and toggle-hold modes.
- **Profiles:** independently stored profiles and mappings, application associations, import/export and macro sharing. A manual profile selection locks that device's profile until automatic switching is resumed; fully exiting PadLab resets the lock.
- **Vibration and diagnostics:** convert game vibration requests into device commands, with independent motor tuning, testing and previews. Diagnostics record input, output, runtime state and logs. Software output is not a direct measurement of physical motor amplitude.

### AME and tilt control processing

AME accepts angular rate and actual sample intervals. `GyroTrajectoryGate` evaluates motion evidence, followed by optional 18–45 Hz motor interference cancellation and motion-aware vibration suppression, yielding base/lead angular rates and timing/state data. `SteeringFusionEngine` subsequently combines acceleration observations and center calibration for attitude/tilt processing; output-axis selection, curves and mapping belong to subsequent control logic. AME is not simply a low-pass filter and does not own USB transport.

The 2D attitude fusion branch uses the AME base gyro rate. The 3D attitude fusion branch instead uses raw three-axis gyroscope and accelerometer data; AME lead and related outputs still feed downstream control logic.

![AME and tilt control processing](../assets/technology/05-ame.svg)

## 6. Firmware research and technical sources

PadLab Firmware Tool v0.1.0 is a standalone C# / WPF EXE unifying three paths: D10 wired V0.1 (260610-based 380 KiB program region, retaining the private tail), D10 receiver V0.61/V0.5ae (user obtains the specific official EXE and generates an updater), and X01 wired M-button extension V0.1 (full backup, local patch and serial modification). D10 factory 260610 restoration and X01 reference-serial restoration are not personal backup restores. FT requires neither PadLab nor Python and is not embedded in Setup. PL core Setup contains no vendor firmware. FT embeds D10 program regions and BR23/BR25 loaders. Its original PC-side code, including Receiver Core, is GPL-3.0-only; see [FT copyright and notices](../../licenses/FT_COPYRIGHT_AND_NOTICES.txt) for firmware provenance and third-party licenses.

| Path | Reading and identification | Modification and verification |
| --- | --- | --- |
| D10 controller | BR23 loader; read and back up the 380 KiB program region, identify model and layout | Write V0.1 or factory 260610 program region and compare full-region readback; preserve private data from `0x5F000` onward |
| D10 receiver | Verify size, SHA256 and embedded firmware of user-supplied official V10_251022 EXE | Rebuild and validate the updater using the V0.61/V0.5ae profile; the user separately runs the generated EXE to flash |
| X01 controller | BR25 loader; read and back up the full 512 KiB flash, identify factory or modified state | Local M and serial changes; write only changed sectors and verify each by readback; reference-serial restoration is not restoration of the individual original serial |

The two controller paths read, back up and prepare before the user confirms writing. The receiver path only generates and validates an updater, without automatically starting flashing. The controller backup scopes differ: the D10 program-region backup is not a full-flash backup.

![Firmware Tool three routes](../assets/technology/06-firmware-tool.svg)

Thanks to [Andrey Grigoryev (kagaimiq)](https://github.com/kagaimiq) for [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool), whose protocol research, communication implementation and loader resources supported X01 research, and to JieLi Technology for publishing the [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK). The loader's specific provenance and licensing are documented with the corresponding FT source.

The main application uses established technologies including WinUSB, ViGEmBus, Nefarius.ViGEm.Client, HidHide, Microsoft Fluent System Icons and Inno Setup. Third-party components retain their own licenses; see [third-party licenses](../../licenses/) and the provenance records in the corresponding public source archive.

## 7. Development, validation and building

Development starts from an accepted version. We research problems against actual data and source code before choosing an implementation, then carry out the appropriate builds, automated checks and Windows/hardware testing. I decide when the actual behavior is ready for release. The real-device evidence and analysis supplied by diniskss in [Issue #1](https://github.com/Murphy605/PadLab/issues/1) helped resolve D10 wireless special-button compatibility, an example of valuable community research.

Public source is distributed through [GitHub Releases](https://github.com/Murphy605/PadLab/releases), not the automatically generated repository Source code ZIP. The v0.5.1 archive `PadLab-v0.5.1-Source.zip` contains all six projects, solution, build configuration, the required DLL and release scripts.

Building requires 64-bit Windows and a .NET 8 SDK compatible with `global.json`; running requires .NET 8 Desktop Runtime x64. Rebuilding the installer requires Inno Setup 7 x64. After extracting the source, follow its `README.md` or use `release/Build_Setup_From_Source.ps1` to rebuild Setup. A rebuilt installer need not be byte-identical to the official Setup.

The FT source is `PadLab-Firmware-Tool-v0.1.0-Source.zip`. Build on Windows x64 using .NET 8 SDK and `01_Build_EXE.cmd`; output is a framework-dependent single EXE requiring .NET 8 Desktop Runtime x64. The old patcher releases remain historical.

## 8. Participation and licensing

Official PadLab releases are free of charge. Testing, feedback and research are welcome; see [Participation Guidelines](../../CONTRIBUTING.md) for mainline maintenance. Original material the author has the right to license is GPL-3.0-only, and lawful GPL-compliant commercial redistribution remains permitted. Commercial products, proprietary software or OEM integrations seeking different terms may discuss separate licensing for material the author has the right to license.

[Development Journey](../history/HISTORY.md) · [Release history](https://github.com/Murphy605/PadLab/releases) · [LICENSE](../../LICENSE) · [Copyright notice](../../COPYRIGHT.txt) · [Third-party licenses](../../licenses/)
