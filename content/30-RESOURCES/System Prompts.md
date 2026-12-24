---
uid: 20261208103917
title: System Prompts
aliases:
  - T-System Prompts
  - System Prompt
  - 系统提示词
description: 应用开发者在对话之外单独提供、每次请求重发、用来设定模型角色与行为规则的常设指令
tags:
  - AI
  - 术语
  - 提示词
date-created: 2026-12-08
date-modified: 2026-12-08
content-type: term
up: "[[提示词工程]]"
---

## 术语：System Prompts

> 主题：#AI/上下文工程

### 定义

System Prompts（系统提示词，也作 system message、developer message、system instructions）是应用开发者在对话轮次之外单独提供的一段常设指令：它在每次请求中随消息一起送入模型，设定助手的角色、行为规则、语气与输出格式；它不属于任何一轮用户输入，通常也不显示在聊天界面上。模型本身无状态，因此这段文本必须在每一次请求里重新发送，并计入该次的输入 token。

各厂商放置的位置不同：OpenAI 用 `developer` 消息（或 Responses API 顶层的 `instructions`），Anthropic Messages API 用顶层 `system` 参数，Gemini API 用 `system_instruction`。名称不统一，职责相同——把「对所有请求都成立的规则」与「本轮才有的任务和数据」分开。OpenAI 的提示词指南给出的分工是：整体语气或角色要求放系统消息，具体任务细节与示例放用户消息。

定义依据为三家厂商的官方 API 文档，链接见文末「外部资料」。

### 边界

以它为宿主的能力，不等于它自己的能力。下表逐项写清归属，避免把相邻机制收进本术语的外延：

| 能力 | 实际归属 | 与本术语的关系 |
|:---|:---|:---|
| 冲突时哪条指令胜出 | 模型的指令层级与训练 | 依赖：系统或开发者层排在用户层之前是优先级，不是由这段文本自己裁决 |
| 跨会话记住事实 | 应用侧的记忆与外部存储 | 只是每次重放的文本，模型不因它产生持久状态 |
| 工具的声明、执行与权限拦截 | [[Harness]] | 宿主：它承载工具说明与调用规则，实际执行由 harness 完成 |
| 权限、密钥、数据访问控制 | 应用代码 | 不是安全边界：指令可被提示词注入绕过，也可能被用户套出，机密不应写在这里 |
| 当轮的任务、数据与示例 | 用户消息（user message） | 同一次请求里的另一个角色，内容分工不同 |
| 能力的完整正文与参考资料 | [[渐进披露]] | 依赖：常驻的往往只是能力清单与触发条件，正文按需加载 |
| 上下文预算与输入费用 | [[上下文窗口]] | 占用：每次请求都计入输入 token；改动它会让已缓存的前缀失效 |

### 跨学科含义

- 在 LLM API 中：它是一个请求字段或消息角色。每次重发意味着固定成本；把稳定内容放在请求开头才能命中提示词缓存。OpenAI 的文档还区分了两种位置——可复用规则放 `developer` 消息并置于输入开头，仅当前请求生效的指令放顶层 `instructions`，后者在用 `previous_response_id` 串联轮次时不会自动沿用。
- 在 Agent 与 [[Harness]] 中：它是会话的行为基线，角色、工具策略、输出契约都从这里定；`AGENTS.md`、`CLAUDE.md` 这类文件是它的外部载体。改它等于改整段会话的默认行为，因此适合按代码一样做版本管理与评测，见 [[提示词工程最佳实践]]。
- 在提示词工程中：官方建议把语气与角色放系统层、把任务细节与少样本示例放用户层；两者冲突时，模型被训练为优先遵循开发者层，OpenAI 的评测指南把「用户提示词与系统提示词冲突时是否仍遵循系统提示词」列为指令遵循的评测项。
- 在安全工程中：它处在指令层级的开发者层，但只是软约束。提示词注入与提示词泄漏说明它既不能充当权限边界，也不适合存放密钥；权限、支付、数据访问一类的硬约束必须在代码里执行。

### 知识图谱

- **上位**：[[提示词工程]] — 它是提示词工程按消息角色切分出的一个具体对象
- **相关**：
	- [[上下文窗口]] — 每次请求都占用窗口预算，长度直接决定留给对话与资料的空间
	- [[渐进披露]] — 能力清单留在系统提示词、完整正文按需加载，是控制其长度的主要手段
	- [[Harness]] — Agent 里由 harness 组装并注入这段文本，且负责它声明的工具
	- [[提示词工程最佳实践]] — 怎么写、怎么版本化与怎么评测的操作侧
	- [[系统提示词示例]]
- **外部资料**
	- [OpenAI：编写提示词](https://platform.openai.com/docs/guides/prompting) — 系统消息放语气与角色、用户消息放任务细节；提示词按应用代码管理
	- [OpenAI：提示词缓存](https://platform.openai.com/docs/guides/prompt-caching) — `developer` 消息与顶层 `instructions` 的位置、缓存前缀与跨轮沿用规则
	- [Anthropic：使用 Messages API](https://platform.claude.com/docs/zh-CN/build-with-claude/working-with-messages) — 顶层 `system` 字段与对话中途的 `role: "system"` 消息
	- [Google：文本生成（Gemini API）](https://ai.google.dev/gemini-api/docs/text-generation?hl=zh-cn) — `system_instruction` 参数用于配置模型行为
