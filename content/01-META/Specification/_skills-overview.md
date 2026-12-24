---
uid: 202606121400
title: _skills-overview
aliases: []
tags:
  - 方法论
  - llm-wiki
date-created: 2026-06-12
date-modified: 2026-11-27
content-type: article
up: "[[llm-wiki-schema]]"
---

## Skills 概览

本库 6 个本地 skill，按 PARA 分层组织，职责互不重叠。

> [!important] 两条必须遵守的义务，住在本文件
> **创建或重写笔记一律走 `obsidian-note-local`**，它内部会同步 `wiki-index` / `sync-state`。跳过它就会留下不同步的索引。
>
> **改过任何 `SKILL.md` 之后同步本文件**：版本号、description、分层归属、总览表与计数。这条原来只写在 `CLAUDE.md`，而 WorkBuddy 不加载那个文件，所以搬到这里——规则要住在被约束对象旁边。

### 三层架构

| 层 | Skill | 版本 | 职责 | 操作范围 |
|---|---|---|---|---|
| **创建层** | `obsidian-note-local` | v3.3.1 | 创建/更新笔记 + 挂载父页面 + 同步元数据 + 评估 + 核查 | 内容页 + 父页面 + 01-META |
| **元数据层** | `wiki-sync-local` | v3.2.0 | 维护 wiki-index、suggest-log、sync-state（wiki-index 格式遵守 `_wiki-index-format`；不写 wiki-log） | 仅 `01-META/` |
| | `content-evaluator-local` | v1.2.0 | 健康检查（lint），含 content-type 模板对比 | 全库只读 |
| | `content-verifier-local` | v1.1.0 | 内容质量核查，按模板章节对比 | 指定笔记 |
| **内容层** | `llm-wiki-local` | v1.0.0 | ingest / query / lint / graph | 内容页 |
| | `learning-project-local` | v1.2.0 | 为陌生领域起草学习专项：先判有生命周期还是扁平主题（链 / 排除项二选一）→ 列缺口 → 对库，缺的读物留灰链；骨架固定 `template_learning_project` | 起草期只读库外；落盘委托创建层 |

### 调用流程

```mermaid
flowchart LR
    A[/obsidian-note-local v3/]
    A --> B[创建笔记 + 挂载父页面]
    A --> C[wiki-sync-local]
    A --> D[content-evaluator-local]
    A --> E[content-verifier-local]
    B -.-> F[(内容页)]
    C -.-> G[(01-META)]
    H[/learning-project-local v1/] -->|落盘委托| A
```

```bash
obsidian-note-local → 创建 + 挂父页面 + 同步 + 评估 + 核查（一键完成）
learning-project-local → 起草完交给 obsidian-note-local，不自己写文件
```

### 各 skill 详解

#### obsidian-note-local

**用途**：一键创建/更新笔记全流程。支持两种模式：

```bash
# 创建模式
/obsidian-note-local create concept "闭包"
/obsidian-note-local create question "如何进行代码重构？"

# 更新模式
/obsidian-note-local update 30-RESOURCES/闭包.md "新的内容"
```

**做了什么**：
1. 按 content-type 读取对应模板，生成/修改笔记
2. 读取 `up` 字段，更新父页面引用
3. 内部调用 `wiki-sync-local`：更新 wiki-index、sync-state
4. 内部调用 `content-evaluator-local`：评估笔记健康度
5. 内部调用 `content-verifier-local`：核查内容质量（create 用 light，update 用 full）

---

#### wiki-sync-local

**用途**：维护系统元数据层。手动触发（创建/删除笔记后）或自动触发（会话启动时检测 git 变更）。

**手动模式**：

```bash
/wiki-sync-local create "30-RESOURCES/MOC-Angular面试题.md"
/wiki-sync-local delete "30-RESOURCES/某页面.md"
```

**做了什么**：
1. 更新 `wiki-index.md`（添加/移除条目）
2. 更新 `wiki-sync-state.json`
3. git commit 状态文件

**不做什么**：不修改任何内容页；**不写 `wiki-log.md`**（该文件冻结于 2026-10-27，变更与决策记录改记库根 `.workbuddy/memory/YYYY-MM-DD.md`）。

---

#### llm-wiki-local

**用途**：知识库内容工作流。四个子路由：

| 路由 | 触发词 | 职责 |
|---|---|---|
| ingest | 消化、整理、添加笔记 | 将 atomic 整合到 wiki 层 concept/moc |
| query | 查询、关于 XX | 基于知识库回答问题 |
| lint | 检查知识库、健康检查 | 执行健康度检查（委托 content-evaluator） |
| graph | 图谱、关联 | 分析知识网络结构 |

```bash
/llm-wiki ingest "消化新的 atomic 笔记"
/llm-wiki query "闭包是什么？"
/llm-wiki lint full
/llm-wiki graph
```

---

#### content-evaluator-local

**用途**：执行 `_lint-rules.md` 定义的健康检查。

```bash
/content-evaluator-local full
/content-evaluator-local light
```

**检查维度**：
- 矛盾检测
- 孤儿页面
- 概念缺口
- 过时断言
- 索引一致性

---

#### content-verifier-local

**用途**：逐层核查单篇笔记质量。

```bash
/content-verifier-local "30-RESOURCES/闭包.md"
```

**检查维度**（由浅到深）：
1. 模板完整 — frontmatter、章节结构
2. 知识网络 — 引用是否正确、双向链接
3. 逻辑正确 — 断言是否准确
4. 内容覆盖 — 是否有明显缺口

---

#### learning-project-local

**用途**：为一个陌生领域起草学习专项。**只管起草与验收，不自己写文件**——写完交给 `obsidian-note-local`，否则索引不同步。

**产物三件**：判定链（范围）、成功标准（验收）、`读什么` 节里带灰链的清单（判断缺口）。灰链不是笔记，也不裁定体裁；标题语法决定将来落成 `atomic` / `term` / `concept`，优先命题句。骨架固定 `template_learning_project`，不再二选一；结果外在他处的专项不属本 skill 触发范围。

```bash
/learning-project-local "分布式缓存" 锚点=课纲某份
/learning-project-local "Agent 工程" 锚点=某 JD 的能力项
```

**为什么值得独立成 skill**：它的价值不在步骤内容，在**信息到达的顺序**。Truth 文档是整篇读进去的，「此刻还不许看库」这种约束，文档表达不了；skill 在任务被识别时注入，先于任何探索，才能真的拦住。

**三道闸**（违反顺序 = 白做）：

| 闸 | 能看什么 | 不能看什么 |
|:--|:--|:--|
| G1 画链 | 领域名、锚点 | 库内任何文件 |
| G2 列缺口 | 同 G1 | 库；也不能看 G1 的结果 |
| G3 对库 | 全库 | —— |

**验收**：`check_criteria.py --todo` 的灰率（冷领域 40% 以上正常，低于 20% 说明又照库列了）；`validate_meta --all` / `--links`。

**实测背景**（2026-11-10）：四篇在用专项共 46 条读物链，灰的只有 2 条（4.3%）。灰链为 0 不是完备，是清单被库约束过的痕迹——详见 `Truth/project 设计`「读什么：断链即待写」。

---

### 相关文档

- `llm-wiki-schema.md` — 知识库工作流整体架构
- `_ingest-rules.md` — ingest 工作流详细规则
- `_lint-rules.md` — lint 工作流 + 分析脚本
- `_content-type-rules.md` — 已废弃（DEPRECATED），定义见 [[笔记类型规范]]
- `_query-rules.md` — query 工作流
- `_sync-rules.md` — sync 工作流
- `_anki-sync-rules.md` — Anki 集成规则（卡片来源、格式、同步工作流）
- `_wiki-index-format.md` — wiki-index 索引格式规范
