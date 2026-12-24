# Lenovo ThinkPad E15 Gen 2

**[下载 v0.8.6 完整 EFI 压缩包](https://github.com/XB136/Lenovo-ThinkPad-E15-Gen-2-EFI/releases/download/v0.8.6/Lenovo-ThinkPad-E15-Gen-2-EFI-v0.8.6.zip)** · 解压后按下方步骤填写设备标识。请下载发行附件，GitHub 自动生成的 Source code 包只含仓库文档。

**Intel 20TD · macOS Tahoe 26.7.5 (25G450) · EFI v0.8.6**

这份 OpenCore 配置用于第 11 代 Intel 版 E15 Gen 2。第一层菜单默认启动 Windows，按 **2** 进入 OpenCore。仓库不含 macOS 安装镜像、Windows 引导文件或个人设备标识。

> **使用前先填写设备标识，并从备用 U 盘试启动。** AMD 版、不同声卡或无线网卡的机型不能直接套用。此版本保留原有音频配置，未加入曾造成声音消失的 v0.8.7 补丁。

## 实机记录

| 项目 | 硬件及状态 |
| --- | --- |
| 处理器 | Intel Core i5-1135G7，Tiger Lake |
| 显示 | Intel 核显，使用 WhateverXe。锁屏曾出现绿条，硬件加速和外接显示未完整验证 |
| 输入 | 自带键盘和触摸板可用，未确认全部手势 |
| 网络 | Intel AX201 可联网，蓝牙控制器已识别。隔空投送双方无法发现，屏幕镜像未验证成功 |
| 声音 | Realtek ALC257，保留 alcid=11。扬声器和普通应用录音可用，数字麦克风需配套 HAL |
| Siri | 实测选到了 AppleHDA 输入，语音识别仍有问题 |
| 其他 | 电池显示、休眠唤醒、摄像头及有线网络请按本机验证 |

## 一、准备与备份

1. 下载上方发行附件 并解压。确认能看到 `EFI/BOOT/BOOTX64.EFI`、`EFI/BOOT/OCV8.EFI` 和 `EFI/OC/config.plist`。
2. 将内置盘的整个 EFI 分区备份到其他存储设备，保留原启动 U 盘。使用 BitLocker 时，先确认能取回恢复密钥。确认按 F12 能选择 Windows Boot Manager。
3. 准备带 FAT32 EFI 分区的备用 U 盘。新装系统需另外准备 macOS 安装介质，已有系统可直接试引导。使用 UEFI 模式，确认固件允许启动本包的未签名引导程序。不要随意改变磁盘控制器模式。
4. 该配置的 OpenCore SecureBootModel 为 Disabled，csr-active-config 为 03080000，系统完整性保护有所降低。请评估风险，勿在存放敏感数据的主力系统上直接覆盖测试。

## 二、在本地填写 SMBIOS

使用 [ProperTree](https://github.com/corpnewt/ProperTree) 打开复制到工作目录的 `EFI/OC/config.plist`，展开 `PlatformInfo → Generic`。保留机型 **MacBookPro16,2**。同一台已正常使用的电脑优先从自己的原配置迁移以下四项。首次配置可用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成匹配的序列号、MLB 和 UUID。

| 字段 | 类型 | 填写方式 |
| --- | --- | --- |
| SystemSerialNumber | String | 本机使用的序列号 |
| MLB | String | 对应的主板序列号 |
| SystemUUID | String | 本机唯一的 UUID |
| ROM | Data | 本机固定网卡的 6 字节 MAC 地址，输入 12 位十六进制数，去掉冒号 |

保存后检查数据类型。不要把填好的配置回传仓库。为防误传，建议在仓库目录外单独维护自用副本。更新时不要覆盖自己的四项标识。

## 三、从 U 盘启动

1. 把配好的整个 `EFI` 文件夹放到备用盘 EFI 分区根目录。正确路径为 `EFI/BOOT/BOOTX64.EFI`，避免多套一层 EFI。
2. 开机按 F12 选择 UEFI U 盘。看到 Lenovo 20TD 菜单后，在 5 秒内按 **2**，再选 macOS、安装器或恢复环境。安装过程中每次重启都从同一 U 盘进入，若出现 macOS Installer，优先完成安装。
3. 第一层按 **1** 或等待 5 秒直接进入 Windows。不要在第二层 OpenCore 中选 Windows，避免已遇到的 ACPI_BIOS_ERROR。若无法唯一定位 Windows 引导，按 F12 直接选择 Windows Boot Manager。
4. 先测试两套系统、键盘、触摸板、网络和音频。确认正常后再考虑迁移到内置盘。备份已有 BOOT 和 OC 后替换这两个目录，保留 Microsoft 及其他系统目录。若固件仍直接进入 Windows，可继续使用 F12 选择对应 EFI 启动项。

## 四、声音与无线核显

- **麦克风**　TGLDmic.kext 0.5.0 还需要匹配的 [TGLDmic HAL 组件](https://github.com/labrouss/TGLDmic/releases)。若已安装且能录音，无需重复安装。重启后在系统设置 → 声音 → 输入中选 Internal Microphone (TGLDmic)，
修复Siri语音打开 音频 MIDI 设置
点击左下角 +。
选择「创建聚集设备」。
只勾选Internal Microphone (TGLDmic)
在设置→ 声音 →输入中选 聚合设备
- **无线**　使用 [ForbiddenItlwm 0.8.0-alpha.2 和 BTLEAdvFixup 0.9.15](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2)。联网正常不代表 AirDrop 可用。升级 macOS 前，按上游要求先从 boot-args 去掉 `-btleadv` 和 `-btleadvnodupfilter` 并启动一次，核对新构建支持情况。
- - **麦核显**　通过引导后安装WhateverXe的pkg  https://github.com/b00t0x/WhateverXe-Graphics/releases首次开机在锁屏界面会出现绿色条纹
- **检查**　在解压目录打开终端，执行 `/bin/bash Check.command`。脚本仅读取状态。提交反馈前遮盖序列号、UUID 和网络地址。
- **USB**　UTBMap 来自这台机器。若摄像头、蓝牙或接口缺失，请按本机使用 [USBToolBox](https://github.com/USBToolBox/tool) 重新定制。

## 五、回退与参考

试启动失败时拔掉备用盘，按 F12 选择原引导。若已迁移至硬盘，从保留的启动盘进入系统，恢复备份的 BOOT 和 OC。无需格式化 EFI 分区。详细启动文字来自本版保留的 `-v` 参数。

压缩包内附第一层菜单源码（Source）与第三方许可（EFI/ThirdPartyLicenses） · [OpenCore](https://github.com/acidanthera/OpenCorePkg) · [AppleALC](https://github.com/acidanthera/AppleALC) · [参考的 G83 项目](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)

本仓库是个人硬件适配记录。第三方组件依各自许可使用，其他机器和其他系统构建未经验证。
