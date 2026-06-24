---
name: github-trending-weekly
description: GitHub热点周报 - 一键创建 GitHub Trending 周报自动化定时任务的跨平台模板。支持定制周榜/黑马榜/专项板块、推送时间和报告语言。当用户说"帮我创建 GitHub 周报""我想自动推送 GitHub 热点""设置 GitHub Trending 定时任务"时触发。
---

# GitHub Trending 周报自动化技能（跨平台模板）

此技能帮助用户一键创建 GitHub Trending 周报自动化定时任务，自动抓取 GitHub 热门仓库生成结构化周报。

> 本技能改造自 WorkBuddy 生成的原始技能，已**与具体平台解耦**：核心报告 prompt（`references/automation-template.md`）与专项板块预设（`references/section-presets.md`）完全平台无关，可在 **WorkBuddy / Claude（Claude Code）/ 豆包** 等平台直接复用。
>
> 「如何把拼好的 prompt 注册成定时任务」这一步因平台而异，详见 [`docs/平台接入指南.md`](docs/平台接入指南.md)。

## 触发场景

- 用户首次说"帮我创建 GitHub Trending 周报""设置 GitHub 热点推送""自动生成 GitHub 周报"
- 用户说"修改我的 GitHub 周报配置""调整周报板块""换个推送时间"
- 用户说"GitHub 周报默认配置""全用默认就行"

## 工作流程

### 第一步：了解用户需求

与新用户对话时，依次询问以下配置项。每轮 1-2 个问题，自然推进：

1. **推送时间**：哪天几点推送？（默认：每周一和周日 20:00）
2. **周榜数量**：周榜显示几条？（默认 10 条）
3. **黑马数量**：黑马榜显示几条？（默认 5 条）
4. **专项板块**：关注什么领域？（默认：AI×游戏，可选：AI、金融、前端、游戏、美妆、或去除专项板块）
5. **报告语言**：简介用中文还是保持原文？（默认：中文）

用户说"全默认"或"默认配置"即可跳过所有问题。

### 第二步：构建 Automation Prompt

根据用户选择，从 `references/automation-template.md` 加载完整模板，将 `[CONFIG]` 区的变量替换为用户值。

专项板块的搜索关键词从 `references/section-presets.md` 中读取对应预设。

默认值参照：

| 配置项 | 默认值 |
|--------|--------|
| WEEKLY_TOP_N | 10 |
| DARK_HORSE_TOP_N | 5 |
| 推送时间 rrule | `FREQ=WEEKLY;BYDAY=MO,SU;BYHOUR=20;BYMINUTE=0` |

### 第三步：将 Prompt 注册为定时任务（平台相关）

把第二步拼好的完整 prompt 注册成一个按 RRULE 周期触发的定时任务。**具体接入方式取决于你所在的平台**，请参考 [`docs/平台接入指南.md`](docs/平台接入指南.md)：

- **WorkBuddy**：使用 `automation_update` 工具（mode="create"）创建任务。
- **Claude / Claude Code**：将本技能目录放入 skills 目录，用 `/schedule` 或定时 agent（cron）注册。
- **豆包（Doubao）**：将替换好变量的 prompt 整段粘贴进豆包的定时任务/自动化入口。

创建前请检查是否已存在同名任务。若存在则询问用户是否覆盖或修改。

### 第四步：确认交付

创建完成后告知用户：
- 自动化任务名称和 ID（或平台对应的任务标识）
- 推送时间和频率
- 报告板块配置明细
- 报告保存位置（默认 `~/.workbuddy/data/github-trending-reports/`，其他平台可自定义目录）
- "想修改配置随时跟我说就行"

## 修改已有任务

当用户要求修改已有周报时：

1. 列出 / 定位对应的定时任务（平台对应的 list 操作）
2. 查看当前 prompt
3. 修改 prompt 中 `[CONFIG]` 区对应变量
4. 若修改推送时间，同步更新 `rrule` / 调度配置
5. 保存更新

## 注意事项

- 通过平台提供的定时任务接口管理任务，不要绕过接口直接改底层存储（尤其 WorkBuddy 必须用 `automation_update`，详见平台接入指南）。
- 创建任务前扫描已有任务，避免重复。
- 推送时间使用 RFC 5545 RRULE 格式。
- 如果只改参数不改时间，不要动 rrule 字段。
- 简介需按用户选择翻译为中文（保留技术术语原名）。
- 专项板块数据需真实从 GitHub 抓取，禁止编造。
