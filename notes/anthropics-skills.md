# 学习笔记：anthropics/skills

> 来源：[anthropics/skills](https://github.com/anthropics/skills)（Anthropic 官方 Agent Skills 仓库），整理于 2026-12-14。本文是自己的学习提炼，不复制原文。

## 一句话理解

Skill 是一个文件夹，用 `SKILL.md` 教 AI 按固定方法做一类任务；需要时再附脚本、参考资料和素材。它不是一次性提示词，而是可以反复触发、持续改进的工作方法。

## 最小结构

```text
my-skill/
└── SKILL.md
```

`SKILL.md` 以 YAML frontmatter 开头，`name` 和 `description` 必不可少。其中 `description` 最关键：AI 靠它判断要不要启用这个 skill，所以要同时写清它做什么、什么场景触发，最好带上用户可能说的关键词。

## 复杂 skill 怎么拆

```text
skill-name/
├── SKILL.md      # 触发说明和核心流程
├── scripts/      # 可重复执行的脚本
├── references/   # 按需读取的详细资料
└── assets/       # 模板、图片等素材
```

原则是渐进式披露：核心流程放 `SKILL.md`，细节放参考文件，AI 需要时再读，省上下文也好维护。

## 我的阅读顺序

1. `template/SKILL.md` — 最小模板，先看骨架。
2. `skills/brand-guidelines` — 最简单的完整例子，只有知识和规则。
3. `skills/frontend-design` — 纯指令如何改变输出质量。
4. `skills/mcp-builder` — 复杂 skill 如何拆成参考文档和脚本。
5. `skills/skill-creator` — 最后看，学怎么测试和优化自己的 skill。

## 对我的启发

第一个练习可以做 `github-manager` 一类的 skill：先确认仓库和分支状态、小步提交、改完读回验证、不可逆操作先确认。后来我们实际用的 `github-repo-steward` 就是沿着这个思路长出来的。
