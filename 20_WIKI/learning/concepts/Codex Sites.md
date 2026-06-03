---
type: wiki
domain: learning
status: draft
source: 10_RAW/learning/x/2026-06-03_X_Codex_Sites发布和示例.md
created: 2026-06-03
updated: 2026-06-03
tags: [Codex, Codex-Sites, OpenAI, AI工作流, 可分享应用]
---

# Codex Sites

## 一句话结论

Codex Sites 是 Codex 从“生成代码 / 文档”走向“生成可分享交互式工作台”的能力：把计划、分析、材料、仪表盘或项目文档变成 workspace 内可访问的网页应用。

## 背景

OpenAI 在 2026-06-02 发布 Codex for every role, tool, and workflow，提出新的 role-specific plugins、Sites 和 annotations。Min Choi 在 X 上用一个短视频展示了 Codex Sites 的使用方式和几个示例。

## 核心观点

### 1. 输出形态变了

以前 Codex 的典型输出是代码、PR、文档、表格、PPT 或脚本。Sites 让输出变成一个可以打开、分享、协作的交互式页面。

这意味着“知识库 -> 输出物”的终点不一定是 Markdown，也可以是：

- 项目看板
- 决策页
- 数据仪表盘
- 发布中心
- 客户 review 工作区
- 轻量工具
- 学习地图

### 2. 最适合承接“已有材料很多，但需要共同看懂”的场景

官方和视频中的典型场景包括：

- landing page
- new-hire portal
- revenue dashboard
- launch readiness tracker
- product launch hub
- scenario planner
- event operations dashboard

这些场景有一个共同点：不是从零聊天，而是把已经存在的计划、材料、数据、节点、负责人和问题，整理成一个团队能共同访问和推进的界面。

### 3. 对个人知识库的启发

个人 LLM Wiki 可以继续保持 Markdown-first，但后续输出可以分两层：

- `20_WIKI`：沉淀稳定知识和判断。
- `50_OUTPUTS`：把某个主题做成可展示、可交互、可分享的页面或工作台。

例如：

- 天虹实体零售 AI 策略雷达：每周沉淀到 WIKI，关键趋势做成内部雷达看板。
- 会议纪要：从文字纪要升级成“议题、决策、负责人、风险、下次动作”的项目页。
- 学习笔记：从文章摘要升级成概念地图、案例库和自测页。
- 产品想法：从需求池升级成 landing page、竞品拆解页和发布准备度 tracker。

## 可复用表达

- “不要只把资料整理成文档，关键主题可以继续生成一个交互式工作台。”
- “Codex Sites 的价值不在做漂亮网页，而在把复杂材料变成多人能共同理解和推进的界面。”
- “Markdown 是知识沉淀层，Sites 可以是输出和协作层。”

## 适用边界

- 当前是 Business / Enterprise 预览能力，不应默认个人账号已经可用。
- 官方说明偏 workspace-internal，不等同于公开互联网产品发布。
- 涉及公司资料、客户资料、策略材料时，先按敏感级别判断；不应把敏感工作内容直接做成外部可访问页面。
- Sites 适合承载阶段性工作台，但稳定知识仍应回写到 Markdown WIKI，避免只存在临时页面里。

## 相关条目

- [[20_WIKI/learning/methods/Codex日常高频场景清单|Codex 日常高频场景清单]]
- [[01_INBOX/learning/2026-06-03_X_Codex_Sites发布和示例|X：Codex Sites 发布和示例]]

## 来源

- X 原帖：https://x.com/minchoi/status/2061994028166775247
- OpenAI 官方发布页：https://openai.com/index/codex-for-every-role-tool-workflow/
- OpenAI Help Center：https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan
