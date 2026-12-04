# 本仓库的认证与令牌处理

本文根据仓库当前源码、工作流配置和课程说明，梳理网站 API 与 GitHub Actions 的身份处理方式。

## 先看结论

- **FastAPI 网站没有用户登录认证。** 活动查询和报名接口都不验证用户身份。
- **GitHub Actions 使用 GitHub 自动提供的 `GITHUB_TOKEN`。** 工作流通过权限声明限制它能执行的仓库操作。
- **GitHub、Codespaces 和 Copilot 的登录由 GitHub 管理。** 这不是本仓库中的 FastAPI 认证模块。

## 组件

| 组件 | 位置 | 作用 |
| --- | --- | --- |
| FastAPI 应用 | [src/app.py](../src/app.py) | 重定向到网页、返回活动数据、处理报名 |
| 静态网页 | [src/static](../src/static) | 提供浏览器页面 |
| GitHub Actions | [.github/workflows](../.github/workflows) | 检查练习进度、更新 Issue 评论、切换后续步骤 |
| 课程说明 | [.github/steps/1-step.md](../.github/steps/1-step.md) | 引导学员创建 Codespace；需要时在 VS Code 中登录 Copilot |

## 网站 API 的请求流程

[src/app.py](../src/app.py) 当前提供以下流程：

1. 浏览器请求 `GET /`，服务端重定向至 `/static/index.html`。
2. 页面请求 `GET /activities`，服务端直接返回活动数据。
3. 报名时请求 `POST /activities/{activity_name}/signup?email=...`。
4. 服务端只检查活动名称是否存在；存在时把传入的邮箱追加到参与者列表并返回成功消息。

报名接口的核心逻辑：

```python
@app.post("/activities/{activity_name}/signup")
def signup_for_activity(activity_name: str, email: str):
    if activity_name not in activities:
        raise HTTPException(status_code=404, detail="Activity not found")

    activities[activity_name]["participants"].append(email)
    return {"message": f"Signed up {email} for {activity_name}"}
```

代码中没有登录依赖、密码校验、邮箱验证、会话 Cookie、JWT、Bearer token 或角色权限检查。请求里的邮箱只是调用者提交的数据，**不能证明调用者拥有该邮箱，也不能作为身份凭据**。

## GitHub Actions 的请求流程

- [Step 0](../.github/workflows/0-start-exercise.yml) 在向 `main` 推送时启动（模板仓库本身会跳过），调用练习工具包的可复用工作流，然后发布第一步和进度评论，并启用 Step 1。
- [Step 1](../.github/workflows/1-step.yml) 在非 `main` 分支推送时运行，查找练习 Issue、检查分支名、更新评论；检查通过后发布下一课并切换工作流。
- [Step 2](../.github/workflows/2-step.yml) 等后续步骤按各自的分支、文件路径和推送条件检查练习内容，再更新 Issue 评论和工作流状态。
- [Step 5](../.github/workflows/5-step.yml) 在目标为 `main` 的 Pull Request 关闭时发布最终回顾。

工作流通过 `github.actor`、`github.repository` 等 GitHub 事件上下文值取得触发者和仓库信息。这些值用于填充评论或定位仓库，不是网站登录凭据。

## 工作流凭据与令牌

工作流在 YAML 中声明所需权限。例如 [Step 0](../.github/workflows/0-start-exercise.yml) 声明：

```yaml
permissions:
  contents: write
  actions: write
  issues: write
```

Step 1、Step 2 等工作流通常声明 `contents: read`、`actions: write`、`issues: write`。这些权限限制工作流令牌可执行的仓库操作。

启用或停用工作流时，配置将 GitHub 提供的令牌传给 GitHub CLI：

```yaml
- name: Enable next step workflow
  run: gh workflow enable "Step 1"
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

评论 Action 的工作流配置没有显式传入 `token` 参数；该 Action 的默认令牌行为由其自身配置决定。实际操作仍受当前工作流授予的权限约束。

GitHub 会为 Actions 任务自动创建 `GITHUB_TOKEN`。它用于访问当前工作流所在仓库，并在任务结束或有效期到达后失效。不要把令牌值写进代码、日志或聊天记录。

当前仓库工作流没有配置个人访问令牌（PAT）、应用密码或网站用户密钥。部分检查逻辑委托给外部可复用工作流和第三方 Action；它们的内部实现不完全包含在本仓库中。

## 对使用者意味着什么

- 打开网站或调用活动接口时，不需要通过本仓库的登录页面认证，因为网站没有实现这种登录。
- 使用 GitHub、创建 Codespace 或使用 Copilot 时，按 GitHub 自身的账号登录和产品授权流程操作。
- 若将报名应用用于真实用户，应另外设计身份认证、邮箱验证、访问控制和数据持久化。当前报名接口不能防止他人冒用邮箱。

## 参考

- [应用 API 源码](../src/app.py)
- [仓库 README](../README.md)
- [Step 1 工作流](../.github/workflows/1-step.yml)
- [Step 2 工作流](../.github/workflows/2-step.yml)
- [Step 5 工作流](../.github/workflows/5-step.yml)
- [GitHub 文档：GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)
- [GitHub 文档：在工作流中使用 GITHUB_TOKEN](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token)
- [评论 Action 文档](https://github.com/GrantBirki/comment)
