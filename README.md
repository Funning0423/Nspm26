# Nspm26 - 网速监控工具

一款 macOS 菜单栏网速监控工具，实时显示网络上传/下载速度，支持进程级流量监控。

## 功能特性

- **实时网速显示** - 在菜单栏显示上传/下载速度
- **进程级流量监控** - 显示各应用的实时下载速度
- **流量使用排行** - 统计各应用的累计流量使用
- **智能应用识别** - 自动识别 Electron 应用（如 Trae）及其 Helper 进程
- **开机自启动** - 支持设置开机自动启动

## 下载与安装

在 [v1.0.1 发布页](https://github.com/Funning0423/Nspm26/releases/tag/v1.0.1) 下载 `Nspm26-v1.0.1.dmg`。打开磁盘映像，把 Nspm26 拖到「应用程序」后启动。此版本修复了切换 VPN 时总网速统计偏低或突变的问题。

## 从源码运行

[Swift Package](NetSpeedMonitor/Package.swift) 声明的最低系统版本为 macOS 10.13，构建需要 Swift 5.5 或更高版本的工具链。

```bash
git clone https://github.com/Funning0423/Nspm26.git
cd Nspm26/NetSpeedMonitor
swift run -c release NetSpeedMonitor
```

## 使用

点击菜单栏图标打开面板，查看：
- 当前上传/下载速度
- 应用下载速度排行
- 流量使用排行

[观看演示](https://funnyai.ggff.net/#net) · 如果它帮你找到了占用带宽的应用，欢迎给这个仓库点 Star。

[MemoryGuard](https://github.com/Funning0423/MemoryGuard) 也集成了 Nspm26 的网速监控功能，可以同时查看内存压力和网络流量。

## ⚖️ 许可、不可商用与免责声明 · License, Non-Commercial Use & Disclaimer

- **上游开源保留 · Upstream Attribution**：本仓库基于 MIT 协议的 `NetSpeedMonitor` 进行二次开发，原始代码部分继续遵循 [`NetSpeedMonitor/LICENSE`](./NetSpeedMonitor/LICENSE)（MIT License, Copyright (c) 2024 NetSpeedMonitor）。
- **新增内容非商用许可 · Non-Commercial License for Additions**：本仓库中由作者（`Funning0423`）新增的修改、功能增强、打包脚本与文档采用根目录 [Non-Commercial License](./LICENSE)，**仅限个人学习、研究与非商业使用**，未经书面授权禁止用于任何商业用途。
- **免责声明 · Disclaimer**：本项目按 **“现状（AS IS）”** 提供，不附带任何明示或暗示担保；使用本工具监控网络或运行打包脚本所产生的一切风险由使用者自行承担。
