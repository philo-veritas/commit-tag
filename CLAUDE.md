# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

Claude Code Skill：生成 git commit message 并通过 `Co-Authored-By` trailer 标记 AI/Human 作者。

## 项目结构

- `SKILL.md` — Skill 定义文件（触发条件、流程、规则），是核心逻辑所在
- `scripts/commit-stats.sh` — AI/Human commit 统计脚本（独立工具，不属于 Skill 流程）

## 核心机制

- AI commit 追加 `Co-Authored-By: AI-Agent <ai@noreply>` trailer
- 人类 commit 不追加任何 trailer
- commit message 使用中文，遵循 conventional commits 格式（`type(scope): 描述`）

## 修改注意事项

- 修改 Skill 行为逻辑 → 编辑 `SKILL.md`
- `SKILL.md` 的 frontmatter（`allowed-tools`、`description`）影响 Skill 的触发和权限，改动需谨慎
