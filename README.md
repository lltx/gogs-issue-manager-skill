# Gogs Issue Manager Skill

一个用于管理 Gogs 仓库 issue 的 Claude Code skill。

## 功能

- **列出 issues** - 查看仓库中的所有 issue，支持状态过滤（open/closed/all）
- **关闭 issue** - 将指定的 issue 标记为已关闭
- **评论 issue** - 在 issue 上添加评论

## 安装

使用 Claude Code 安装此 skill：

```bash
claude skill install gogs-issue-manager.skill
```

或者从源码安装：

```bash
cp -r gogs-issue-manager ~/.claude/skills/
```

## 配置

在使用此 skill 之前，需要设置环境变量：

```bash
export GOGS_TOKEN="your_personal_access_token"
```

**注意**：此 skill 配置为 `https://git.pig4cloud.com` Gogs 实例。

### 获取 Personal Access Token

1. 登录到 Gogs 实例
2. 进入 Settings → Applications
3. 创建新的 Personal Access Token
4. 复制 token 并设置到环境变量

## 使用示例

### 列出 issues

```
帮我查看一下 pig/pigx 仓库中所有打开的 issue
```

### 关闭 issue

```
关闭 pig/pigx 仓库的 issue #42
```

### 添加评论

```
在 pig/pigx 的 issue #15 上添加评论：已经在最新版本中修复
```

## API 端点

此 skill 使用以下 Gogs API 端点：

- `GET /api/v1/repos/{owner}/{repo}/issues` - 列出 issues
- `PATCH /api/v1/repos/{owner}/{repo}/issues/{index}` - 更新 issue（关闭）
- `POST /api/v1/repos/{owner}/{repo}/issues/{index}/comments` - 添加评论

## 许可证

MIT License

## 贡献

欢迎提交 issue 和 pull request！
