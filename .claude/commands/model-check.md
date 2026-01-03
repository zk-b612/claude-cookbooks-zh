---
allowed-tools: Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*)
description: 验证 Claude 模型的使用是否符合当前公开模型的要求
---

**重要提示**：仅审查提示中明确列出的文件。不要搜索或审查其他文件。

审查指定的更改文件中关于 Claude 模型的使用情况。

首先，从以下位置获取当前允许的模型列表：
https://docs.claude.com/en/docs/about-claude/models/overview.md

然后检查：
1. 所有模型引用是否来自当前公开模型列表
2. 标记任何已弃用的模型（旧版 Sonnet 3.5、Opus 3 版本）
3. 标记任何内部/非公开模型名称
4. 建议使用以 -latest 结尾的别名以提高可维护性

对发现的任何问题提供清晰、可操作的反馈。

**重要提示：使用以下命令将您的发现作为评论发布到拉取请求：`gh pr comment $PR_NUMBER --body "your findings"`**

---
