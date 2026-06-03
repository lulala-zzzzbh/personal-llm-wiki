# 01_INBOX 临时收集区

这里放所有“刚看到、还没整理”的内容。

第一层先按领域分：

- `learning`：通用学习、公众号、X、网页、书、课程、工具方法。
- `work`：工作项目、客户沟通、会议、内部材料、业务方案。
- `uncertain`：暂时判断不清，整理时再分流。

你不需要在这里写得很完美，只要保留：

- 领域：学习 / 工作 / 不确定
- 来源
- 链接
- 标题
- 为什么值得存
- 正文、摘录、截图说明或关键观点

推荐文件名：

```text
learning/YYYY-MM-DD_来源_标题.md
work/YYYY-MM-DD_来源_标题.md
```

例子：

```text
2026-06-01_X_LLMWiki_vs_RAG.md
2026-06-01_公众号_个人知识库方法.md
2026-06-01_网页_AI知识管理案例.md
```

## 分流规则

- 天虹、灵智、客户、会议、项目、数据、汇报材料：放 `work`。
- 公众号、X、网页、课程、书、工具方法：放 `learning`。
- 工作中提炼出的通用方法：原文留 `work`，脱敏方法可另存 `learning`。
- 判断不稳：先放 `uncertain`，不要硬分。

处理状态：

- `status: unprocessed`：还没整理
- `status: done`：本轮整理完成
- `status: raw_only`：只归档到 RAW，不进入 WIKI
- `status: discarded`：只保留记录，不进入知识层

处理结果用 `processed_to` 记录：

```yaml
processed_to: [raw, wiki, prompt]
```

常见组合：

- `[raw]`：只做原始归档
- `[raw, wiki]`：已归档并生成知识条目
- `[raw, wiki, prompt]`：已归档、生成知识条目，并提炼可复用 Prompt
