# GitHub Trending 周报自动化模板

一套可复用的**跨平台模板**，帮你一键创建「GitHub Trending 周报」自动化定时任务：到点自动抓取 GitHub 热门仓库，生成结构化中文周报（周榜 + 周黑马 + 你关心的专项领域）。

支持在 **WorkBuddy / Claude（Claude Code）/ 豆包（Doubao）** 上接入。

## 它能做什么

- 📊 **周榜**：本周 Trending Top N（前半按本周新增星数、后半按总星数排序）
- 🐎 **周黑马**：近 7 天新建、增长最快的仓库（硬性校验 `created_at ≤ 7 天`）
- 🎯 **专项板块**：自定义关注领域（AI / 金融 / 前端 / 游戏 / 美妆 / AI×游戏…）
- ⏰ **可配推送时间**：RFC 5545 RRULE，默认每周一、周日 20:00
- 🌐 **可配语言**：项目简介默认翻译为中文（保留技术术语原名）
- ♻️ **幂等安全**：同一天多次运行不重复累加、不覆盖旧报告

## 核心价值

真正干活的是 [`references/automation-template.md`](references/automation-template.md) 里的那段 prompt——它平台无关，内含缓存结构、幂等规则、双向交叉标注、在榜次数统计、完整报告格式和 15 条硬性要求。**任何能"按周期执行一段 prompt"的工具都能直接复用。**

## 文件结构

```
.
├── README.md                  # 本文件
├── SKILL.md                   # 编排说明（询问配置 → 拼装 prompt → 注册定时任务）
├── references/
│   ├── automation-template.md # ⭐ 核心报告 prompt（平台无关，可直接复用）
│   └── section-presets.md     # 专项板块关键词预设
└── docs/
    └── 平台接入指南.md         # WorkBuddy / Claude Code / 豆包 三种接法
```

## 快速上手

1. 阅读 [`SKILL.md`](SKILL.md) 了解整体流程。
2. 打开 [`references/automation-template.md`](references/automation-template.md)，把 `[CONFIG]` 区变量替换为你的选择；专项领域关键词从 [`references/section-presets.md`](references/section-presets.md) 复制。
3. 按你所在平台，照 [`docs/平台接入指南.md`](docs/平台接入指南.md) 把这段 prompt 注册成定时任务。

## 许可

[MIT](LICENSE)

---

*本模板由 [WorkBuddy](https://github.com/) 生成的技能改造而来，已解耦平台相关步骤，便于在多平台复用。*
