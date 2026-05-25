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
  <strong>See your work rhythm, live earnings, and AI token usage.</strong>
</p>

<p align="center">
  VibeWorking is a native macOS work dashboard. It turns your keyboard and mouse activity, working hours, earnings estimate, and local Code App AI usage into quiet, readable, long-running insight.
</p>

---

## Download

Download the latest `VibeWorking-*-macOS.dmg` from Releases, open it, and drag `VibeWorking.app` into `Applications`.

On first launch, macOS may ask you to grant Accessibility permission. VibeWorking needs this permission to count global clicks, keystrokes, and mouse movement distance. After permission is granted, tracking resumes automatically.

## What You Can See

### Today's Work

VibeWorking shows today's earnings, monthly total, clicks, keystrokes, mouse movement distance, and monthly activity heatmap in real time. It is designed to run quietly in the background, with a menu bar live counter for quick checks.

### Trends

The Trends view supports Last 24 Hours, Today, This Week, and This Month. You can see how clicks, keystrokes, and mouse movement change over time, and spot the hours when you are truly in flow.

### AI Token

The AI view summarizes token usage from local session records, with filters by Code App, time range, workspace, model, and tool call. It helps answer questions like:

- How much did AI participate in today's work?
- Which project consumed the most tokens?
- How are different models and tool calls distributed?
- Is cache usage actually helping reduce cost?

Currently supported local sources:

| App | Local source |
| --- | --- |
| Claude Code | `~/.claude/projects/` |
| Cursor | Cursor local stats, optionally with a global hook for chat stats |
| OpenCode | OpenCode local database |
| Codex | Codex local state and session records |

## Features

- Real-time click, keystroke, and mouse movement tracking
- Work-hour aware split between general activity and work activity
- Today and monthly earnings estimate based on monthly salary
- Menu bar live counter for background progress checks
- Activity heatmap, weekly trends, and monthly trends
- AI token overview, model ranking, workspace ranking, and tool call ranking
- Dark, light, and system theme modes
- Chinese and English interface
- Start at login and close behavior preferences
- All statistics are stored locally on your Mac

## Privacy

VibeWorking is designed to be local-first. It does not require an account, upload your statistics, or include third-party analytics SDKs.

It records event counts, mouse movement distance, time-bucketed aggregates, and AI token summaries. It does not send your code, prompts, or conversation content to the cloud. AI token data is parsed from existing local Code App session files or databases.

Because keyboard and mouse tracking depends on macOS Accessibility permission, only install DMGs from trusted release sources, and make sure the authorized app in System Settings is `VibeWorking.app`.

## Who It Is For

VibeWorking is for people who use AI coding tools heavily and want to understand their working rhythm: developers, independent builders, remote workers, and anyone who wants to turn "how much did I actually do today?" from a feeling into visible data.

It is not a time clock or surveillance tool. It is closer to a desk-side dashboard: quiet, persistent, and ready when you want to review your day.
