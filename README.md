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


<a name="features"></a>

## 核心功能 / Core Features

### 六轴体感 / Motion Control

倾斜控制、鼠标体感与摇杆体感三种模式，支持灵敏度与响应调校、体感回中及四方向动作绑定。D10 可进行硬件三轴校准和静止校准。  
Tilt Control, Gyro Mouse and Gyro Stick, with sensitivity and response tuning, recentering and four-direction motion bindings. Hardware accelerometer and stationary calibration are available for D10.

### 摇杆与扳机 / Stick & Trigger Tuning

- 摇杆：内死区、有效行程、反死区、最大输出、响应曲线、独立轴缩放及反向；硬件输入边界与软件输出边界独立设置，软件支持圆形、圆角方形和完整方形输出。  
  Sticks: inner deadzone, effective travel, anti-deadzone, maximum output, response curves, independent axis scaling and inversion; separate hardware input and software output shapes, including circular, rounded-square and full-square output.
- 扳机：原始、连续及数字输出，有效行程、反死区、最大输出和响应曲线；支持独立按下与释放阈值，以及动态快速触发。  
  Triggers: raw, analog and digital output, effective travel, anti-deadzone, maximum output and response curves; separate press and release thresholds and dynamic rapid trigger.

### 按键与映射 / Input Mapping

自定义正面按键、背键、摇杆和扳机映射，支持虚拟手柄、键盘、鼠标、媒体操作及宏；摇杆可控制鼠标或滚动，也可映射为 WASD、方向键及自定义四方向按键，支持斜向双键。  
Customize front and rear buttons, sticks and triggers with virtual gamepad, keyboard, mouse, media and macro actions. Map sticks to mouse movement, scrolling, WASD, arrow keys or custom four-direction keys, including dual-key diagonals.

### 宏编辑 / Macro Studio

支持单次执行、按住循环、开关循环、分段触发和开关保持五种模式；录制、编辑按下与释放事件及延时，使用标准或录制延时，支持宏导入导出。  
Five playback modes: once on press, while held, toggle loop, segmented and toggle hold. Record and edit press, release and delay events, use standard or recorded delays, and import or export macros.

### 配置管理与分享 / Profile Management & Sharing

独立管理各设备的配置与应用关联，支持自动切换、手动选择与锁定，以及配置和宏的导入导出。  
Manage profiles and application associations per device, with automatic switching, manual selection and locking, and profile and macro import and export.

### 震动调校 / Vibration Tuning

游戏震动总强度、左右马达独立开关与响应曲线、最小及最大输出、联动调校、实时输出预览与马达测试。  
Adjust overall game rumble, individual motor enablement, response curves, minimum and maximum output, linked tuning, live output previews and motor testing.

### 多设备管理 / Multi-device Management

独立识别、登记与管理多台支持的手柄，按设备保存配置与校准数据；可切换当前编辑设备、辨识在线设备，并按设备类型恢复原生输入或移除登记。  
Identify, register and manage multiple supported controllers independently, with per-device profiles and calibration data. Switch the device being edited, identify connected devices, restore native input or remove registrations as appropriate.

PadLab 提供最高 60 FPS 的实时界面预览、中英文界面、浅色与深色主题，以及诊断记录和应急工具。具体功能取决于设备、固件及接入方式；X01 不支持六轴体感，D10 蓝牙及 X01 无线不在当前支持范围内。  
PadLab offers live GUI previews at up to 60 FPS, Chinese and English interfaces, light and dark themes, diagnostics and recovery tools. Available features depend on the device, firmware and connection method. X01 has no motion control; D10 Bluetooth and X01 wireless are not currently supported.

### 功能演示 / Feature Demonstrations

![六轴体感功能 / Motion Control](docs/assets/promo/01-motion.svg)

![摇杆与扳机调校 / Stick & Trigger Tuning](docs/assets/promo/02-stick-trigger.svg)

![按键与映射 / Input Mapping](docs/assets/promo/03-input-mapping.svg)

![五种宏模式 / Five macro modes](docs/assets/promo/04-macro.svg)

以上动画为功能示意，非实测数据。 / The animations above are conceptual illustrations, not measured data.

## 底层技术 / Core Technology

**1 kHz · 按需扩展报告 / On-demand USB reports**  
D10 本体 V0.1（有线）与接收器 V0.61（2.4G）通过 EP81 统一传输普通输入、六轴及 M 组件数据。PadLab 通过 5D 探测能力、5E 切换 20B 普通报告与 34B 扩展报告，实测主机报告运输频率约 1 kHz。兼容旧有线 EP83（约 500 Hz）和旧无线 V0.5ae（约 330 Hz 六轴/M 共享控制传输预算）。  
D10 wired firmware V0.1 and 2.4G receiver firmware V0.61 carry standard input, six-axis motion and M-component data together over EP81. PadLab probes capabilities with 5D and switches between 20-byte standard and 34-byte extended reports with 5E, achieving approximately 1 kHz host-side report transport in tests. Legacy wired EP83 (around 500 Hz) and wireless V0.5ae (around 330 Hz shared motion/M control-transfer budget) remain supported.

**AME · 自适应运动引擎 / Adaptive Motion Engine**  
PadLab 的倾斜控制路径使用自主实现的运动预处理，包括采样时间处理、轨迹判断、可选马达干扰消除与自适应震动抑制，在后续姿态融合及输出映射之前处理陀螺仪数据。  
PadLab's tilt-control path uses its own adaptive motion preprocessing, including sample timing, trajectory evaluation, optional motor interference cancellation and adaptive vibration suppression, before attitude fusion and output mapping.

![D10 按需扩展报告与 AME / D10 On-demand USB Reports and Adaptive Motion Engine](docs/assets/promo/00-firmware-technology.svg)

1 kHz 指 USB 主机报告运输频率，不等同于 IMU 物理采样率或无线空口更新率。图中波形及时间轴为概念示意，5E 控制报告格式，不是 AME 开关。  
1 kHz refers to USB host-side report transport, not the physical IMU sampling rate or wireless air-interface update rate. Waveforms and timing in the illustration are conceptual; 5E controls the report format, not AME itself.

## 软件界面 / Software Interface

以下为英文实机界面及双语说明，共 18 个画面：设备管理、输入映射、输入调校、宏编辑、六轴体感、震动调校及配置管理。  
18 screenshots of the actual English interface with bilingual captions, covering device management, input mapping, input tuning, macros, motion control, vibration and profiles.

![PadLab 英文实机界面轮播 / PadLab English GUI Carousel](docs/assets/gui/00-gui-carousel.svg)

## 文档 / Documentation

<a name="guide"></a>

[固件刷写教程](docs/guides/FIRMWARE.zh-CN.md) | [Firmware Guide](docs/guides/FIRMWARE.md)

[安装与设备接入教程](docs/guides/INSTALLATION.zh-CN.md) | [Installation Guide](docs/guides/INSTALLATION.md)

[技术与开发说明](docs/technology/TECHNOLOGY.zh-CN.md) | [Technology and Development](docs/technology/TECHNOLOGY.md)

[开发历程](docs/history/HISTORY.zh-CN.md) | [Development Journey](docs/history/HISTORY.md)

[参与规则](CONTRIBUTING.zh-CN.md) | [Participation Guidelines](CONTRIBUTING.md)

[发行版本与对应源码 / Releases & Source Code](https://github.com/Murphy605/PadLab/releases)

PadLab Firmware Tool 是独立的固件工具，按固件教程选择 D10 有线、D10 无线接收器或 X01 有线路线。主程序与固件工具的发行文件及对应源码均通过 Releases 提供。  
PadLab Firmware Tool is a standalone firmware utility. Follow the firmware guide for D10 wired, D10 wireless receiver or X01 wired firmware. Release binaries and matching source packages for both applications are available through Releases.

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
