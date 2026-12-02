# 开发说明 / Development Notes

[返回首页 / Back to README](../README.md)

## 项目定位 / Project Scope

PadLab 是独立开源社区项目，目前主要围绕 EasySMX D10 的 PC 体验、体感输入、设备配置和相关工具进行研究与开发。PadLab 这一通用名称为未来可能加入的其他控制器保留空间，不代表目前已支持多个设备型号。PadLab 并非 EasySMX 官方软件，也不代表其官方立场。

PadLab is an independent open-source community project currently focused on the EasySMX D10, including its PC experience, motion input, device configuration, and related tools. The broader PadLab name leaves room for possible future controller projects; it does not imply current support for multiple controller models. PadLab is not official EasySMX software and does not represent EasySMX.

## 开发方式 / Development Approach

本项目采用 **AI-assisted engineering（AI 辅助工程）** 的开发方式。项目方向、需求定义、产品设计、行为取舍、真实硬件测试、验收和发布决策由项目作者负责。研究、分析、代码实现、测试辅助、工程整理和文档工作中大量使用 AI 工具。

This project uses an **AI-assisted engineering** workflow. Project direction, requirements, product design, behavioral decisions, physical hardware testing, acceptance, and release decisions are handled by the project author. AI tools are extensively used to assist with research, analysis, implementation, testing, engineering work, and documentation.

## 项目原则 / Project Principles

- 面向用户的核心功能免费提供。/ Core user-facing features remain free.
- 根据真实硬件测试及用户反馈持续改进。/ Development is driven by physical hardware testing and user feedback.
- 自动化测试通过不等于真实硬件验证通过。/ Passing automated tests does not automatically establish physical hardware validation.
- 区分已确认事实、实际测试结果、推测及待验证结论。/ Distinguish confirmed facts, actual test results, hypotheses, and unverified conclusions.
- 涉及手柄、接收器、体感、固件及游戏兼容性的行为，尽可能通过真实硬件测试确认。/ Validate controller, receiver, motion-control, firmware and game-compatibility behavior on physical hardware whenever possible.

## AME 与技术历史 / AME & Technical History

PadLab 中自适应运动引擎（Adaptive Motion Engine，AME）的原始实现由 Murphy605 以 AI 辅助方式研发。具体技术演进见开发历程，不将历史实验结果自动视为当前版本的性能结论。

The original Adaptive Motion Engine (AME) implementation in PadLab was developed by Murphy605 with AI assistance. See the development journey for its technical evolution; historical experiments are not automatically claims about current-version performance.

[开发历程](../HISTORY.zh-CN.md) · [Development Journey](../HISTORY.md)

[项目历史](PROJECT_HISTORY.zh-CN.md) · [Project History](PROJECT_HISTORY.md)

## 反馈、参与与 Fork / Feedback, Participation & Forks

PadLab 开放源码，但官方主线目前不接受外部代码贡献。欢迎 Bug 报告、兼容性反馈、真实硬件测试、日志与诊断信息、功能建议、协议观察、问题原因分析和技术思路。PadLab 可参考公开分析，并通过自己的维护流程独立实现；外部 Fork 的代码不会自动进入官方主线。

PadLab is open source, but the official mainline currently does not accept external code contributions. Bug reports, compatibility feedback, physical hardware tests, logs and diagnostics, feature requests, protocol observations, root-cause analysis and technical ideas are welcome. PadLab may consider public analysis and independently implement solutions through its own maintenance workflow; external fork code does not automatically enter the official mainline.

在适用许可证允许的范围内，可以 Fork、研究、修改、编译、使用及再分发。私人修改无需提交回主线。修改版不能冒充 PadLab 官方发布或暗示获得 PadLab 官方认可。

Within the applicable license terms, users may fork, study, modify, build, use and redistribute the project. Private modifications do not need to be submitted upstream. Modified versions must not be misrepresented as official PadLab releases or imply official endorsement.

[参与规则](../CONTRIBUTING.zh-CN.md) · [Participation Guidelines](../CONTRIBUTING.md) · [Issues](https://github.com/Murphy605/PadLab/issues)

## 固件工具与第三方材料 / Firmware Tools & Third-party Material

PadLab 不提供或重新分发 EasySMX 官方固件。Receiver Firmware Patcher 要求用户自行获得对应官方文件，再由工具进行处理。EasySMX 官方固件、官方软件、商标及其他第三方材料保留原有权利与许可。独立发行的 Receiver Firmware Patcher 的许可证不因 PadLab 软件的版权补充声明而改变。

PadLab does not provide or redistribute official EasySMX firmware. Users must obtain the corresponding official file themselves before processing it with Receiver Firmware Patcher. Official EasySMX firmware, software, trademarks and other third-party materials retain their respective rights and licenses. The license of the separately distributed Receiver Firmware Patcher is unchanged by the PadLab software copyright clarification.

## 许可证、商业授权与版权 / License, Commercial Licensing & Copyright

除非另有说明，PadLab 有权授权的原创内容采用 GNU General Public License v3.0 only（GPL-3.0-only）许可。对于不希望受到 GPL 开源义务约束的专有软件、商业产品或 OEM 集成，可另行获得商业授权；具体条款在实际需要时单独协商。PadLab 官方发行免费，符合 GPL 要求的合法商业再分发仍然允许。

Unless otherwise stated, original material that PadLab has the right to license is released under the GNU General Public License v3.0 only (GPL-3.0-only). Separate commercial licensing may be available for proprietary software, commercial products or OEM integrations that do not wish to operate under GPL requirements; terms are negotiated separately when needed. Official PadLab releases are free of charge, and lawful GPL-compliant commercial redistribution remains permitted.

**Copyright (C) 2026 Murphy605**。原创项目及项目研发：Murphy605（PadLab）。历史版本 v0.1.0 与 v0.2.5 的版权归属补充不改变原 GPL-3.0-only 授权，也不增加第 7 条附加条件。再分发时请遵守适用 GPL 义务并保留准确版权与来源信息。

**Copyright (C) 2026 Murphy605.** Original project and project development: Murphy605 (PadLab). Copyright clarifications for historical releases v0.1.0 and v0.2.5 do not change their original GPL-3.0-only grants or add Section 7 terms. Please comply with applicable GPL obligations and retain accurate copyright and origin information when redistributing covered material.

完整权威声明 / Full authoritative notices: [LICENSE](../LICENSE) · [COPYRIGHT.txt](../COPYRIGHT.txt) · [Third-party licenses](../licenses/).

[发行记录 / Releases](https://github.com/Murphy605/PadLab/releases) · [v0.1.0](https://github.com/Murphy605/PadLab/releases/tag/v0.1.0) · [v0.2.5](https://github.com/Murphy605/PadLab/releases/tag/v0.2.5)
