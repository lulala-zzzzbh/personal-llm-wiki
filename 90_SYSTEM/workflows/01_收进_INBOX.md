# 工作流：收进 INBOX

## 你对 Codex 说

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

## Codex 要做

1. 先判断领域：`learning`、`work` 或 `uncertain`。
2. 在对应目录新建采集卡：`01_INBOX/learning` 或 `01_INBOX/work`。
3. 文件名使用 `YYYY-MM-DD_来源_标题.md`。
4. 如果只有链接，标记 `content_status: link_only`。
5. 如果有正文或摘录，标记 `content_status: excerpted`。
6. 如果有全文，标记 `content_status: full_text`。
7. 新采集卡默认 `status: unprocessed`，`processed_to: []`。
8. 不急着生成 WIKI，除非你明确要求。

## 状态字段

`status` 只表示当前处理状态：

- `unprocessed`：刚收进来，还没整理。
- `done`：本轮整理完成。
- `raw_only`：只归档到 RAW，不进入 WIKI。
- `discarded`：只保留记录，不进入知识层。

`processed_to` 表示已经产出了什么：

- `[raw]`：已归档到 RAW。
- `[raw, wiki]`：已归档并生成 WIKI。
- `[raw, wiki, prompt]`：已归档、生成 WIKI，并提炼 Prompt。

## 工作 / 学习判断

- `work`：天虹、灵智、客户、会议、内部项目、业务数据、汇报材料、工作复盘。
- `learning`：公众号、X、网页文章、课程、书、工具方法、通用概念。
- `uncertain`：来源像学习，但内容直接用于工作决策；或来源是工作，但可沉淀为通用方法。

## 入库判断

- 先收，不急着分类。
- 必须写“我为什么存它”。
- 来源不清楚的内容可以收，但要标记来源不完整。
