# 工作流：整理 INBOX 为 WIKI

## 你对 Codex 说

```text
整理个人知识库 INBOX：
1. 原始内容归档到 RAW
2. 可长期复用的知识沉淀到 WIKI
3. 好用的提示词和处理方式放到 PROMPTS
4. 更新 00_INDEX
5. 告诉我哪些内容只保留 raw，不进入 wiki
```

## Codex 要做

1. 阅读 `01_INBOX` 中 `status: unprocessed` 的采集卡。
2. 先按领域归档：学习进 `10_RAW/learning`，工作进 `10_RAW/work`。
3. 再按来源类型或主题放入二级目录。
4. 判断是否值得进入 `20_WIKI/learning` 或 `20_WIKI/work`。
5. 一篇 WIKI 只回答一个问题。
6. 从多条 RAW 合并共同观点时，保留来源列表。
7. 可复用的处理方法写入 `40_PROMPTS/learning`、`40_PROMPTS/work` 或 `40_PROMPTS/general`。
8. 更新原 INBOX 文件的 `status` 和 `processed_to`。
9. 更新 `00_INDEX.md` 的最近整理记录和主题导航。
10. 输出整理报告。

## 分流原则

- 原文涉及工作敏感信息时，默认留在 `PRIVATE/work` 或 `10_RAW/work`，不要直接同步 GitHub。
- 工作中提炼出的通用方法，可以另写脱敏版到 `20_WIKI/learning/methods`。
- 学习材料被用于具体工作项目时，原文留 `10_RAW/learning`，项目引用放 `30_PROJECTS/work`。

## 不进入 WIKI 的情况

- 只是临时收藏。
- 只有链接且没有可判断内容。
- 内容重复，已有 WIKI 可覆盖。
- 事实很碎，尚未形成稳定判断。

## INBOX 状态回写

整理后不要删除 INBOX 文件，除非用户明确要求清理。按实际产出回写：

```yaml
status: done
processed_to: [raw, wiki, prompt]
```

如果只归档、不生成 WIKI：

```yaml
status: raw_only
processed_to: [raw]
```

## 整理报告格式

```markdown
# 本次整理报告

## 新增 RAW

## 新增 WIKI

## 新增 PROMPTS

## 仅保留 RAW

## 需要你补充的信息
```
