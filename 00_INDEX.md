# 个人 LLM Wiki 知识库

## 这套库用来做什么

把公众号、X、网页、AI 对话、会议材料、读书学习内容，沉淀成可追溯、可复用、可让 AI 继续加工的本地 Markdown 知识库。

核心原则：

- `10_RAW` 保存原始事实和来源。
- `20_WIKI` 保存整理后的知识和判断。
- `40_PROMPTS` 保存可复用的提示词和处理流程。
- 学习和工作分开存储：先判断 `learning` / `work`，再判断来源类型。
- Git 记录每次知识变化。
- Obsidian 负责阅读、搜索、双链和图谱。

## 日常入口

### 1. 收进 INBOX

把内容发给 Codex 时，用这段话：

```text
收进个人知识库 INBOX：

领域：学习 / 工作 / 不确定
来源：公众号 / X / 网页 / AI对话 / 会议 / 其他
链接：
标题：
作者/账号：
我为什么存它：
关键词：
正文/摘录/截图：
```

Codex 会生成采集卡，放入：

```text
01_INBOX/learning/YYYY-MM-DD_来源_标题.md
01_INBOX/work/YYYY-MM-DD_来源_标题.md
```

如果你没写领域，Codex 先判断；判断不稳时放入 `01_INBOX/uncertain`。

### 2. 整理 INBOX

需要整理时，对 Codex 说：

```text
整理个人知识库 INBOX：
1. 原始内容归档到 RAW
2. 可长期复用的知识沉淀到 WIKI
3. 好用的提示词和处理方式放到 PROMPTS
4. 更新 00_INDEX
5. 告诉我哪些内容只保留 raw，不进入 wiki
```

### 3. 基于 WIKI 回答

需要调用知识库时，对 Codex 说：

```text
基于我的个人知识库回答：
问题：……
优先查 20_WIKI，其次查 10_RAW。
```

## 目录导航

- [[01_INBOX/README|01_INBOX 临时收集区]]
- [[10_RAW/README|10_RAW 原始资料层]]
- [[20_WIKI/README|20_WIKI 知识层]]
- [[30_PROJECTS/README|30_PROJECTS 项目层]]
- [[40_PROMPTS/README|40_PROMPTS Prompt 缓存]]
- [[50_OUTPUTS/README|50_OUTPUTS 输出归档]]
- [[90_SYSTEM/README|90_SYSTEM 系统规则]]

## 当前示例

- [[20_WIKI/learning/concepts/LLM Wiki 不是 RAG|LLM Wiki 不是 RAG]]
- [[20_WIKI/learning/concepts/AI Agent工具地图|AI Agent 工具地图]]
- [[20_WIKI/learning/concepts/Codex Sites|Codex Sites]]
- [[20_WIKI/learning/methods/Codex使用方法总览|Codex 使用方法总览]]
- [[20_WIKI/learning/methods/Codex日常高频场景清单|Codex 日常高频场景清单]]
- [[20_WIKI/learning/methods/把一本书转成AI Skill的方法|把一本书转成 AI Skill 的方法]]
- [[20_WIKI/work/concepts/天虹AI零售判断总览|天虹 AI 零售判断总览]]
- [[40_PROMPTS/learning/把书转成AI Skill|把书转成 AI Skill]]
- [[40_PROMPTS/general/整理 INBOX 为 LLM Wiki|整理 INBOX 为 LLM Wiki]]
- [[50_OUTPUTS/learning/2026-06-03_个人知识库自检报告|2026-06-03 个人知识库自检报告]]

## 工作 / 学习分流

| 类型 | INBOX | RAW | WIKI | PROJECTS | PROMPTS |
| --- | --- | --- | --- | --- | --- |
| 学习 | `01_INBOX/learning` | `10_RAW/learning` | `20_WIKI/learning` | `30_PROJECTS/learning` | `40_PROMPTS/learning` |
| 工作 | `01_INBOX/work` | `10_RAW/work` | `20_WIKI/work` | `30_PROJECTS/work` | `40_PROMPTS/work` |
| 不确定 | `01_INBOX/uncertain` | 整理时再分 | 整理时再分 | 整理时再分 | 整理时再分 |

判断规则：

- 和天虹、灵智、客户、会议、项目、汇报、数据、业务方案有关，默认是工作。
- 和通用方法、公众号学习、X 观点、书、课程、工具认知有关，默认是学习。
- 同时有工作和学习价值时，原文进入工作区；脱敏后的方法论可再沉淀到学习区。

## 最近整理记录

| 日期 | 动作 | 说明 |
| --- | --- | --- |
| 2026-06-03 | 知识库自检修复 | 更新 README、GitHub 说明、INBOX 状态规则，补齐 AI Skill 条目和主题索引 |
| 2026-06-03 | 收录 X 内容 | 沉淀“Codex Sites 发布和示例”到学习区 |
| 2026-06-03 | 收录 X 内容 | 沉淀“Codex 最常用 10 个日常场景”到学习区 |
| 2026-06-01 | 分流升级 | 增加工作 / 学习分区规则 |
| 2026-06-01 | 初始化 | 建立个人 LLM Wiki 第一版骨架 |

## 每周固定检查

每周对 Codex 说：

```text
执行个人知识库每周自检：
1. 检查 01_INBOX 未处理内容
2. 检查 RAW 是否缺来源
3. 检查 WIKI 是否缺一句话结论
4. 检查重复主题和孤立条目
5. 给我一份下周整理建议
```
