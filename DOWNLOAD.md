# Download PlayMark for Windows

[简体中文](#简体中文) · [Back to overview](README.md)

**[Download Windows preview 0.2.0](https://github.com/sauce8ox/PlayMark/releases/tag/v0.2.0)** — choose PlayMark-Setup-0.2.0.exe under Assets.

## Install

1. Open this repository's **Releases** section and choose the latest release.
2. Expand **Assets** and download the file named `PlayMark-Setup-<version>.exe`.
3. Run the installer, then open PlayMark.

Choose the `.exe` installer rather than GitHub's automatically generated **Source code (zip)** or **Source code (tar.gz)** archives. This repository contains product documentation, not the application source or a portable installation.

Supported systems: **64-bit Windows 10 version 2004 or later, and Windows 11**. The installer may need internet access to install a missing WebView2 Runtime. If .NET Framework 4.8 is missing, follow the installer's instructions to install it first.

Current installers are unsigned. Windows or your security software may display a warning; do not disable security protections. Verify the download source and the SHA-256 checksum published with the release. A matching checksum confirms that the file matches the published build; it does not replace a digital signature or establish that a file is safe.

To compute a downloaded file's checksum in PowerShell, replace the filename below with your downloaded installer:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PlayMark-Setup-<version>.exe'
```

## Upgrade and uninstall

Installing a newer version over the existing installation preserves your teams and settings. For automatic checks, PlayMark contacts its update service approximately every six hours. This service currently uses Tencent Cloud COS; updating is not limited to GitHub downloads.

Uninstall through Windows Settings. When asked whether to remove application data, choose **No** if you want to keep it for a later reinstallation.

## 简体中文

**[下载 Windows 预览版 0.2.0](https://github.com/sauce8ox/PlayMark/releases/tag/v0.2.0)**，在 Assets 中选择 PlayMark-Setup-0.2.0.exe。

1. 打开本仓库的 **Releases**，选择最新发布版本。
2. 展开 **Assets**，下载 `PlayMark-Setup-<版本号>.exe`。
3. 运行安装程序，再打开软件。

不要下载 GitHub 自动生成的 **Source code (zip)** 或 **Source code (tar.gz)** 来安装软件。这些压缩包只包含本仓库的介绍资料。

系统要求为 **64 位 Windows 10 2004 或更新版本，或 Windows 11**。补装 WebView2 需要联网；若缺少 .NET Framework 4.8，请按安装程序提示先安装。

目前安装包尚未代码签名，Windows 或安全软件可能提示风险。请核对下载来源及随版本发布的 SHA-256 校验值，不要关闭安全防护。校验值一致只能确认文件与发布版本一致，不能替代数字签名或证明文件安全。

覆盖安装新版会保留关注与设置。自动更新约每六小时检查一次，目前使用腾讯云 COS 更新服务，不仅依赖 GitHub 下载。卸载时若希望下次安装保留数据，请在清除数据的询问中选择“否”。

