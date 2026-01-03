---
allowed-tools: Read,Glob,Grep,Edit
description: 向 registry.yaml 添加一个新的 notebook
---

为上述提示中指定的 notebook 在 `registry.yaml` 中添加一个新条目。

## 说明

1. **阅读 notebook**：在指定路径阅读 notebook 以了解其内容
2. **检查作者是否存在**于 `authors.yaml` 中：
   - 询问用户 notebook 作者的 GitHub 用户名
   - 读取 `authors.yaml` 并检查该用户名是否作为键存在
   - 如果作者**不存在**，询问用户的详细信息并将其添加到 `authors.yaml` 中：
     - **name**：全名显示名称
     - **website**：GitHub 个人资料 URL 或个人网站
     - **avatar**：默认使用 `https://github.com/<username>.png`
3. **生成注册表条目**，包含以下字段：

### 必填字段
- **title**：从 notebook 的第一个标题中提取，或创建一个简洁、描述性的标题
- **description**：写一段简短的 1-2 句话的描述，总结该 notebook 教授的内容
- **path**：相对于仓库根目录的 notebook 路径
- **authors**：使用步骤 2 中的 GitHub 用户名
- **date**：使用今天的日期，格式为 YYYY-MM-DD
- **categories**：从此列表中选择 1-2 个合适的类别：
  - Agent Patterns
  - Claude Agent SDK
  - Evals
  - Fine-Tuning
  - Multimodal
  - Integrations
  - Observability
  - RAG & Retrieval
  - Responses
  - Skills
  - Thinking
  - Tools

### 风格指南
- 标题应简洁但具有描述性（参见现有条目作为示例）
- 描述应约为 15-20 个词，重点描述用户将学习/构建的内容
- 选择与 notebook 主要重点最匹配的类别

## 输出

1. 如果作者是新作者，显示提议的 `authors.yaml` 条目供审阅，并在批准后添加
2. 向用户显示提议的 `registry.yaml` 条目供审阅
3. 获得用户批准后，使用 Edit 工具将条目追加到 `registry.yaml`
4. 在文件内按路径的字母顺序排列，如果不清楚则追加到末尾

## 示例条目格式

### authors.yaml（仅限新作者）
```yaml
github-username:
  name: Full Name
  website: https://github.com/github-username
  avatar: https://github.com/github-username.png
```

### registry.yaml
```yaml
- title: Example Notebook Title
  description: Brief description of what this notebook covers and teaches users.
  path: category/notebook_name.ipynb
  authors:
  - github-username
  date: 'YYYY-MM-DD'
  categories:
  - Category Name
```

---
