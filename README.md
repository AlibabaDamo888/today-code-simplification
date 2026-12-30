# today-code-simplification

```yaml
skill: code-simplification
repo: https://github.com/AlibabaDamo888/today-code-simplification
for: Today (todayai.cn) local skill
category: coding
what: "在不改变行为的前提下简化代码：去重复、削嵌套、起好名、删死代码，让代码好读好维护。"
use_when:
  - "代码能跑但难读、难改"
  - "重构一段绕来绕去的逻辑"
  - "评审时看到多余复杂度"
not_for:
  - "改功能或修 bug（会变行为）"
  - "压行数、玩技巧式短写"
triggers:
  - "帮我把这段代码简化"
  - "这函数太绕了"
  - "重构一下让它好读"
skill_path: ~/.today/skills/user/code-simplification/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-code-simplification.git ~/.today/skills/user/code-simplification
commands:
  - "读 references/upstream-skill.md 看五原则原文"
input: "一段代码或文件路径"
output: "简化后的代码 + 改动理由清单"
runtime: "纯提示词"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-code-simplification.git ~/.today/skills/user/code-simplification
```

给它文件或代码段说「简化这段，行为别变」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
