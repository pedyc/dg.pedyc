---
uid: 20261224165006
title: Skills 主线流程-规格定稿
aliases:
  - 主线流程-规格
description: 主线第二段：把已有对话收束成一份可验收的规格，不许出现新决定
tags:
  - AI编程
  - 学习专项
  - Skills
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> `/to-spec` 原文第一句就是「不要访谈用户，只综合你已经知道的」。**它是收束，不是补问**——规格里出现会话中从未说过的决定，就是这一段的缺陷。

## 这一段判什么

已有对话能否收束成一份可验收的规格：动哪些模块、明确不做什么、验收依据是什么。

判错的代价：规格含糊或范围膨胀；到合并前审查的 Spec 轴才发现实现对不上源头。

## 读什么

依据：仓库 `skills/engineering/to-spec/SKILL.md`、`skills/engineering/tdd/SKILL.md`。灰链即待写清单，不标「待写」。

- [[测试接缝]] — 规格落笔前就要与用户确认接缝；优先复用已有接缝、取最高的那个、理想数量是一个
- [[ready-for-agent 标签]] — 贴上它表示无需再分诊，不等于授权代理把整份规格一次做完
- [[规格只收束已做的决定]] — 不访谈、只综合；未经盘问的取舍进了规格，再没人质疑它
- [[规格不写文件路径与代码片段]] — 它们过期极快；唯一例外是原型产出的、能比散文更精确编码决定的片段
- [[Out of Scope]] — 规格模板里的固定一节，是范围在文档里的落点
- [[跳过规格]] — 能装进一个上下文窗口的变更硬走流程，只多出一次综合失真

## 自测

答不出就是没学：

1. `to-spec` 为什么明令不访谈用户？它和上一段的盘问怎么分工？
2. 接缝为什么必须在规格阶段定，而不是留到实现时再说？理想接缝数是几个？
3. 规格里写死文件路径会怎样？为什么原型片段是例外？
4. `ready-for-agent` 贴上之后，代理拿到的是什么？它不授权什么？

## 外部真值

[to-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md) 规格模板七节与接缝规则原文 · [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md) 接缝的定义与「未确认的接缝不写测试」
