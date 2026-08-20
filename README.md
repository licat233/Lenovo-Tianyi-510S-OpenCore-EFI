# Lenovo Tianyi 510s OpenCore EFI

联想天逸 510s 黑苹果 OpenCore EFI，包含两套配置：

- `裸装-无BCM94352Z/EFI`：裸装版，不启用 BCM94352Z 无线网卡驱动。
- `BCM94352Z/EFI`：适配 Broadcom BCM94352Z / DW1560，包含 Wi‑Fi 与蓝牙驱动配置。

## 已验证环境

- 机型：Lenovo Tianyi 510s
- macOS：Ventura 13.7.x
- OpenCore：0.9.5 RELEASE
- SMBIOS：iMac20,1
- 引导参数：`alcid=3 igfxonln=1`

## 使用前必须修改 SMBIOS

仓库中的 `PlatformInfo -> Generic` 已替换为公开分享用的占位值。首次使用前，请使用 GenSMBIOS 生成本机独立的 SMBIOS，并替换：

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`

不要让多台电脑共用同一套 SMBIOS，也不要把个人真实 SMBIOS 上传到公开仓库。

## BCM94352Z 版本说明

`BCM94352Z/EFI` 已配置：

- AirportBrcmFixup
- AirPortBrcmNIC_Injector
- BrcmFirmwareData
- BrcmPatchRAM3
- BlueToolFixup
- USBToolBox + UTBMap，并将内部蓝牙 USB 端口映射为 HS14

这套配置针对 Ventura 的原生无线框架适配；不要直接套用 Sonoma 专用的 IOSkywalk/OCLP 根补丁方案。

## 安装方式

1. 挂载系统 EFI 分区。
2. 先备份原有 EFI。
3. 根据无线网卡型号复制对应目录中的 `EFI` 文件夹到 EFI 分区。
4. 修改 `PlatformInfo -> Generic` 中的本机 SMBIOS。
5. 重启后在 OpenCore 菜单选择 macOS。

## 免责声明

本仓库包含 OpenCore 及第三方 kext 的二进制文件。各组件版权和许可证以其上游项目为准；请遵守 Apple 软件许可及相关硬件、软件许可证。

