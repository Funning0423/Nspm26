# Nspm26 - 网速监控工具

一款 macOS 菜单栏网速监控工具，实时显示网络上传/下载速度，支持进程级流量监控。

## 功能特性

- **实时网速显示** - 在菜单栏显示上传/下载速度
- **进程级流量监控** - 显示各应用的实时下载速度
- **流量使用排行** - 统计各应用的累计流量使用
- **智能应用识别** - 自动识别 Electron 应用（如 Trae）及其 Helper 进程
- **开机自启动** - 支持设置开机自动启动

## 系统要求

- macOS 10.13 或更高版本

## 构建

```bash
cd NetSpeedMonitor
swift build -c release
```

## 打包

```bash
# 创建 app 包
mkdir -p dist/Nspm26.app/Contents/MacOS
mkdir -p dist/Nspm26.app/Contents/Resources
cp .build/release/NetSpeedMonitor dist/Nspm26.app/Contents/MacOS/
chmod +x dist/Nspm26.app/Contents/MacOS/NetSpeedMonitor
```

## 使用

点击菜单栏图标打开面板，查看：
- 当前上传/下载速度
- 应用下载速度排行
- 流量使用排行

## 许可证

MIT License

---

> **项目演进说明 / Evolution Notice**：本项目的核心 macOS 菜单栏实时网速监控能力现已重构并原生融合至新项目 [**MemoryGuard**](https://github.com/Funning0423/MemoryGuard) 中，推荐前往体验最新版本。

## ⚖️ 许可、不可商用与免责声明 · License, Non-Commercial Use & Disclaimer

- **上游开源保留 · Upstream Attribution**：本仓库基于 MIT 协议的 `NetSpeedMonitor` 进行二次开发，原始代码部分继续遵循 [`NetSpeedMonitor/LICENSE`](./NetSpeedMonitor/LICENSE)（MIT License, Copyright (c) 2024 NetSpeedMonitor）。
- **新增内容非商用许可 · Non-Commercial License for Additions**：本仓库中由作者（`Funning0423`）新增的修改、功能增强、打包脚本与文档采用根目录 [Non-Commercial License](./LICENSE)，**仅限个人学习、研究与非商业使用**，未经书面授权禁止用于任何商业用途。
- **免责声明 · Disclaimer**：本项目按 **“现状（AS IS）”** 提供，不附带任何明示或暗示担保；使用本工具监控网络或运行打包脚本所产生的一切风险由使用者自行承担。
