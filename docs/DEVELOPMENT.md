# PadLab Development Notes

[简体中文](DEVELOPMENT.zh-CN.md) · [Back to README](../README.md)

## 1. About the Project

PadLab is an independent open-source controller customization project initiated and maintained by Murphy605. It currently focuses on wired and 2.4 GHz use of the EasySMX D10 on Windows. The project began with PC motion control and gradually expanded into input mapping, stick and trigger tuning, macros, profile management, and related features.

PadLab is not official EasySMX software and does not represent EasySMX. The broader name leaves room for future device support; it does not mean that multiple controller models are currently supported.

## 2. Development Approach and Responsibilities

PadLab is developed through **AI-assisted engineering**. AI is extensively involved in research, design, and implementation, rather than being used only for code completion or documentation. I do not come from a traditional software engineering background, and most of the project's code writing, modifications, and test-tool implementation are carried out by AI.

**My responsibilities:**

- Identify practical user needs and define the project direction, feature scope, product behavior, interface design, and interaction requirements.
- Participate in research and design discussions, evaluate whether proposals meet practical needs, choose which approaches to adopt, revise, or abandon, and authorize implementation.
- Run builds, tests, and diagnostic tools in my local Windows environment; operate physical controllers and receivers; collect raw data, logs, and screenshots; and evaluate software behavior and in-game experience.
- Report problems and correct discrepancies based on actual results. Decide which candidate builds to accept, which require further work, and when to release. Handle publishing, project maintenance, and community feedback.

**AI's main responsibilities:**

- Research technical references and analyze source code, USB/HID/RF data, firmware, and logs; propose explanations, research hypotheses, and possible solutions.
- Assist with architecture, motion-processing algorithms, device communication, input mapping, GUI and interaction design, and implement or modify the corresponding code.
- Develop tests, diagnostic tools, build and release scripts; perform simulations, automated tests, regression checks, and source audits in available execution environments; analyze results returned from local Windows and physical-device testing.
- Organize version differences, research evidence, engineering handoffs, and release materials; assist with documentation, translation, and promotional assets.

This is neither software autonomously developed and released by AI nor a project in which I personally hand-wrote all the code. AI-generated recommendations and implementations can be wrong. I decide which solutions and builds to accept and whether to publish them. This division of responsibilities does not imply that every line of code has received an independent human code review.

## 3. Engineering Workflow and Validation

The following workflow has gradually developed over the course of the project:

1. **Establish the baseline and problem.** Start from an accepted engineering build and identify the current requirements, scope of changes, and available evidence.
2. **Research before implementation.** Investigate the problem using source code, historical data, technical references, and observed behavior. Product source code is not modified without authorization during research. I decide whether to proceed once a proposal is ready for implementation.
3. **Implement and check.** Modify code within the agreed scope, perform necessary builds, regression tests, and targeted checks, and avoid unrelated changes or unnecessary complexity.
4. **Validate on Windows and physical hardware.** Run relevant tests in a real Windows environment according to the nature of the change. Conclusions about devices, firmware, sensors, or actual usage require corresponding hardware evidence or hands-on evaluation.
5. **Accept and release.** Decide whether to finalize a candidate based on test results and actual behavior, retaining the current candidate, relevant evidence, and known issues. Unapproved research proposals do not automatically become the next implementation plan. Public releases and internal candidates are managed separately.

Automated tests check defined engineering behavior; they are not a substitute for physical-device testing. Passing a test establishes only that the covered behavior meets the test's expectations, not that every hardware revision, system, game, or use case has been validated. In the past, approaches that passed automated testing have still been rejected when physical-device behavior failed to meet expectations.

For example, a community member provided independent hardware testing, RF captures, and source analysis in [Issue #1](https://github.com/Murphy605/PadLab/issues/1). Based on that evidence, the project revisited historical captures and performed targeted hardware tests, ultimately unifying special-button parsing across two known wireless packet layouts in version 0.4.2. This also illustrates the value of community-provided evidence.

## 4. Technology and Provenance

PadLab does not reinvent the operating system, drivers, every algorithm, or every component from scratch. It combines project-specific implementations with existing technologies.

- **Devices and input:** Windows WinUSB is used for device access, together with research into D10 USB and wireless protocols and receiver behavior. ViGEmBus and Nefarius.ViGEm.Client provide virtual Xbox 360 controller output.
- **Application and distribution:** The application and interface are built using technologies including C#, .NET, and WPF, with resources such as Microsoft Fluent System Icons and the Inno Setup installer tool.
- **AME:** The Adaptive Motion Engine is the project's motion-data processing component. Its original implementation in PadLab was developed by Murphy605 with AI assistance. AME handles sensor data, timing, abnormal samples, and motion interference. AI assistance here describes the development approach; it does not characterize AME as an AI model or claim ownership of underlying mathematical methods or independent implementations.
- **Receiver firmware tool:** Receiver Firmware Patcher is a separate tool for processing a supported official receiver firmware file. PadLab does not provide or redistribute official EasySMX firmware. Users must obtain the supported official file themselves before processing it with the tool.

See the [Development Journey](../HISTORY.md) for the research process and [Project History](PROJECT_HISTORY.md) for version changes. Historical experimental results should not be treated as current-version performance claims.

## 5. Feedback, Maintenance, and Participation

PadLab's core user-facing features are provided free of charge. Development continues in response to practical needs, hardware testing, and community feedback.

The project is open source, but its official mainline currently does not accept external pull requests. Bug reports, compatibility testing, raw data, diagnostic logs, technical analysis, and feature suggestions are welcome. The project may use this evidence and these ideas to implement solutions through its own maintenance workflow.

This maintenance policy does not restrict forking, studying, modifying, using, or redistributing the project as permitted by the GPL, nor does it require private modifications to be submitted upstream. See the [Participation Guidelines](../CONTRIBUTING.md) and use [GitHub Issues](https://github.com/Murphy605/PadLab/issues) for formal issue tracking.

## 6. License and Copyright

Unless otherwise stated, original PadLab material that Murphy605 has the right to license is released under **GPL-3.0-only**. Official releases are free of charge, and GPL-compliant commercial redistribution remains permitted. For commercial products, proprietary software, or OEM integrations seeking different licensing terms, separate commercial licensing may be negotiated for material the project author has the right to license.

Official EasySMX firmware, software, trademarks, and other third-party material retain their respective rights and licenses. The license of the separately distributed Receiver Firmware Patcher is unchanged by the PadLab software copyright clarification. Use of third-party technology and resources does not imply endorsement by their rights holders.

The copyright and origin clarifications for historical versions v0.1.0 and v0.2.5 do not change their original GPL grants or add terms under Section 7 of GPLv3. Modified or third-party versions must not be misrepresented as official PadLab releases.

**Copyright (C) 2026 Murphy605.**

Full notices: [LICENSE](../LICENSE) · [COPYRIGHT.txt](../COPYRIGHT.txt) · [Third-party licenses](../licenses/)

Public source code and release files: [GitHub Releases](https://github.com/Murphy605/PadLab/releases)
