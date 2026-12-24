---
uid: 20261224165005
title: Skills 主线流程-需求盘问
aliases: [主线流程-盘问]
description: 主线第一段：把需求问成设计树，边问边把术语与决策落成文件
tags: [AI编程, 学习专项, Skills]
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> `/grill-with-docs` 本身只是一层薄壳：它连调 `grilling` 与 `domain-modeling` 两个技能。盘问由前者做，术语表与 ADR 由后者产出——**把「盘问留下了文件」当成这个命令的产出，是把两个技能的工作记在一个命令头上**。

## 这一段判什么

这次到底要解决哪个问题、边界在哪；说不清的术语与难解释的选择，是否当场固化进文件。

判错的代价：把错的问题做对——到规格评审或演示时才暴露「根本不是我想要的」。

## 读什么

依据：仓库 `skills/engineering/grill-with-docs/SKILL.md`、`skills/productivity/grilling/SKILL.md`、`skills/engineering/domain-modeling/SKILL.md`。灰链即待写清单，不标「待写」。

- [[设计树]] — 盘问把决策画成一棵树，每个决策分出挂在它下面的决策；不画树就会平铺问题清单，漏掉依赖
- [[frontier]] — 一轮只问前置条件已定的决策；同轮问题相互依赖时，整轮答案随后作废
- [[事实归 agent 查，决策归用户]] — 可从代码或环境查得的事实派子代理去查，抛给用户既耗轮次又越权
- [[术语表]] — `GLOSSARY.md` 术语当场落，不攒到收尾；它只装术语，不装实现细节
- [[ADR]] — 三条同时成立才建：难以逆转、脱离上下文令人意外、源于真实取舍；缺一条就不建
- [[bounded context]] — `GLOSSARY-MAP.md` 存在即多上下文，术语表按上下文分开放

## 自测

答不出就是没学：

1. 盘问结束、上下文清空之后，哪些东西还在文件系统里？哪些只存在于会话里？
2. 一个决策要落成 ADR，三条判据各是什么？只满足两条为什么不该建？
3. 用户说「这个状态字段先这样」，而代码里已有三种状态——这一轮该问用户，还是该先去查代码？
4. 为什么一轮里不能同时问两个互相依赖的问题？

## 外部真值

[grill-with-docs](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) 薄壳，只连调两个技能 · [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) 设计树与 frontier 的原文 · [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) 术语表与 ADR 的三条判据
