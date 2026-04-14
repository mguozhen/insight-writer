# insight-writer

一个 Claude Code Skill。

用一种特定的中文写作口吻，把原始信息——产品、架构、策略、硬件、商业逻辑——重新表达成别人愿意读下去的样子。

短句。金句密度。先破后立。分层揭示。

---

## 安装

```bash
mkdir -p ~/.claude/skills/insight-writer
curl -L https://raw.githubusercontent.com/mguozhen/insight-writer/main/SKILL.md \
  -o ~/.claude/skills/insight-writer/SKILL.md
```

或者直接 clone：

```bash
git clone https://github.com/mguozhen/insight-writer.git ~/.claude/skills/insight-writer
```

## 触发

在 Claude Code 里说：

- "帮我梳理一下 [内容]"
- "用这个口吻写一篇"
- "整理成可读的格式"
- "写个内部文章讲清楚 [主题]"

Skill 会自动加载。

## 它做什么

把以下几种东西写成结构化的中文洞察稿：

- 产品定位 / 硬件叙事
- 架构解释
- 策略备忘
- 投资人级思考
- 团队内部知识文档

## 背后的想法

见 [ARTICLE.md](./ARTICLE.md)。

## License

MIT
