# BitDeviceMCP

面向 AI Agent 的跨平台计算机控制与设备接入工具。

本仓库用于发布官方安装包、版本信息和用户更新说明。程序源码在独立私有仓库维护，本仓库不包含源码或开发凭据。

## 下载

请从 [Releases](https://github.com/Tonyhzk/bit-device-mcp-releases/releases) 选择稳定版本：

| 系统 | 首次安装 |
| --- | --- |
| macOS 14 及以上，Apple Silicon | Release 中标记为推荐的 PKG 安装包 |
| Windows 10/11，x64 | `BitDeviceMCP-版本号-Setup.exe` |
| Windows 便携版 | `BitDeviceMCP-版本号.exe` |

**1.1.0 macOS 请使用 [r1 修订安装包](https://github.com/Tonyhzk/bit-device-mcp-releases/releases/download/v1.1.0/BitDeviceMCP-1.1.0-macos-arm64-r1.pkg)**，修复原 PKG 的安装失败问题。原 `BitDeviceMCP-1.1.0.pkg` 已停用，仅供留档。

macOS 应用本体使用维护者自签名证书，PKG 外层不附加自签名。尚未经过 Apple Developer ID 签名或公证；首次打开可能需要根据系统「隐私与安全性」提示手动允许，无需导入证书或关闭 Gatekeeper。

## 应用内更新

从支持应用内更新的版本起，在左下角「更新日志」中检查新版。下载完成后点击「重启并更新」，程序会完成替换并重新打开，无需再次操作安装向导。Windows 已安装版可能需要确认系统 UAC。

自动检查每天进行一次，可在应用内关闭。下载和重启由用户决定；请在重要任务完成后重启。更新保留已有配置、认证信息和隧道身份。

旧版若没有更新入口，需要先手动安装一次带有此功能的新版。

## 发布附件

- PKG、Setup 和 EXE：用于首次安装或手动更新。
- `macos-arm64.zip`：供 macOS 应用内更新使用。
- `update.json`：包含经过 Ed25519 签名的版本、文件大小和 SHA-256 信息，由程序验证。
- Releases 中的更新说明：面向用户的功能变化。

请仅使用本仓库正式发布的附件。
