# GitHub 私有库同步说明

## 当前策略

当前知识库已经连接到 GitHub 私有仓库，并使用本地 Git 同步。

远程仓库：

```text
git@github-personal-llm-wiki:lulala-zzzzbh/personal-llm-wiki.git
```

当前分支：

```text
main
```

同步状态可以这样检查：

```bash
git status --short --branch
git remote -v
```

## 后续同步

每次整理知识库后：

```bash
git add .
git commit -m "整理 YYYY-MM-DD 知识库内容"
git push
```

## 当前提交习惯

提交说明要能看懂本次知识变化，例如：

```text
收录X内容：Codex Sites发布和示例
整理知识库状态规则和主题索引
同步策略雷达到知识库
```

## 隐私规则

- GitHub 仓库必须保持 private。
- 不提交账号密码、验证码、身份证、合同敏感原文。
- `PRIVATE/` 是本地私有资料区，已被 `.gitignore` 忽略，默认不进入 GitHub。
- 工作资料可以沉淀脱敏结论、摘要和方法；敏感原件只放本地 `PRIVATE/`。
- 如果不确定某份材料能否上云，先放 `PRIVATE/`，不要 push。

## 常见问题

### GitHub 上看不到 PRIVATE

这是正常情况。`PRIVATE/` 是本地私有沉淀区，不同步。

### 提示没有可提交内容

说明本地没有新变化，先检查：

```bash
git status --short
```

### 推送失败

常见原因：

- 网络或代理问题。
- SSH 配置失效。
- GitHub 仓库权限变化。
- 远端有更新，需要先拉取。

失败时把报错发给 Codex，不要反复乱改命令。

## 历史初始化说明

本库最早通过 GitHub 网页创建 private repository，再用本地 Git 连接。旧的首次初始化命令只作为历史参考，不再是日常操作。
