---
allowed-tools: Bash(gh pr diff:*), Bash(gh pr view:*), Bash(gh pr review:*), Bash(git diff:*), Bash(git log:*), Task, Read, Glob, Grep
description: 审查 Pull Request 并将审查结果发布到 GitHub（CI/自动化使用）
---

## 参数

- `$ARGUMENTS`：要审查的 PR 编号

## 你的任务

审查指定的 Pull Request 并将审查结果发布到 GitHub。此命令专为 CI/自动化环境设计。

### 步骤 1：收集 PR 上下文

获取 PR 详情和差异内容：
```
gh pr view $ARGUMENTS
gh pr diff $ARGUMENTS
```

### 步骤 2：审查代码变更

使用 `subagent_type: "code-reviewer"` 的 Task 工具对变更内容进行彻底的代码审查。将差异内容和变更文件传递给代理进行分析。

code-reviewer 代理将分析：
- 代码质量和最佳实践
- 潜在的 Bug 或问题
- 安全隐患
- 性能考量
- 文档和注释

### 步骤 3：确定审查结果

根据代码审查的发现，确定适当的审查操作：
- **APPROVE** (`--approve`)：代码看起来不错，未发现重大问题
- **REQUEST_CHANGES** (`--request-changes`)：存在合并前必须修复的关键问题
- **COMMENT** (`--comment`)：不阻碍合并的建议或轻微问题

### 步骤 4：发布审查

使用以下命令将审查结果发布到 GitHub：
```
gh pr review $ARGUMENTS --body "YOUR_REVIEW_BODY" --approve|--request-changes|--comment
```

使用以下模板格式化你的审查正文，其中包含可折叠部分：

```markdown
## PR Review

**Recommendation**: APPROVE | REQUEST_CHANGES | COMMENT

### Summary
[1-2 sentence overview of what this PR does]

<details>
<summary>Actionable Feedback (N items)</summary>

List specific items that need attention. Use checkboxes for trackable items:

- [ ] `file.py:42` - Description of issue or required change
- [ ] `notebook.ipynb` (in cell with `some_code = ...`) - Description
- [ ] General: Description of non-file-specific feedback

</details>

<details>
<summary>Detailed Review</summary>

### Code Quality
[Analysis of code patterns, readability, maintainability]

### Security
[Any security considerations or concerns]

### Suggestions
[Optional improvements that aren't blocking]

### Positive Notes
[What was done well - be specific]

</details>
```

**指导原则：**
- 保持摘要和可执行的反馈可见（位于可折叠部分之外）
- 将详细分析放入可折叠的“详细审查”部分，以减少干扰
- 在可执行的反馈中使用复选框，以便作者跟踪他们已处理的内容
- 对于 Jupyter notebooks，请引用代码片段而不是单元格编号（例如，“在包含 `data = pd.read_csv(...)` 的单元格中”）

**重要提示：** `gh pr review` 命令在成功时不会产生任何输出。请仅运行此命令一次 - 如果没有输出，请不要重试，因为这表示操作成功。

---
