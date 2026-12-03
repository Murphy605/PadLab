# PadLab 安装与设备切换教程

语言：**简体中文** | [English](INSTALLATION.md) | [返回首页](../README.md)

适用于 PadLab 0.4.2、EasySMX D10 和 Windows x64。本文介绍首次安装、接收器固件准备、两种设备模式切换、首次六轴校准以及驱动恢复。PadLab 与补丁工具配图采用中文界面，依据 0.4.2 及补丁工具源码重建。第三方固件升级器仅有英文界面证据，保留其实际英文文字。所有配图均为操作示意，并非实机截图；实际设备 ID、系统文件对话框及窗口尺寸可能不同。

## 1. 下载安装

从 [最新发行页面](https://github.com/Murphy605/PadLab/releases/latest) 下载用户组合包（0.4.2 为 `PadLab-0.4.2.zip`），完整解压后再安装，不要下载源码包作为安装程序。

打开解压后的目录，按顺序安装以下组件。已有依赖的用户可以跳过相应步骤。

![发行包目录](assets/setup/zh-CN/27-release-files.svg)

![运行依赖文件](assets/setup/zh-CN/28-prerequisites.svg)

| 文件 | 用途 |
| --- | --- |
| `Prerequisites/PadLab_Download_NET8_Desktop_Runtime.html` | 打开微软官网下载 Windows x64 的 .NET 8 Desktop Runtime（桌面运行库，不是 SDK） |
| `Prerequisites/ViGEmBus_1.22.0_x64_x86_arm64.exe` | 安装虚拟 Xbox 360 手柄所需的 ViGEmBus |
| `PadLab-v0.4.2-Setup.exe` | 安装 PadLab |

升级前完全退出旧版 PadLab（包括系统托盘），并关闭设备设置工具。安装程序不会自动安装上述依赖，也不会自动切换设备驱动。安装完成后，可从开始菜单或安装时选择创建的桌面快捷方式启动 PadLab。

## 2. 选择连接方式

- **有线 USB：** 使用数据线连接 D10，跳过第 3 节，直接进入第 4 节。无需刷写任何固件。
- **2.4G：** 使用 D10 的 USB 接收器。若接收器已经使用受支持的 V0.5ae 固件，跳过第 3 节；否则先完成接收器固件准备。

第一次设置时建议只保留准备操作的一种连接。手柄本体不需要刷写固件。PadLab 目前不通过蓝牙或 Switch 模式实现此安装流程。

## 3. 2.4G 专用：准备接收器固件

> **注意：** 固件更新存在损坏设备的风险。以下操作仅针对受支持的 D10 USB 接收器，不适用于手柄本体、其他设备或其他固件文件。有线用户、已使用受支持 V0.5ae 的用户跳过本节。

### 3.1 获取指定官方升级程序

打开组合包中的 `Receiver Firmware Patcher/D10_Receiver_Firmware_Patcher.exe`。必要时切换右上角语言。点击 **EasySMX 官方下载**，获取指定文件：

`EasySMX D10 Receiver_V10_251022.exe`

PadLab 不随组合包分发官方升级程序或修改后的固件。补丁工具只接受经过身份校验的指定官方文件。

![补丁工具目录](assets/setup/zh-CN/29-patcher-files.svg)

![补丁工具启动界面（界面示意）](assets/setup/zh-CN/30-patcher-start.svg)

### 3.2 选择并验证官方文件

点击 **选择官方固件…**，手动选取刚下载的文件。确认出现绿色验证成功提示。

![选择官方文件](assets/setup/zh-CN/36-patcher-select-file.svg)

![官方文件验证成功（界面示意）](assets/setup/zh-CN/31-patcher-verified.svg)

如果提示 `SOURCE_IDENTITY_MISMATCH` 或不支持的源文件，停止本次操作并重新选择正确官方文件。不要尝试绕过校验。

![不支持的源文件](assets/setup/zh-CN/35-patcher-invalid.svg)

### 3.3 生成并运行 V0.5ae 升级器

点击 **生成 V0.5ae…**，在另存为窗口中自行选择位置，默认文件名为 `D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`。等待工具生成并重新验证成功。正常生成流程不会修改原始官方文件，也不会覆盖已存在的目标文件。

成功后点击 **运行升级器**。

![另存为](assets/setup/zh-CN/37-patcher-save-as.svg)

![生成并验证](assets/setup/zh-CN/32-patcher-creating.svg)

![生成成功](assets/setup/zh-CN/34-patcher-success-dialog.svg)

### 3.4 进入更新状态并刷写接收器

插入 D10 USB 接收器。升级器可能首先显示 `OFFLINE`。保持接收器连接，长按**接收器上的配对键**约 5 秒，进入更新状态，等待升级器显示 `ONLINE`。

![OFFLINE](assets/setup/zh-CN/38-updater-offline.svg) 

![ONLINE](assets/setup/zh-CN/39-updater-online.svg) 

仅在 `ONLINE` 状态下点击 **Update Firmware**。更新期间不要拔出接收器、关闭升级器或中断电源。等待 `SUCCESS` 和 `100%` 后，关闭升级器，再拔出并重新插入接收器。

![升级器显示 SUCCESS 100%（界面示意）](assets/setup/zh-CN/40-updater-success.svg)

如果无法进入 ONLINE 或更新未显示成功，不要将其视为已经完成。请先保留现场状态并反馈问题。后续是否能在 PadLab 中正常使用，以设备设置中的实际协议验证为准。

补丁工具的[历史公开源码](https://github.com/Murphy605/PadLab/releases/download/v0.1.0/D10_Receiver_Firmware_Patcher_V1_Source.zip)单独提供，无需为了使用工具下载旧版 PadLab。

## 4. 首次切换至 PadLab 模式

有线与 2.4G 共用以下流程。无线用户在拔插确认时操作的是 USB 接收器，而不是手柄本体。

### 4.1 打开设备设置

启动 PadLab，点击左侧导航栏最下方的 **程序设置**，向下滚动至 **设备模式设置**，点击 **打开设备设置**。正常切换不使用紧急工具箱。

![程序设置页面下部：左侧导航与两个工具入口（源码示意）](assets/setup/zh-CN/44-settings-navigation.svg)

![设备设置入口（源码示意）](assets/setup/zh-CN/01-device-setup-entry.svg)

### 4.2 开始首次设置

设备设置检测到候选设备后，点击 **开始首次设置**。候选 ID 仅供识别参考，不必与图中示例一致。

![首次设置（源码示意）](assets/setup/zh-CN/02-first-setup.svg)

### 4.3 拔出目标设备，再插回同一设备

出现 **等待拔出** 时，仅拔出准备设置的有线 D10 数据线或 2.4G 接收器。等待出现 **等待插回**，再插回刚才拔掉的同一设备。

![等待拔出（源码示意）](assets/setup/zh-CN/03-wait-unplug.svg)

![等待插回（源码示意）](assets/setup/zh-CN/04-wait-reconnect.svg)

检测到设备重新出现后，点击 **确认并继续**。

![确认插回（源码示意）](assets/setup/zh-CN/05-confirm-replug.svg)

### 4.4 切换驱动

确认目标后，页面显示当前为 Windows 官方模式。点击 **切换到 PadLab 模式**，允许 Windows 管理员授权。

![切入 PadLab 模式（源码示意）](assets/setup/zh-CN/06-enter-padlab.svg)

处理期间不要拔出设备或强制关闭工具。

![切换处理中（源码示意）](assets/setup/zh-CN/18-switching.svg)

### 4.5 按需重启 Windows

只有当设备设置要求重启时，才点击 **立即重新启动 Windows**。先保存其他工作；也可以选择稍后重启。重启后重新启动 PadLab，打开设备设置继续流程。无需重新进行首次拔插确认。

![按需重启（源码示意）](assets/setup/zh-CN/07-restart.svg)

### 4.6 确认成功

等待设备验证完成。重启后，正在确认设备及首次设置完成的界面可能仅短暂出现，随后进入下图所示的就绪界面。出现 **设置完成** 或 **PadLab 模式已就绪**，且当前模式为 **PadLab 模式 · 已就绪**，即可关闭设备设置，返回主程序。

![已验证设备就绪（源码示意）](assets/setup/zh-CN/08-ready.svg)

## 5. 首次六轴校准与启用

如果只使用按键映射、宏、摇杆和扳机调校等功能，不必为了这些功能强行进行六轴校准。需要使用六轴体感时，再完成本节。

### 5.1 三轴硬件校准（15 个姿势）

点击左侧导航栏第三项 **体感控制**，在页面左列找到硬件校准。如果当前连接尚无有效硬件校准，点击对应按钮：**校准有线手柄三轴硬件** 或 **校准 2.4G 手柄三轴硬件**。开始前关闭六轴运行。

![体感控制页面左侧局部：导航、六轴操作及硬件校准（源码示意）](assets/setup/zh-CN/45-motion-navigation.svg)

![硬件校准入口](assets/setup/zh-CN/41-hardware-calibration-entry.svg)

![15 姿势校准入口（有线示例，源码示意）](assets/setup/zh-CN/14-hardware-calibration-intro.svg)

点击 **开始校准**。按界面指示依次摆放或握持手柄，保持每个姿势稳定，不要操作按键及摇杆。角度只是参考，系统在满足稳定采集条件后自动推进，无需手动确认每个姿势。

![校准第一个姿势（源码示意）](assets/setup/zh-CN/15-hardware-calibration-pose.svg)

全部 15 个姿势成功并显示硬件校准已保存后，**完整退出 PadLab，再重新打开**。关闭主窗口时选择 **退出主程序**，不要选择 **最小化当前程序**。有效的硬件校准通常无需每次启动重新执行；有线与 2.4G 应以当前连接的校准状态为准。

![硬件校准已保存](assets/setup/zh-CN/22-hardware-calibration-saved.svg)

![退出程序确认](assets/setup/zh-CN/21-exit-confirmation.svg)

### 5.2 静止校准

重新进入体感控制页面，确认当前连接的硬件校准已经加载。点击 **静止校准**，将手柄正面朝上平放在稳定桌面，点击确认后保持静止，直到陀螺仪校准完成。

![静止校准提示（源码示意）](assets/setup/zh-CN/16-static-calibration.svg)

![静止校准进行中](assets/setup/zh-CN/26-static-calibration-progress.svg)

![静止校准完成](assets/setup/zh-CN/23-static-calibration-complete.svg)

### 5.3 自然握持并启用体感

当前版本在静止校准完成后保持六轴关闭。自然握持手柄，点击 **启用体感**，或者短按 **M + 十字键↑**。不要把桌面静止姿态当成实际握持中心。

![校准后未启用](assets/setup/zh-CN/24-motion-calibrated.svg)

![六轴运行中](assets/setup/zh-CN/25-motion-running.svg)

## 6. 恢复 Windows 官方模式与再次切换

### 6.1 恢复官方模式

需要回到普通 Windows 驱动时，进入 **程序设置 → 设备模式设置 → 打开设备设置**。当前设备处于 PadLab 模式时，点击 **恢复 Windows 官方模式**，允许管理员授权，按需重启并等待恢复完成。

![恢复按钮（源码示意）](assets/setup/zh-CN/08-ready.svg)

![正在恢复官方模式](assets/setup/zh-CN/42-restoring.svg)

![恢复完成（源码示意）](assets/setup/zh-CN/09-restored.svg)

关闭 PadLab、退出托盘或拔插设备，都不等同于恢复 Windows 官方驱动。恢复官方模式只切换 Windows 设备驱动，不会自动还原接收器固件。

### 6.2 再次切回 PadLab

重新打开设备设置，已经验证过的设备通常直接显示当前官方模式，点击 **切换到 PadLab 模式** 即可，无需重复首次拔插。

![已验证设备再次切入（源码示意）](assets/setup/zh-CN/10-verified-official.svg)

如更换连接设备、USB 实例发生变化或未被识别为已验证设备，按实际提示进行首次设置。若同时检测到多台已验证设备，暂时只保留当前要操作的一台。

## 7. 遇到异常时

优先使用正常的设备设置界面，不要随意使用第三方驱动替换工具。

| 界面状态 | 处理方式 |
| --- | --- |
| 未发现候选设备 | 检查数据线或接收器连接；等待自动更新 |
| 无法唯一确认拔出或插回的设备 | 重新开始，一次只操作同一个目标设备 |
| 已取消管理员操作 | 重新检查当前状态，再按需发起切换 |
| 需要重启 | 真实重新启动 Windows，然后打开设备设置；不要仅注销或休眠 |
| 无法自动确认 Windows 重启 | 手动真实重启后，使用界面提供的确认按钮 |
| Code 28 | 按页面提示恢复 Windows 官方模式，再进行 PadLab 设置 |
| PadLab 模式设置尚未完成 | 按提示继续完成，或恢复 Windows 官方模式 |
| 设备验证未通过 | 按提示恢复 Windows 官方模式；无线用户检查接收器兼容性 |
| 上一次恢复尚未完成 | 按提示继续恢复，不要开启另一个目标的切换 |

![Code 28 恢复入口（源码示意）](assets/setup/zh-CN/11-code28.svg)

![未完成的切换（源码示意）](assets/setup/zh-CN/12-incomplete.svg)

![验证失败（源码示意）](assets/setup/zh-CN/13-verification-failed.svg)

正常切换无法解决、确有驱动异常时，才进入左侧 **程序设置**，向下滚动并点击左侧卡片的 **打开紧急工具箱**（见第 4.1 节）。仅保留需要恢复的一种连接，点击 **检测驱动状态**，等待只读检测结果。只有确认对应连接异常后，相关的强制恢复按钮才会开放。按实际提示继续恢复；若没有可用恢复入口，不要强行修改驱动，保留诊断信息并反馈。

![紧急工具箱初始状态（源码示意）](assets/setup/zh-CN/19-emergency-toolbox.svg)

## 8. 升级与卸载

升级时先完整退出旧版及设备设置工具，运行新版 Setup。已使用受支持 V0.5ae 接收器的用户不需要因 0.4.2 的无线按键修复再次刷写固件。

如果希望卸载后继续使用普通 Windows 手柄驱动，请先按照第 6 节恢复 Windows 官方模式并确认完成，再完整退出 PadLab，最后使用 Windows 的已安装应用页面卸载。卸载保留用户配置，不会自动恢复设备驱动。

遇到问题可在 [GitHub Issues](https://github.com/Murphy605/PadLab/issues) 提供 Windows 版本、PadLab 版本、连接方式、当前设备设置状态、复现步骤及相关截图或诊断日志。
