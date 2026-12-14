---
name: github-idea-scout
description: 从 GitHub 发现值得学习的热门项目和产品 idea 时使用，包括每周 GitHub 热门简报、查看 Trending、按主题寻找 Agent Skills 或 AI Agent 项目、评估一个仓库为什么热门，以及把热门项目缩小成一周能完成的小实验。用户说想从 GitHub 获得 idea、看看大家在做什么、做一份热门简报时，优先使用这个 skill。
---

# GitHub Idea Scout

目标：不追逐总星标榜，而是找到最近真正有人在用、解决真实痛点、并且能转化成自己小实验的项目。

## 个人偏好（可 fine tuning）

- 关注主题：Agent Skills、AI Agent、MCP、用 Agent 管理 GitHub
- 语言：中文简报，适合 GitHub 新手
- 每期数量：5 个项目
- 输出落点：聊天简报，并可整理进 agent-skills-lab 的 notes 或 experiments
- 排除：纯营销榜单、没有实际代码或文档的项目、明显刷星或无法核实描述的项目

之后根据用户反馈调整主题、数量、深度和排除项，并把调整记录到实验复盘里。

## 检索方法

1. 看 GitHub Trending，记录今天或本周大家在关注什么。
2. 按主题搜，例如 `topic:agent-skills`、`topic:ai-agents`、`topic:mcp`。
3. 用最近创建加高星筛新爆火项目，例如 `created:>YYYY-MM-DD stars:>500 topic:agent-skills`，日期取最近 30 天。
4. 搜具体 skill 时用 `filename:SKILL.md 关键词`，并优先看官方和大集合仓库。
5. 避免只按总星标排序，总星标只能说明历史积累，不能说明最近趋势。

## 筛选标准

每个候选项目都要回答：

- 它解决谁的什么痛点？
- 为什么是现在热门，而不是以前？
- 最近是否有提交、Issue 或真实使用证据？
- 许可证是什么，能不能学习和复用？
- 是否带脚本、hooks 或 MCP server，安装前需要审查什么？
- 能不能缩小成一周内完成的小实验？

证据不足时明确标注未知，不编造星标、功能或用户评价。

## 输出格式

每期简报包含 5 个项目，每个项目写清：

- 项目链接和星标
- 做什么，一句话说清
- 为什么最近热门
- 我能学什么
- 一周小实验建议

最后给出本周最推荐深入看的一个项目，并说明理由。结尾问用户要不要把其中一个变成 agent-skills-lab 的实验或笔记。

## 安全边界

- 纯 SKILL.md 相对安全；带 scripts、hooks、MCP server 的项目相当于软件，安装或运行前必须审查。
- 不直接运行陌生仓库的脚本，不把令牌或私密资料发给第三方项目。
- 引用他人内容时标注来源和许可证，不复制大段原文。

## 迭代记录

- v0.1：从每周 GitHub 热门简报需求出发，先固定检索、筛选和输出格式，之后按使用反馈 fine tuning。
