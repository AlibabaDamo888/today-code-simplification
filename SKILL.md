---
name: code-simplification
description: "在不改变行为的前提下简化代码：去重复、削嵌套、起好名、删死代码，让代码好读好维护。用户说「帮我把这段代码简化」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Edit"
---

# code-simplification（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：代码能跑但难读、难改
- **用**：重构一段绕来绕去的逻辑
- **用**：评审时看到多余复杂度
- **不用**：改功能或修 bug（会变行为）
- **不用**：压行数、玩技巧式短写

## 怎么做

1. 先确认行为基线：有没有测试，没有就让用户确认可接受的验证方式。
2. 读目标代码，标出：重复分支、深层嵌套、含糊命名、死代码、过度抽象。
3. 一次只做一种简化，改完对一遍行为；有测试就跑测试。
4. 列出改了什么、为什么不会变行为。

## 规则

- 行为不变是硬前提；拿不准就停手问。
- 不为少几行牺牲可读性（不玩三元套嵌、不删显式命名）。
- 不改公共 API 签名。
