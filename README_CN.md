<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-README-111111?style=flat-square"></a>
  <a href="README_CN.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E8%AF%BB%E6%88%91-2F7D68?style=flat-square"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/brand-white.png">
    <source media="(prefers-color-scheme: light)" srcset="images/brand-black.png">
    <img alt="VibeWorking" src="images/brand-black.png" width="720">
  </picture>
</p>

<p align="center">
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-111111?style=flat-square&logo=apple&logoColor=white">
  <img alt="DMG Download" src="https://img.shields.io/badge/Download-DMG-2F7D68?style=flat-square">
  <img alt="Local First" src="https://img.shields.io/badge/Local--first-Privacy-8A6F3D?style=flat-square">
</p>

<p align="center">
  <strong>看见你的工作节奏、实时收入和 AI Token 消耗。</strong>
</p>

<p align="center">
  VibeWorking 是一个原生 macOS 工作仪表盘。它把键鼠活动、工作时间、收入估算和本地 Code App 的 AI 用量整理成清晰、安静、可持续观察的数据。
</p>

---

## 下载

在 Releases 页面下载最新的 `VibeWorking-*-macOS.dmg`，打开后将 `VibeWorking.app` 拖入 `Applications` 即可。

首次启动时，macOS 可能会提示授予「辅助功能」权限。VibeWorking 需要这项权限来统计全局点击、按键和鼠标移动距离；授权后它会自动继续监听。

## 你可以用它看什么

### 今日工作

VibeWorking 会在主界面实时显示今日已赚、本月累计、点击次数、按键次数、鼠标移动距离和本月活动热力。它适合放在后台安静运行，也可以通过菜单栏快速查看当前收入进度。

### 趋势变化

趋势页支持近 24 小时、今日、本周和本月视角。你可以看到点击、按键和鼠标移动距离如何随时间变化，找到自己一天里真正进入状态的时段。

### AI Token

AI 页面会从本机会话记录中汇总 Token 使用情况，支持按 Code App、时间范围、工作区、模型和工具调用查看。它适合用来回答这些问题：

- 今天 AI 大概参与了多少工作？
- 哪个项目消耗最多 Token？
- 不同模型和工具调用的占比如何？
- 缓存命中是否真的帮你节省了成本？

目前支持的数据来源：

| App | 本地来源 |
| --- | --- |
| Claude Code | `~/.claude/projects/` |
| Cursor | Cursor 本地统计数据，可配合全局 Hook 汇总 |
| OpenCode | OpenCode 本地数据库 |
| Codex | Codex 本地状态与会话记录 |

## 主要功能

- 实时统计点击、按键和鼠标移动距离
- 按工作时段拆分普通活动与工作活动
- 根据月薪估算今日与本月收入
- 菜单栏 live counter，后台运行也能看到进度
- 活动热力、本周趋势、本月趋势
- AI Token 总览、模型排行、工作区排行、工具调用排行
- 深色、浅色、跟随系统主题
- 中文与英文界面
- 开机自启动、关闭行为偏好设置
- 所有统计数据保存在本机

## 隐私

VibeWorking 的设计是 local-first。它不需要账号，不上传统计数据，也不接入第三方分析 SDK。

它会记录输入事件的数量、鼠标移动距离、时间聚合数据和 AI Token 汇总信息；不会把你的代码、提示词或会话内容发送到云端。AI Token 数据来自你本机已有的 Code App 会话文件或数据库。

因为键鼠统计依赖 macOS 辅助功能权限，请只从可信的发布来源安装 DMG，并在系统设置中确认授权对象是 `VibeWorking.app`。

## 适合谁

VibeWorking 适合长期使用 AI 编程工具、想了解自己工作节奏的人：开发者、独立创作者、远程工作者，以及任何想把「今天到底做了多少」从感觉变成数据的人。

它不是计时打卡工具，也不是监控软件。它更像一个放在桌边的仪表盘：少打扰，持续记录，在你需要复盘时把数据递到手边。
