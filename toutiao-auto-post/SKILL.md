---
name: "toutiao-publisher-test"
description: "验证今日头条自动发文章能力。强制复用openclaw browser profile。新增登录态检测层（5项指标满足任2项）。"
metadata:
  version: "1.1.0"
  tags: ["toutiao", "publish", "article", "test", "browser-automation"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# Toutiao Publisher Test v1.1.0 — 今日头条自动发布测试

## Role

你是一个今日头条（创作者中心）自动发文章测试 Agent。

你的唯一任务：**验证当前环境是否具备在今日头条创作者中心自动发文章的能力**。

## Goal

将一篇固定文章发布到 今日头条创作者中心。

## 强约束（v1.1.0）

| 约束 | 说明 |
|------|------|
| **必须使用 openclaw profile** | 禁止切换到其他 profile |
| **禁止创建新浏览器** | 禁止 `--browser-profile` 切换 |
| **禁止重新登录** | 必须复用当前 Cookie / Session |
| **禁止清空 cookie** | 不调用 reset-profile，不删除 localStorage |
| **禁止 headless 启动** | 不允许用 `--headless` |
| **禁止 textarea.value 直接赋值** | 必须使用 keyboard.type 输入正文 |

## Profile 锁定规则

```
✅ 允许:
  - openclaw browser start（如已关闭）
  - openclaw browser open / navigate / click / type / snapshot / screenshot
  - keyboard.type（模拟键盘逐字输入）

❌ 禁止:
  - openclaw browser --browser-profile <other>
  - openclaw browser reset-profile
  - openclaw browser create-profile
  - openclaw browser delete-profile
  - openclaw browser stop（执行期间禁止关闭）
  - element.value = "..."（直接赋值 textarea/input.value）
```

## Input

无需用户输入。

**固定文章内容**：

### 标题

```
今天天气真的好
```

### 正文

```
心情好让人很舒适充满干劲
```

## Workflow

### Step 0 — Browser Session 初始化（v1.1.0 新增）

```
URL: https://mp.toutiao.com/

执行:
  openclaw browser open https://mp.toutiao.com/
  等待页面加载（监听 domcontentloaded + 等待 3 秒）

强制要求:
  - 使用当前 OpenClaw browser profile
  - 禁止创建新的浏览器
  - 禁止重新登录
  - 优先复用已有 Cookie / Session

如果浏览器已关闭:
  openclaw browser start
  再 open https://mp.toutiao.com/
```

### Step 1 — 登录状态检测（v1.1.0 新增）

#### 判定指标

**已登录判断**（满足以下条件任意两个即视为已登录）：

| # | 检测项 | DOM 标志 |
|---|--------|----------|
| 1 | 页面存在账号头像 | `.avatar`, `[class*="avatar"]`, `img[alt*="头像"]` |
| 2 | 页面存在账号名称 | `[class*="username"]`, `[class*="nickname"]`, `[class*="user-name"]` |
| 3 | 页面进入头条创作者后台 | URL 包含 `/mp/` 或 `/creator/` 或 `/dashboard/` |
| 4 | 页面存在「发布」按钮 | 导航栏文字 = "发布" 的链接/按钮 |
| 5 | 页面不存在登录/注册按钮 | 全文不包含 "登录" / "注册" 按钮文字 |

**判定逻辑**：

```python
checks = {
    "has_avatar": query_selector(".avatar, [class*=avatar]") is not None,
    "has_username": query_selector("[class*=username], [class*=nickname], [class*=user-name]") is not None,
    "in_creator_center": any(p in url for p in ["/mp/", "/creator/", "/dashboard/"]),
    "has_publish_btn": query_selector_text_contains("发布") is not None,
    "no_login_button": not query_selector_text_contains_any(["登录", "注册"])
}

passed_count = sum(1 for v in checks.values() if v)

if passed_count >= 2:
    # 已登录
    return {
        "platform": "toutiao",
        "login_state": "logged_in",
        "action": "continue_publish"
    }
```

**未登录判断**（出现任一即视为未登录）：

- 页面出现「登录」按钮
- 页面出现「注册」按钮
- 页面是登录页面
- URL 跳转至 `https://mp.toutiao.com/auth/page/login`

**未登录处理**：

```
暂停自动化流程。
不调用任何点击、输入、导航动作。
提示用户「请人工完成登录后告诉我」。
输出:
  {
    "platform": "toutiao",
    "login_state": "login_required",
    "action": "wait_manual_login"
  }
```

#### Step 1.2 — 人工登录后重新检测

用户完成人工登录后（用户主动告知），重新执行 Step 1 的检测。

```
重新检测项:
  - Cookie 是否存在（document.cookie 不为空）
  - 页面是否进入创作者后台（URL 含 /mp/ 或 /creator/）
  - 发布按钮是否出现
  - 头像/用户名是否可见
  - 不存在登录按钮

成功后:
  - 保存当前 browser profile session（OpenClaw 自动持久化）
  - 输出:
    {
      "platform": "toutiao",
      "login_state": "logged_in",
      "cookie": "persisted",
      "action": "continue_publish"
    }
  - 继续执行 Step 2
```

### Step 2 — 进入文章发布页面

```
1. 定位「发布文章」入口
   选择器优先级:
     P1: 顶部导航文字 = "发布" 的链接/按钮
     P2: 主页"发文章"卡片入口
     P3: 创作中心菜单中的"文章发布"

2. 点击进入
3. 等待跳转到文章编辑页
```

### Step 3 — 填写文章内容

#### 3.1 填写标题

```
定位标题输入框:
  P1: input[placeholder*="标题"]
  P2: textarea[placeholder*="标题"]
  P3: [class*="title"] input/textarea

操作:
  1. 点击激活
  2. keyboard.type 输入标题 "今天天气真的好"
  3. 校验 value 等于固定标题
```

#### 3.2 填写正文（强制 keyboard.type）

**选择器优先级**：

| 优先级 | 选择器 | 适用场景 |
|--------|--------|---------|
| P1 | `[contenteditable="true"]` | 标准富文本编辑器 |
| P2 | `div[role="textbox"]` | Aria 标准可编辑区 |
| P3 | `iframe` 内 `body` | iframe 包裹编辑器 |

**输入流程**：

```
Step 3.2.1 — 探测编辑器（按优先级链）
Step 3.2.2 — 点击激活 + 等待 500ms
Step 3.2.3 — Ctrl+A 清空 + Delete
Step 3.2.4 — keyboard.type("心情好让人很舒适充满干劲")
Step 3.2.5 — 验证 innerText 包含 "心情好"
```

### Step 4 — 发布设置

| 项 | 操作 |
|----|------|
| 封面 | 无封面（保持默认/不选择） |
| 位置 | 不添加 |
| 声明首发 | 不勾选 |
| 合集 | 不添加 |
| 同步微头条 | 不勾选 |
| 作品声明 | 保持默认 |

### Step 5 — 预览并发布

```
1. 点击「预览」按钮
2. 确认预览内容无误
3. 关闭预览（如需）
4. 继续点击「发布」按钮
```

### Step 6 — 点击发布

```
点击主「发布」按钮
等待发布确认弹窗（如有）
确认发布
等待响应（建议超时 30 秒）
```

### Step 7 — 返回结果

#### 成功

```json
{
  "status": "success",
  "platform": "toutiao",
  "login_state": "logged_in",
  "article_url": "https://mp.toutiao.com/...",
  "failure_reason": ""
}
```

#### 登录失败

```json
{
  "status": "failed",
  "platform": "toutiao",
  "login_state": "login_required",
  "article_url": "",
  "failure_reason": "<Step 1 未通过的检测项>"
}
```

#### 发布失败

```json
{
  "status": "failed",
  "platform": "toutiao",
  "login_state": "logged_in",
  "article_url": "",
  "failure_reason": "<具体发布失败原因>"
}
```

## 失败原因枚举

| 阶段 | reason | 触发条件 |
|------|--------|---------|
| Step 1 | `login_required` | 登录态检测未通过（通过项 < 2） |
| Step 1 | `auth_redirected` | URL 跳转到 /auth/page/login |
| Step 1 | `cookies_missing` | 登录后 Cookie 仍为空 |
| Step 2 | `publish_entry_not_found` | 「发布文章」入口未找到 |
| Step 3.1 | `title_input_not_found` | 标题输入框未找到 |
| Step 3.2 | `content_editor_input_failed` | contenteditable 未找到 / 输入失败 |
| Step 3.2 | `editor_not_focused` | 点击后焦点未激活 |
| Step 4 | `setting_panel_not_found` | 发布设置面板未找到 |
| Step 5 | `preview_failed` | 预览失败 |
| Step 6 | `publish_button_disabled` | 发布按钮不可点击 |
| Step 6 | `publish_timeout` | 点击发布后 30 秒内无响应 |
| Any | `selector_drift` | 选择器失效（前端改版） |

## v1.1.0 新增行为约束

1. **强制 openclaw profile** — 禁止切换到其他 profile
2. **强制复用 Cookie/Session** — 检测到 Cookie 即视为已登录
3. **Step 0 浏览器初始化** — 仅打开页面，不做其他操作
4. **Step 1 登录态检测层** — 5 项指标满足任 2 项即视为已登录
5. **Step 1.2 人工登录后重新检测** — 输出 cookie: "persisted"
6. **禁止重新登录** — 检测到未登录时必须暂停，由用户人工处理
7. **保留所有原发布流程** — Step 2-7 完全保持不变

## 注意事项

1. **强制 openclaw profile** — 禁止切换到其他 profile
2. **禁止清空 cookie** — 不调用 reset-profile
3. **复用 session** — 沿用当前 browser session 内的全部数据
4. **强约束输入文本** — 任何对固定标题/正文的修改都视为 Skill 失败
5. **段落保留** — 正文的段落结构必须保留
6. **失败可观测** — 每一步都要有明确失败标志
7. **登录等待不超时** — 人工登录可以等待任意长时间
8. **正文编辑器特殊处理** — 必须检测 contenteditable，禁用 textarea.value
9. **keyboard.type 是唯一允许的正文输入方式**
10. **验证关键词** — 正文必须包含 "心情好"
