# YonyouBroker 更新分发仓库

> 本仓库**只用于发布 YonyouBroker 安装包的在线更新**，**不包含任何源码**。
> 源码保留在本地私有环境。

## 这是什么

YonyouBroker 是一个桌面端 AI 中转/代理工具，有 Windows 版（系统托盘常驻）和 macOS 版（菜单栏常驻，Apple 芯片）。本仓库作为它的**更新通道**：

- 每个版本把安装包以 GitHub **Release** 资产（asset）的形式发布
- 应用内「检查更新」功能读取本仓库的最新 Release，自动识别新版本并下载安装
- 安装器支持**覆盖安装 / 版本升级**，可保留已有配置

## 如何安装

### Windows

1. 打开本仓库 [Releases](releases) 页面
2. 下载最新版的 `YonyouBroker-Setup-<版本>.exe`
3. 双击运行安装器，按提示完成（默认装到 `%LOCALAPPDATA%\Programs\YonyouBroker`，无需管理员权限）
4. 从开始菜单/桌面快捷方式启动 YonyouBroker

### macOS（Apple 芯片）

需要 M 系列芯片、macOS 13 或更新；Intel 的 Mac 用不了。

1. 打开 [mac 版下载列表](https://github.com/Servopn/Relay-broker/releases?q=mac-v&expanded=true)，下载最新的 `YonyouBroker-<版本>-mac-arm64.dmg`
2. 双击打开，把 YonyouBroker 拖进“应用程序”文件夹
3. 双击运行。第一次会被系统拦下（安装包没有经过苹果公证）：到“系统设置 → 隐私与安全性”，点“仍要打开”
4. 点“登录用友账号”，在浏览器里授权后就能用

更详细的步骤在安装包里的《安装说明.txt》。

## 如何更新

### Windows

- **在线**：在 YonyouBroker 托盘菜单点击「检查更新」→ 发现新版本 → 自动下载并运行安装器升级
- **手动**：到 Releases 下载最新安装包，直接覆盖安装即可

### macOS

- 启动时自动检查，有新版会发系统通知；也可以在主界面“关于 → 软件更新”里手动检查
- 点“下载安装包”，下载后打开，拖进“应用程序”选“替换”，设置和登录都会保留

## Release 规范

| 项 | 约定 |
|----|------|
| Tag | `v<版本号>`，例如 `v1.4.0.64`（须与安装包版本号一致，更新靠它比对）|
| 资产 | `YonyouBroker-Setup-<版本>.exe` |
| 说明 | 标题就用 `YonyouBroker v<版本>`，正文写更新日志 |

macOS 版单独一条版本线，和 Windows 的更新检查互不影响：

| 项 | 约定 |
|----|------|
| Tag | `mac-v<版本号>`，例如 `mac-v2.2.3` |
| 资产 | `YonyouBroker-<版本>-mac-arm64.dmg` |
| 说明 | 标题用 `YonyouBroker mac 版 <版本>`，正文写更新日志；发布时 Release label 选 None，不要选 Latest |

> 版本号格式 `主.次.修订.构建`（如 `1.4.0.64`），由构建脚本自动根据 git 提交数生成。

## 说明

- 本仓库**无源码**，仅存安装包二进制，供更新分发
- 如需反馈问题，请联系维护者
