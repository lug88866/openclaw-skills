# OpenClaw Skills

> **A curated collection of AI Agent skills for end-to-end content publishing automation across Chinese knowledge platforms.**

[![Platforms](https://img.shields.io/badge/Platforms-6-blue?style=flat-square)](#supported-platforms)
[![Architecture](https://img.shields.io/badge/Architecture-Skill--Based-success?style=flat-square)](#core-capabilities)
[![Automation](https://img.shields.io/badge/Automation-Browser--Driven-orange?style=flat-square)](#workflow-architecture)
[![Security](https://img.shields.io/badge/Security-Zero--Credentials-brightgreen?style=flat-square)](#security--privacy)
[![Privacy](https://img.shields.io/badge/Privacy-Local--Only-important?style=flat-square)](#security--privacy)

---

## 🎯 What is this?

**OpenClaw Skills** is a portfolio of production-tested AI Agent skills that automate content publishing workflows across Zhihu, Eefocus, 21IC, Toutiao, Weibo, and Yidian — six of the most influential Chinese knowledge and creator platforms.

Each skill is a self-contained, declarative specification that drives an AI Agent through a complete publish flow: from login-state detection, through rich-text editor input, to platform-specific publishing and result verification.

This is not a generic "auto-post bot". This is a **disciplined AI Agent product portfolio** — built around browser automation constraints, failure observability, and human-in-the-loop safety.

---

## 💡 Why this project matters

Most "auto-post" tools on GitHub stop at the proof-of-concept stage. They break the moment a platform changes its DOM, they leak credentials into repos, or they get banned because they bypass input events with `element.value = "..."`.

This project is different because it was designed from day one as an **AI Agent product**, not a script:

| Product Dimension | How this project delivers |
|---|---|
| **Constraint enforcement** | Strict `openclaw` profile lock — no profile switching, no cookie reset, no headless bypass |
| **Failure observability** | Every step emits a `failure_reason` enum — never silently retries, never loops on publish |
| **Human-in-the-loop** | Login gates preserved as the only manual step — no auto-register, no auto-password-fill |
| **Input authenticity** | `keyboard.type` only — no `clipboard.writeText`, no `element.innerHTML` mutation |
| **Composability** | Each skill follows an identical layered architecture — drop-in for any new platform |

If you are building AI Agents that touch the real web, the patterns in this repo will save you weeks of debugging.

---

## ✨ Core Capabilities

### 🌐 1. Browser Automation
A unified browser automation specification governs every skill in this collection. All seven skills share the same `openclaw` profile, the same input strategy, and the same failure-handling protocol.

**Stack:** OpenClaw browser tool · keyboard events · DOM selectors · contenteditable priority chain

### 📚 2. Multi-platform Content Publishing
Six end-to-end publishing flows across heterogeneous platform architectures:

- **Creator centers** with rich-text editors (Zhihu, Toutiao, Yidian)
- **Article platforms with file upload** (Eefocus — `.docx` + cover image + metadata)
- **Discuz-style BBS forums** (21IC — board navigation + category selection + auto-tag)
- **Feed-style social platforms** (Weibo — orange-anchor visual selection)

### 🔁 3. Workflow Orchestration
Each skill is structured as an explicit, deterministic workflow with discrete steps. Every step has:

- A single responsibility
- A verifiable success condition
- A typed failure enum

This is **agent orchestration**, not scripting. Skills can be triggered, inspected, and recovered mid-flight.

### 🧩 4. Skill-based Agent Architecture
Skills are declarative frontmatter + Markdown spec — not coupled to any specific runtime. The architecture composes cleanly into four layers:

```
Layer 4 — Platform-specific extensions (selectors, content types, upload strategies)
Layer 3 — Login-state detection (4 or 5 indicator heuristics)
Layer 2 — Editor input strategy (keyboard.type → execCommand → KeyboardEvent)
Layer 1 — Browser automation spec (profile lock, failure enum, file upload)
```

Adding a new platform means extending Layer 4 only. Layers 1–3 stay untouched.

---

## 🌐 Supported Platforms

| Platform | Skill | Content Type | Login Detection | Special Feature |
|---|---|---|---|---|
| **Zhihu** 知乎 | [`zhihu-auto-post`](./zhihu-auto-post/) | Article | 4 indicators | Standard rich-text editor |
| **Eefocus** 与非网 | [`eefocus-auto-post`](./eefocus-auto-post/) | Solution (with file) | 4 indicators | `.docx` + cover image upload + category cascade |
| **21IC** 21IC 论坛 | [`21ic-auto-post`](./21ic-auto-post/) | BBS Post | 4 indicators | Discuz-style multi-step + auto-tag + v1.2 auto-publish |
| **Toutiao** 今日头条 | [`toutiao-auto-post`](./toutiao-auto-post/) | Article | 5 indicators | Strict `keyboard.type` enforcement |
| **Weibo** 微博 | [`weibo-auto-post`](./weibo-auto-post/) | Short Post | 1 indicator (orange-anchor) | Visual-anchor selection, simplified login check |
| **Yidian** 一点资讯 | [`yidian-auto-post`](./yidian-auto-post/) | Article | 5 indicators | Hardened 5-step contenteditable input flow |

### ➕ Additional Skill

| Skill | Purpose |
|---|---|
| [`weibo-ielts-content`](./weibo-ielts-content/) | Knowledge content generation + API-based publishing for IELTS education, with 9-item Risk Control checklist |

---

## 🔄 Workflow Architecture

The canonical execution path for every browser-driven skill in this collection:

```
┌─────────────────────────────────────────────────────────────┐
│  INPUT                                                       │
│  - Fixed article (title + body)                              │
│  - Target platform URL                                       │
│  - Active openclaw profile session                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  SKILL WORKFLOW  (declarative, step-by-step)                 │
│  Step 0 — Browser init                                       │
│  Step 1 — Login-state detection  ◄─── ONLY human gate       │
│  Step 2 — Enter creator entry                                 │
│  Step 3 — Select content type                                │
│  Step 4 — Fill title + body (keyboard.type)                  │
│  Step 5 — Configure metadata                                 │
│  Step 6 — Publish                                           │
│  Step 7 — Verify result                                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  BROWSER AUTOMATION  (common spec)                           │
│  - openclaw profile lock                                     │
│  - keyboard.type / execCommand / KeyboardEvent              │
│  - contenteditable priority chain (P1 → P2 → P3)            │
│  - File upload via openclaw browser upload                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  PLATFORM PUBLISHING  (Layer-4 extensions)                   │
│  - Zhihu · Eefocus · 21IC · Toutiao · Weibo · Yidian         │
│  - Per-platform selectors, content types, success signals   │
└─────────────────────────────────────────────────────────────┘
```

**Key principle:** Layers are strict. A platform-specific bug never leaks into the browser automation layer. A login-detection bug never leaks into the input strategy layer.

---

## 🔒 Security & Privacy

This repo is **safe to publish publicly**. It contains:

- ✅ **No credentials** — no usernames, no passwords, no API keys
- ✅ **No cookies** — no session tokens, no auth headers
- ✅ **No private configuration** — no local paths, no `.env` files, no SSH keys
- ✅ **No real publishing data** — fixed fixture text only (e.g. `今天天气真好呀～`)

### What the skills explicitly forbid

| Forbidden Action | Why |
|---|---|
| `openclaw browser --browser-profile <other>` | Would break login-state isolation |
| `openclaw browser reset-profile` / `delete-profile` | Would erase authenticated session |
| `element.value = "..."` on contenteditable | Bypasses React/Vue event loop, breaks editor state |
| `clipboard.writeText()` → paste | Bypasses keyboard events, detectable by anti-automation |
| Auto-register / auto-fill mobile verification code | Out of scope; preserved as manual gate |
| Loop-clicking publish button | Avoids spam detection; one click, one wait |
| Matching historical posts to verify success | Avoids false positives from prior test data |

### What the skills explicitly require

- ✅ Force `openclaw` profile (no switching, no reset, no creation)
- ✅ Use `keyboard.type` for all text input
- ✅ Detect `contenteditable` before fallback
- ✅ Wait for human login (no timeout on manual gates)
- ✅ Verify via network response / toast / URL — never via history list

Full security audit: [`docs/security-scan-report.md`](./docs/security-scan-report.md)

---

## 📁 Project Structure

```
openclaw-skills/
│
├── README.md                              # This file
│
├── zhihu-auto-post/                       # Zhihu creator center
│   ├── SKILL.md                           # Skill definition
│   ├── workflow.md                        # Detailed workflow spec
│   └── screenshots/                       # Empty placeholder
│
├── eefocus-auto-post/                     # Eefocus creator center (file upload)
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── 21ic-auto-post/                        # 21IC BBS forum (Discuz-style)
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── toutiao-auto-post/                     # Toutiao creator center
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── weibo-auto-post/                       # Weibo short post
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── weibo-ielts-content/                   # Weibo IELTS content generation
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── yidian-auto-post/                      # Yidian creator center
│   ├── SKILL.md
│   ├── workflow.md
│   └── screenshots/
│
├── common/
│   └── browser-automation.md              # Unified browser automation spec
│
└── docs/
    ├── architecture.md                    # Architecture + design decisions
    ├── screenshots-guide.md               # Screenshot contribution guide
    └── security-scan-report.md            # Full security audit report
```

---

## 🚀 Quick Start

Each skill is designed to be invoked directly through the OpenClaw runtime:

```bash
# From any OpenClaw session
@zhihu-auto-post    # Verify Zhihu auto-article capability
@eefocus-auto-post  # Verify Eefocus auto-solution capability
@21ic-auto-post     # Publish to 21IC BBS forum
@toutiao-auto-post  # Verify Toutiao auto-article capability
@weibo-auto-post    # Verify Weibo auto-post capability
@yidian-auto-post   # Verify Yidian auto-article capability
```

**Prerequisite:** The `openclaw` browser profile must be pre-authenticated on each target platform. Login state is persisted by OpenClaw automatically.

---

## 🧠 What this project demonstrates

For **AI Agent Product Managers** evaluating this repo:

| Capability | Evidence in this repo |
|---|---|
| **Constraint specification** | Every skill opens with a hard-constraints table — profile lock, headless ban, JS-mutation ban |
| **Failure taxonomy design** | Each skill ships with a typed `failure_reason` enum table (10–15 values) |
| **Human-in-the-loop design** | Login gates preserved as the only manual step across all 7 skills |
| **Cross-platform abstraction** | Layered architecture separates platform-specific code from shared spec |
| **Safety-by-default** | Anti-bypass rules (no clipboard, no headless, no auto-register) are first-class constraints |
| **Versioned evolution** | Skills ship semantic versions (v1.0 → v1.2) with changelogs visible in the spec itself |
| **Knowledge product framing** | `weibo-ielts-content` shows how to layer content-generation + risk-control on top of publishing primitives |

---

## 🗺️ Roadmap

- [ ] Add execution screenshots to each `screenshots/` directory
- [ ] Extend to more platforms (Baijiahao, CSDN Blog, Zhihu Column)
- [ ] Add post-publish callback / notification mechanism
- [ ] Multi-account profile isolation (subject to security spec revision)
- [ ] CI-based smoke test against a sandboxed platform mirror

---

## 📚 Further Reading

- [`docs/architecture.md`](./docs/architecture.md) — Layered architecture + 5 key design decisions
- [`docs/security-scan-report.md`](./docs/security-scan-report.md) — 8-rule security audit with 100% pass rate
- [`common/browser-automation.md`](./common/browser-automation.md) — Unified browser automation specification

---

## 🙏 Acknowledgements

- [OpenClaw](https://github.com/openclaw/openclaw) — the runtime that powers these skills
- Each target platform's creator center — for the UI surfaces these skills navigate