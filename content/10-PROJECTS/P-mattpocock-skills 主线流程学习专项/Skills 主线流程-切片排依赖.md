---
uid: 20261224165007
title: Skills 主线流程-切片排依赖
aliases:
  - 主线流程-拆票
description: 主线第三段：切成带阻塞边的垂直切片，每张票能独立演示
tags:
  - AI编程
  - 学习专项
  - Skills
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> 这一段的产物是票据，票据的核心是**阻塞边**。原文要求把拆法摆给用户过一遍：粒度对不对、阻塞边是否只连真正挡住它的票、要不要合并或再拆。

## 这一段判什么

能否切成带阻塞边的垂直切片，先后顺序与依赖边是否自洽。

判错的代价：切成水平大块或错连阻塞边；在实现中途卡住或返工时暴露。

## 读什么

依据：仓库 `skills/engineering/to-tickets/SKILL.md`。灰链即待写清单，不标「待写」。

- [[垂直切片]] — 每片贯穿 schema / API / UI / 测试各层，能独立演示，且小到装进一个全新上下文窗口
- [[阻塞边]] — 每张票声明谁挡住它；无阻塞的票可立即开工，这条边决定并行度
- [[expand–contract]] — 宽重构是垂直切片的例外：先并存新旧、再分批迁移调用点、最后删旧形式，全程保持 CI 绿
- [[验收标准]] — 票内 checkbox；若在实现起点就已成立、或只能靠另一张票满足，它就不算验收标准
- [[prefactoring]] — 先让改动变容易，再做容易的改动；预重构排在票之前
- [[frontier]] — 同一词在拆票里指「阻塞全部完成的那批票」，是并行开工的入口

## 自测

答不出就是没学：

1. 按 UI / API / schema 分层拆出来的票，为什么不能独立演示？
2. 一次重命名波及上千调用点，为什么塞不进垂直切片？expand–contract 的三段各是什么？
3. 一条验收标准在开工前就已经成立，这条票关闭时证明了什么？
4. 阻塞边连多了会怎样？连少了又会怎样？

## 外部真值

[to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) 垂直切片四条规则、宽重构例外与两种发布形态原文
