---
uid: 20261224165009
title: Skills 主线流程-实现与提交
aliases:
  - 主线流程-实现
description: 主线第四段：在约定好的接缝上红绿推进，止于提交，不关票
tags:
  - AI编程
  - 学习专项
  - Skills
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> `implement` 原文只五句：取票、在约定接缝上调 tdd、常规跑类型检查与单测、末尾跑全量、提交后调 code-review。**它不关票、不勾验收项**——收尾是提交，不是结单。

## 这一段判什么

是否在事先约定的接缝上按红-绿推进，每一片是否小到可单独回退。

判错的代价：跳过失败测试、接缝漂移；在审查时暴露，漏掉则在线上或下一个人手里暴露。

## 读什么

依据：仓库 `skills/engineering/implement/SKILL.md`、`skills/engineering/tdd/SKILL.md`。灰链即待写清单，不标「待写」。

- [[红绿循环]] — 先写失败的测试，再写刚好让它通过的代码；不预判后续测试
- [[重构不属红绿循环]] — 原文明确把重构划归审查阶段，不在实现循环里做
- [[接缝未约定时 tdd 退化]] — `implement` 只说「where possible」；接缝没定过，tdd 就静默退化成直接写代码
- [[实现期不重开上游决定]] — 重新设计会让 Spec 轴失去对照基准
- [[提交不等于关票]] — 误以为提交就是收尾，依赖链会在板上永久卡住

## 自测

答不出就是没学：

1. 规格和开工都没约定接缝，`implement` 调 tdd 会发生什么？为什么不会报错？
2. 为什么重构被划到审查阶段，而不是红绿循环里？
3. `implement` 提交之后做什么？它不做的是什么？
4. 一次实现里顺手重开了一个上游决定，Spec 轴为什么就失效了？

## 外部真值

[implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md) 五步原文 · [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md) 循环三条规则与四种反模式
