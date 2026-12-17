# PadLab 技术与开发说明

[English](TECHNOLOGY.md) · [返回首页](../../README.md)

## 1. 关于项目

PadLab 是由 Murphy605 发起并维护的独立开源 Windows 手柄配置工具。从 D10 的 PC 六轴体感实验发展到 v0.5.1，目前支持 EasySMX D10 有线及兼容 2.4G 接收器、EasySMX X01 有线 XInput。两种设备使用不同的接入方式，并在统一界面中独立管理。

PadLab 不是 EasySMX 官方软件。感谢易速马免费提供 X01 测试样机。具体兼容范围和操作方法见[安装与设备接入教程](../guides/INSTALLATION.zh-CN.md)及[固件刷写教程](../guides/FIRMWARE.zh-CN.md)。

## 2. 开发方式与分工

本项目采用 **AI-assisted engineering（AI 辅助工程）** 的开发方式。AI 指 OpenAI ChatGPT，深度参与研究、方案设计和代码实现，并不只是补全代码或润色文档。我不是传统软件工程背景的开发者，项目中的代码编写、修改及测试工具实现主要由 AI 完成。

| 我（Murphy605）负责 | ChatGPT 主要负责 |
| --- | --- |
| 实际需求、项目方向、功能及界面设计决策 | 技术资料检索、协议、固件、源码及日志分析 |
| 研究路线选择、技术取舍及施工授权 | 架构、运动处理、输入逻辑和界面的方案设计及代码实现 |
| Windows 本地构建运行、真机测试、抓包、诊断和游戏体验 | 编写构建、测试及诊断工具，执行可用环境内的模拟、自动化检查并分析返回数据 |
| 纠正实际行为偏差、候选验收、发布及社区维护 | 源码审计、版本差异与交接整理、文档、翻译及配套素材 |

项目不是 AI 自主开发、自行验收和发布，也不是由我独立手写全部代码。最终采用什么方案、接受什么版本及何时发布由我决定。这不意味着每一行代码都经过独立的人工代码审查。

## 3. 软件运行架构

主程序使用 C#、.NET 8 和 WPF。正式源码包含六个工程项目：

| 项目 | 职责 |
| --- | --- |
| `PadLab.Control` | 主界面、配置编辑、实时预览、设备管理 |
| `PadLab.Service` | 后台运行、多设备生命周期、IPC |
| `PadLab.Core` | 硬件通信、运动处理、调校、映射、宏、震动、配置 |
| `PadLab.Protocol` | 数据契约、配置格式、IPC 及设备身份 |
| `PadLab.DeviceSetup` | 独立 D10 设备设置界面 |
| `PadLab.DeviceSetup.Core` | 设备观察、兼容性验证、驱动切换与恢复 |

```text
PadLab.exe（WPF 主界面）
  ├─ 按需启动 PadLab.DeviceSetup.exe（D10 驱动设置）
  └─ Named Pipe IPC ↔ PadLab.Service.exe（后台进程）
                         └─ MultiDeviceService
                              ├─ D10 Runtime（WinUSB）
                              └─ X01 Runtime（XUSB + HidHide）
```

`PadLab.Service.exe` 是由主程序启动的后台进程，而不是安装到 Windows 服务控制管理器中的系统服务。界面通过命名管道传递配置及控制命令、读取状态；高频实体输入的处理留在后台，不依赖界面刷新频率。Device Setup 独立处理 D10 驱动转换，完成后返回主程序。

![软件运行架构](../assets/technology/01-software-architecture.svg)

## 4. 设备接入与多设备运行

### D10

PadLab 模式通过 WinUSB 通信。兼容旧有线固件的 EP83 运输约 500Hz；无线 V0.5ae 通过 EP81 读取普通输入、C0/5A 与 C0/5C 获取六轴与特殊键相关数据（共享请求预算约 330Hz）。本体 V0.1 与接收器 V0.61 使用 EP81 34B 扩展报告（普通输入 20B、六轴 12B、M 字节、计数或保留字节），主机运输约 1kHz。5D 能力协商、5E 控制扩展运输启停；有线与无线身份独立。原运动处理路径保持，运输频率不等于物理采样率或空口新鲜率。Device Setup 负责原厂驱动切换与恢复。

#### 按需扩展报告与兼容路线

默认 EP81 普通输入报告为 20 字节。实际 Runtime 接管后才发送 `C0/5D` 读取 14 字节能力响应，随后通过 `C0/5E`（`wValue=1`）请求扩展并检查单字节应答 `01`，读取到正确的 34B 输入报告才选用新运输路径。释放运输时发送 `wValue=0`，检查 `00` 应答及 20B 普通报告；切换时可能仍有上一格式的残留报告。设备枚举不切换运输。5E 控制的是 USB 报告格式，不是 AME 开关，也不是身份认证。

| EP81 字节偏移（从 0 起） | 内容 |
| --- | --- |
| 0–19 | 原普通输入，报告头 `00 14` |
| 20–31 | Gx、Gy、Gz、Ax、Ay、Az，各为小端有符号 16 位整数 |
| 32 | M 组件（M：`0x60`，M1/M2：bit 0/1） |
| 33 | 无线滚动计数；有线保留为 0 |

独立的 3B 状态报告保持不变。兼容旧有线 EP83 和旧无线 5A/5C 的路线仍然存在，不能仅凭 5D 探测失败认定固件版本。旧无线共享 EP0 请求预算与新 EP81 运输是不同路径；两者均不应与 IMU 物理采样率混为一谈。

早期 `11C0:5506` 有线固件虽然具有 EP83，但实测未提供有效六轴/M 数据；部分 2026 新批次设备刷入 251027 后出现 IMU 初始化异常，而旧批次可正常工作。V0.1 采用 260610 母本，在已验证样本上统一有线运输，保留旧兼容路线。实际刷写和兼容边界见固件教程。

![D10 USB 报告运输](../assets/technology/03-d10-transport.svg)

### X01

保留 Windows 原生 xusb22 驱动，后台读取目标 XUSB 实体报告，不使用常驻 USBPcap 抓包。启用接管时创建虚拟手柄并通过 HidHide 隔离原实体输入；停止接管时释放对应输出、映射和 PadLab 持有的隔离。兼容 BR25 修改固件（FT V0.1 / 历史 R1）可提供 M、M1–M4 特殊键数据；普通映射及快捷操作按设备实际支持范围处理。X01 不提供 D10 六轴功能。

原生 `GET_STATE` 的返回由 `X01InputReport` 解析为普通 XInput 按键、扳机及摇杆，以及独立的扩展字节（偏移 23，M 为 bit 6，M1–M4 为低四位）。HidHide 用于隔离实体输入而非替换 xusb22；PadLab 读取实体后，才建立对应虚拟输出与隔离。

![X01 原生驱动接管](../assets/technology/04-x01-native.svg)

### 独立设备管理

`MultiDeviceService` 为登记实体分别建立 Runtime、应用运行对象和配置、映射仓库，以物理 InstanceId 为依据，而不是 XInput 玩家编号。注册信息和设备数据位于 `%LOCALAPPDATA%\PadLab` 下；`devices/` 中以实体 InstanceId 的 SHA256 区分独立目录。后台仍共享设备观察、键鼠输出仲裁及 HidHide 管理，不是为每台手柄重复启动整套程序。

各设备处理后的手柄输入通过 ViGEm 输出为虚拟 Xbox 360 手柄，也可按配置输出键盘与鼠标事件。游戏震动则经对应虚拟输出反馈、调校及实体震动通路返回手柄。断线时释放虚拟输出；多设备的具体同时输出能力受系统、驱动和设备状态限制。

![多设备输入与输出](../assets/technology/02-multi-device.svg)

## 5. 核心技术

- **AME（Adaptive Motion Engine，自适应运动引擎）：** PadLab 自身的运动预处理实现，包括采样时间处理、轨迹证据判断、可选马达干扰消除及运动相关震动抑制。它不直接决定摇杆或鼠标输出。在当前版本中，倾斜控制的 `SteeringFusionEngine` 调用 AME；鼠标体感与摇杆体感的角速度模式使用 `MouseMotionMath`，并非全部经过 AME。AI 指研发方式，不是 AME 在运行时调用在线 AI 模型。
- **调校与输入映射：** 对摇杆和扳机应用死区、响应曲线及输出处理，将实体输入转换为虚拟手柄、键鼠或宏事件，并处理输出持有与释放。
- **宏：** 按事件序列执行按下、释放和延时，支持单次、按住循环、开关循环、分段触发和开关保持等触发方式。
- **配置管理：** 配置及映射随设备独立保存，支持应用关联、导入导出和宏分享。手动选择配置后锁定该设备，用户可恢复自动切换；完整退出程序后锁定重置。
- **震动与诊断：** 将游戏震动请求转换为对应设备的输出命令，支持左右马达调校、测试及预览。诊断记录输入、输出、运行状态及相关日志；软件输出不等于实测马达物理振幅。

### AME 与倾斜控制的处理关系

AME 以角速度及真实采样间隔为输入，先由 `GyroTrajectoryGate` 处理运动证据，再进行可选的 18–45Hz 马达干扰消除及运动相关震动抑制，输出 base/lead 角速度与相关时间、状态数据。`SteeringFusionEngine` 在其后结合加速度观测和中心校准进行姿态/倾斜处理；输出轴选择、曲线和映射属于后续控制逻辑。二维姿态融合使用 AME 的 base 角速度；三维姿态融合分支直接使用原始三轴角速度及加速度，AME 的 lead 等输出仍用于后续控制逻辑。AME 不是简单的低通滤波器，也不负责 USB 运输。

![AME 与倾斜控制处理](../assets/technology/05-ame.svg)

## 6. 固件研究与技术来源

PadLab Firmware Tool v0.1.0 是独立 C# / WPF 单 EXE，统一三条固件路径：D10 有线 V0.1（基于 260610 的 380 KiB 通用程序区，保留私有后部区域）、D10 无线 V0.61/V0.5ae（用户取得指定官方 EXE，再生成升级器）、X01 有线 M 组件扩展 V0.1（完整读取备份、局部补丁及 Serial 修改）。D10 恢复原厂 260610 与 X01 恢复参考 Serial 都不是个人备份还原。FT 不依赖 PL 或 Python，不集成进 PL 安装器。主程序 Setup 不含厂商固件；FT 内嵌 D10 程序区及 BR23/BR25 Loader。FT 原创 PC 端代码（包括 Receiver Core）采用 GPL-3.0-only，固件来源及第三方许可见 [FT 版权与声明](../../licenses/FT_COPYRIGHT_AND_NOTICES.txt)。

| 路线 | 读取及识别 | 修改与验证 |
| --- | --- | --- |
| D10 本体 | BR23 Loader；读取并备份 380 KiB 程序区，检查实际型号及布局 | 写入 V0.1 或原厂 260610 程序区，整段回读比较；不覆盖 `0x5F000` 之后的私有区域 |
| D10 接收器 | 校验用户提供的原厂 V10_251022 EXE 文件大小、SHA256 及内嵌固件 | 根据 V0.61/V0.5ae profile 重建升级器并校验目标；由用户另行运行生成的 EXE 刷写 |
| X01 本体 | BR25 Loader；读取并备份完整 512 KiB Flash，识别原厂或修改状态 | M 组件及 Serial 局部处理，只写发生变化的扇区并逐扇区回读；恢复参考 Serial 不等于原个人 Serial |

FT 在本体路线中先读取、备份和准备，再由用户确认写入；接收器路线只生成并验证升级器，不自动启动刷写。两条本体路线的备份范围不同，不能把 D10 程序区备份理解为完整 Flash 备份。

![固件工具三条路线](../assets/technology/06-firmware-tool.svg)

感谢 [Andrey Grigoryev（kagaimiq）](https://github.com/kagaimiq) 的 [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) 为 X01 提供协议研究、通信实现及 Loader 资源，感谢杰理科技公开 [AC63 SDK](https://github.com/Jieli-Tech/fw-AC63_BT_SDK)。Loader 的具体来源和许可记录见 FT 对应源码及声明。

主程序使用 WinUSB、ViGEmBus、Nefarius.ViGEm.Client、HidHide、Microsoft Fluent System Icons 和 Inno Setup 等现有技术。第三方组件保留各自许可，见[第三方许可证](../../licenses/)及正式发行对应源码中的来源记录。

## 7. 开发、验证与构建

日常开发以已验收版本为起点，先对照实际数据和源码研究问题，再决定实施方案；实现后进行相应构建、自动化检查和 Windows/真机验证，由我根据实际行为决定是否收口、发行。[Issue #1](https://github.com/Murphy605/PadLab/issues/1) 中 diniskss 的实际数据和分析帮助解决了 D10 无线特殊键兼容性问题，是社区研究参与的一个例子。

公开源码随 [GitHub Releases](https://github.com/Murphy605/PadLab/releases) 提供，而不是本仓库的自动生成 Source code ZIP。v0.5.1 对应 `PadLab-v0.5.1-Source.zip`，包含六个项目、解决方案、构建配置、所用 DLL 和发行脚本。

主程序构建需要 64 位 Windows、与 `global.json` 兼容的 .NET 8 SDK，运行需要 .NET 8 Desktop Runtime x64。重新生成安装器需 Inno Setup 7 x64。解压源码后按包内 `README.md` 构建，或者使用 `release/Build_Setup_From_Source.ps1` 生成安装器。重新构建的 Setup 不要求与正式安装器逐字节相同。

FT 对应源码为 `PadLab-Firmware-Tool-v0.1.0-Source.zip`；在 Windows x64、.NET 8 SDK 下运行 `01_Build_EXE.cmd`，生成 framework-dependent 单 EXE。运行只需 .NET 8 Desktop Runtime x64。旧 Patcher 及其源码仍属历史发行。

## 8. 参与及许可

PadLab 正式发行免费，欢迎测试、反馈和研究，官方主线维护方式见[参与规则](../../CONTRIBUTING.zh-CN.md)。有权授权的原创内容采用 GPL-3.0-only；符合 GPL 要求的商业再分发仍然允许。对于希望采用其他授权条件的商业产品、专有软件或 OEM 集成，可就项目作者有权授权的部分另行协商商业许可。

[开发历程](../history/HISTORY.zh-CN.md) · [发行记录](https://github.com/Murphy605/PadLab/releases) · [LICENSE](../../LICENSE) · [版权声明](../../COPYRIGHT.txt) · [第三方许可证](../../licenses/)
