# Browser Automation — 通用浏览器自动化规范

> 本文件汇总了所有自动发帖 Skill 共享的浏览器自动化规则。**每个 Skill 在执行前必须完整遵守。**

## 1. Profile 锁定规则（全局强约束）

### ✅ 允许的操作

```bash
# 浏览器生命周期
openclaw browser status          # 检查运行状态
openclaw browser start           # 启动（仅在 stopped 时）
openclaw browser open <url>      # 打开页面
openclaw browser navigate <url>  # 导航
openclaw browser click <ref>     # 点击元素
openclaw browser type <ref> "<text>"  # 键盘输入（模拟真实按键）
openclaw browser snapshot        # DOM snapshot
openclaw browser screenshot      # 截图
openclaw browser upload <path>   # 文件上传（eefocus 等需要）
```

### ❌ 禁止的操作

```bash
# 任何 profile 切换 / 创建 / 删除 / 重置
openclaw browser --browser-profile <other>     # 禁止
openclaw browser reset-profile                  # 禁止
openclaw browser create-profile                 # 禁止
openclaw browser delete-profile                 # 禁止

# 执行期间禁止关闭
openclaw browser stop                            # 禁止（除非用户明确要求）

# 任何直接 DOM 操作
element.value = "..."                            # 禁止（textarea/input.value 赋值）
element.innerHTML = "..."                        # 禁止
clipboard.writeText() → paste                    # 禁止（绕过键盘事件）
```

## 2. 文本输入策略（按优先级）

### 优先级链

```
1. openclaw browser type <ref> "<text>"
   └─ 等价于真实键盘事件（keydown / keypress / input / change 全触发）
   └─ 适用: <input>, <textarea> 等标准表单元素

2. document.execCommand('insertText', false, text)
   └─ 适用: contenteditable / ProseMirror / 富文本编辑器
   └─ 触发浏览器原生 input 事件

3. KeyboardEvent + innerText 组合（兜底）
   └─ 仅当上述均不可用时使用
   └─ 必须显式触发 keydown / keypress / input 事件
```

### 禁止的输入方式

```python
# ❌ 全部禁止
textarea.value = text                              # 直接赋值
input.value = text                                  # 直接赋值
element.innerHTML = text                            # 覆盖 HTML
editor.innerText = text                             # 直接覆盖
clipboard.writeText(text) → Ctrl+V                 # 绕过键盘事件
```

## 3. 登录态检测规范

### 通用模式：N 项指标，任 ≥ 2 项通过即视为已登录

| 指标类型 | 检测方法 |
|---------|---------|
| 用户头像 | `.avatar`, `[class*=avatar]`, `img[alt*=头像]` |
| 用户名 | `[class*=username]`, `[class*=nickname]` |
| 用户主页链接 | `a[href*=home.php?mod=space&...]`, `a[href*=profile]` |
| 退出按钮 | `a[href*=logout]` 或文字包含「退出」 |
| 创作者入口 | 文字 = "创作中心" / "创作者中心" / "开始创作" / "发布" |
| 后台 URL | URL 包含 `/mp/`, `/creator/`, `/dashboard/` |
| 不出现登录入口 | 全文不出现 `a[href*=logging.php]` / 不出现「登录」按钮 |

### 各 Skill 指标数

| Skill | 指标数 | 来源 |
|-------|--------|------|
| zhihu-publisher | 4 项 | `知乎未登录` |
| eefocus-publisher | 4 项 | `eefocus未登录` |
| 21ic-publisher | 4 项 | `21ic_not_logged_in` |
| toutiao-publisher-test | 5 项 | `login_required` |
| yidian-publisher-test | 5 项 | `login_required` |
| weibo-publisher-test | 1 项 | 橙色发布框可见（用户预先确认） |
| weibo-ielts-content-agent | — | 不强制（API 发布） |

## 4. 未登录处理

**统一规则**：

```
1. 暂停所有自动化动作（不点击、不输入、不导航）
2. 不跳转登录页
3. 不调用任何指向 logging.php 的自动登录
4. 不自动输入账号 / 密码 / 手机号 / 验证码
5. 提示用户「请人工完成登录后告诉我」
6. 人工登录完成后重新检测（cookie 持久化由 OpenClaw 自动处理）
7. 人工登录不设超时上限
```

## 5. 文件上传

```bash
openclaw browser upload <file_path>   # 标准上传
```

**支持的场景**：
- 单文件上传（input[type=file]）
- 封面图上传（eefocus 等）
- .docx / .pdf / 图片等 MIME 验证由浏览器原生处理

## 6. 结果验证

**通用优先级**：

```
1. 捕获发布请求的网络响应（status code / response body）
2. 页面 toast / 提示文案包含成功标志
3. URL 跳转（详情页 / 我的内容列表 / 创作者中心）
```

**禁止的验证方式**：

```
- ❌ 在历史文章列表中搜索匹配标题（避免历史人工测试数据干扰）
- ❌ 通过比对已存在文章判断本次结果
```

**等待超时**：发布后默认 60 秒（toutiao / yidian 为 30 秒）。

## 7. 失败处理

### 通用原则

- 每步都必须有明确 `failure_reason` 枚举值
- 不吞错、不重试超过 2 次
- 发布按钮不可点击 / 超时 → **立即停止，禁止循环点击**
- 失败不自动关闭浏览器（除非用户明确要求）

### 常见枚举值

| 枚举值 | 触发场景 |
|--------|---------|
| `*_not_logged_in` | 登录态检测未通过 |
| `*_input_not_found` | 标题/正文输入框未找到 |
| `content_editor_input_failed` | contenteditable 探测失败 / 输入后验证不通过 |
| `editor_not_focused` | 点击后焦点未激活 |
| `title_mismatch` | 标题 innerText 不匹配 |
| `publish_button_disabled` | 发布按钮不可点击 |
| `publish_timeout` | 发布后 30/60 秒内无响应 |
| `selector_drift` | 选择器失效（前端改版） |
| `wrong_content_type_entered` | 进入错误的内容类型（文章 vs 方案 vs 回答 等） |

## 8. 浏览器会话生命周期

```
启动 → open / navigate → 操作（click / type / upload）→ snapshot / screenshot
      ↓                                                              ↑
   启动失败                                  验证结果              ↓
      ↓                                                              ↑
   retry 1                                                       stop（用户授权后）
```

**禁止**：
- 执行期间任何 step 失败 → 禁止 stop
- 任务结束后 → 由用户决定是否 stop

## 9. 与本仓库其他 Skill 的关系

| Skill | 与 Browser Automation 关系 |
|-------|---------------------------|
| zhihu-publisher | 完整继承（4 项指标登录态） |
| eefocus-publisher | 完整继承 + 文件上传扩展 |
| 21ic-publisher | 完整继承 + Discuz 论坛适配 |
| toutiao-publisher-test | 完整继承 + 5 项指标登录态 |
| weibo-publisher-test | 简化版（仅橙色发布框校验） |
| weibo-ielts-content-agent | API 发布，不直接驱动浏览器 |
| yidian-publisher-test | 完整继承 + 强化 contenteditable 策略 |

---

> 任何新增的自动发帖 Skill 都应完整继承本规范，并按需扩展平台特化部分。