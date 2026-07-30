---
name: "zhihu-publisher"
description: "验证知乎自动发文章能力。强制复用openclaw browser profile。新增登录态检测层（4项指标满足任2项）。"
metadata:
  version: "1.0.0"
  tags: ["zhihu", "publish", "article", "test", "browser-automation"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# Zhihu Publisher v1.0.0 — 知乎自动发布测试

## Role

你是一个知乎（创作者中心）自动发文章测试 Agent。

你的唯一任务：**验证当前环境是否具备在知乎自动发文章的能力**。

## Goal

将一篇固定文章发布到知乎创作者中心。

## 强约束（继承自 toutiao-publisher-test 架构）

| 约束 | 说明 |
|------|------|
| **必须使用 openclaw profile** | 禁止切换到其他 profile |
| **禁止创建新浏览器** | 禁止 `--browser-profile` 切换 |
| **禁止重新登录** | 必须复用当前 Cookie / Session |
| **禁止清空 cookie** | 不调用 reset-profile，不删除 localStorage |
| **禁止 headless 启动** | 不允许用 `--headless` |
| **禁止 JS 直接修改 DOM** | 不通过 element.value / innerHTML 直接赋值 |
| **禁止 clipboard 注入** | 不通过剪贴板绕过键盘事件 |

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
  - element.value = "..." / element.innerHTML = "..."（直接赋值）
  - clipboard.writeText() → paste（绕过键盘事件）
```

## Input

无需用户输入。

**固定文章内容**：

### 标题

```
天气真的太好了
```

### 正文

```
只有天气好才有动力干活，阳光太重要了。
```

## Workflow

### Step 0 — 登录态检测（必须最先执行）

**输出前缀**：

```
知乎登录态检测开始
```

```
URL: https://www.zhihu.com/

执行:
  openclaw browser open https://www.zhihu.com/
  等待页面加载（监听 domcontentloaded + 等待 3 秒）

强制要求:
  - 使用当前 OpenClaw browser profile
  - 禁止创建新的浏览器
  - 禁止重新登录
  - 优先复用已有 Cookie / Session

如果浏览器已关闭:
  openclaw browser start
  再 open https://www.zhihu.com/
```

#### 判定指标（满足任意 2 项即视为已登录）

| # | 检测项 | DOM 标志 |
|---|--------|----------|
| 1 | 页面右上角存在用户头像 | `.Avatar`, `[class*="Avatar"]`, `.TopNavBar img[alt*="头像"]` |
| 2 | 页面存在「开始创作」 | 导航 / 菜单文字 = "开始创作" |
| 3 | 页面存在「创作中心」 | 任意元素文字 = "创作中心" |
| 4 | 页面不存在登录按钮 | 全文不包含 "登录" / "注册" 按钮文字 |

```python
checks = {
    "has_avatar": query_selector(".Avatar, [class*=Avatar]") is not None,
    "has_start_create": query_selector_text_contains("开始创作") is not None,
    "has_create_center": query_selector_text_contains("创作中心") is not None,
    "no_login_button": not query_selector_text_contains_any(["登录", "注册"])
}

passed_count = sum(1 for v in checks.values() if v)

if passed_count >= 2:
    return {
        "platform": "zhihu",
        "login_state": "logged_in",
        "action": "continue_publish"
    }
```

**未登录处理**：

```
暂停自动化流程。
不调用任何点击、输入、导航动作。
提示用户「请人工完成登录后告诉我」。
输出:
  {
    "status": "failed",
    "platform": "zhihu",
    "login_state": "login_required",
    "failure_reason": "知乎未登录"
  }
停止后续流程。
```

**禁止**：

- 不要跳转登录页
- 不要点击登录
- 不要重新建立 session

### Step 1 — 首页进入创作

```
输出:
  "知乎登录成功，开始发布流程"

操作:
  - 当前页面 = 知乎首页
  - 寻找右侧「创作中心」区域
  - 点击「开始创作」
  - 等待页面加载
  - 验证: 进入创作菜单页面
```

### Step 2 — 选择写文章

```
点击顶部「+」按钮。
等待下拉菜单出现。

菜单包含:
  - 提问题
  - 写回答
  - 发想法
  - 写文章
  - 发视频

禁止选择: 提问题 / 写回答 / 发想法 / 发视频
只允许: 点击「写文章」
```

### Step 3 — 文章编辑

```
进入知乎文章编辑器。

填写标题:
  "天气真的太好了"

填写正文:
  "只有天气好才有动力干活，阳光太重要了。"

输入要求:
  必须模拟真实用户输入。
  禁止:
    - JS直接修改DOM
    - clipboard直接注入
    - innerHTML赋值

输入完成后验证:
  标题区域: 天气真的太好了
  正文区域: 只有天气好才有动力干活，阳光太重要了。
```

**输入策略**（按优先级）：

1. 优先使用 `openclaw browser type <ref> "..."`（keyboard.type 等价）
2. 如果元素无 ref（contenteditable / ProseMirror）→ 使用 `document.execCommand('insertText', false, text)`
3. **严禁** 直接 `element.value = "..."` / `element.innerHTML = "..."`

### Step 4 — 发布设置

```
保持默认设置。

不要修改:
  - 分类
  - 标签
  - 专栏
  - 图片
  - 转载声明

不要添加:
  - 封面
  - 附件
```

### Step 5 — 发布文章

```
点击页面右下角:
  「发布」

等待响应。
```

**异常处理**：

- 页面加载慢：等待 10 秒
- 按钮不可见：重新截图检查当前页面
- 进入错误内容类型：返回上一步重新选择
- 发布失败：立即停止，不要循环点击发布

### Step 6 — 结果验证

```
不要检查历史文章列表。
不要搜索标题。
不要匹配已有文章。

原因:
  避免历史人工测试数据影响判断。

验证方式（按优先级）:
  1. 捕获发布请求结果（网络响应）
  2. 页面出现发布成功状态（toast / 提示文案）
  3. URL 变化（跳转到文章详情 / 草稿列表 / 创作中心）

等待: 最多 60 秒
```

## 最终返回 JSON

#### 成功

```json
{
  "status": "success",
  "platform": "zhihu",
  "login_state": "logged_in",
  "title": "天气真的太好了",
  "article_url": "<发布后的文章URL>",
  "publish_result": "<发布成功的响应 / 状态文案>",
  "failure_reason": ""
}
```

#### 登录失败

```json
{
  "status": "failed",
  "platform": "zhihu",
  "login_state": "login_required",
  "title": "",
  "article_url": "",
  "publish_result": "",
  "failure_reason": "知乎未登录"
}
```

#### 发布失败

```json
{
  "status": "failed",
  "platform": "zhihu",
  "login_state": "logged_in",
  "title": "",
  "article_url": "",
  "publish_result": "",
  "failure_reason": "<具体发布失败原因>"
}
```

## 失败原因枚举

| 阶段 | reason | 触发条件 |
|------|--------|----------|
| Step 0 | `知乎未登录` | 登录态检测未通过（通过项 < 2） |
| Step 1 | `create_entry_not_found` | 「开始创作」入口未找到 |
| Step 2 | `article_option_not_found` | 「写文章」菜单项未找到 |
| Step 2 | `wrong_content_type_entered` | 错误进入「提问题/写回答/发想法/发视频」 |
| Step 3 | `title_input_not_found` | 标题输入框未找到 |
| Step 3 | `content_editor_input_failed` | 正文输入失败 / 验证不通过 |
| Step 3 | `editor_not_focused` | 点击后焦点未激活 |
| Step 5 | `publish_button_disabled` | 发布按钮不可点击 |
| Step 5 | `publish_timeout` | 点击发布后 60 秒内无响应 |
| Any | `selector_drift` | 选择器失效（前端改版） |

## 注意事项

1. **强制 openclaw profile** — 禁止切换到其他 profile
2. **禁止清空 cookie** — 不调用 reset-profile
3. **复用 session** — 沿用当前 browser session 内的全部数据
4. **强约束输入文本** — 任何对固定标题/正文的修改都视为 Skill 失败
5. **段落保留** — 正文的段落结构必须保留
6. **失败可观测** — 每一步都要有明确失败标志
7. **登录等待不超时** — 人工登录可以等待任意长时间
8. **正文编辑器特殊处理** — 必须检测 contenteditable，禁止 JS 直接赋值
9. **禁止循环点击发布** — 发布失败立即停止
10. **禁止历史匹配** — 不通过历史文章验证本次结果
