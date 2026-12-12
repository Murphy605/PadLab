# PadLab 固件刷写教程

语言：**简体中文** | [English](FIRMWARE.md) | [安装与设备接入教程](INSTALLATION.zh-CN.md) | [返回首页](../README.md)

适用于 PadLab v0.4.5、EasySMX D10 和 X01。本教程仅介绍固件准备与恢复，不涉及 Windows 驱动切换或 PadLab 接管。配图为操作示意，实际 Serial、备份路径及窗口外观可能不同；第三方 D10 升级器保留其英文界面。

## 1. 开始之前

从 [v0.4.5 发行页面](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5) 下载 `PadLab-0.4.5.zip` 并完整解压。固件工具可以独立运行，无需先安装 PadLab。

| 设备与连接方式 | 是否需要准备固件 |
| --- | --- |
| D10 有线 USB | 使用兼容的手柄固件即可，无需刷接收器 |
| D10 2.4G | 需要兼容的 V0.5ae 接收器固件；已有兼容固件则跳过 |
| X01 有线 XInput | 完整 M、M1–M4 支持已在兼容 BR25 R1 修改固件上验证；已有兼容修改固件则跳过 |

升级 PadLab 本身不要求重复刷写兼容固件。X01 无线及其他固件版本不属于已验证的支持范围。

> 固件修改存在损坏设备的风险。D10 工具修改 **USB 接收器**，X01 工具修改 **手柄本体**。不要混用。实际刷写期间保持连接与供电，不要关闭工具。开始前完全退出 PadLab（包括系统托盘）及设备设置工具。

## 2. D10：准备 2.4G 接收器固件

有线用户或已经使用兼容 V0.5ae 接收器的用户跳过本节。

### 2.1 获取指定官方固件

打开 `02_D10接收器固件 - D10 Receiver Firmware` 目录，运行 `D10_Receiver_Firmware_Patcher.exe`。必要时切换语言。点击 **EasySMX 官方下载**，取得指定官方升级程序 `EasySMX D10 Receiver_V10_251022.exe`。

![D10 固件工具目录](assets/setup/zh-CN/29-patcher-files.svg)

![D10 Patcher 启动界面](assets/setup/zh-CN/30-patcher-start.svg)

官方升级器与生成的修改版升级器均不随 PadLab 组合包分发。补丁工具仅接受通过身份校验的指定官方文件。

### 2.2 验证并生成修改版升级器

点击 **选择官方固件…**，手动选择下载的官方文件，确认绿色验证成功提示。若文件被拒绝，参见第 3 节。

![官方文件验证成功](assets/setup/zh-CN/31-patcher-verified.svg)

点击 **生成 V0.5ae…**，在另存为窗口选择保存位置。默认文件名为 `D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`。等待生成并重新验证成功。正常流程不修改原始官方文件，也不覆盖已存在的目标文件。完成后点击 **运行升级器**。

![修改版升级器生成成功](assets/setup/zh-CN/34-patcher-success-dialog.svg)

### 2.3 刷写接收器

插入 D10 USB 接收器。升级器可能先显示 `OFFLINE`。保持接收器连接，长按**接收器上的配对键**约 5 秒，进入更新状态。等待显示 `ONLINE` 后，点击 **Update Firmware**。

![接收器 ONLINE](assets/setup/zh-CN/39-updater-online.svg)

等待 `SUCCESS` 和 `100%`，关闭升级器，再拔出并重新插入接收器。此时升级器已报告成功；最终能否接入 PadLab，以设备设置中的协议验证为准。

![接收器更新成功](assets/setup/zh-CN/40-updater-success.svg)

D10 补丁工具的[历史公开源码](https://github.com/Murphy605/PadLab/releases/download/v0.1.0/D10_Receiver_Firmware_Patcher_V1_Source.zip)单独提供，无需下载旧版 PadLab。

## 3. D10：常见问题

| 状态 | 处理方法 |
| --- | --- |
| `SOURCE_IDENTITY_MISMATCH` 或不支持的源文件 | 重新取得指定官方升级器，不绕过验证 |
| 升级器显示 `OFFLINE` | 检查接收器连接，按第 2.3 节进入更新状态 |
| 更新未显示 `SUCCESS / 100%` | 不视为完成；保留现场与错误信息并反馈 |
| 更新成功但 PadLab 验证未通过 | 参见[安装与设备接入教程](INSTALLATION.zh-CN.md)的故障排查 |

![不支持的官方文件示例](assets/setup/zh-CN/35-patcher-invalid.svg)

本教程不提供未经验证的 D10 原厂接收器固件恢复流程。PadLab 中的「恢复 Windows 官方模式」只恢复 Windows 驱动，不会还原接收器固件。

## 4. X01：修改手柄固件

仅适用于已验证的 EasySMX X01 BR25 固件布局。本工具启用 M、M1–M4 的特殊键支持，并为首次修改的设备分配八位随机 USB Serial。

**为什么要修改 USB Serial？** 双机测试中，两台使用相同原厂 USB Serial 的 X01 在 Windows 中只显示一个对应的 USB 根节点；改为不同 Serial 后，两台手柄可以被独立识别。修改 Serial 是为了让 Windows 和 PadLab 能够分别识别和管理多台 X01。

### 4.1 启动工具并进入下载模式

完全退出 PadLab，仅连接准备修改的一台 X01，使用 USB 数据线。打开 `03_X01手柄固件 - X01 Firmware`，运行 `X01_Firmware_Patcher.exe` 并允许管理员权限。无需另行安装 Python。

![X01 固件工具目录](assets/setup/zh-CN/46-x01-patcher-files.svg)

![X01 Patcher 初始界面](assets/setup/zh-CN/48-x01-patcher-start.svg)

按住 **X + Y + HOME** 进入下载模式，点击 **刷新连接**。出现「已检测到 BR25 下载模式设备 · 待识别固件」后，才可继续识别。检测到下载接口并不代表固件已经通过兼容性检查。

### 4.2 识别、备份并准备修改

点击 **识别并修改**，等待工具读取固件、保存备份并识别固件身份。确认出现「已识别原厂固件 · 修改已准备」，核对当前与目标 Serial，并保留备份目录中的原始 BIN 文件。

![原厂固件识别成功，修改已准备](assets/setup/zh-CN/50-x01-patcher-prepared.svg)

在确认刷写之前，工具不会擦除或写入 Flash。如果显示「已识别修改固件 · 原厂功能恢复已准备」，则设备已处于工具识别的修改状态；希望继续使用修改固件时直接关闭工具即可，无需恢复后重刷。

### 4.3 确认并刷写

点击 **刷入修改固件**，阅读确认弹窗，核对后选择「是」。等待写入及回读完成。

![确认刷写修改固件](assets/setup/zh-CN/51-x01-patcher-confirm.svg)

出现「所需扇区回读一致。请重新连接手柄并验证功能。」后，按提示重新连接手柄并检查功能。不要仅凭进度条是否已满来判断成功。

![刷写成功](assets/setup/zh-CN/52-x01-patcher-success.svg)

后续使用有线 XInput 模式；启用 PadLab 接管前清除手柄原厂 M1–M4 绑定。具体设备登记和接管见[安装与设备接入教程](INSTALLATION.zh-CN.md)。

## 5. X01：恢复原厂功能（可选）

若希望撤销特殊键补丁，先停止 X01 接管并完整退出 PadLab，再按第 4.1 节让目标手柄进入下载模式。刷新连接，点击 **识别并修改**。当工具识别出修改固件时，第三个按钮将变为 **恢复原厂功能**。

![原厂功能恢复已准备](assets/setup/zh-CN/53-x01-patcher-restore.svg)

点击恢复按钮，阅读提示并确认。等待所需扇区回读一致，再重新连接手柄验证功能。

![确认恢复原厂功能](assets/setup/zh-CN/57-x01-patcher-restore-confirm.svg)

恢复操作撤销 M 补丁、恢复固定参考 Serial `32869681`，保留不参与修改的固件区域；**不是逐字节刷回该手柄的原始完整备份**。工具不支持任意 BIN 刷写或自动救砖。

再次修改时会分配新的随机八位 Serial，PadLab 不会自动继承旧设备身份的配置。随机值排除当前 Serial 和固定参考值，但没有全局查重；同时使用多台 X01 时，请确认各自 USB Serial 不同。

## 6. X01：常见问题与备份

以主界面的当前状态提示为准，底部详情提供具体错误原文。

| 主界面状态 | 处理方法 |
| --- | --- |
| 未检测到下载模式设备 | 检查数据线和下载模式，刷新连接 |
| 检测到多个下载模式设备 | 仅保留目标手柄，再刷新 |
| 连接检测失败 | 查看底部详情，检查连接后刷新 |
| 识别或修改失败，未擦写 Flash | 检查失败原因；保留已有备份，不支持的固件不要强制修改 |
| 刷写未完成 | 保持连接和供电，不重启、不再次刷写，保留现场并反馈 |

### 6.1 识别失败

`Unsupported hardware`、`Unsupported firmware / unknown firmware state` 或 `Firmware CRC mismatch` 表示硬件或固件没有通过工具的检查。识别或准备失败尚未擦写 Flash。如果已完成读取和备份，原始 BIN 会被保留；读取不完整或保存失败时则不一定存在完整备份。此时进度条可能已满，并不表示固件修改成功。

![未知固件识别失败示例](assets/setup/zh-CN/55-x01-patcher-unsupported.svg)

### 6.2 刷写失败

`Readback mismatch` 表示写入后的扇区回读不一致。`Transfer failed`、`SCSI status` 等通信错误也可能发生在识别阶段或刷写阶段，应结合当前主界面状态判断。

**如果已经进入刷写失败状态，即使进度为零，也可能有部分 Flash 已被擦除或写入。** 保持连接，不重启、不重试，保留窗口及底部错误详情并反馈。

![刷写回读失败示例](assets/setup/zh-CN/56-x01-patcher-write-failed.svg)

### 6.3 保存备份与反馈

默认备份目录为 `%LOCALAPPDATA%\X01 Firmware Patcher\Backups`，每次准备使用独立的时间戳目录。点击 **打开备份目录** 查看本次文件（如已保存），保留原始 BIN 和已生成的目标文件。未知固件若完整读取并成功保存，通常保留为 `unknown_read.bin`。

底部详情是窗口内累计文本，不自动生成独立日志文件。反馈时请复制最后的错误详情或保存完整窗口截图，说明操作步骤及设备状态。若需要提供完整厂商固件备份，请通过私人渠道发送，不直接上传公开 Issue。

## 7. 完成固件准备

返回[安装与设备接入教程](INSTALLATION.zh-CN.md)，按照对应型号登记设备。刷写成功不等于已经完成 PadLab 接管。

X01 Patcher 对应源码作为独立资产 `X01_Firmware_Patcher_V1_Source.zip` 提供，见 [v0.4.5 发行页面](https://github.com/Murphy605/PadLab/releases/tag/v0.4.5)。问题反馈：[GitHub Issues](https://github.com/Murphy605/PadLab/issues)。

PadLab 及其固件修改工具为独立非官方项目，与 EasySMX 无官方隶属或认可关系。
