# 为 Claude Cookbooks 做出贡献

感谢您对参与贡献 Claude Cookbooks 感兴趣！本指南将帮助您快速开始开发，并确保您的贡献符合我们的质量标准。

## 开发环境设置

### 先决条件

- Python 3.11 或更高版本
- 推荐使用 [uv](https://docs.astral.sh/uv/) 包管理器，或使用 pip

### 快速开始

1. **安装 uv**（推荐的包管理器）：
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   
   或使用 Homebrew 安装：
   ```bash
   brew install uv
   ```

2. **克隆代码仓库**：
   ```bash
   git clone https://github.com/anthropics/anthropic-cookbook.git
   cd anthropic-cookbook
   ```

3. **设置开发环境**：
   ```bash
   # 创建虚拟环境并安装依赖
   uv sync --all-extras
   
   # 或使用 pip：
   pip install -e ".[dev]"
   ```

4. **安装 pre-commit 钩子**：
   ```bash
   uv run pre-commit install
   # 或：pre-commit install
   ```

5. **配置您的 API 密钥**：
   ```bash
   cp .env.example .env
   # 编辑 .env 文件并添加你的 Claude API 密钥
   ```

## 质量标准

本仓库使用自动化工具来保持代码质量：

### 笔记本验证工具栈

- **[nbconvert](https://nbconvert.readthedocs.io/)**：用于测试的笔记本执行功能
- **[ruff](https://docs.astral.sh/ruff/)**：支持 Jupyter 的快速 Python 代码检查和格式化工具
- **Claude AI 审查**：使用 Claude 进行智能代码审查

**注意**：本仓库中保留了笔记本的输出内容，因为这些输出向用户展示了预期结果。

### Claude Code 斜杠命令

该仓库包含可在 Claude Code（本地开发）和 GitHub Actions CI 中使用的斜杠命令。当您在 Claude Code 中操作此仓库时，这些命令会自动可用。

**可用命令**：
- `/link-review` - 检查 Markdown 和笔记本中的链接有效性
- `/model-check` - 验证 Claude 模型的使用是否为最新
- `/notebook-review` - 对笔记本进行全面的质量检查

**在 Claude Code 中的用法**：
```bash
# 运行与持续集成（CI）相同的验证
/notebook-review skills/my-notebook.ipynb
/model-check
/link-review README.md
```

这些命令与我们的 CI 流水线使用完全相同的验证逻辑，帮助您在推送前发现潜在问题。命令定义文件存储在 `.claude/commands/` 目录中，供本地和 CI 环境共同使用。

### 提交前操作

1. **运行质量检查**：
   ```bash
   uv run ruff check skills/ --fix
   uv run ruff format skills/
   
   uv run python scripts/validate_notebooks.py
   ```

2. **测试笔记本执行**（可选，需要 API 密钥）：
   ```bash
   uv run jupyter nbconvert --to notebook \
     --execute skills/classification/guide.ipynb \
     --ExecutePreprocessor.kernel_name=python3 \
     --output test_output.ipynb
   ```

### Pre-commit 钩子

每次提交前，pre-commit 钩子将自动运行以确保代码质量：

- 使用 ruff 格式化代码
- 验证笔记本结构

如果某个钩子失败，请修复问题后再次尝试提交。

## 贡献指南

### 笔记本最佳实践

1. **使用环境变量存储 API 密钥**：
   ```python
   import os
   api_key = os.environ.get("ANTHROPIC_API_KEY")
   ```

2. **使用当前的 Claude 模型**：
   - 在可能的情况下使用模型别名，以便于维护
   - 最新的 Haiku 模型：`claude-haiku-4-5-20251001`（Haiku 4.5）
   - 查看最新模型列表：https://docs.claude.com/en/docs/about-claude/models/overview
   - Claude 将在 PR 审核期间自动验证模型使用情况

3. **保持笔记本专注**：
   - 每个笔记本只讲解一个概念
   - 提供清晰的解释和注释
   - 将预期输出作为 Markdown 单元格包含在内

4. **测试您的笔记本**：
   - 确保它们能从头到尾无错误运行
   - 示例 API 调用应尽量减少 token 使用
   - 包含错误处理机制

### Git 工作流

1. **创建功能分支**：
   ```bash
   git checkout -b <your-name>/<feature-description>
   # 示例：git checkout -b alice/add-rag-example
   ```

2. **使用约定式提交（conventional commits）**：
   ```bash
   # 格式：<类型>(<范围>): <主题>
   
   # 类型：
   feat     # 新功能
   fix      # 修复缺陷
   docs     # 文档
   style    # 格式化
   refactor # 代码重构
   test     # 测试
   chore    # 维护
   ci       # CI/CD 变更
   
   # 示例：
   git commit -m "feat(skills): add text-to-sql notebook"
   git commit -m "fix(api): use environment variable for API key"
   git commit -m "docs(readme): update installation instructions"
   ```

3. **保持提交原子性**：
   - 每次提交仅包含一个逻辑变更
   - 编写清晰且描述性强的提交信息
   - 如有相关 issue，请在提交中引用

4. **推送并创建 PR**：
   ```bash
   git push -u origin your-branch-name
   gh pr create  # 或使用 GitHub 网页界面
   ```

### Pull Request 指南

1. **PR 标题**：使用约定式提交格式
2. **描述内容** 应包括：
   - 您所做的更改
   - 更改的原因
   - 如何测试这些更改
   - 相关的 issue 编号
3. **保持 PR 专注**：每个 PR 只包含一项功能或修复
4. **及时响应反馈**：尽快处理评审意见

## 测试

### 本地测试

运行验证套件：

```bash
# 检查所有笔记本
uv run python scripts/validate_notebooks.py

# 对所有文件运行 pre-commit
uv run pre-commit run --all-files
```

### CI/CD

我们的 GitHub Actions 工作流将自动执行以下操作：

- 验证笔记本结构
- 使用 ruff 进行代码检查
- 测试笔记本执行（仅限维护者）
- 检查链接有效性
- Claude 审查代码及模型使用情况

为了节约资源，外部贡献者的 API 测试权限将受到限制。

## 获取帮助

- **问题反馈**：[GitHub Issues](https://github.com/anthropics/anthropic-cookbook/issues)
- **讨论区**：[GitHub Discussions](https://github.com/anthropics/anthropic-cookbook/discussions)
- **Discord 社群**：[Anthropic Discord](https://www.anthropic.com/discord)

## 安全性

- 切勿提交 API 密钥或其他敏感信息
- 敏感数据请使用环境变量
- 发现安全问题请通过 security@anthropic.com 私下报告

## 许可证

通过贡献代码，您同意您的贡献将以项目相同的许可证授权（MIT 许可证）。

---
