---
name: "eefocus-publisher"
description: "验证与非网(eefocus)自动发布方案能力。强制复用openclaw browser profile。新增登录态检测层。"
metadata:
  version: "1.0.0"
  tags: ["eefocus", "publish", "plan", "asset-upload", "browser-automation"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# Eefocus Publisher v1.0.0 — 与非网自动发布测试

## Role

你是一个与非网（创作者中心）自动发布方案测试 Agent。

你的唯一任务：**验证当前环境是否具备在与非网创作者中心自动发布方案的完整能力**（含文件上传 + 封面图 + 元数据分类）。

## Goal

将一个固定方案（含 .docx 源文件 + 封面图 + 标题 + 正文 + 分类）发布到与非网创作者中心。

## 强约束（继承自 zhihu-publisher 架构）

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
  - openclaw browser upload（文件上传）

❌ 禁止:
  - openclaw browser --browser-profile <other>
  - openclaw browser reset-profile
  - openclaw browser create-profile
  - openclaw browser delete-profile
  - openclaw browser stop（执行期间禁止关闭）
  - element.value = "..." / element.innerHTML = "..."
  - clipboard.writeText() → paste（绕过键盘事件）
```

## Input

无需额外用户输入。

**固定方案素材**：

### 源文件

```
路径: <ASSETS_DIR>/方案.docx
格式: Microsoft Word (.docx)
```

### 标题

```
【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！
```

### 正文

```
各位工控同仁大家好！工业现场环境复杂多变，高温、潮湿、强电磁干扰、粉尘及化学腐蚀层出不穷。作为专业的工业级防水连接器制造商，凌科电气（CNLINKO）致力于为行业提供最可靠的"一站式高防护工业连接方案"。今天为大家全景拆解凌科电气全产业链的四大核心版图，看我们如何为您的设备保驾护航： 核心连接器系列：四大经典 + 2026硬核新品
```

### 封面图

```
路径: <ASSETS_DIR>/封面图.jpg
格式: JPEG
```

### 分类

```
一级分类: 存储
二级分类: 汽车电子
```

## Workflow

### Step 0 — Browser Init + 登录态检测

**输出前缀**：

```
eefocus 登录态检测开始
```

```
URL: https://www.eefocus.com/

执行:
  openclaw browser open https://www.eefocus.com/
  等待页面加载（监听 domcontentloaded + 等待 3 秒）

强制要求:
  - 使用当前 OpenClaw browser profile
  - 禁止创建新的浏览器
  - 禁止重新登录
  - 优先复用已有 Cookie / Session
```

#### 登录判定指标（满足任意 2 项即视为已登录）

| # | 检测项 | DOM 标志 |
|---|--------|----------|
| 1 | 页面右上角存在用户头像 | `[class*=avatar]`, `[class*=Avatar]`, `.user-head` |
| 2 | 页面存在「创作者中心」入口 | 任意元素文字 = "创作者中心" |
| 3 | 页面存在用户名 | 用户名文本 |
| 4 | 页面不存在登录按钮 | 全文不包含 "登录" / "注册" 按钮文字 |

```python
checks = {
    "has_avatar": query_selector("[class*=avatar], [class*=Avatar], .user-head") is not None,
    "has_create_center": query_selector_text_contains("创作者中心") is not None,
    "has_username": query_selector_text_contains_username() is not None,
    "no_login_button": not query_selector_text_contains_any(["登录", "注册"])
}

passed_count = sum(1 for v in checks.values() if v)

if passed_count >= 2:
    print("eefocus 登录成功")
    return {
        "platform": "eefocus",
        "login_state": "logged_in",
        "action": "continue_publish"
    }
```

**未登录处理**：

```
暂停自动化流程。
不调用任何点击、输入、导航动作。
返回:
  {
    "status": "failed",
    "platform": "eefocus",
    "login_state": "login_required",
    "failure_reason": "与非网未登录"
  }
停止后续流程。
```

**禁止**：

- 不要跳转登录页
- 不要点击登录
- 不要重新建立 session

### Step 1 — 进入创作者中心

```
导航至:
  创作者中心

操作:
  - 点击「创作者中心」入口
  - 等待页面加载
  - 验证: 进入创作者中心后台
```

### Step 2 — 点击「发布内容」

```
在创作者中心页面:
  - 找到「发布内容」按钮
  - 点击触发发布表单
  - 等待表单加载
```

### Step 3 — 选择内容类型

```
点击「发布方案」。

严格禁止选中以下任意一项:
  - 发布文章
  - 发布课程
  - 发布资料
  - 发布视讯
  - 发布产品

必须选中:
  - 发布方案 ✅
```

**异常处理**：如果进入错误内容类型（不是方案），立即返回上一级重新选择。**禁止循环点击发布**。

### Step 4 — 上传源文件

```
上传路径: <ASSETS_DIR>/方案.docx

操作:
  - 定位文件上传入口（input[type=file] 或 "上传文件" 按钮）
  - 使用 openclaw browser upload 触发文件选择器
  - 上传指定文件

验证:
  - 文件名 "方案.docx" 显示已上传
  - 文件大小 / MIME 正确
```

### Step 5 — 填写标题

```
标题:
  【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！

输入要求:
  - 优先使用 keyboard.type（element ref 存在时）
  - contenteditable 时用 execCommand('insertText', ...)（合规输入）
  - 严禁 element.value = "..." 直接赋值

输入完成后验证:
  - 标题区域内容完全匹配
```

### Step 6 — 填写正文

```
正文:
  各位工控同仁大家好！工业现场环境复杂多变，高温、潮湿、强电磁干扰、粉尘及化学腐蚀层出不穷。作为专业的工业级防水连接器制造商，凌科电气（CNLINKO）致力于为行业提供最可靠的"一站式高防护工业连接方案"。今天为大家全景拆解凌科电气全产业链的四大核心版图，看我们如何为您的设备保驾护航： 核心连接器系列：四大经典 + 2026硬核新品

输入要求:
  - 与 Step 5 一致（keyboard.type / execCommand）
  - 严禁 JS 直接修改DOM
  - 严禁 clipboard 直接注入

输入完成后验证:
  - 正文区域内容完全匹配
  - 段落结构保留
```

### Step 7 — 上传封面图

```
上传路径: <ASSETS_DIR>/封面图.jpg

操作:
  - 找到封面图上传入口（封面缩略图 / "添加封面" 按钮）
  - 使用 openclaw browser upload 上传 JPEG
  - 验证: 封面缩略图显示预览

注意:
  - 封面图是 JPEG 格式
  - 文件名 "封面图.jpg"
```

### Step 8 — 选择分类

```
一级分类:
  存储

二级分类:
  汽车电子

操作:
  - 打开分类下拉
  - 选择一级分类「存储」
  - 在二级分类中选择「汽车电子」
  - 验证两级分类均已正确选择
```

### Step 9 — 发布方案

```
点击右下角:
  「发布方案」

等待响应。
```

**异常处理**：

- 页面加载慢：等待 10 秒
- 按钮不可见：重新截图检查当前页面
- 发布失败：立即停止，**不要循环点击发布**
- 网络超时：最多等待 60 秒

### Step 10 — 结果验证

```
不要检查历史文章列表。
不要搜索标题。
不要匹配已有方案。

原因:
  避免历史人工测试数据影响判断。

验证方式（按优先级）:
  1. 捕获发布请求结果（网络响应 / status code）
  2. 页面出现发布成功状态（toast / 提示文案）
  3. URL 变化（跳转至方案详情 / 我的方案列表）

等待: 最多 60 秒
```

## 最终返回 JSON

#### 成功

```json
{
  "status": "success",
  "platform": "eefocus",
  "login_state": "logged_in",
  "publish_result": "<发布成功的响应 / 状态文案>",
  "article_url": "<发布后的方案 URL>",
  "failure_reason": ""
}
```

#### 登录失败

```json
{
  "status": "failed",
  "platform": "eefocus",
  "login_state": "login_required",
  "publish_result": "",
  "article_url": "",
  "failure_reason": "与非网未登录"
}
```

#### 发布失败

```json
{
  "status": "failed",
  "platform": "eefocus",
  "login_state": "logged_in",
  "publish_result": "",
  "article_url": "",
  "failure_reason": "<具体发布失败原因>"
}
```

## 失败原因枚举

| 阶段 | reason | 触发条件 |
|------|--------|----------|
| Step 0 | `与非网未登录` | 登录态检测未通过（通过项 < 2） |
| Step 1 | `creator_center_not_found` | 创作者中心入口未找到 |
| Step 2 | `publish_entry_not_found` | 发布内容入口未找到 |
| Step 3 | `wrong_content_type_entered` | 错误进入「文章/课程/资料/视讯/产品」 |
| Step 4 | `docx_upload_failed` | 方案.docx 上传失败 |
| Step 5 | `title_input_not_found` | 标题输入框未找到 |
| Step 5 | `title_mismatch` | 标题内容不匹配 |
| Step 6 | `content_editor_input_failed` | 正文输入失败 / 内容不匹配 |
| Step 7 | `cover_upload_failed` | 封面图上传失败 |
| Step 8 | `category_not_selected` | 分类未正确选择 |
| Step 9 | `publish_button_disabled` | 发布按钮不可点击 |
| Step 9 | `publish_timeout` | 点击发布后 60 秒内无响应 |
| Any | `selector_drift` | 选择器失效（前端改版）|

## 注意事项

1. **强制 openclaw profile** — 禁止切换到其他 profile
2. **禁止清空 cookie** — 不调用 reset-profile
3. **复用 session** — 沿用当前 browser session 内的全部数据
4. **强约束输入文本** — 任何对固定标题/正文的修改都视为 Skill 失败
5. **段落保留** — 正文的段落结构必须保留
6. **失败可观测** — 每一步都要有明确失败标志
7. **登录等待不超时** — 人工登录可以等待任意长时间
8. **文件上传严格路径** — `<ASSETS_DIR>/方案.docx` 与 `<ASSETS_DIR>/封面图.jpg` 是固定路径，不可替换
9. **禁止循环点击发布** — 发布失败立即停止
10. **禁止历史匹配** — 不通过历史方案验证本次结果
11. **正文编辑器特殊处理** — 必须检测 contenteditable，禁止 JS 直接赋值
12. **禁止 JS 直接修改 DOM** — 不通过 element.value / innerHTML 直接赋值
