# PadLab Firmware Tool 固件刷写教程

语言：**简体中文** | [English](FIRMWARE.md) | [安装与设备接入](INSTALLATION.zh-CN.md) | [返回首页](../../README.md)

适用于 **PadLab Firmware Tool v0.1.0（FT）** 与 **PadLab v0.5.1**。本文介绍固件准备及恢复；Windows 驱动切换、设备登记和 PadLab 接管请见安装教程。

配图按 FT 实际界面及源码绘制，Serial、备份目录、硬件信息和进度为示例，实际以工具显示为准。接收器官方升级器保留其英文界面。

## 1. 开始之前

从 [v0.5.1 Release](https://github.com/Murphy605/PadLab/releases/tag/v0.5.1) 下载并完整解压 `PadLab-0.5.1.zip`，运行根目录中的 `PadLab_Firmware_Tool_v0.1.0.exe`，允许管理员权限。也可以单独运行同一 EXE。

FT 运行于 Windows x64，需要 **.NET 8 Desktop Runtime x64**（组合包的 `02_运行依赖 - Prerequisites` 中提供官方下载入口）。不需要先安装 PadLab、ViGEmBus、HidHide 或 Python，也不需要先将手柄切换至 WinUSB。

### 1.1 选择正确的固件路线

| 手柄及连接 | 固件 | PadLab v0.5.1 支持情况 |
| --- | --- | --- |
| D10 有线 USB | 兼容旧 EP83 固件 | 500Hz 运输，可继续使用 |
| D10 有线 USB | 本体 V0.1（基于 260610） | EP81 1kHz 运输 |
| D10 2.4G 无线 | 接收器 V0.61（推荐） | EP81 1kHz 运输 |
| D10 2.4G 无线 | 接收器 V0.5ae | 旧版兼容运输，仍受支持 |
| X01 有线 XInput | M 组件扩展 V0.1 / 兼容 BR25 R1 修改固件 | M、M1–M4 与独立 USB Serial，无六轴 |

已有兼容固件无需为升级 PadLab 而重新刷写。D10 有线和无线是两个独立固件目标；使用有线不需要更新接收器。1kHz 指主机报告运输频率，不等同于无线空口或 IMU 物理独立新鲜样本率。X01 无线以及 D10 蓝牙、Switch 模式不在本文支持范围内。

> 固件修改有损坏硬件的风险。只操作目标设备，先完整退出 PadLab（包括托盘）及 Device Setup，并退出其他使用目标设备的配置工具。刷写期间保持连接和供电，不关闭程序。

启动后可通过标题栏 `[中 / EN]` 切换语言，选择实际设备型号。

![FT 设备选择](../assets/firmware/zh-CN/01-device.svg)

## 2. D10 有线：手柄本体 V0.1

本节只修改手柄本体，不修改接收器。V0.1 基于 260610，已在相应的新旧批次样本上验证。早期 `11C0:5506` 设备及部分新批次 IMU 初始化问题可参考此路线；不保证所有未见过的硬件修订均兼容。[Issue #2 报告者](https://github.com/Murphy605/PadLab/issues/2#issuecomment-7804166359) 于 2026 年 12 月 17 日确认，刷入 V0.1 后有线及 2.4G 无线均可正常校准并启用体感，接收器 V0.5ae 和 V0.61 均可用；当时尚未进行实际游戏测试。

### 2.1 连接并进入下载模式

选择 **EasySMX D10 → 有线连接**。

![D10 连接方式](../assets/firmware/zh-CN/02-d10-connection.svg)

使用 USB 数据线，仅连接准备刷写的 D10，按住 **X + Y + HOME** 进入固件下载模式（UBOOT）。按照操作准备页的说明完成准备，然后点击 **下一步**。

![D10 有线操作准备](../assets/firmware/zh-CN/04-d10-wired-prepare.svg)

### 2.2 读取、识别并备份

点击 **连接并读取设备**，等待工具读取原程序区、保存备份并检查实际硬件及固件布局。

![D10 连接并读取](../assets/firmware/zh-CN/07-d10-wired-waiting.svg)

出现绿色 **设备已识别** 后，确认所选型号正确，保留原程序区备份。此状态表示支持的硬件及布局通过识别，不表示已经确定当前原厂版本，也不表示当前一定未刷入 V0.1。无需先刷某个官方版本。若识别失败，不强制写入，参见第 6 节。

![D10 已识别并备份](../assets/firmware/zh-CN/08-d10-wired-recognized.svg)

### 2.3 确认并刷写

点击 **刷入 V0.1**，阅读确认弹窗；确定更新后点击 **确认刷写**。确认前不会擦除或写入 Flash。

![确认刷入 D10 V0.1](../assets/firmware/zh-CN/34-confirm-flash.svg)

保持 USB 连接及供电，等待擦除、写入和回读完成。V0.1 仅替换 `0x00000–0x5EFFF`（380 KiB，即 389,120 字节）程序区，保留后部设备私有区域。

### 2.4 完成并检查功能

等待 **写入与回读完成**。回读一致后，按正常方式重启手柄并检查连接、输入及功能。可以点击 **打开备份目录** 保存相关文件。需要接入 PadLab 时，返回[安装教程](INSTALLATION.zh-CN.md)。

![D10 写入与回读完成](../assets/firmware/zh-CN/14-d10-wired-finish.svg)

回读一致只证明目标程序区写入及回读成功，不证明重启及功能已经验收。不要仅凭进度条判断刷写成功。恢复原厂 260610 见第 5.1 节。

## 3. D10 2.4G 无线：接收器 V0.61 / V0.5ae

本节修改 USB 接收器，而不是手柄本体。已有兼容接收器固件且不需要切换版本时可以跳过。FT 只生成修改版升级程序，实际刷写由用户运行生成的升级器完成。

### 3.1 获取指定官方升级程序

在 FT 选择 **EasySMX D10 → 2.4G 无线**。退出正在使用目标设备的配置工具，点击 **打开官方固件下载页面**（[官方下载入口](https://u.pcloud.link/publink/show?code=XZCout5ZM7bGAQvCTYuI8dXn48abyHWuvccX)），获取 `EasySMX D10 Receiver_V10_251022.exe`，然后点击 **下一步**。

![D10 接收器操作准备](../assets/firmware/zh-CN/05-d10-wireless-prepare.svg)

V0.61 与 V0.5ae 使用同一个官方母本。组合包不提供该官方升级器或预先生成的修改版升级器；请自行下载官方母本。

### 3.2 选择目标固件并识别母本

默认选择 **V0.61 · EP81 1000Hz**；需要旧版兼容运输时选择 **V0.5ae · 旧版兼容**。点击 **浏览**，选择刚下载的官方 EXE。

![接收器目标版本及文件选择](../assets/firmware/zh-CN/16-receiver-0.61-waiting.svg)

等待显示绿色 **官方母本已识别**，此时 **生成升级程序** 可用。工具按文件大小和 SHA256 验证母本，而不是仅凭文件名；其他版本不能通过重命名变成兼容母本。

![官方母本已识别](../assets/firmware/zh-CN/17-receiver-0.61-recognized.svg)

### 3.3 生成修改版升级程序

点击 **生成升级程序**，在另存为窗口选择新文件的保存位置（默认桌面）。默认名称为：

- V0.61：`D10_Receiver_V10_251022_0.61_UNOFFICIAL.exe`
- V0.5ae：`D10_Receiver_V10_251022_0.5ae_UNOFFICIAL.exe`

FT 不覆盖官方输入文件或已有输出文件。等待生成及验证完成，出现 **升级程序已生成**。

![接收器升级程序生成完成](../assets/firmware/zh-CN/22-receiver-061-finish.svg)

**此时接收器尚未由 FT 刷写。** 点击 **打开输出文件夹**，找到并自行运行刚生成的 EXE，不要误运行官方母本。FT 不会自动运行它。

### 3.4 运行生成的升级器并刷写接收器

只连接准备更新的 D10 USB 接收器。升级器可能初始显示 `OFFLINE`。保持接收器连接，按住**接收器本体的配对键**约五秒进入更新模式；等待 `ONLINE` 后点击 **Update Firmware**。

![官方升级器 ONLINE 状态示例](../assets/firmware/zh-CN/39-updater-online.svg)

刷写期间不要拔出接收器或中断供电。等待 `SUCCESS` 与 `100%`，关闭升级器，拔插接收器，再通过 Device Setup 验证兼容性。

![官方升级器 SUCCESS 状态示例](../assets/firmware/zh-CN/40-updater-success.svg)

以上两张是保留的官方升级器界面示例，来自旧 V0.5ae 教程；V0.61 使用相同的官方升级器界面，不将旧图视为此次 V0.61 实测记录。升级器报告成功不等于 PadLab 已验证该连接。

完成后返回[安装教程](INSTALLATION.zh-CN.md)。需要切回 V0.5ae 时见第 5.2 节。

## 4. X01 有线：M 组件扩展 V0.1

本节仅用于已验证的 EasySMX X01 BR25 固件布局。V0.1 延续历史 BR25 R1 修改行为，支持 M 及 M1–M4，并在首次修改时分配随机八位 USB Serial。已有兼容修改固件不必重新刷写。

### 4.1 连接并进入下载模式

如果设备已经接管，先在 PadLab 中停止该设备接管，再完整退出 PadLab。选择 **EasySMX X01 → 有线连接**。

![X01 连接方式](../assets/firmware/zh-CN/03-x01-connection.svg)

仅连接目标 X01，使用 USB 数据线，按住 **X + Y + HOME** 进入 UBOOT。按操作准备页说明完成准备，点击 **下一步**。

![X01 有线操作准备](../assets/firmware/zh-CN/06-x01-prepare.svg)

### 4.2 读取完整固件并识别状态

点击 **连接并读取设备**，等待完整 Flash（512 KiB）读取、备份及识别。工具会根据原有 M 补丁状态准备修改或恢复目标，读取与准备阶段不擦除或写入 Flash。

![X01 连接并读取](../assets/firmware/zh-CN/24-x01-waiting.svg)

若显示 **设备已识别** 和 **未启用 M 组件扩展**，确认当前 Serial 与目标 Serial，并保留备份。

![X01 原厂状态已识别](../assets/firmware/zh-CN/25-x01-factory.svg)

若显示 **已启用 M 组件扩展（V0.1）**，可直接关闭工具，继续使用现有固件。此时显示恢复目标 Serial 仅表示准备了恢复方案，并未实际恢复。只有需要撤销补丁时才执行第 5.3 节。

### 4.3 确认并刷写

原厂状态下，点击 **刷入 V0.1**，阅读提示后点击 **确认刷写**。保持连接和供电，等待实际变化扇区的写入及回读验证完成。

![确认刷入 X01 V0.1](../assets/firmware/zh-CN/53-x01-confirm-flash.svg)

### 4.4 完成并检查功能

出现 **写入与回读完成** 后，按正常方式重启手柄并检查功能。保留备份及目标 Serial。保持有线 XInput 和 Windows 原生驱动，按厂商说明清除原厂 M1–M4 绑定，避免板载和软件动作同时触发，再返回[安装教程](INSTALLATION.zh-CN.md)登记设备及启用接管。

![X01 写入与回读完成](../assets/firmware/zh-CN/32-x01-finish.svg)

回读一致不等于重启及功能验收通过。

**为什么修改 Serial？** 此前双机测试中，两台使用相同原厂 USB Serial 的 X01 在 Windows 中无法独立区分；不同 Serial 可独立登记与管理。随机八位值排除当前 Serial 及固定参考值，但没有全局查重。多台 X01 使用时请确认 Serial 互不相同。

## 5. 固件恢复与旧版兼容（按需）

固件恢复不是 Windows 驱动恢复，也不等于从个人备份还原全部 Flash。FT 不提供任意 BIN 刷写或自动救砖功能。

### 5.1 D10 本体：恢复原厂 260610

按第 2.1–2.2 节重新进入 UBOOT 并读取设备。出现 **设备已识别** 后点击 **恢复原厂 260610**，阅读提示并点击 **确认恢复**。

![确认 D10 本体恢复](../assets/firmware/zh-CN/35-confirm-d10-restore.svg)

等待 **写入与回读完成**，正常重启并检查功能。

![D10 本体恢复完成](../assets/firmware/zh-CN/15-d10-wired-restore-finish.svg)

这会写入内置原厂 260610 程序区，保留后部设备私有区域，同时失去扩展 EP81 功能；不是还原个人原始备份或任意历史原厂固件版本。Windows 驱动绑定不会自动改变。

### 5.2 D10 接收器：切回 V0.5ae 旧版兼容

如果需要使用 V0.5ae，按第 3 节选择 **V0.5ae · 旧版兼容**，使用相同官方母本生成新的修改版升级器，再自行运行并按相同流程更新接收器。

![V0.5ae 兼容目标已选中](../assets/firmware/zh-CN/19-receiver-0.5ae-recognized.svg)

V0.5ae 本身是修改版固件，不是原厂恢复。本文不提供未经验证的接收器原厂固件恢复流程；如需恢复真正原厂固件，请向厂商确认适配的官方升级器及说明。不要使用 D10 本体恢复按钮处理接收器。

### 5.3 X01：恢复原厂功能

先导出需要保留的 PadLab 配置，停止目标 X01 接管并完整退出 PadLab。按第 4.1–4.2 节重新进入 UBOOT 并读取设备。已修改的固件显示 **已启用 M 组件扩展（V0.1）**，并提供 **恢复原厂功能**。

![X01 已修改状态及恢复入口](../assets/firmware/zh-CN/26-x01-patched.svg)

点击 **恢复原厂功能**，阅读提示并点击 **确认恢复**。保持连接及供电，等待验证完成。

![确认 X01 恢复原厂功能](../assets/firmware/zh-CN/36-confirm-x01-restore.svg)

![X01 恢复完成](../assets/firmware/zh-CN/33-x01-restore-finish.svg)

此操作撤销 M 补丁并恢复固定参考 Serial `32869681`，保留未修改的固件区域，不是个人完整 Flash 备份还原。回读一致后正常重启并检查功能。

再次修改将生成新的随机 Serial，原设备身份对应的 PadLab 配置不保证自动继承。不要为了继续使用兼容修改固件而先恢复再刷写。

## 6. 备份与故障排查

### 6.1 保留原始备份

本体固件备份位于 `%LOCALAPPDATA%\PadLab Firmware Tool\Backups`，按 `D10` / `X01` 及时间戳建立子目录。识别成功或完成后，可点击 **打开备份目录**。

| D10 本体 | X01 本体 |
| --- | --- |
| `program_read.bin`：原程序区 | `factory_read.bin` / `r1_read.bin`：原完整 Flash（未识别时可能为 `unknown_read.bin`） |
| `program_target.bin`：刷写目标 | `r1_target.bin` / `factory_target.bin`：准备好的修改或恢复目标 |
| `program_readback.bin`：回读成功后的程序区记录 | 按变化扇区进行回读验证 |
| `result.json`：成功结果记录 | `result.json`：成功结果记录 |

失败时可能生成 `error.txt`。实际文件取决于操作完成阶段及本地保存是否成功，并非每次都有全部文件。保留原始备份，不要公开上传完整厂商固件或个人设备备份。接收器路线请保留官方母本及生成的升级器。

### 6.2 常见问题

| 实际状态 | 处理 |
| --- | --- |
| 无法连接或读取设备 | 检查 USB 数据线、目标型号、UBOOT 状态；只保留目标设备，按提示重新进入下载模式后读取 |
| 设备固件型号或布局不支持 | 停止操作，保留已有备份和技术详情，不强制刷写 |
| 官方母本不匹配 / 无法读取官方升级程序 | 重新取得指定官方 EXE；不要仅重命名文件或绕过验证 |
| 输出文件已存在，或不能覆盖原厂文件 | 使用新的文件名或路径，保留原件 |
| 升级程序生成失败 | 保留官方母本，查看技术详情后排查 |
| 官方升级器显示 OFFLINE | 检查接收器连接及官方驱动状态，按第 3.4 节进入更新模式 |
| 官方升级器未显示 SUCCESS / 100% | 不视为更新完成；保留状态并报告错误 |
| 更新完成但 PadLab 验证失败 | 参考[安装教程](INSTALLATION.zh-CN.md)的故障排查，不盲目重刷 |

官方母本不匹配示例：文件名相同也不代表内容正确。此时不能生成升级程序。两个 Profile 使用的指定母本为 `EasySMX D10 Receiver_V10_251022.exe`（12,957,295 字节）。

![官方母本不匹配](../assets/firmware/zh-CN/20-receiver-mismatch.svg)

有线识别失败示例：即使读取进度已经完成并保存了备份，布局检查仍可能失败；此时没有发出擦除或写入命令。

![不支持的设备固件布局](../assets/firmware/zh-CN/41-error-identity.svg)

### 6.3 区分三个不同的异常阶段

**尚未发出擦除命令，准备操作失败：** 目标准备未完成，不代表 Flash 已被擦写。保留技术详情，解决原因后，按工具提示重新进入 UBOOT 再读取。

![擦除前准备失败](../assets/firmware/zh-CN/46-error-before-erase.svg)

**刷写未完成：** 保持设备连接和供电，不重启、不再次刷写。保留备份、实际中断阶段及技术详情，先排查原因。关闭窗口不会重置手柄。进度为零也不能证明设备未发生修改；回读进度达到全部字节但校验不一致，也不属于成功。

![刷写或回读失败](../assets/firmware/zh-CN/47-error-flash.svg)

**回读已一致，但部分本地记录保存失败：** 固件回读成功仍然成立，不需要因此重新刷写。保留提示并正常重启检查功能。

![回读一致但本地记录保存失败](../assets/firmware/zh-CN/49-finish-record-warning.svg)

## 7. 完成固件准备

确认设备正常启动、连接及基本功能后，需要使用 PadLab 时请继续[安装与设备接入教程](INSTALLATION.zh-CN.md)。D10 通过 Device Setup 验证对应运输，X01 使用有线 XInput 并按安装教程启用接管。

恢复固件、恢复 Windows 官方驱动、停止接管、移除设备登记和卸载 PadLab 是不同操作。如果遇到问题，请在 [GitHub Issues](https://github.com/Murphy605/PadLab/issues) 提供 Windows 版本、PL / FT 版本、手柄型号、连接方式、实际操作阶段、技术详情与必要截图。

PadLab 与 FT 均为独立非官方社区工具，与 EasySMX 无隶属或官方背书关系。
