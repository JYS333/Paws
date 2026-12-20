# Paws

一款免费、无广告的桌面陪伴应用：你敲键盘、移动鼠标时，TA 会伸出爪子跟着你互动。

本仓库只用于发布官方安装包和历史版本，不公开应用源代码。

## 下载

请根据自己的电脑选择对应文件：

| 设备 | 当前版本 | 下载 |
| --- | --- | --- |
| Apple 芯片 Mac（M 系列） | v0.5.0 | [下载 DMG](https://github.com/JYS333/Paws/releases/download/v0.5.0/Paws_0.5.0_macos_apple-silicon.dmg) |
| Intel 芯片 Mac | 后续支持 | 暂未开放 |
| Windows x64 绿色版 | 后续支持 | 暂未开放 |

文件名带有 update.tar.gz 的归档和 latest.json 由 Paws 的应用内更新器自动使用，**不需要手动下载**。普通用户只需下载表中的 DMG。

[查看全部版本与更新说明](https://github.com/JYS333/Paws/releases)

## 安装

1. 下载对应芯片的 DMG。
2. 打开 DMG，把 **Paws** 拖入“应用程序”。
3. 从“应用程序”启动 Paws。首次使用时，请按应用内提示在“系统设置 → 隐私与安全性 → 输入监控”中开启 Paws。

Intel Mac 暂时不能通过 Rosetta 运行当前版本；请等待后续提供的原生 Intel 安装包。Windows 版本开放后也会在本页列出。

## 检查更新

Paws 0.5.0 及以上版本内置更新功能。打开“设置 → 关于 → 应用更新”，点击“检查更新”。

- 只有主动点击时才会连接更新服务，不会在后台自动检查。
- 发现新版本后先显示版本和更新说明，确认后才下载。
- 下载完成后会校验更新签名；安装完成后可以自行选择何时重启。
- 更新包使用独立签名验证，正式版本同时经过 Apple Developer ID 签名与公证。

如果暂时无法检查更新，请先确认网络能够访问 GitHub，再稍后重试。当前版本不会因此失效。

## 版本规则

- **Apple 芯片 Mac**：安装包使用 macos_apple-silicon，更新归档使用同名前缀并注明 update。
- **Intel Mac**：后续使用独立的 macos_intel 安装包。
- **Windows**：后续提供 windows_x64_portable.zip 绿色版。
- 每个正式版本的安装包和历史记录都保留在 Releases。

本仓库不会上传 Paws 的 TypeScript、Rust 或其他应用源码。
