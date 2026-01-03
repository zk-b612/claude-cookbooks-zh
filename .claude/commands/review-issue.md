---
allowed-tools: Bash(gh issue view:*), Bash(gh issue list:*), Bash(gh issue comment:*), Bash(gh issue edit:*), Bash(gh issue close:*), Read, Glob, Grep, AskUserQuestion
description: 审查并回复 GitHub issue
---

## 参数

- `$ARGUMENTS`：要审查的 issue 编号

## 你的任务

审查指定的 GitHub issue，并根据我们的社区准则帮助起草合适的回复。

### 第 1 步：收集 issue 上下文

获取 issue 详情，包括评论：
```bash
gh issue view $ARGUMENTS --repo anthropics/claude-cookbooks --json number,title,body,author,labels,state,comments,createdAt
```

### 第 2 步：对 issue 进行分类

根据内容确定 issue 类型：

1. **垃圾信息/干扰**：乱码、测试帖、无关内容或恶意意图
2. **Bug 报告**：报告代码损坏、链接失效或手册中的信息错误
3. **手册提案**：提议新内容或重大补充
4. **提问**：询问用法、API 行为或寻求澄清
5. **社区资源**：分享外部项目或资源（重定向至 Discord）
6. **重复**：issue 已存在或已解决

### 第 3 步：检查相关上下文

如果 issue 引用了特定文件或笔记本：
- 阅读引用的文件以了解上下文
- 检查 issue 是否有效（例如，损坏的链接是否确实存在）
- 查找可能解决该问题的相关 issue 或 PR

### 第 4 步：起草回复

根据 issue 类型，按照以下准则起草合适的回复：

#### 对于垃圾信息/干扰：
- 建议直接关闭，不添加评论
- 标记任何安全问题

#### 对于 Bug 报告：
- 确认收到报告并感谢报告者
- 如果可能，验证问题（检查引用的文件/代码）
- 如果有效且简单：邀请他们提交带有签名提交的 PR
- 如果有效但复杂：确认收到并表示我们已关注
- 如果已修复：引用修复内容（PR/提交）
- 示例："Thanks for the report! Would you be open to submitting a PR to fix this? If so, please ensure you use [signed commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)"

#### 对于手册提案：
- 感谢他们的提议
- 根据我们的标准进行评估：
  - 是否直接专注于 Claude API/SDK 功能？
  - 是否实用且具有清晰的教育价值？
  - 是否与现有内容有所区分？
- 如果有前景：表示兴趣，如有需要提出澄清问题
- 如果不合适：礼貌地解释原因，重定向至适当的资源
- 重定向示例："While [topic] is interesting, we focus on showcasing Claude's native API capabilities. We'd encourage you to think about what specific Claude features you want to demonstrate rather than translating patterns from external frameworks."

#### 对于提问：
- 尽可能提供有帮助、直接的回答
- 链接到相关文档：https://docs.claude.com
- 如果适用，引用特定的手册示例
- 建议使用 Discord 进行持续讨论：https://anthropic.com/discord
- 如果是 API bug：引导他们通过适当的渠道报告

#### 对于社区资源：
- 感谢他们的分享，但重定向至更合适的场所
- 此仓库仅用于手册 issue，而非社区展示
- 重定向后关闭 issue
- 示例："Thanks for sharing your project! We don't track community resources as GitHub issues, but there are great places to share your work: the **#share-your-project** channel on our [Discord](https://anthropic.com/discord) or the [r/ClaudeAI](https://reddit.com/r/ClaudeAI) community on Reddit."

#### 对于重复：
- 引用原始 issue/PR
- 如果合适，将其标记为重复并关闭

### 第 5 步：建议标签

根据 issue 类型推荐合适的标签：
- `bug` - Bug 报告
- `enhancement` - 功能请求或提案
- `question` - 提问
- `documentation` - 文档改进
- `duplicate` - 已存在
- `wontfix` - 不会处理
- `good first issue` - 适合新贡献者的简单修复

### 第 6 步：展示审查结果

向用户展示你的发现：

1. **Issue 摘要**：简要描述 issue 的内容
2. **分类**：issue 的类型
3. **有效性检查**：issue 是否有效/可操作（如果你已检查）
4. **建议回复**：待发布的评论草稿
5. **建议标签**：待添加的标签
6. **建议操作**：是否评论、关闭或采取其他操作

### 第 7 步：获取用户批准

使用 AskUserQuestion 询问：
- 是否发布起草的回复
- 是否添加建议的标签
- 是否关闭 issue（如果合适）

### 第 8 步：执行操作（如果已批准）

根据用户批准情况：

**发布评论：**
```bash
gh issue comment $ARGUMENTS --repo anthropics/claude-cookbooks --body "YOUR_RESPONSE"
```

**添加标签：**
```bash
gh issue edit $ARGUMENTS --repo anthropics/claude-cookbooks --add-label "label1,label2"
```

**关闭 issue：**
```bash
gh issue close $ARGUMENTS --repo anthropics/claude-cookbooks --reason "not planned"
```
或附带评论：
```bash
gh issue close $ARGUMENTS --repo anthropics/claude-cookbooks --comment "Closing because..."
```

## 回复语气准则

- 专业、友好且简洁
- 感谢贡献者的参与
- 拒绝提议时直接但不轻慢
- 尽可能提供可操作的后续步骤
- 链接到资源，而不是在行内解释所有内容
- 不要过度解释或过度道歉

## 回复示例

**Bug 报告回复：**
```
Hi @username, thanks for the detailed report!

I can confirm the link is broken. Would you be open to submitting a PR to fix this? If so, please ensure you use [signed commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

If you'd prefer not to submit a PR, no worries - we'll get this fixed.
```

**提问回复：**
```
Hi @username!

The `cache_control` parameter is needed because... [explanation]

For more details, check out the [prompt caching documentation](https://docs.claude.com/en/docs/build-with-claude/prompt-caching).

If you have follow-up questions, our [Discord](https://anthropic.com/discord) is a great place for discussion!
```

**提案拒绝回复：**
```
Hi @username, thanks for the detailed proposal!

While the concept is interesting, we focus our cookbooks on demonstrating Claude's native API capabilities directly. We'd encourage you to consider:

- What specific Claude API features are you showcasing?
- How is this differentiated from existing documentation?
- Can users run this self-contained without external dependencies?

If you can reframe the proposal around these questions, we'd be happy to reconsider. Thanks for your engagement with the SDK!
```

---
