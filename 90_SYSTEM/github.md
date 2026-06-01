# GitHub 私有库同步说明

## 当前策略

第一版使用 GitHub 网页创建 private repository，再用本地 Git 命令连接。

本机已具备 Git。当前没有安装 GitHub CLI，所以不使用 `gh` 命令。

## 第一次同步

### 1. 在 GitHub 网页创建私有库

建议仓库名：

```text
personal-llm-wiki
```

创建时选择：

- Visibility：Private
- 不要勾选自动创建 README
- 不要勾选 .gitignore
- 不要勾选 license

创建后复制仓库地址，例如：

```text
https://github.com/你的用户名/personal-llm-wiki.git
```

### 2. 在本地连接远程仓库

在 `/Users/zxy/Documents/个人知识库` 运行：

```bash
git remote add origin https://github.com/你的用户名/personal-llm-wiki.git
git push -u origin main
```

如果 GitHub 要求登录，按浏览器或终端提示完成授权。

## 后续同步

每次整理知识库后运行：

```bash
git add .
git commit -m "整理 YYYY-MM-DD 知识库内容"
git push
```

## 隐私规则

- GitHub 仓库必须是 private。
- 不提交账号密码、验证码、身份证、合同敏感原文。
- 工作资料可以沉淀结论、摘要和方法，敏感原件建议只放本地 `PRIVATE/`。
- 如果不确定某份材料能否上云，先不要 push。

## 常见问题

### 提示 remote origin already exists

说明已经连接过远程仓库。先查看：

```bash
git remote -v
```

### 推送失败

常见原因：

- GitHub 仓库地址填错。
- 仓库不是空仓库。
- GitHub 需要重新登录。
- 网络或代理问题。

失败时把报错发给 Codex，不要反复乱改命令。
