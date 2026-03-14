# Skill: jike-cli — 即刻社交网络 CLI 工具

## Purpose

引导用户通过 jike-cli 命令行工具与即刻 (Jike) 社交网络交互：扫码登录、浏览动态、发帖、评论、搜索等。适合 AI Agent（如 OpenClaw）在 IM 对话中引导小白用户完成操作。

## 安装

```bash
# 推荐
uv tool install jike-cli

# 或
pipx install jike-cli

# 或
pip install jike-cli
```

安装完成后终端输入 `jike --version` 验证，应输出版本号。

## 登录流程（核心：扫码认证）

jike-cli 使用即刻 App 扫描二维码登录，无需输入密码。整个流程对用户来说只需要"扫一扫"。

### Step 1: 创建登录会话

Agent 执行：

```bash
jike login
```

该命令会：
1. 调用 `POST https://api.ruguoapp.com/sessions.create` 获取 `uuid`
2. 生成二维码内容：`jike://page.jk/web?url=<urlencoded scan URL>&displayHeader=false&displayFooter=false`
3. 在终端打印 ASCII 二维码
4. 开始轮询等待扫码确认（最长 3 分钟）

### Step 2: 向用户展示二维码（IM 场景）

如果 Agent 运行在 IM 工具中（微信、飞书、Slack 等），终端 ASCII 二维码无法直接展示。此时 Agent 应：

1. 从 `jike login` 的输出中提取二维码内容（`jike://page.jk/...` 开头的 URL）
2. 通过在线 QR 生成服务将内容转为图片发送给用户：

```
https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=<urlencoded QR content>
```

示例：如果 uuid 是 `c075565c-3538-40c7-a714-a00bc3a7f6b5`，则：

- QR 内容：`jike://page.jk/web?url=https%3A%2F%2Fwww.okjike.com%2Faccount%2Fscan%3Fuuid%3Dc075565c-3538-40c7-a714-a00bc3a7f6b5&displayHeader=false&displayFooter=false`
- 图片 URL：`https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=jike%3A%2F%2Fpage.jk%2Fweb%3Furl%3Dhttps%253A%252F%252Fwww.okjike.com%252Faccount%252Fscan%253Fuuid%253Dc075565c-3538-40c7-a714-a00bc3a7f6b5%26displayHeader%3Dfalse%26displayFooter%3Dfalse`

3. 将该图片 URL 发送给用户，并附文字引导：

> 请用即刻 App 扫描下方二维码登录：
> [二维码图片]
> 打开即刻 App → 左上角扫一扫 → 扫描此码 → 点击确认登录

### Step 3: 等待用户扫码

- `jike login` 命令会自动轮询 `GET https://api.ruguoapp.com/sessions.wait_for_confirmation?uuid=<uuid>`
- 每秒轮询一次，超时 3 分钟
- 用户扫码确认后，自动获取 token 并保存到 `~/.config/jike-cli/tokens.json`
- 登录成功会输出 `Login successful!`

### Step 4: 登录成功确认

Agent 告知用户：

> 登录成功！现在可以使用即刻的所有功能了。试试 `jike feed` 看看你的关注动态？

### 登录失败处理

| 情况 | 处理 |
|------|------|
| 超时（3 分钟无人扫码） | 重新执行 `jike login` |
| 二维码过期 | 重新执行 `jike login` 获取新 uuid |
| 网络错误 | 检查网络后重试 |

## 命令速查

所有命令在登录后可用。读取类命令支持 `--json` 输出（方便程序处理），管道输出时自动切换 JSON 格式。

### 浏览动态

```bash
# 查看关注动态（默认 20 条）
jike feed

# 限制条数
jike feed -n 10

# JSON 格式输出（可配合 jq 使用）
jike feed --json
jike feed --json | jq '.[].content'
```

### 搜索

```bash
jike search "AI"
jike search "产品设计" -n 10
jike search "摄影" --json
```

### 发帖与删帖

```bash
# 发帖
jike post "Hello from jike-cli!"

# 发帖并获取 JSON 响应（含帖子 ID）
jike post "测试帖子" --json

# 删帖（需要帖子 ID）
jike delete-post <post_id>
```

### 评论

```bash
# 给帖子添加评论
jike comment <post_id> "写得好！"

# 删除评论
jike delete-comment <comment_id>
```

### 用户相关

```bash
# 查看用户资料
jike profile <username>

# 查看粉丝列表
jike followers <user_id>

# 查看关注列表
jike following <user_id>
```

### 通知

```bash
# 查看所有通知
jike notifications

# 仅查看未读数量
jike notifications --unread-only
```

### 登出

```bash
jike logout
```

## Agent 引导话术模板

### 首次使用引导

```
你好！我来帮你设置即刻 CLI 工具。

1. 首先确认已安装：在终端运行 `jike --version`
   - 如果提示找不到命令，先运行：`pip install jike-cli`

2. 接下来登录：运行 `jike login`
   - 我会把二维码发给你，用即刻 App 扫一扫就行

3. 登录成功后，你就可以：
   - `jike feed` 看动态
   - `jike post "内容"` 发帖
   - `jike search "关键词"` 搜索
```

### 扫码引导

```
请用即刻 App 扫描这个二维码：
[二维码图片]

步骤：打开即刻 → 左上角扫一扫 → 对准二维码 → 确认登录

⏳ 二维码有效期 3 分钟，请尽快扫描。
```

### 登录成功

```
✅ 登录成功！

你现在可以：
• `jike feed` — 查看关注动态
• `jike search "关键词"` — 搜索内容
• `jike post "你的内容"` — 发布动态
• `jike notifications` — 查看通知

试试看？
```

## Token 管理

- Token 保存位置：`~/.config/jike-cli/tokens.json`
- 文件权限：`0600`（仅用户可读写）
- Token 自动刷新：API 返回 401 时自动使用 refresh_token 刷新，命令执行后回写最新 token
- 清除 token：`jike logout`

## 错误处理

| 错误信息 | 含义 | 解决 |
|----------|------|------|
| `Not logged in` | 未登录或 token 已失效 | 运行 `jike login` |
| `401` 后仍失败 | refresh_token 也过期了 | 运行 `jike login` 重新登录 |
| `HTTPError` | API 请求失败 | 检查网络，稍后重试 |
| `Timeout — no scan` | 3 分钟内未扫码 | 重新运行 `jike login` |

## 注意事项

- 即刻 API 非官方公开 API，可能随时变更
- Token 不要分享给他人，不要提交到代码仓库
- 发帖/评论内容需遵守即刻社区规范
- 轮询间隔保持 1 秒，避免过于频繁请求
