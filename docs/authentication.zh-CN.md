# 本仓库的认证与令牌处理

本文说明本仓库中应用接口与 GitHub Actions 各自如何处理身份和凭据。根据当前代码，**FastAPI 网站没有实现用户登录认证**；GitHub Actions 的自动化则使用 GitHub 平台签发的工作流令牌。

## 1. 组件

| 组件 | 位置 | 作用 |
| --- | --- | --- |
| FastAPI 应用 | [src/app.py](../src/app.py) | 返回活动列表、处理报名请求 |
| 静态网页 | [src/static](../src/static) | 提供浏览器页面 |
| 工作流编排 | [.github/workflows](../.github/workflows) | 检查学员步骤、更新 Issue 评论、切换后续工作流 |
| 课程说明 | [.github/steps/1-step.md](../.github/steps/1-step.md) | 引导用户创建 Codespace，并在需要时登录 GitHub Copilot |

GitHub 网站登录、Codespaces 权限和 Copilot 扩展登录由 GitHub 管理；它们不是本仓库 FastAPI 应用里的认证模块。

## 2. 网站接口请求流程

[src/app.py](../src/app.py) 定义的主要路由：

1. 浏览器请求 `GET /`，服务端重定向到 `/static/index.html`。
2. 页面请求 `GET /activities`，服务端返回活动数据。
3. 报名时调用 `POST /activities/{activity_name}/signup?email=...`。FastAPI 将 `email` 作为普通请求参数传入 `signup_for_activity`。
4. 服务端只检查活动名称是否存在；存在时就把邮箱追加到参与者列表并返回成功消息。

关键逻辑可概括为：

```python
@app.post("/activities/{activity_name}/signup")
def signup_for_activity(activity_name: str, email: str):
    if activity_name not in activities:
        raise HTTPException(status_code=404, detail="Activity not found")

    activities[activity_name]["participants"].append(email)
    return {"message": f"Signed up {email} for {activity_name}"}
```

这里没有登录依赖、密码校验、邮箱验证、会话 Cookie、JWT、Bearer token 或角色权限检查。邮箱只是调用者提交的数据，不能证明调用者拥有该邮箱。因此，当前接口不能据此识别或授权真实用户。

## 3. GitHub Actions 请求流程

- [Step 0](../.github/workflows/0-start-exercise.yml) 在向 `main` 推送时启动（模板仓库本身会跳过）。它调用 `skills/exercise-toolkit` 的可复用工作流，随后发布第一步和进度评论，并启用 Step 1。
- [Step 1](../.github/workflows/1-step.yml) 在非 `main` 分支推送时运行，查找练习 Issue、检查分支名称、更新评论；通过后发布下一课并切换工作流。
- 后续步骤按各自的推送和文件路径条件检查练习内容，并继续发布进度评论。
- [Step 5](../.github/workflows/5-step.yml) 在目标为 `main` 的 Pull Request 关闭时发布最终回顾。

评论写入由 `GrantBirki/comment@v2.1.1` 执行；检查和课程查找也有工作流委托给 `skills/exercise-toolkit`。这些工作流使用 `github.actor`、`github.repository` 等事件上下文值来填充用户名和仓库名称。这些值用于标识触发者和目标仓库，不是网站登录凭据。

## 4. 工作流凭据与权限

工作流在 YAML 中声明令牌权限。例如 Step 0 设置：

```yaml
permissions:
  contents: write
  actions: write
  issues: write
```

Step 1、Step 2 等步骤设置 `contents: read`、`actions: write`、`issues: write`。权限决定令牌能执行哪些仓库操作。

在启用或停用下一步工作流时，工作流明确把 GitHub 提供的令牌交给 GitHub CLI：

```yaml
- name: Enable next step workflow
  run: gh workflow enable "Step 1"
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

评论 Action 没有在工作流配置中显式传入 `token` 参数。该 Action 文档给出的默认值是 `${{ github.token }}`，所以评论操作依赖当前运行任务的令牌和权限。

GitHub 会为每个 Actions 任务自动创建唯一的 `GITHUB_TOKEN`。它只授权访问包含该工作流的仓库，并在任务结束或达到有效最长时限后过期。令牌值不应写进代码、日志或聊天记录。

本仓库上述工作流没有配置个人访问令牌（PAT）、应用密码或网站用户密钥。外部可复用工作流和第三方 Action 的内部实现不完全在本仓库中；其实际能力受当前工作流授予的权限约束。

## 5. 实际含义

- 打开本地或部署后的网站，不需要通过本仓库的登录页面认证，因为目前没有这样的认证流程。
- 使用 GitHub、创建 Codespace 或使用 Copilot 时，按 GitHub 自身的账号和产品授权流程登录。
- 如果将活动报名应用部署给真实用户使用，应另行设计身份认证、邮箱验证、访问控制和数据持久化；当前报名接口不能防止他人冒用邮箱。

## 参考

- [应用 API 源码](../src/app.py)
- [仓库 README](../README.md)
- [Step 1 工作流](../.github/workflows/1-step.yml)
- [Step 2 工作流](../.github/workflows/2-step.yml)
- [Step 5 工作流](../.github/workflows/5-step.yml)
- [GitHub 文档：GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)
- [GitHub 文档：在工作流中使用 GITHUB_TOKEN](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token)
- [评论 Action 文档](https://github.com/GrantBirki/comment)
