---
allowed-tools: Bash(gh pr checkout:*), Bash(gh pr diff:*), Bash(gh pr view:*), Bash(gh pr review:*), Bash(git diff:*), Bash(git log:*), Task, Read, Glob, Grep, AskUserQuestion
description: 审查一个开放的拉取请求，并可选择将审查结果发布到 GitHub
---

## 参数

- `$ARGUMENTS`：要审查的 PR 编号或 URL

## 你的任务

审查指定的拉取请求并提供反馈。

### 步骤 1：检出 PR

首先，使用以下命令检出 PR：
```
gh pr checkout $ARGUMENTS
```

### 步骤 2：收集 PR 上下文

获取 PR 详情：
```
gh pr view $ARGUMENTS
gh pr diff $ARGUMENTS
```

### 步骤 3：审查代码更改

使用 `subagent_type: "code-reviewer"` 的 Task 工具对更改进行彻底的代码审查。将 diff 和更改的文件传递给代理进行分析。

code-reviewer 代理将分析：
- 代码质量和最佳实践
- 潜在的 bug 或问题
- 安全隐患
- 性能考虑
- 文档和注释

### 步骤 4：展示审查结果

代码审查完成后，使用以下格式向用户展示审查结果：

```
## PR Review

**Recommendation**: APPROVE | REQUEST_CHANGES | COMMENT

### Summary
[1-2 sentence overview of what this PR does]

### Actionable Feedback (N items)
- [ ] `file.py:42` - Description of issue or required change
- [ ] `notebook.ipynb` (in cell with `some_code = ...`) - Description

### Detailed Review

#### Code Quality
[Analysis of code patterns, readability, maintainability]

#### Security
[Any security considerations]

#### Suggestions
[Optional improvements]

#### Positive Notes
[What was done well]
```

**指南：**
- 使用复选框标记可执行项目，以便作者跟踪进度
- 对于 Jupyter notebooks，请引用代码片段而不是单元格编号
- 尽可能提供具体的文件:行号引用

### 步骤 5：询问是否发布审查结果

使用 AskUserQuestion 工具询问用户：
- 是否要将此审查发布到 GitHub
- 采取何种审查操作：APPROVE（批准）、REQUEST_CHANGES（请求更改）还是 COMMENT（评论）

### 步骤 6：发布审查结果（如果已确认）

如果用户确认，使用以下命令发布审查结果：
```
gh pr review $ARGUMENTS --body "YOUR_REVIEW_BODY" --approve|--request-changes|--comment
```

发布到 GitHub 时，请将“详细审查”部分包裹在可折叠的 `<details>` 标签中，以减少干扰：

```markdown
## PR Review

**Recommendation**: APPROVE | REQUEST_CHANGES | COMMENT

### Summary
[summary]

<details>
<summary>Actionable Feedback (N items)</summary>

- [ ] items...

</details>

<details>
<summary>Detailed Review</summary>

[full review content]

</details>
```

根据用户的选择使用相应的标志：
- `--approve` 代表 APPROVE
- `--request-changes` 代表 REQUEST_CHANGES
- `--comment` 代表仅 COMMENT

**重要：** `gh pr review` 命令成功时不会产生任何输出。仅运行此命令一次 - 如果没有输出，请不要重试，因为那表示成功。

---
