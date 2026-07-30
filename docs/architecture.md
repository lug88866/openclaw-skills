# Architecture — openclaw-skills 架构说明

## 1. 设计目标

整理一组**自动发帖类 OpenClaw Skill**，展示在统一浏览器自动化规范下的多平台适配能力。

- **统一性**：所有 Skill 共享同一份浏览器自动化规则
- **可移植性**：强制 openclaw profile，复用现有登录态
- **可观测性**：每步都有 `failure_reason` 枚举
- **可推广性**：从「单平台验证」演进到「多平台模板」

## 2. 顶层结构

```
openclaw-skills/
├── README.md                          # 项目说明 + Skill 索引
│
├── zhihu-auto-post/                   # 知乎创作者中心
│   ├── SKILL.md                       # Skill 定义
│   ├── workflow.md                    # 工作流详细文档
│   └── screenshots/                   # 占位目录（执行截图）
│
├── eefocus-auto-post/                 # 与非网创作者中心（含文件上传）
│
├── 21ic-auto-post/                    # 21IC BBS 论坛（Discuz 风格）
│
├── toutiao-auto-post/                 # 今日头条创作者中心
│
├── weibo-auto-post/                   # 微博首页（视觉锚点定位）
│
├── weibo-ielts-content/               # 微博雅思内容生成 + API 发布
│
├── yidian-auto-post/                  # 一点资讯创作者中心
│
├── common/
│   └── browser-automation.md          # 浏览器自动化通用规范
│
└── docs/
    └── architecture.md                # 本文件
```

## 3. 自动化能力分层

```
┌────────────────────────────────────────────────────────────┐
│ Layer 4 — 平台特化层（每个 Skill 的差异化部分）             │
│   - 选择器 / DOM 标志                                      │
│   - 内容类型选择（文章 vs 方案 vs 卡片）                   │
│   - 上传策略（封面图 / 源文件）                            │
└────────────────────────────────────────────────────────────┘
                              ↑ 继承
┌────────────────────────────────────────────────────────────┐
│ Layer 3 — 平台登录态检测层                                 │
│   - 4 / 5 项指标检测                                       │
│   - 未登录 → 人工兜底                                       │
└────────────────────────────────────────────────────────────┘
                              ↑ 继承
┌────────────────────────────────────────────────────────────┐
│ Layer 2 — 编辑器输入策略层                                  │
│   - keyboard.type 优先级                                   │
│   - contenteditable 优先级链                               │
│   - 禁止 element.value / innerHTML / clipboard             │
└────────────────────────────────────────────────────────────┘
                              ↑ 继承
┌────────────────────────────────────────────────────────────┐
│ Layer 1 — Browser Automation 规范层（common/）              │
│   - Profile 锁定规则                                       │
│   - 失败处理 / 枚举值                                      │
│   - 文件上传 / 结果验证                                     │
└────────────────────────────────────────────────────────────┘
```

## 4. Skill 能力矩阵

| Skill | 平台类型 | 内容类型 | 输入策略 | 登录态 | 文件上传 | 结果验证 |
|-------|---------|---------|---------|--------|---------|---------|
| zhihu | 创作者中心 | 文章 | contenteditable | 4 项 | 否 | URL/toast |
| eefocus | 创作者中心 | 方案 | contenteditable | 4 项 | 是（.docx + 封面图） | URL/toast |
| 21ic | Discuz BBS | 帖子 | 富文本编辑器 | 4 项 | 否 | URL 跳转 |
| toutiao | 创作者中心 | 文章 | contenteditable | 5 项 | 否 | URL/toast |
| weibo | 微博首页 | 短帖 | textarea | 1 项（橙色框） | 否 | URL/toast |
| weibo-ielts | 微博 API | 长文 | — | — | — | post_url |
| yidian | 创作者中心 | 文章 | contenteditable（强化） | 5 项 | 否 | URL/toast |

## 5. 演进历史

```
v0.x (toutiao-publisher-test) → v1.0 → v1.1
  └─ 5 项登录态检测
  └─ 强制 keyboard.type

v1.0 (zhihu-publisher) → v1.0
  └─ 继承 toutiao 架构
  └─ 4 项登录态检测（知乎有「开始创作」入口）

v1.0 (eefocus-publisher) → v1.0
  └─ 继承 zhihu 架构
  └─ 新增文件上传（.docx + 封面图）

v1.0 (yidian-publisher-test) → v1.1 → v1.2
  └─ 强化 contenteditable 优先级链
  └─ 强制「激活 + 清空 + 输入 + 验证」5 步
  └─ 禁止 textarea.value 赋值

v1.0 (weibo-publisher-test) → v1.1
  └─ 简化登录态校验（仅橙色发布框可见）
  └─ 视觉锚点定位（边框 / 按钮颜色）

v1.0 (21ic-publisher) → v1.1 → v1.2
  └─ 适配 Discuz! 风格论坛
  └─ 富文本 vs Markdown 编辑器切换
  └─ 自动标签按钮探测
  └─ v1.2 取消发布前人工确认

v1.0 (weibo-ielts-content-agent)
  └─ 内容生产 + API 发布模式
  └─ Risk Control 9 项审核清单
```

## 6. 关键设计决策

### D1 — 强制 openclaw profile

**理由**：
- 复用已登录 cookie，避免每个 Skill 重复登录
- 隔离不同 Skill 间的状态污染
- 简化部署：用户只需在一个 profile 内登录所有平台

**约束**：禁止切换 / 重置 / 创建新 profile。

### D2 — 禁止直接 DOM 赋值

**理由**：
- 主流富文本编辑器依赖真实键盘事件触发内部状态机
- `element.value = "..."` 在 React / Vue / contenteditable 上通常无效
- 绕开事件循环会导致编辑器状态不一致

**约束**：使用 `keyboard.type` → `execCommand('insertText')` → 显式 KeyboardEvent 三级降级。

### D3 — 登录态检测作为强约束层

**理由**：
- 自动登录涉及账号密码 / 手机号验证码 / 二次验证 → 合规与安全风险
- 各平台登录流程差异大 → 通用方案不可靠
- 保留人工门可显著降低失败模式复杂度

**约束**：未登录 → 暂停 + 人工兜底，不自动登录。

### D4 — 不查历史验证

**理由**：
- 历史人工测试数据可能与本次发布标题重合
- 历史文章列表查询不稳定（分页 / 排序 / 缓存）

**约束**：仅依赖本次发布的网络响应 / toast / URL 跳转。

### D5 — 失败可观测

**理由**：
- 自动发帖失败时缺少上下文会导致用户无法定位问题
- 枚举值便于按 Skill 维度统计失败原因

**约束**：每步都有 `failure_reason` 枚举，不吞错。

## 7. 安全与合规

| 维度 | 约束 |
|------|------|
| Profile 切换 | ❌ 禁止 |
| 自动登录 | ❌ 禁止（保留人工） |
| 自动注册 | ❌ 禁止 |
| 自动输入密码 | ❌ 禁止 |
| 自动输入手机号 / 验证码 | ❌ 禁止 |
| Cookie / Token 持久化 | ✅ 复用（由 OpenClaw 处理） |
| 失败重试 | ≤ 2 次（验证失败后） |
| 发布按钮循环点击 | ❌ 禁止 |
| 历史匹配验证 | ❌ 禁止 |
| 风险内容（如雅思保过） | ❌ 强制 Risk Control |

## 8. 扩展指南

新增一个自动发帖 Skill 时：

1. **复制 `common/browser-automation.md`** 作为基础规范
2. **填充平台特化部分**：
   - 登录态检测指标（N 项）
   - 编辑器选择器优先级链
   - 失败枚举值
3. **生成 `SKILL.md`**（保留原格式 frontmatter）
4. **生成 `workflow.md`**（按本文 §4 矩阵填写能力列）
5. **截图**（可选，存放到 `screenshots/`）
6. **更新 README.md 索引表**

## 9. 已知边界

| 边界 | 应对策略 |
|------|---------|
| 前端改版导致选择器失效 | `selector_drift` 枚举 + 报告 |
| 多重登录验证（短信 / 邮箱） | 保留人工门 |
| 反爬风控（验证码 / 滑块） | 不在 Skill 范围内，由上游风险控制处理 |
| 内容审核不通过 | 平台侧处理，Skill 仅记录 `publish_failed` |
| 文件上传大小限制 | 上传后由浏览器原生校验，失败时返回 `*_upload_failed` |