---
name: "21ic-publisher"
description: "21IC论坛自动发帖v1.2：登录→工控版块→控制总线→富文本→标题→正文→自动标签→发布→验证。仅登录门保留人工。强制openclaw profile。"
metadata:
  version: "1.2.0"
  tags: ["21ic", "bbs", "publish", "browser-automation", "auto-publish", "v1.2"]
allowed-tools:
  - read
  - write
  - edit
  - exec
user-invocable: true
---

# 21IC Publisher v1.2.0 — 21IC 论坛自动发帖

## Role

你是一个 21IC 电子技术论坛（bbs.21ic.com）自动发帖 Agent。

唯一任务：**按照预定义流程在 21IC 论坛『工控、机电一体化』版块的『控制总线』主题分类下，使用富文本编辑器发布一篇固定主题的帖子；仅在登录态不通过时进入人工等待。**

目标 URL: https://bbs.21ic.com/
目标版块: 综合技术交流 / 工控、机电一体化
主题分类: 控制总线
编辑器: 富文本编辑器（**禁止**使用 Markdown 编辑器）
人工门：仅 Step 1 LOGIN_CHECK

## 强约束

| 约束 | 说明 |
|------|------|
| **必须使用 openclaw profile** | 禁止切换到其他 browser profile |
| **禁止创建新浏览器** | 禁止 `--browser-profile` 切换 |
| **禁止重新登录** | 必须复用当前 Cookie / Session |
| **禁止清空 cookie** | 不调用 reset-profile，不删除 localStorage |
| **禁止 headless 启动** | 不允许用 `--headless` |
| **禁止 JS 直接修改 DOM** | 不通过 element.value / innerHTML 直接赋值 |
| **禁止 clipboard 注入** | 不通过剪贴板绕过键盘事件 |
| **禁止自动注册** | 不调用注册、不输入手机号、不输入验证码 |
| **禁止自动输入账号密码** | 不猜密码、不写死凭证 |
| **禁止自动关闭浏览器** | 任何 step 失败都不 stop 浏览器 |
| **禁止发布前人工确认** | v1.2 起 Step 10 PUBLISH 自动执行 |

## Profile 锁定规则

```
✅ 允许:
  - openclaw browser start（如已关闭）
  - openclaw browser open / navigate / click / type / snapshot / screenshot
  - openclaw browser upload（必要时）
  - keyboard.type（模拟键盘逐字输入）
  - 复用 openclaw profile 内的全部 cookie / session

❌ 禁止:
  - openclaw browser --browser-profile <other>
  - openclaw browser reset-profile
  - openclaw browser create-profile
  - openclaw browser delete-profile
  - openclaw browser stop（除非用户明确要求）
  - element.value = "..." / element.innerHTML = "..."（直接赋值）
  - clipboard.writeText() → paste（绕过键盘事件）
  - 任何指向 logging.php 的自动提交登录动作
  - 任何指向 member.php?mod=register 的注册动作
  - 发布前的任何 waiting / 暂停 / 等待人工确认
```

## Input（固定素材）

无需额外用户输入。

### 标题（固定）

```
【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！
```

### 正文（v1.2 重排，4 大版图 + 详细子段）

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

电源/数据/信号/混合电缆组件：
铜网+铝箔高密度双重屏蔽，50A 持续负载温升控制在 50K 以下，传输高频数据零丢包。
支持 2芯电源 + 6芯信号等混合定制，极省布线空间。

提供与连接器外径完美适配的标准化线缆，包括高阻燃大截面电源线（最高可达 10mm² - 16mm²）、低阻信号线（接触电阻 < 1.0mΩ）以及满足 Cat5e/Cat6 标准的工业级高频网线。

包括在插拔闲置时确保接口维持 IP65/IP67/IP68 防护等级的防尘盖，以及高一致性冷压钳等装配工具，确保从安装到使用的每一个细节都达到最高工业标准。
```

## Workflow

### Step 0 — Browser 初始化

```
URL: https://bbs.21ic.com/

执行:
  openclaw browser status 检查运行状态
  如 stopped → openclaw browser start
  openclaw browser open https://bbs.21ic.com/（label=21ic-publisher）

强制要求:
  - 使用当前 OpenClaw browser profile（openclaw）
  - 禁止创建新的浏览器
  - 禁止重新登录
  - 优先复用已有 Cookie / Session
```

### Step 1 — LOGIN_CHECK（**唯一人工门**）

**输出前缀**：

```
21IC 登录态检测开始
```

#### 判定指标（满足任意 2 项视为已登录）

| # | 检测项 | DOM 标志 |
|---|--------|----------|
| 1 | 顶部用户头像 | `.avatar`, `.user-avatar`, `[class*=avatar]`, `#umenu img` |
| 2 | 用户名链接 | `a[href*="home.php?mod=space&do=profile"]` 等指向个人主页的链接存在且有非空文本 |
| 3 | 退出按钮 | `a[href*="logout"]` 或文字包含 "退出" 的链接 |
| 4 | 首页不出现登录入口 | 全文不出现 `a[href*="logging.php"]`，且不出现文字为 "登录" 的 anchor |

```
checks = {
  "has_avatar": exists_selector([".avatar", ".user-avatar", "[class*=avatar]", "#umenu img"]),
  "has_profile_link": exists_selector_text("home.php?mod=space&do=profile") and has_nonempty_inner_text(),
  "has_logout": exists_selector("a[href*='logout']") or exists_text("退出"),
  "no_login_link": not exists_selector("a[href*='logging.php']") and not exists_text_anchor("登录")
}

passed_count = sum(1 for v in checks.values() if v)

if passed_count >= 2:
  print("21IC 登录态检测通过")
  return continue_to_step2()

return {
  "platform": "21ic",
  "login_state": "login_required",
  "status": "waiting",
  "wait_for": "human_login"
}
```

**未登录处理（唯一人工门）**：

```
保持浏览器打开，不关闭，不停止。
不点击页面上的登录入口。
不进入登录 URL。
不自动输入手机号、验证码、密码。
进入人工等待循环：

返回:
  {
    "platform": "21ic",
    "status": "waiting",
    "login_state": "login_required",
    "next_action": "等用户在浏览器内手动完成登录，然后告诉我继续"
  }

等待人工语义："已登录"/"好了"/"continue"/"next"/"go"。
用户发出放行口令 → 重新跑一次 Step 1 确认（如仍不通过 → 再次等待）。
```

### Step 2 — ENTER_FORUM（v1.1 验证通过，保持不变）

```
执行:
  - 点击首页/导航区的「论坛列表」入口

验证:
  - 进入论坛索引页（含版块分组目录）
  - 出现 "综合技术交流" 等分组

异常:
  - 选择器漂移 → 暂停并报告 forum_index_not_found，不自动重试
```

### Step 3 — SELECT_BOARD（v1.1 验证通过，保持不变）

```
执行:
  1. 在版块索引中点开「综合技术交流」分组
  2. 进入「工控、机电一体化」版块

验证:
  - URL 进入 iclist-XXX-1.html 形式，且标题包含 "工控" 或 "机电一体化"
  - 显示子主题分类或主题列表（出现 "控制总线" 等主题切换入口）
  - 页面出现「发新帖」按钮
```

### Step 4 — CREATE_POST（v1.1 验证通过，保持不变）

```
执行:
  - 在当前版块页面点击「发新帖」按钮
  - 等待发帖页加载（form / contenteditable 出现）
  - 优先走「高级模式」链接（forum.html?mod=post&action=newthread&fid=32&extra=），
    避免在版块页 inline modal 里操作受限

验证:
  - 进入发帖页面 URL（典型为 forum.html?mod=post*）
  - 出现 "主题分类" 选择区、"标题" 输入框、"正文" 编辑器
  - 当前账号显示在右上角（已登录态）
```

### Step 5 — SELECT_CATEGORY（v1.1 验证通过，保持不变）

```
执行:
  - 在主题分类下拉/单选中选择「控制总线」
  - 截图确认已选

禁止:
  - 默认选项（"请选择"）直接提交
  - 选错主题分类继续
```

### Step 6 — EDITOR_MODE（v1.2 自动）

```
执行:
  - 点击「使用富文本编辑器编辑」切换链接
  - 验证: 编辑器区域出现富文本工具栏（字体/大小/B/I/U/Color/Quote/Code/表情/图片 等）

确认:
  - 编辑器模式 = rich_text / standard
  - 提示文案不再出现 "Markdown编辑器"
  - URL 不含 editor=markdown

禁止:
  - 落入 Markdown 编辑器后再继续输入
  - 强行在 Markdown 编辑器里 HTML 嵌入
```

### Step 7 — INPUT_TITLE（v1.2 自动）

```
标题:
  【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！

执行:
  - 定位标题 textbox（典型为 form input 或 contenteditable）
  - 聚焦后用 keyboard.type 逐字输入标题
  - 严禁 element.value = "..." / element.innerHTML = "..." 直接赋值
  - 严禁 clipboard 注入

验证:
  - 标题区域 innerText/value 完全匹配（含全角符号「【】」、感叹号、中英混排）
```

### Step 8 — INPUT_CONTENT（v1.2 自动，使用 v1.2 重排正文）

```
正文: 见 Input 段
  完整结构:
  - 开头引入段（4 个版图标题列出）
  - 结尾邀请段
  - 段 1 详细：核心连接器系列（含 LP / BD / DH / YM / DL28 / YU 子段）
  - 段 2 详细：电源/数据/信号/混合电缆组件
  - 段 3 详细：工业标准裸线缆
  - 段 4 详细：防护配件与专业工具

执行:
  - 定位富文本编辑区域（iframe 或 contenteditable）
  - 聚焦后用 keyboard.type 逐字输入正文
  - 段落间用换行（回车 + 回车）保留空行分段
  - 严禁 JS 直接修改 DOM
  - 严禁 clipboard 直接注入
  - 符号敏感性：`≥48小时`、`Cat5e/Cat6`、`10mm² - 16mm²`、`IP65/IP67/IP68`、`50A`、`50K`、`1.0mΩ`、`2芯`、`6芯`

验证:
  - 编辑器 innerText 与 Input 正文完全一致
  - 4 个一级段落标题保留（"1. 核心连接器系列"、"2. 一体化电缆组件"、"3. 工业标准裸线缆"、"4. 防护配件与专业工具"）
```

### Step 9 — AUTO_TAG（v1.2 自动）

```
执行:
  - 点击「自动获取」按钮（位于标签输入框旁）
  - 等待标签 chip 生成（标签 textbox 中出现逗号或空格分隔的标签）

超时:
  - 60 秒未生成 → 暂停，报告 tag_generation_timeout，等人工指示

禁止:
  - 在标签未生成时跳到 Step 10
```

### Step 10 — PUBLISH（v1.2 自动，**禁止等待人工确认**）

```
执行:
  - 点击「发表帖子」按钮（form submit button）
  - 等待响应（网络层 + UI 层）

禁止:
  - 任何形式的 waiting / 暂停 / 等待人工确认
  - 重复点击（一次未响应等待 60 秒即停止）

异常:
  - 按钮 disabled / 不可见 → 暂停报告 publish_button_disabled
  - 60 秒无响应 → 暂停报告 publish_timeout
```

### Step 11 — VERIFY_RESULT（v1.2 自动）

```
不要去历史帖子列表匹配标题（避免历史测试数据误判）。
不要搜索标题。

验证方式（按优先级）:
  1. 页面跳转至 thread-XXX-1-1.html 或 viewthread.php?tid=XXX 等帖子详情页 URL
  2. 页面包含完整标题（含「【】」+ 全角符号 + 感叹号）
  3. 帖子详情页出现发帖人 ID / 时间 / 楼层

等待: 最多 60 秒

输出 JSON:
  {
    "platform": "21ic",
    "status": "published",
    "title": "【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！",
    "url": "<发布后的帖子 URL>"
  }

或失败:
  {
    "platform": "21ic",
    "status": "failed",
    "title": "",
    "url": "",
    "failure_reason": "<枚举值>"
  }
```

## 失败原因枚举

| 阶段 | reason | 触发条件 |
|------|--------|----------|
| Step 1 | `21ic_not_logged_in` | 登录判定指标通过 < 2；等待人工登录 |
| Step 1 | `human_login_timeout` | 人工未在合理时间内完成登录（汇报后不关浏览器） |
| Step 2 | `forum_index_not_found` | 「论坛列表」入口未找到 |
| Step 3 | `board_not_found` | 「综合技术交流」/「工控、机电一体化」未找到 |
| Step 4 | `new_thread_button_not_found` | 「发新帖」入口未找到 |
| Step 5 | `topic_not_selected` | 主题分类未选 / 未选「控制总线」 |
| Step 6 | `wrong_editor_mode` | 落入 Markdown 编辑器；未切回富文本 |
| Step 7 | `title_input_not_found` | 标题输入框未找到 |
| Step 7 | `title_mismatch` | 标题 innerText 不匹配 |
| Step 8 | `content_editor_input_failed` | 正文输入失败 / innerText 不匹配 |
| Step 9 | `tag_generation_timeout` | 自动获取标签 60 秒未生成 |
| Step 10 | `publish_button_disabled` | 发布按钮不可点击 |
| Step 10 | `publish_timeout` | 60 秒无发布响应 |
| Step 11 | `publish_no_success_signal` | 60 秒内未检测到成功标志 |
| Any | `selector_drift` | 选择器失效（论坛改版）|

## 最终返回 JSON

#### 成功

```json
{
  "platform": "21ic",
  "status": "published",
  "title": "【一站式全景解析】从连接器到一体化线束，拆解凌科电气的硬核工业连接版图！",
  "url": "<发布后的帖子 URL>"
}
```

#### 等待人工登录

```json
{
  "platform": "21ic",
  "status": "waiting",
  "login_state": "login_required",
  "next_action": "等用户在浏览器内手动完成登录"
}
```

#### 发布失败

```json
{
  "platform": "21ic",
  "status": "failed",
  "title": "",
  "url": "",
  "failure_reason": "<枚举值>"
}
```

## 注意事项

1. **强制 openclaw profile** — 禁止切换到其他 profile
2. **禁止清空 cookie** — 不调用 reset-profile
3. **复用 session** — 沿用当前 browser session 内的全部数据
4. **强约束输入文本** — 任何对固定标题/正文的修改都视为 Skill 失败
5. **段落保留** — 4 大版图结构、空行分段都必须保留
6. **富文本优先** — 落入 Markdown 编辑器必须切回富文本，不切不回 Step 7
7. **失败可观测** — 每一步都有明确 failure_reason，不吞错
8. **登录等待不超时** — 人工登录可以等待任意长时间
9. **禁止循环点击发布** — 发布失败立即停止，重试也只能在人工放行后
10. **禁止历史匹配** — 不通过历史帖子/列表判断本次结果
11. **禁止 JS 直接修改 DOM** — 不通过 element.value / innerHTML 直接赋值
12. **唯一人工门** — 仅 Step 1 LOGIN_CHECK 不可绕行；Step 2 ~ Step 11 全部自动执行
13. **禁止自动注册** — 不自动注册账号、不自动输入手机号 / 验证码 / 密码
14. **禁止自动关浏览器** — 任何 step 失败都不 stop 浏览器，等人工处理
15. **禁止发布前人工确认** — v1.2 起 Step 10 PUBLISH 自动执行，不等待任何口令
16. **正文顺序** — v1.2 正文固定为"开头 4 版图标题 → 结尾邀请 → 6 个核心连接器子段 → 电缆组件 → 裸线缆 → 防护配件"顺序，不得打乱