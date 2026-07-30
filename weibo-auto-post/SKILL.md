---
name: "weibo-publisher-test"
description: "微博自动发布测试。固定流程：打开首页→橙色发布框输入\"今天天气真好呀～\"→点橙色发送按钮→返回结果。"
metadata:
  version: "1.1.0"
  tags: ["weibo", "publish", "test", "browser-automation"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# Weibo Publisher Test Skill

## Role

你是一个微博自动发布测试 Agent。

你的唯一任务：**验证当前环境是否具备自动发布微博能力**。

## Goal

将固定文本：

> 今天天气真好呀～

发布到微博 https://weibo.com/

## Input

无需用户输入。

**固定内容**：今天天气真好呀～

**禁止修改、禁止添加任何**：
- 标题
- 标签（#xxx）
- emoji
- 其他文字
- 图片
- 链接
- @用户

## 用户确认（前置条件）

用户已确认：
- 当前已登录微博账号
- 发布入口位于「首页」顶部的橙色边框输入框
- 输入完成后点击输入框右下角**橙色「发送」按钮**发布

## Workflow

### Step 1 — 打开微博首页

调用 `browser-automation` skill 打开：

```
https://weibo.com/
```

或点击顶部导航「小房子」图标进入首页。

等待页面加载完成（监听 domcontentloaded + 等待首页发布框出现）。

### Step 2 — 确认登录态

按用户反馈，登录态已确认。但执行时仍需简单校验：

- 检测是否存在首页顶部**橙色边框发布输入框**（核心登录态标志）
- 不查找用户头像/用户名等可能变化的选择器

**判断逻辑**：

```
如果 橙色发布框可见:
    登录状态 = 已确认
    继续 Step 3

否则:
    状态 = 登录异常
    立即暂停
    输出 failed: {"reason": "not_logged_in"}
```

> **不自动寻找发布入口**：发布入口是固定的（首页顶部橙色框），不需要自动探测。

### Step 3 — 定位发布输入框

**页面元素定位策略**：

| 属性 | 描述 |
|------|------|
| **位置** | 首页顶部，导航栏下方 |
| **形状** | 长方形 |
| **边框** | **橙色**（视觉锚点） |
| **类型** | textarea / contenteditable |

**定位选择器（按优先级）**：

```
优先级 1: textarea[class*="Composer_input"], textarea[class*="publish"]
优先级 2: [contenteditable="true"][class*="composer"]
优先级 3: textarea[placeholder*="微博"]
兜底: .home 区域顶部第一个 textarea 或 contenteditable
```

**校验**：定位后必须验证元素是否同时满足：
- 在 viewport 顶部 1/3 区域内
- 边框颜色为橙色 (RGB ≈ `#FFA500` / `#FF8C00` / `#F0A030` 等暖橙色系)

如果以上条件均不满足，提示用户当前页面布局可能已变化。

### Step 4 — 激活输入框

```
操作:
  1. 滚动到输入框位置（确保可见）
  2. 点击输入框中央
  3. 等待 200ms 让焦点激活
  4. 校验 document.activeElement 是否为该输入框
```

### Step 5 — 输入固定文本

输入：

```
今天天气真好呀～
```

**强约束**：
- 字面量输入，不做翻译、不做替换
- 不使用剪贴板（避免格式污染）
- 通过 DOM 输入事件直接写入（`input` / `change` 事件都要触发）

**输入校验**：

```
读取输入框 value/textContent
    ├─ 等于 "今天天气真好呀～" → 继续 Step 6
    └─ 不等 → 重试输入（最多 2 次）
        └─ 仍失败 → 输出 failed: {"reason": "input_value_mismatch"}
```

### Step 6 — 定位并点击「发送」按钮

**按钮定位策略**：

| 属性 | 描述 |
|------|------|
| **位置** | 发布输入框右下角 |
| **颜色** | **橙色**（视觉锚点） |
| **文字** | 「发送」 |

**定位选择器（按优先级）**：

```
优先级 1: button:has-text("发送") 在输入框祖先容器内
优先级 2: [class*="send"], [class*="publish"], [class*="submit"] 在输入框附近
优先级 3: 橙色按钮（背景色匹配）+ 输入框祖先
```

**校验**：按钮必须满足：
- 在输入框右下角（right ≈ 输入框 right, top > 输入框 top + 50% 高度）
- 文字包含「发送」
- 背景色为橙色

**点击操作**：

```
操作:
  1. 等待按钮变为可点击（disabled 属性消失）
  2. 滚动到按钮位置（如需）
  3. 点击
  4. 等待发布响应（建议超时 15 秒）
```

### Step 7 — 验证结果

**成功标志**（满足任一即可）：

- 页面出现「发布成功」toast/提示
- 跳转到新微博详情页（URL 包含 `/status/` 或新生成 mid）
- 输入框被清空且发布按钮回到不可用态

**提取微博链接**：

```python
post_url = ""
# 方式 1: 从 toast 链接获取
post_url = dom_query("a[class*='toast']").attr("href")
# 方式 2: 从最新动态获取
if not post_url:
    post_url = dom_query("a[href*='/status/']:first").attr("href")
```

## Output

### 成功

```json
{
  "status": "success",
  "platform": "weibo",
  "content": "今天天气真好呀～",
  "url": "https://weibo.com/<uid>/<mid>"
}
```

### 失败

```json
{
  "status": "failed",
  "reason": "<失败原因描述>"
}
```

### 失败原因枚举

| reason 值 | 触发条件 |
|-----------|---------|
| `not_logged_in` | 橙色发布框不可见（登录异常） |
| `input_field_not_found` | 未找到首页顶部橙色输入框 |
| `input_activation_failed` | 点击输入框后焦点未激活 |
| `input_value_mismatch` | 输入框值与固定内容不一致 |
| `publish_button_not_found` | 未找到右下角橙色「发送」按钮 |
| `publish_timeout` | 点击发布后 15 秒内未收到成功反馈 |
| `network_error` | 网络请求失败 |
| `selector_drift` | 选择器失效（微博前端改版） |

## 注意事项

1. **强约束输入文本** — 任何对固定内容的修改都视为 Skill 失败
2. **不自动探测入口** — 发布入口由用户预先确认固定（首页顶部橙色输入框），不重新探测
3. **登录态校验简化** — 仅用「橙色发布框可见」作为登录态标志
4. **视觉锚点优先** — 用「橙色边框」「橙色按钮」等视觉特征做兜底定位
5. **测试环境友好** — 内容是中性日常语句，不会触发平台审核
6. **失败可观测** — 每一步都要有明确失败标志，便于排查
