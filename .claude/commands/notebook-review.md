---
allowed-tools: Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*),Bash(echo:*),Read,Glob,Grep,WebFetch
description: 对 Jupyter 笔记本和 Python 脚本进行综合审查
---

**重要提示**：仅审查提示中明确列出的文件。请勿搜索或审查其他文件。

使用 Notebook review 技能审查指定的 Jupyter 笔记本和 Python 脚本。

提供清晰的摘要，包括：
- ✅ 看起来不错的地方
- ⚠️ 改进建议
- ❌ 必须修复的关键问题

**重要提示：使用以下命令将您的审查作为评论发布到拉取请求上：`gh pr comment $PR_NUMBER --body "your review"`**

---
