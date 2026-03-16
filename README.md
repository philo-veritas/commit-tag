# commit-tag

Claude Code Skill：分析改动，生成中文 git commit message，并通过 `Co-Authored-By` trailer 标记代码作者（AI / Human）。

## 安装

```bash
# 方式一：symlink 到 skills 目录
ln -s /path/to/commit-tag ~/.claude/skills/commit-tag

# 方式二：直接复制
cp -r /path/to/commit-tag ~/.claude/skills/commit-tag
```

## 使用

在 Claude Code 中：

```
/commit-tag          # 交互式选择作者类型
/commit-tag --ai     # 标记为 AI 编写
/commit-tag --human  # 标记为人类编写
```

也可以用自然语言触发："提交代码"、"commit"、"帮我提交"。

## 核心机制

- AI commit 追加 `Co-Authored-By: AI-Agent <ai@noreply>` trailer
- 人类 commit 不追加任何 trailer
- commit message 使用中文，遵循 [Conventional Commits](https://www.conventionalcommits.org/) 格式

## 智能暂存

Skill 不会盲目 `git add -A`，而是按以下优先级决定提交范围：

1. **已暂存文件优先** — 尊重用户手动 `git add` 的选择
2. **会话上下文推断** — 根据当前会话中讨论和修改过的文件判断
3. **全量提交兜底** — 仅在无法判断时使用

多主题改动时会建议拆分 commit。提交前自动检查并排除敏感文件（`.env`、`*.key` 等）。

## 项目结构

```
├── SKILL.md    # Skill 定义（触发条件、流程、规则）
├── CLAUDE.md   # Claude Code 项目指引
└── README.md
```

## License

MIT
