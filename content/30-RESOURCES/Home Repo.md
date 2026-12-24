---
uid: 20261207111653
title: Home Repo
aliases:
  - C-Home Repo
  - Home Repo Pattern
  - C-Harness-Home Repo
description: 一个仓库集中放 skills、AGENTS.md 与共享文档，并用指针指向其他仓库；agent 会话都从它启动
tags:
  - AI
  - Agent
  - 工程化
date-created: 2026-12-07
date-modified: 2026-12-07
content-type: concept
up: "[[Harness]]"
---

## 概念：Home Repo

> Home Repo 是一个只放 skills、AGENTS.md 与共享文档，并用一行行指针指向其他仓库的 git 仓库；所有 agent 会话都从它启动，需要哪个仓库就当场打开或 clone 哪个。

解决的核心痛点：项目跨多个仓库时，从其中一个仓库启动的 agent 只看得见这一个仓库。每个仓库于是各自复制一份 skill 与 agent 配置，副本逐渐漂移；规划一个跨仓库的功能，也拿不到全局视野。

**Home Repo 卖的不是「把代码放到一起」，而是把指导材料收成唯一一份**：代码、历史、remote 与 issue 全留在各自仓库，Home Repo 只持有「去哪找」这条信息。下面两条命题是它的前提，不是它的论据。

### 核心命题

- [[Agent 的 Context 是对 LLM 可见信息的动态选择，不是静态快照]]
- [[子代理的拆分标准是上下文边界，但第一问是「要不要拆」]]

顺序不能倒：第一条管上下文，说明「从哪启动」只给了 agent 一个默认可见范围，真正的 Context 仍是每轮选出来的——所以 Home Repo 靠的是可展开的指针，不是一个更大的目录。第二条管组织边界，说明多个工作单元并存时先要回答「要不要拆」；Home Repo 的答案是仓库不拆、只把指导材料集中。合起来才说明为什么是「指针」而不是「合并」。

### 运行机制

```mermaid
flowchart TB
    S[会话在 Home Repo 启动] --> A[加载 AGENTS.md]
    A --> P[Other Repos 指针：名称 / 本地路径 / clone 来源]
    P --> D{该路径上已有仓库}
    D -->|是| W[就地打开]
    D -->|否| C[clone 到指针指定路径]
    W --> R[按需读取该仓库自己的 AGENTS.md]
    C --> R
    R --> X[跨仓库改动在单次会话内完成]
```

指针是一行文本，格式固定为「名称（是什么）：本地路径。缺失时从 remote clone」。需要额外提示就写在同一行，例如「改它之前先读它的 AGENTS.md」。

内容分工是这套机制的另一半：

| 放进 Home Repo | 留在每个子仓库 |
|:---|:---|
| 跨仓库复用的 skills | 仓库自己的代码 |
| AGENTS.md，含指向每个仓库的指针 | 自己的 AGENTS.md、构建与测试命令 |
| 共享文档：编码规范、术语表、影响整个系统的决策 | 只讲这个仓库的文档 |
| 工具，例如连接外部服务的 CLI | 历史、remote、issue 跟踪 |

配套的搭建流程把材料分成四桶再决定去处：shared 与 duplicate 搬进 Home Repo（重复项只留最新的一份），repo-specific 留在原仓库，installed（来自已发布 skills 仓库或市场）保持安装状态不动。搬迁时在各子仓库另开本地分支删除副本，只在 Home Repo 提交。

### 关键区别

| 维度 | Home Repo | [[Monorepo]] | 用户级 `~/.claude/skills` | git submodule |
|:---|:---|:---|:---|:---|
| 代码是否合并 | 不合并，各仓库保留自己的历史与 remote | 合并进一个仓库 | 不涉及 | 不合并，作为子模块挂入 |
| 指导材料放哪 | 集中在 Home Repo，用 git 版本化 | 集中在仓库根 | 散在个人目录，不随项目走 | 随各仓库 |
| agent 从哪启动 | Home Repo | 仓库根 | 取决于当前工作目录 | 父仓库 |
| 适用前提 | 不能合并成 monorepo 时（公私仓库混合、团队不愿迁移） | 能统一成一个仓库时 | 单人、过渡期 | 5 到 10 个仓库的小规模 |

作者把用户级 skill 目录明确称为「过渡方案」：理想终态是所有人在项目里用同一份 skills，而 Home Repo 是一个项目，因此能被团队共享。submodule 在 5 到 10 个仓库时可用，但普通指针不用 submodule 就能做同样的事。

### 适用范围

- 适用场景
	- 项目跨多个仓库，且需要在一次会话里完成跨仓库改动
	- 公有与私有仓库混合，或团队不愿迁移到 monorepo
	- 团队共用一套 agent 配置：此时 Home Repo 本身就是被共享的那个东西
	- 在 CI 或 software factory 里把它放进沙箱，由它按需 clone 其他仓库
- 误用
	- 只有一个仓库：没有指针可写，收益为零
	- 能上 monorepo 却不用：合并代码仍是更完整的方案
	- 把子仓库的代码、构建命令搬进 Home Repo：那不是共享材料，搬走之后子仓库就无法独立工作
- 失效边界
	- 约 20 个仓库以内，一行一个指针够用；到几百个时，一个仓库一项决策太多，改为按业务域分成一个域一个文件、AGENTS.md 只指向这些文件（[[渐进披露]]）；到数千个仓库，skills 的消费者多到该改用 skills marketplace
	- 指针只解决「去哪找」：跨仓库的原子提交、权限、CI 仍归各仓库，Home Repo 不提供这些能力
	- 指针是手工维护的本地路径与 remote，机器换过、仓库搬过，它不会自己报错

### 批判

- 内在张力
	- 「shared / duplicate / repo-specific / installed」四分类靠人判，没有自动判据。判错的代价很安静：子仓库里留下过期副本，agent 读到的仍是旧习惯。
	- 集中一份也意味着不再有跨仓库的版本：作者在推文回复里明确说 skills 不做版本化，「就放在 Home Repo 里」。多仓库节奏不一致时，这是取舍而不是解法。
	- 会话起点成为单点：一切依赖「从 Home Repo 启动」。不同 harness 在会话开始时加载哪个文件并不一致，指针要放进实际会被加载的那一份，否则整套导航根本不生效。
- 社区追问（原帖回复区）
	- 共享知识如何不失效、跨项目差异要不要再放一份 per-project 配置（作者答「是，就是这么做的」）
	- git worktree 与权限设置下 agent 找不到 skills、部分 skills 不在 git 里
	- 与 dotfiles 仓库的职责差别：两者都在分发同一批配置，边界没有在原文里划清

### 知识图谱

- **上位**：[[Harness]] — 它是围绕 Agent 搭工程化体系时，指导材料与会话起点的一种布局
- **并列**：
	- [[Monorepo]] — 同为多仓库组织方式，一个合并代码，一个只留指针，可互替
	- [[Skills 最佳实践(Claude Code)]] — 同样回答 skills 怎么放，但对象是单个 skill 的写法与边界
- **相关**：
	- [[渐进披露]] — 仓库数上去之后，指针按业务域分组靠它收窄每次要做出的选择
	- [[AI Agent 与工具]] — 该专题的入口，本概念归在它的工程化体系一支
	- [[Agent]] — 会话起点决定它默认可见的范围
- **外部资料**
	- [The Home Repo Pattern — Matt Pocock, AI Hero](https://www.aihero.dev/the-home-repo-pattern) — 2026-11-12 更新；含四步搭建 prompt、导航指针写法、与 monorepo 及 submodule 的分界
	- [Matt Pocock 的推文（2026-11-12）](https://x.com/mattpocockuk/status/2120847219788308872) — 提出该模式的原帖，附约 9 分钟讲解视频；回复区有版本漂移、worktree、dotfiles 等追问
	- [Home Repo — AI Coding Dictionary](https://www.aihero.dev/ai-coding-dictionary/home-repo) — 官方词条；内容分工表与 20 / 数百 / 数千仓库的规模口径出自此处
