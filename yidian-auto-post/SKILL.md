---
name: "yidian-publisher-test"
description: "验证一点资讯自动发文章。强制openclaw profile+contenteditable输入策略（禁止textarea.value赋值）。"
metadata:
  version: "1.2.0"
  tags: ["yidian", "publish", "article", "test", "browser-automation"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# Yidian Publisher Test v1.2.0 — 一点资讯自动发布测试

## Role

你是一个一点资讯（创作者中心）自动发文章测试 Agent。

你的唯一任务：**验证当前环境是否具备在一点资讯创作者中心自动发文章的能力**。

## Goal

将一篇固定文章发布到 一点资讯创作者中心。

## 强约束（v1.2.0 强化）

| 约束 | 说明 |
|------|------|
| **必须使用 openclaw profile** | 禁止切换到其他 profile |
| **禁止创建新浏览器** | 禁止 `--browser-profile` 切换 |
| **禁止清空 cookie** | 不调用 reset-profile，不删除 localStorage |
| **保留已有 session** | 复用当前 browser session 内的全部 cookie |
| **禁止 headless 启动** | 不允许用 `--headless` |
| **禁止 textarea.value 赋值** | 强制使用 keyboard.type 输入正文 |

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
【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！
```

### 正文

```
各位工控同仁大家好！工业现场环境复杂多变，高温、潮湿、强电磁干扰、粉尘及化学腐蚀层出不穷。作为专业的工业级防水连接器制造商，凌科电气（CNLINKO）致力于为行业提供最可靠的"一站式高防护工业连接方案"。今天为大家全景拆解凌科电气全产业链的四大核心版图，看我们如何为您的设备保驾护航：

1. 核心连接器系列：四大经典 + 2026硬核新品

2. 一体化电缆组件（工业线束）

为解决现场剥线、接线及密封难题，凌科提供"连接器+线缆"一体注塑成型的"交钥匙"方案：

3. 工业标准裸线缆

4. 防护配件与专业工具

欢迎大家在帖子下方交流探讨恶劣工况下的布线与防护难题，也欢迎大家关注凌科电气，共同推动工业连接方案的革新！

经典 LP 系列（2026德国 iF 设计大奖）：全塑/半金属快速连接，单手按扣、一秒插拔，极其适合高频维护和户外抗暴晒场景。

美学 BD 系列（德国红点/iF 双料大奖）：流线型外壳，最新升级分体式结构设计，接线定位不散落，极大提升现场装配效率，高端设备首选。

重载 DH 系列：全金属高强度锌合金外壳，三点螺旋卡扣锁紧，抗拉扯、抗冲击、防爆，电磁屏蔽性能优异。

耐腐 YM 系列：采用高分子工程塑料（PBT），轻松通过 ≥48小时 强酸碱盐雾测试，海洋监测、化学工业等恶劣环境的不二之选。

2026 新品 DL28 大电流系列：同等电流下体积缩小 50%，创新双保险锁止，完美替代传统工业插头。

2026 新品 YU 数据系列：提供 IP68 气密级保护，专为工业相机、检测仪器等高速数据流传输设计。

电源/数据/信号/混合电缆组件：铜网+铝箔高密度双重屏蔽，50A 持续负载温升控制在 50K 以下，传输高频数据零丢包。支持 2芯电源 + 6芯信号等混合定制，极省布线空间。

提供与连接器外径完美适配的标准化线缆，包括高阻燃大截面电源线（最高可达 10mm² - 16mm²）、低阻信号线（接触电阻 < 1.0mΩ）以及满足 Cat5e/Cat6 标准的工业级高频网线。

包括在插拔闲置时确保接口维持 IP65/IP67/IP68 防护等级的防尘盖，以及高一致性冷压钳等装配工具，确保从安装到使用的每一个细节都达到最高工业标准。
```

## Workflow

### Step 1 — 登录状态检测

#### Step 1.1 — 打开创作者中心

```
URL: https://mp.yidianzixun.com/
强制使用 openclaw profile
禁止创建新浏览器、清空 cookie
```

#### Step 1.2 — 检测页面状态

**已登录判定**（满足任 2 项）：

| # | 检测项 |
|---|--------|
| 1 | 页面存在用户头像 |
| 2 | 页面存在账号名称 |
| 3 | 页面存在「发布」按钮 |
| 4 | URL 在创作者后台 |
| 5 | 页面不存在登录/注册按钮 |

```
如果通过 ≥ 2 项:
    output {login_state: "logged_in", action: "continue"}

否则:
    output {login_state: "login_required", action: "wait_manual_login"}
    暂停流程
```

#### Step 1.3 — 人工登录后重新检测

```
重新检测 5 项指标 + cookie 存在性
成功后:
    output {login_state: "logged_in", cookie: "***", action: "continue_publish"}
    继续 Step 2
```

### Step 2 — 进入文章发布入口

```
点击顶部导航「发布」按钮
等待页面跳转至 articleEditor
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
  2. keyboard.type 输入标题
  3. 校验 value 等于固定标题
```

#### 3.2 填写正文（v1.2.0 严格规范）

**选择器优先级**（按顺序探测）：

| 优先级 | 选择器 | 适用场景 |
|--------|--------|---------|
| **P1** | `[contenteditable="true"]` | 标准富文本编辑器（一点资讯的实际结构） |
| **P2** | `div[role="textbox"]` | Aria 标准的可编辑区 |
| **P3** | `iframe` 内 `body` | iframe 包裹的编辑器（如未来前端改版） |

**强制输入流程**：

```
Step 3.2.1 — 探测编辑器
  使用优先级链找到 contenteditable 元素:
    P1: querySelector('[contenteditable="true"]')
    P2: querySelector('div[role="textbox"]')
    P3: 在所有 iframe 内 querySelector('body[contenteditable], body')

  如果全部未找到:
    output failure_reason: "content_editor_input_failed"
    终止流程

Step 3.2.2 — 激活焦点
  点击编辑器元素中央
  等待 500ms
  校验 document.activeElement 是否为编辑器或其子元素

Step 3.2.3 — 清空已有内容
  按 Ctrl+A（全选）
  按 Delete 或 Backspace（删除）
  等待 200ms
  校验 innerText 长度 == 0

Step 3.2.4 — 输入正文
  使用 keyboard.type(text) 逐字输入
  参数:
    - 完整正文段落（含换行符）
    - 不带修改、不带截断
  每输入一段后等待 100ms
  禁止使用 textarea.value = "..." 直接赋值

Step 3.2.5 — 验证
  读取 innerText
  校验包含 "各位工控同仁大家好"
  如果包含: 成功
  如果不包含:
    重试一次（最多 2 次）
    仍失败: output failure_reason: "content_editor_input_failed"
```

**键盘输入实现**：

```python
# 通过 evaluate 触发真实键盘事件
def type_into_editor(editor, text):
    editor.focus()
    for char in text:
        event = new KeyboardEvent("keydown", {key: char, bubbles: true})
        editor.dispatchEvent(event)
        event = new KeyboardEvent("keypress", {key: char, bubbles: true})
        editor.dispatchEvent(event)
        editor.innerText += char
        event = new Event("input", {bubbles: true})
        editor.dispatchEvent(event)
```

或者使用 browser.type 命令（基于真实键盘事件）：

```bash
openclaw browser type <ref> "<text>"
```

**禁止的输入方式**：

```python
# ❌ 禁止
editor.value = text                    # 直接赋值（textarea/input 失效）
editor.innerHTML = text.replace(...)    # 直接覆盖 HTML
```

### Step 4 — 发布设置

#### 4.1 封面：选择「默认」

```
定位 .item 元素，包含文字 "默认" 且不包含 "无"
点击选中
```

#### 4.2 内容声明：选择「无需声明」

```
定位 .item 元素，包含文字 "无需声明"
点击选中
```

#### 4.3 其他设置

```
保持默认
```

### Step 5 — 点击发布

```
定位发布按钮 → 校验可点击 → 点击
等待确认弹窗 → 点击「确定」
等待响应（30 秒）
```

### Step 6 — 返回结果

#### 成功

```json
{
  "status": "success",
  "platform": "yidian",
  "login_state": "logged_in",
  "cookie": "***",
  "title": "【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！",
  "publish_status": "published",
  "failure_reason": ""
}
```

#### 失败（content_editor_input_failed）

```json
{
  "status": "failed",
  "platform": "yidian",
  "login_state": "logged_in",
  "cookie": "***",
  "title": "【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！",
  "publish_status": "not_attempted",
  "failure_reason": "content_editor_input_failed"
}
```

## 失败原因枚举

| 阶段 | reason | 触发条件 |
|------|--------|---------|
| Step 1 | `login_required` | 登录态检测未通过 |
| Step 1 | `cookies_missing` | 登录后 Cookie 仍为空 |
| Step 3.2 | `content_editor_input_failed` | contenteditable 未找到 / 输入失败 / 验证不通过 |
| Step 3.1 | `title_input_not_found` | 标题输入框未找到 |
| Step 3.2 | `editor_not_focused` | 点击后焦点未激活 |
| Step 3.2 | `clear_failed` | Ctrl+A 清空失败 |
| Step 4 | `cover_setting_not_found` | 封面设置区未找到 |
| Step 4 | `declaration_setting_not_found` | 内容声明区未找到 |
| Step 5 | `publish_button_disabled` | 发布按钮不可点击 |
| Step 5 | `publish_timeout` | 点击发布后 30 秒内无响应 |
| Step 5 | `confirm_dialog_missing` | 确认弹窗未出现 |
| Any | `selector_drift` | 选择器失效（前端改版） |

## v1.2.0 新增行为约束

1. **禁止 textarea.value 赋值** — 必须使用 keyboard.type 模拟键盘
2. **强制 contenteditable 选择器优先级** — P1 → P2 → P3
3. **强制激活 + 清空 + 输入 + 验证 流程** — 5 个子步骤不可省略
4. **正文验证关键词** — 必须包含 "各位工控同仁大家好"
5. **最多重试 2 次** — 验证失败后允许 1 次重试，仍失败才上报
6. **保留所有 v1.1.0 登录态检测逻辑** — 不替换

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
10. **验证关键词** — 必须包含 "各位工控同仁大家好"
