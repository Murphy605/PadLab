<p align="center">
  <img src="docs/assets/promo/00-hero.svg" width="100%" alt="PadLab — Controller Studio">
</p>

> [!NOTE]
> **独立项目声明 / Independent Project**  
> PadLab 是独立开源社区项目，并非 EasySMX 官方软件，也不代表 EasySMX 官方立场。  
> PadLab is an independent open-source community project. It is not official EasySMX software and does not represent EasySMX.

<p align="center">
  <a href="https://github.com/Murphy605/PadLab/releases/latest"><img src="https://img.shields.io/github/v/release/Murphy605/PadLab?color=218F7F" alt="Release"></a>
  <img src="https://img.shields.io/badge/platform-Windows-4E8DC2" alt="Platform: Windows">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-62798C" alt="License: GPL-3.0-only"></a>
</p>

<p align="center">
  <strong>面向 Windows 的免费开源手柄配置工具</strong><br>
  Free and open-source controller customization for Windows.<br>
  当前支持 / Currently supported:<br>
  <strong>EasySMX D10 · Wired USB / 2.4 GHz · EP81 1kHz with compatible firmware</strong><br>
  <strong>EasySMX X01 · Wired XInput</strong>
</p>

<p align="center">
  <strong>特别感谢 EasySMX（易速马）</strong> 免费提供 X01 测试样机，为 PadLab 的设备适配开发提供硬件支持！<br>
  <strong>Special thanks to EasySMX</strong> for providing X01 test hardware free of charge to support PadLab's controller integration!
</p>

<p align="center">
  <strong><a href="https://github.com/Murphy605/PadLab/releases/latest">下载最新版本 / Download latest release</a></strong>
</p>

<p align="center">
  <a href="docs/FIRMWARE.zh-CN.md">固件刷写教程</a> | <a href="docs/FIRMWARE.md">Firmware Guide</a><br>
  <a href="docs/INSTALLATION.zh-CN.md">安装与设备接入教程</a> | <a href="docs/INSTALLATION.md">Installation Guide</a>
</p>

<p align="center">
  <strong>支持 PadLab / Support PadLab</strong><br>
  如果你喜欢 PadLab，欢迎请开发者喝杯咖啡，或者给 GPT 龙娘喂点 Token，支持持续开发与更多手柄适配。<br>
  If you enjoy PadLab, feel free to buy the developer a coffee or feed the GPT dragon girl some tokens — and help bring PadLab to even more controllers.
</p>

<p align="center">
  <a href="https://afdian.com/a/padlab"><img src="docs/assets/community/afdian.svg" width="40%" alt="爱发电 / Support PadLab on AFDIAN"></a>
  <a href="https://ko-fi.com/murphypadlab"><img src="docs/assets/community/ko-fi.svg" width="40%" alt="Ko-fi / Support PadLab"></a>
</p>

<p align="center">
  <a href="#features">核心功能 / Features</a>　·　<a href="#guide">文档 / Documentation</a>　·　<a href="#feedback">反馈与社区 / Community</a>
</p>

## 本次更新 / What’s new in v0.5.1

- **D10 有线与无线 1kHz / D10 wired and wireless 1kHz:** 本体 V0.1、接收器 V0.61；旧有线 EP83 与无线 V0.5ae 继续兼容。Controller V0.1 and receiver V0.61; legacy wired EP83 and receiver V0.5ae remain supported. 1kHz refers to host report transport, not independent IMU sample rate.
- **摇杆独立输入与输出 / Independent stick input and output:** 圆形、圆角方形、完整方形软件输出；X01 固定圆角方形硬件输入。Circle, rounded square and full-square software output; fixed rounded-square hardware input on X01.
- **PadLab Firmware Tool v0.1.0:** 独立 C# / WPF 三合一工具，D10 本体、D10 接收器及 X01 本体。Standalone utility covering D10 controller, D10 receiver and X01 controller. [中文固件教程](docs/FIRMWARE.zh-CN.md) · [Firmware Guide](docs/FIRMWARE.md).
- **设备移除及诊断 / Device removal and diagnostics:** 支持离线设备移除及独立数据清理，统一诊断导出。Offline removal with per-device data cleanup, unified diagnostic exports. 移除会删除该设备本地配置与校准数据 / Removing a registered device deletes its local profiles and calibration.

<a name="features"></a>

## 核心功能 / Core Features

### 01 · 六轴体感 / Motion Control

![六轴体感功能 / Motion Control](docs/assets/promo/01-motion.svg)

![英文实机：倾斜控制、鼠标体感、摇杆体感与体感绑定 / Tilt Control, Gyro mouse, Gyro Stick and Motion Bindings](docs/assets/gui/01-motion.svg)

### 02 · 摇杆与扳机 / Stick & Trigger Tuning

![摇杆与扳机调校 / Stick & Trigger Tuning](docs/assets/promo/02-stick-trigger.svg)

圆形、圆角方形和完整方形软件输出可独立于硬件输入设置。Software output can be set to circle, rounded square or full square independently of hardware input. 上图为示意 / Illustration above is conceptual.

![英文实机：摇杆与扳机调校 / Stick and trigger tuning interface](docs/assets/gui/02-stick-trigger.svg)

### 03 · 按键与映射 / Input Mapping

![按键与映射 / Input Mapping](docs/assets/promo/03-input-mapping.svg)

![英文实机：按键、模拟轴及四方向映射 / Button, analog axis and four-direction mapping](docs/assets/gui/03-input-mapping.svg)

### 04 · 宏编辑 / Macro Studio

![五种宏模式 / Five macro modes](docs/assets/promo/04-macro.svg)

![英文实机：宏模式与内容编辑 / Macro mode selection and content editor](docs/assets/gui/04-macro.svg)

## 更多功能 / More Features

### 05 · 配置管理与分享 / Profile Management & Sharing

![英文实机：配置管理与分享 / Profile Management & Sharing](docs/assets/gui/05-profiles.svg)

### 06 · 震动调校 / Vibration Tuning

![英文实机：震动调校 / Vibration Tuning](docs/assets/gui/06-vibration.svg)

### 07 · 多设备管理 / Multi-device Management

![英文实机：设备管理与添加设备 / Manage Devices and Add Device](docs/assets/gui/07-device-management.svg)

## 文档 / Documentation

<a name="guide"></a>

[固件刷写教程](docs/FIRMWARE.zh-CN.md) | [Firmware Guide](docs/FIRMWARE.md)

[安装与设备接入教程](docs/INSTALLATION.zh-CN.md) | [Installation Guide](docs/INSTALLATION.md)

[开发说明](docs/DEVELOPMENT.zh-CN.md) | [Development Notes](docs/DEVELOPMENT.md)

[开发历程](HISTORY.zh-CN.md) | [Development Journey](HISTORY.md)

[项目历史](docs/PROJECT_HISTORY.zh-CN.md) | [Project History](docs/PROJECT_HISTORY.md)

[参与规则](CONTRIBUTING.zh-CN.md) | [Participation Guidelines](CONTRIBUTING.md)

[发行版本与对应源码 / Releases & Source Code](https://github.com/Murphy605/PadLab/releases)

<a name="feedback"></a>

## 反馈与建议 / Feedback & Issues

<p align="center">
  <a href="https://github.com/Murphy605/PadLab/issues/new?template=bug_report.yml"><img src="docs/assets/community/report-bug.svg" width="49%" alt="问题反馈 / Report a Bug"></a>
  <a href="https://github.com/Murphy605/PadLab/issues/new?template=feature_request.yml"><img src="docs/assets/community/request-feature.svg" width="49%" alt="功能建议 / Request a Feature"></a>
</p>

[查看全部 Issues / Browse Issues](https://github.com/Murphy605/PadLab/issues)

## 加入社区 / Join the Community

<p align="center">
  <img src="docs/assets/community/qq.svg" width="49%" alt="QQ group 1131983503">
  <a href="https://discord.gg/dEBXrFhEK8"><img src="docs/assets/community/discord.svg" width="49%" alt="Discord / PadLab Community"></a>
</p>

## 鸣谢 / Acknowledgements

感谢 Andrey Grigoryev（kagaimiq）的 [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) 协议研究及公开通信实现，以及杰理科技公开的 [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK)。  
Thanks to Andrey Grigoryev (kagaimiq) for the protocol research and open-source communication implementation in jl-uboot-tool, and to JieLi Technology for publishing the AC63 SDK.

感谢 [diniskss](https://github.com/diniskss) 为 D10 无线兼容性研究提供真机数据与技术分析，也感谢所有参与测试和反馈的社区用户。  
Thanks to diniskss for real-device data and technical analysis for D10 wireless compatibility, and to everyone in the community who has contributed testing and feedback.

---

<p align="center">Copyright © 2026 Murphy605 · PadLab</p>
