# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [最新发布](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [源代码](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

用于诊断网站存储写入请求的浏览器扩展。在 Chrome 上，还可以调节部分受支持输入框的草稿保存间隔。Firefox 支持诊断功能。统计数据可能与实际 SSD 写入量不同。

## 安装

请关闭 Firefox 以及本安装程序打开的 Chrome for Testing，然后以普通用户身份运行。无需登录 GitHub 或安装开发工具。下载浏览器需要网络连接和足够的磁盘空间。

**Windows** · 运行 [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe)，或在 PowerShell 中执行以下命令。该安装程序 EXE 未进行 Windows 代码签名。

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · 适用于带有 systemd 用户会话的 x86-64 桌面环境。依赖基础桌面库以及 `tar`、`xz`。在 Ubuntu 上，可通过 APT 将缺失的 NSS、NSPR、ALSA 库下载到用户目录。

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **默认模式**：在 Google Chrome for Testing 专用配置文件中启用开发者模式并加载扩展。不会导入普通 Chrome 的登录信息和设置。安装后请使用 Windows 桌面或 Linux 应用菜单中的 **Save My SSD** 快捷方式启动。
- **普通 Chrome（`-regular`）**：如需安装到已安装的普通 Google Chrome 的 `Default` 配置文件，请在首次运行时加上 `-regular`。首次设置需手动启用开发者模式，并通过 **加载已解压的扩展程序** 选择显示的路径。
- **Firefox**：安装经过 Mozilla 签名的 XPI。若能唯一识别已安装 Firefox 的默认配置文件则直接使用；否则会创建专用配置文件，必要时会从 Mozilla 下载 Firefox。Windows 安装过程中可能需要管理员批准。
- **其他参数**：`-isolated` 会让 Firefox 也使用独立配置文件，`-no-open` 在安装后不自动打开窗口。请在扩展弹窗中手动允许站点访问和自动调节。

## 自动更新

Windows 任务计划程序或 Linux systemd 用户定时器会每 30 分钟检查一次公开版本。Chrome for Testing 和 Firefox 在窗口关闭时更新扩展；普通 Chrome 在运行时应用更新。若存在旧版安装程序创建的任务，请将其停止以避免重复检查。

| 平台 | 可执行文件路径 |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

可在同一目录下的 `updates.log` 中查看更新结果。使用 `-update` 立即检查更新，使用 `-stop` 移除更新任务和快捷方式（不会删除浏览器和配置文件）。隔离安装请同时加上 `-isolated`。

## 隐私与仓库范围

安装程序和扩展从 GitHub 下载，所需浏览器从 Google 和 Mozilla 下载。设置与观测统计信息仅保存在本机。本仓库仅用于分发二进制文件，不包含原始开发源码和签名密钥。
