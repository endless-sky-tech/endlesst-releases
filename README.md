# Endless 版本发布

Endless Terminal **0.2.13 开发版**已发布至 [AtomGit 国内下载](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/v0.2.13) 和 [GitHub 下载](https://github.com/endless-sky-tech/endlesst-releases/releases/tag/v0.2.13)。本仓库有多个产品，请按产品选择下载链接。

在本地或远程使用 Codex 调试板卡时，可以用 `bench capture` 采集串口日志和画面，修复后用 `bench compare` 对比两次结果。请将现场 Terminal 和操作端 CLI 一起升级。详见[中文说明](https://github.com/endless-sky-tech/endless-terminal/blob/v0.2.13/README.zh-CN.md)和 [English guide](https://github.com/endless-sky-tech/endless-terminal/blob/v0.2.13/README.md)。

Windows x64 推荐 Setup 安装版。便携版需手动更新。升级前请先保存工作并退出旧程序。

Endless 项目所有组件的统一发布渠道，包括 Terminal、CLI、原生服务和 Endless IPC Yocto SDK。

## 下载

| 目标 | 下载 |
|---|---|
| Endless IPC Yocto SDK AArch64 | [5.0.20（2026-10-23）](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/yocto-sdk-5.0.20-2026-10-23) |
| Endless IPC Yocto SDK 全平台历史版 | [5.0.20（2026-10-11）](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/yocto-sdk-5.0.20-2026-10-11) |
| Windows x64 安装版（默认） | [Endless Terminal 0.2.13 Setup](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/Endless.Terminal-Setup-0.2.13-x64.exe) |
| Windows x64 便携版（可选） | [Endless Terminal 0.2.13 Portable](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/Endless.Terminal-Portable-0.2.13-x64.exe) |
| Linux 现场电脑 | [从同版源码构建 Terminal Server](https://github.com/endless-sky-tech/endless-terminal/blob/v0.2.13/docs/运维/terminal-server.md)，本版无 ARM 原生包 |
| CLI Linux x64（glibc） | [0.2.13 tar.gz](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/endlesst-cli-0.2.13-linux-x64.tar.gz) |
| CLI Windows x64 | [0.2.13 ZIP](https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/endlesst-cli-0.2.13-windows-x64.zip) |

两站 Terminal 0.2.13 的 29 个附件均已通过匿名下载及摘要校验。串口联调用了模拟设备，真实板卡和视频采集卡仍需现场验证。

## CLI 安装

无需 Node.js/npm，也可下载压缩包后直接运行。

Linux x64（glibc）：

```sh
curl -fsSL https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/install.sh | ENDLESST_RELEASE_BASE=https://atomgit.com/endless-sky-tech/endlesst-releases/releases sh
export PATH="$HOME/.local/bin:$PATH"
```

Windows x64（PowerShell）：

```powershell
$env:ENDLESST_RELEASE_BASE = 'https://atomgit.com/endless-sky-tech/endlesst-releases/releases'
irm https://atomgit.com/endless-sky-tech/endlesst-releases/releases/download/v0.2.13/install.ps1 | iex
```

0.2.3 起，CLI 的 `endlesst-cli update` 与 Windows Terminal 内置更新默认优先 AtomGit，网络故障时回退 GitHub。历史版本可重新运行本页对应平台的安装命令。运行中的 `cloud daemon` 需在升级前停止，升级后重启。

安装命令显式指定 AtomGit 下载源。CLI 使用 SHA-256 校验，Windows 安装版使用 latest.yml 中的 SHA-512 校验。

## 连接设备

在 [注册页](https://terminal.endless-sky-tech.com/account/?register=1) 创建账号，在 Terminal 登录，再执行：

```sh
endlesst-cli cloud login
endlesst-cli cloud connect
```

设备与授权管理见 [账号中心](https://terminal.endless-sky-tech.com/account/)。

## Cloud 协议 8 与版本重新起算

0.1.0 的 Cloud、CLI、Windows Terminal 和 Linux AArch64 Terminal 必须同步升级。CLI 命令使用 `cloud` 与 `--cloud`，云端 WebSocket 为 `/cloud`。退出旧程序并备份配置后，将 `svr-config.json` 的 `agent.hubUrl` 改为 `agent.cloudUrl`，`account.json` 的 `hub` 改为 `cloud`，`cli-servers.json` 的 `hubs` 改为 `clouds`、设备条目的 `hub` 改为 `cloud`。保留设备身份、注册凭据、访问秘钥、账号令牌与调试档案；旧常驻连接先用旧 CLI 停止，升级后以 `cloud daemon start` 重启。
