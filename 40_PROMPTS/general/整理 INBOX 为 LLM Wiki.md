---
type: prompt
domain: general
status: active
created: 2026-06-01
updated: 2026-06-01
tags: [LLM Wiki, 知识库, 整理流程]
---

# 整理 INBOX 为 LLM Wiki

## 适用场景

当 `01_INBOX` 积累了一批公众号、X、网页、AI 对话、会议材料时，用这个 prompt 让 Codex 统一整理。

## 输入材料

- `01_INBOX` 中未处理的采集卡
- 必要时参考 `10_RAW` 和已有 `20_WIKI`

## 输出目标

- 原文归档到 RAW
- 长期知识进入 WIKI
- 可复用方法进入 PROMPTS
- 更新 `00_INDEX.md`
- 输出整理报告

## 提示词

```text
整理个人知识库 INBOX：

请读取 /Users/zxy/Documents/个人知识库/01_INBOX 中 status: unprocessed 的采集卡。

处理规则：
1. 原始内容归档到 10_RAW，尽量保留全文、链接、作者、采集时间。
2. 判断哪些内容值得长期沉淀为 20_WIKI。
3. 一篇 WIKI 只回答一个明确问题，不要堆原文。
4. 好用的问题、整理方法、提示词，写入 40_PROMPTS。
5. 更新 00_INDEX.md 的最近整理记录和主题导航。
6. 对只值得收藏、不值得进入 WIKI 的内容，保留 RAW 并说明原因。
7. 输出本次整理报告。

请不要删除原始 INBOX 文件，除非我明确要求清理。
```

## 使用注意

- 如果 INBOX 里只有链接且无法读取正文，先保留为 RAW，不要硬编 WIKI。
- 如果多个来源表达同一观点，优先合并为一篇 WIKI。
- 如果涉及工作敏感信息，先做摘要，不要默认推送到 GitHub。
