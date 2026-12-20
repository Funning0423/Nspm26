# 网速显示 (NetSpeedMonitor)

一款 macOS 菜单栏网速监控应用，实时显示网络速度和应用流量统计。

## 功能特性

- ✅ 实时显示下载/上传速度
- ✅ 毛玻璃效果菜单面板
- ✅ 应用下载速度排行
- ✅ 流量使用累计统计
- ✅ 开机自启动选项
- ✅ 显示/隐藏上传下载速度
- ✅ 重置流量统计
- ✅ macOS 风格应用图标

## 本仓库中的版本

这个目录保留了 NetSpeedMonitor 的 Swift 包名。当前仓库以 Nspm26 发布应用。[观看演示](https://funnyai.ggff.net/#net) · [查看项目说明](../README.md)

[Package.swift](Package.swift) 声明的最低系统版本为 macOS 10.13，构建工具为 Swift 5.5 或更高版本。

## 安装

在 [v1.0.1 发布页](https://github.com/Funning0423/Nspm26/releases/tag/v1.0.1) 下载 `Nspm26-v1.0.1.dmg`，打开磁盘映像，将 Nspm26 拖到「应用程序」。

也可以从源码运行。

```bash
git clone https://github.com/Funning0423/Nspm26.git
cd Nspm26/NetSpeedMonitor
swift run -c release NetSpeedMonitor
```

## 使用方法

1. 点击菜单栏图标查看详细网速信息
2. 在菜单中可以：
   - 显示/隐藏上传速度
   - 显示/隐藏下载速度
   - 设置开机自启动
   - 重置流量统计
   - 退出应用

## 技术栈

- Swift 5.5
- AppKit
- SystemConfiguration 和 CoreWLAN

## 许可证

上游 NetSpeedMonitor 的代码保留 [MIT License](LICENSE)。本仓库作者的新增部分遵循[根目录的非商用许可](../LICENSE)。

## 贡献

欢迎提交 Issue 和 Pull Request！
