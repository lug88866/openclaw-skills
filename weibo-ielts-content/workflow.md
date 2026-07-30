# Workflow — 微博雅思内容自动生成与发布（weibo-ielts-content）

## 1. Skill 用途

自动生成并发布**雅思考试知识科普**类微博内容。

- **目标平台**：微博（weibo.com）
- **能力定位**：知识科普内容生产 + 微博发布 API
- **首期默认主题**：雅思考试题型分布科普
- **核心约束**：**去营销化 + 合规优先于流量**
- **角色**：雅思教育内容官（不是营销号，不是保过承诺者）

## 2. 自动化流程

```
┌─ Step 1 选题与知识抽取 ──────────────────────────────────┐
│  输入: topic                                              │
│  操作: 从 Knowledge Module 抽取结构化知识点              │
│  输出: key facts 清单                                    │
└────────────────────────────────────────────────────────────┘
                              ↓
┌─ Step 2 内容生成 ────────────────────────────────────────┐
│  输入: key facts + target_audience + post_format          │
│  操作: 按 Content Generation Module 规则生成文案          │
│  输出: Markdown 草稿 + 配图建议                          │
└────────────────────────────────────────────────────────────┘
                              ↓
┌─ Step 3 微博适配 ─────────────────────────────────────────┐
│  输入: 草稿                                              │
│  操作: 按 Weibo Adaptation Module 优化标题/正文/标签      │
│  输出: 微博平台原生格式内容                              │
└────────────────────────────────────────────────────────────┘
                              ↓
┌─ Step 4 风险审核（★必须全部通过★）───────────────────────┐
│  Risk Control 清单 9 项逐条校验                          │
│  通过 → Step 5 / 不通过 → 立即改写                       │
└────────────────────────────────────────────────────────────┘
                              ↓
┌─ Step 5 发布 ─────────────────────────────────────────────┐
│  - 工具: baoyu-post-to-weibo（OAuth） / weibo-cli（草稿）│
│  - auto_publish=false 时只保存草稿                       │
│  输出: post_url + post_id + timestamp                    │
└────────────────────────────────────────────────────────────┘
```

## 3. 输入

```yaml
topic:                          # 必填
  type: string
  example: "雅思考试题型分布"

target_audience:                # 选填
  enum: [zero_basics, intermediate, advanced]
  default: zero_basics

post_format:                    # 选填
  enum: [long_text, single_image, multi_image, article]
  default: long_text

auto_publish:                   # 选填
  type: boolean
  default: false                # 默认只生成草稿

publish_time:                   # 选填 HH:MM
hashtags:                       # 选填，自定义 + 系统推荐合并
```

## 4. 执行步骤

| Step | 动作 | 关键产物 |
|------|------|---------|
| 1 | 选题与知识抽取 | key facts 清单 |
| 2 | 内容生成 | Markdown 草稿 + 配图建议 |
| 3 | 微博适配（前 2 行 hook + emoji + 标签） | 微博原生内容 |
| 4 | Risk Control 9 项审核 | 通过 / 需修改 |
| 5 | 发布（auto_publish=true 时） | post_url + post_id |

**Risk Control 9 项**：营销承诺 / 虚假提分 / 作弊暗示 / 绝对化用语 / 违规标签 / 数据准确性 / 平台规则 / 版权合规 / 诱导互动。

## 5. 输出结果

**控制台输出**：
```
=== Weibo IELTS Content Agent ===

📌 Topic: 雅思考试题型分布
🎯 Audience: zero_basics
📝 Format: long_text

--- 生成的草稿 ---
[Title] ...
[Content] ...
[Hashtags] #雅思 #IELTS #雅思干货 #雅思备考
[Image Suggestion] ...
[Risk Control] ✅ 通过 — 9/9 项全部合规

--- 发布结果 ---
[Published] post_url=https://weibo.com/<uid>/<mid>
```

**文件输出**：
```
drafts/
├── {topic-slug}-{YYYY-MM-DD}.md    # Markdown 草稿
└── {topic-slug}-{YYYY-MM-DD}.json  # 结构化数据 + publish_metadata
```

## 6. 使用场景

- 雅思教育账号的**周期性内容生产**
- 知识科普类内容的**合规化批量生成**
- 作为「去营销化 + 数据溯源」内容模式的参考实现
- 评估 Risk Control 9 项清单的可推广性

## 7. 内容生成规则（节选）

**标题规则**：
- ✅ 数字型 / 痛点型 / 揭秘型
- ❌ 警告型（避免营销感）
- 长度 15-25 字，上限 30 字
- ❌ 禁用：「保过」「一次过」「提分神器」「裸考 7+」「稳过 7 分」

**正文结构**：
- Hook（1-2 句引入）→ 正文（3-5 分点，每点 80-120 字）→ 总结（1-2 句）→ 互动（开放式提问）
- 单段 ≤ 3 行，总字数 200-500 字

**标签策略**：
- 学科大类 1-2 个 + 学科细分 1-2 个 + 内容形式 1 个 + 情绪/场景 0-1 个
- 总标签 3-5 个最佳
- ❌ 禁用：`#雅思保过` `#雅思7分` `#雅思速成`

## 8. 安全约束（节选）

- 风险审核不通过时，**宁可不发也不发错**
- 同一文案被 Risk Control 退回 ≥ 3 次 → 暂停并提示人工介入
- 涉及预测类内容 → 必须人工二次确认
- 数据点必须标注来源（剑桥雅思真题 / IELTS 官方指南 / Band Descriptors）