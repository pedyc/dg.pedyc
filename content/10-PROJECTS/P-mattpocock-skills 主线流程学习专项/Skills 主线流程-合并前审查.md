---
uid: 20261224165010
title: Skills 主线流程-合并前审查
aliases:
  - 主线流程-审查
description: 主线第五段：Standards 与 Spec 两轴并行各判各的，结论不合并重排
tags:
  - AI编程
  - 学习专项
  - Skills
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> 原文有一节专门解释「为什么两轴」：符合规范但做错事、做事对但违反约定，这两种改动都存在。**分开报告是为了不让一轴盖住另一轴**，所以第 5 步明令不得合并或重排。

## 这一段判什么

Standards 与 Spec 两轴各判各的；每条发现能回指它引用的规则或规格行。

判错的代价：把漏做的需求或违反约定的改动放行；合并或上线后才暴露，回滚代价高。

## 读什么

依据：仓库 `skills/engineering/code-review/SKILL.md`。灰链即待写清单，不标「待写」。

- [[两轴审查]] — 两个子代理并行、各自全新上下文，报告并列呈现，不合并不重排
- [[气味基线]] — 仓库没写标准时也有话可说；仓库明文规范永远覆盖它，且每条气味永远只是判断项
- [[规格缺失时 Spec 轴跳过]] — 找不到来源规格就声明「no spec available」，不从 diff 反推需求
- [[固定点]] — 先确认 ref 能解析、diff 非空，再派子代理；坏 ref 不该在两个子代理里才失败
- [[发现是待核实的假设]] — 报告可能引错位置或夸大影响，采信前回查它引的那条规则或规格行

## 自测

答不出就是没学：

1. 一个改动可以 Standards 通过而 Spec 失败吗？反过来呢？各举一例。
2. 汇总时为什么明令不许合并两轴结论、不许跨轴选一个最严重的？
3. 仓库没写任何规范文件，Standards 轴是不是就无话可说？为什么？
4. 找不到规格时，为什么不能从 diff 反推需求？
5. 为什么固定点要先验证，再派子代理？

## 外部真值

[code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) 五步流程、十二种气味基线与「Why two axes」原文
