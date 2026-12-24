---
uid: 20261224165011
title: Skills 主线流程-改环境
aliases:
  - 主线流程-改环境
description: 主线第六段：retro 的交付物是代理环境的改动建议，不是代码修复
tags:
  - AI编程
  - 学习专项
  - Skills
content-type: record
up: "[[mattpocock-skills 主线流程学习专项]]"
url: https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md
date-created: 2026-12-24
date-modified: 2026-12-24
---

> 原文第一句就定了交付物：**建议改进编码代理的环境**。七类候选里没有「修 bug」这一项——拿 retro 修代码会与 code-review 重叠，也阻止不了同类错误再犯。

## 这一段判什么

这次踩的坑该归因到环境（导航、自动检查、标准、工具）还是纯人为失误，改哪一处最值。

判错的代价：环境缺口不修，同类错误下次重犯；乱改环境配置则污染后续每一次改动。

## 读什么

依据：仓库 `skills/engineering/retro/SKILL.md`、`skills/productivity/writing-for-agents/SKILL.md`。灰链即待写清单，不标「待写」。

- [[机械性违规落成确定性检查]] — 固定语法模式、禁用 API 一律进 linter 或钩子；`CODING_STANDARDS.md` 只留给工具无法判定的判断类
- [[规范交给审查代理]] — 实现代理上下文压力最大，审查代理拿到 diff 无需探索；新规则交给压力最小的那一侧
- [[AGENTS.md 只放导航指针]] — 它每次会话都进上下文，每多一条指令都压低其余每一条的分量
- [[无护栏本身是发现]] — 没有 pre-commit 钩子也没有 CI 跑 lint 的仓库，是一次长期错失的机会，不是中性默认
- [[no-op 指令]] —  steering 文件里不改变代理行为的指令，清单越大越该查
- [[工具经济]] — 昂贵的工具调用与 token 低效的自定义工具，也是改进候选

## 自测

答不出就是没学：

1. 为什么 retro 的交付物不是代码修复？它和 code-review 的分工在哪？
2. 一条「禁止直接 import 某模块」的规则，该写进 `CODING_STANDARDS.md` 还是做成检查？为什么？
3. 为什么新规则该交给审查代理，而不是写进每次会话都加载的 `AGENTS.md`？
4. 仓库没有 pre-commit 钩子、CI 也不跑 lint——这算不算一条发现？为什么不是中性状态？
5. 七类候选里，哪几类指向「代理找不到信息」而不是「代理做错了」？

## 外部真值

[retro](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md) 七类候选与「实现 vs 审查」分工原文 · [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) steering 文件的写法口径
