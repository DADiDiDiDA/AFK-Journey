# 剑与远征：启程 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/AFK-Journey?label=release)](https://github.com/DADiDiDiDA/AFK-Journey/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/AFK-Journey?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《剑与远征：启程》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 仅在 MuMu 模拟器上测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **6 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **🎮 进入游戏** | 启动游戏并进入主界面，可在选项中关闭自动启动 | 是 | 启动模式 |
| **🤝 领取并赠送友情点** | 进入好友界面领取友情点，并回赠给好友 | 是 | — |
| **⚡ 领取快速挂机奖励** | 领取挂机收益，并使用一次快速挂机次数 | 是 | — |
| **🏟️ 每日竞技场一次** | 进入竞技场完成一次挑战 | 是 | — |
| **🛒 商城购买一次** | 购买公会商店「每日刷新」中的全英雄招募与史诗招募物品 | 是 | — |
| **📧 领取邮箱奖励** | 一键领取邮箱内的全部奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 🎮 进入游戏 | 启动模式 | 🚀 启动游戏 / 📋 不需要启动游戏 | 🚀 启动游戏 |

- **🚀 启动游戏**（默认）：让模拟器启动游戏。
- **📋 不需要启动游戏**：不启动游戏，使用启动器设置里的方式启动。

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`
- **模拟器**：MuMu 模拟器，分辨率建议 **1080 × 1920**
- 建议单开一个竖屏模拟器：模拟器横竖屏切换会导致多种截图方式失败
- 不自动领取每日任务奖励：次日会发到邮箱，由「📧 领取邮箱奖励」统一处理

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/AFK-Journey/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `AFK-Journey-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
