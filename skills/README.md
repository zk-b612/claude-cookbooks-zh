# Claude 技能秘籍 🚀

一份使用 Claude 的“技能”功能进行文档生成、数据分析和业务自动化的综合指南。本秘籍演示了如何利用 Claude 的内置技能来创建 Excel、PowerPoint 和 PDF，以及如何为特定工作流构建自定义技能。

> **🎯 亲眼见证技能：** 查看 **[Claude 创建文件](https://www.anthropic.com/news/create-files)**，了解这些技能如何为 Claude 在 Claude.ai 和桌面应用中直接创建和编辑文档提供动力！

## 什么是技能？

技能是经过组织的指令包、可执行代码和资源，赋予 Claude 完成特定任务的专业能力。可以将它们视为 Claude 可以动态发现和加载的“专业知识包”，用于：

- 创建专业文档（Excel、PowerPoint、PDF、Word）
- 执行复杂的数据分析和可视化
- 应用公司特定的工作流和品牌规范
- 利用领域专业知识自动化业务流程

📖 阅读我们的工程博客文章：[通过技能为现实世界中的智能体赋能](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

## 主要特性

- ✨ **渐进式披露架构** - 技能仅在需要时加载，优化 token 使用量
- 📊 **聚焦金融** - 面向金融和商业分析的真实案例
- 🔧 **自定义技能开发** - 学习构建和部署你自己的技能
- 🎯 **生产就绪示例** - 可直接改编使用的代码

## 秘籍结构

### 📚 [Notebook 1：技能入门](notebooks/01_skills_introduction.ipynb)

通过快速入门示例学习 Claude 技能功能的基础知识。

- 了解技能架构
- 使用 beta 标头设置 API
- 创建你的第一个 Excel 电子表格
- 生成 PowerPoint 演示文稿
- 导出为 PDF 格式

### 💼 [Notebook 2：金融应用](notebooks/02_skills_financial_applications.ipynb)

利用真实金融数据探索强大的业务用例。

- 使用图表和数据透视表构建金融仪表板
- 投资组合分析和投资报告
- 跨格式工作流：CSV → Excel → PowerPoint → PDF
- Token 优化策略

### 🔧 [Notebook 3：自定义技能开发](notebooks/03_skills_custom_development.ipynb)

掌握创建你自己专业技能的艺术。

- 构建财务比率计算器
- 创建公司品牌指南技能
- 进阶：金融建模套件
- [最佳实践](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/best-practices)和安全注意事项

## 快速开始

### 前置条件

- Python 3.8 或更高版本
- Anthropic API 密钥（[在此获取](https://console.anthropic.com/)）
- Jupyter Notebook 或 JupyterLab

### 安装

1. **克隆仓库**

```bash
git clone https://github.com/anthropics/claude-cookbooks.git
cd claude-cookbooks/skills
```

2. **创建虚拟环境**（推荐）

```bash
python -m venv venv
source venv/bin/activate  # 在 Windows 上：venv\Scripts\activate
```

3. **安装依赖项**

```bash
pip install -r requirements.txt
```

4. **配置 API 密钥**

```bash
cp .env.example .env
# 编辑 .env 文件并添加您的 ANTHROPIC_API_KEY
```

5. **启动 Jupyter**

```bash
jupyter notebook
```

6. **从 Notebook 1 开始**
   打开 `notebooks/01_skills_introduction.ipynb` 并跟随操作！

## 示例数据

本秘籍在 `sample_data/` 中包含逼真的金融数据集：

- 📊 **financial_statements.csv** - 季度损益表、资产负债表和现金流量数据
- 💰 **portfolio_holdings.json** - 带有绩效指标的投资组合
- 📋 **budget_template.csv** - 带有差异分析的部门预算
- 📈 **quarterly_metrics.json** - 关键绩效指标和运营指标

## 项目结构

```
skills/
├── notebooks/                    # Jupyter notebooks
│   ├── 01_skills_introduction.ipynb
│   ├── 02_skills_financial_applications.ipynb
│   └── 03_skills_custom_development.ipynb
├── sample_data/                  # Financial datasets
│   ├── financial_statements.csv
│   ├── portfolio_holdings.json
│   ├── budget_template.csv
│   └── quarterly_metrics.json
├── custom_skills/                # Your custom skills
│   ├── financial_analyzer/
│   ├── brand_guidelines/
│   └── report_generator/
├── outputs/                      # Generated files
├── docs/                         # Documentation
├── requirements.txt             # Python dependencies
├── .env.example                 # Environment template
└── README.md                    # This file
```

## API 配置

技能需要特定的 beta 标头。Notebook 会自动处理这些，但以下是幕后发生的情况：

```python
from anthropic import Anthropic

client = Anthropic(
    api_key="your-api-key",
    default_headers={
        "anthropic-beta": "code-execution-2025-08-25,files-api-2025-04-14,skills-2025-10-02"
    }
)
```

**必需的 Beta 标头：**

- `code-execution-2025-08-25` - 启用技能的代码执行功能
- `files-api-2025-04-14` - 下载生成的文件所必需
- `skills-2025-10-02` - 启用技能功能

## 使用生成的文件

当技能创建文档（Excel、PowerPoint、PDF 等）时，它们会在响应中返回 `file_id` 属性。你必须使用 **Files API** 来下载这些文件。

### 工作原理

1. **技能创建文件** - 在代码执行期间
2. **响应包含 file_ids** - 针对每个创建的文件
3. **使用 Files API** - 下载实际的文件内容
4. **本地保存** 或根据需要处理

### 示例：创建并下载 Excel 文件

```python
from anthropic import Anthropic

client = Anthropic(api_key="your-api-key")

# 步骤 1：使用技能创建文件
response = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=4096,
    container={
        "skills": [
            {"type": "anthropic", "skill_id": "xlsx", "version": "latest"}
        ]
    },
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
    messages=[{
        "role": "user",
        "content": "Create an Excel file with a simple budget spreadsheet"
    }]
)

# 步骤 2：从响应中提取 file_id
file_id = None
for block in response.content:
    if block.type == "tool_result" and hasattr(block, 'output'):
        # 在工具输出中查找 file_id
        if 'file_id' in str(block.output):
            file_id = extract_file_id(block.output)  # 解析 file_id
            break

# 步骤 3：使用 Files API 下载文件
if file_id:
    file_content = client.beta.files.download(file_id=file_id)

    # 步骤 4：保存到磁盘
    with open("outputs/budget.xlsx", "wb") as f:
        f.write(file_content.read())

    print(f"✅ File downloaded: budget.xlsx")
```

### Files API 方法

```python
# 下载文件内容（二进制）
content = client.beta.files.download(file_id="file_abc123...")
with open("output.xlsx", "wb") as f:
    f.write(content.read())  # 使用 .read() 而不是 .content

# 获取文件元数据
info = client.beta.files.retrieve_metadata(file_id="file_abc123...")
print(f"Filename: {info.filename}, Size: {info.size_bytes} bytes")  # 使用 size_bytes 而不是 size

# 列出所有文件
files = client.beta.files.list()
for file in files.data:
    print(f"{file.filename} - {file.created_at}")

# 删除文件
client.beta.files.delete(file_id="file_abc123...")
```

**重要提示：**

- 文件临时存储在 Anthropic 的服务器上
- 下载的文件应保存到本地的 `outputs/` 目录
- Files API 使用与 Messages API 相同的 API 密钥
- 所有 Notebook 都包含文件下载的辅助函数
- **文件默认会被覆盖** - 重新运行单元格将替换现有文件（你会在输出中看到 `[overwritten]`）

查看 [Files API 文档](https://docs.claude.com/en/api/files-content) 了解完整详情。

## 内置技能参考

Claude 内置了以下预构建技能：

| 技能       | ID     | 描述                                                     |
| ---------- | ------ | -------------------------------------------------------- |
| Excel      | `xlsx` | 使用公式、图表和格式创建及操作 Excel 工作簿              |
| PowerPoint | `pptx` | 生成包含幻灯片、图表和过渡效果的专业演示文稿             |
| PDF        | `pdf`  | 创建包含文本、表格和图像的格式化 PDF 文档                |
| Word       | `docx` | 生成具有丰富格式和结构的 Word 文档                       |

## 创建自定义技能

自定义技能遵循以下结构：

```
my_skill/
├── SKILL.md           # Required: Instructions for Claude
├── scripts/           # Optional: Python/JS code
│   └── processor.py
└── resources/         # Optional: Templates, data
    └── template.xlsx
```

在 [Notebook 3](notebooks/03_skills_custom_development.ipynb) 中了解更多信息。

## 常见用例

### 财务报告

- 自动化季度报告
- 预算差异分析
- 投资绩效仪表板

### 数据分析

- 使用复杂公式进行基于 Excel 的分析
- 数据透视表生成
- 统计分析和可视化

### 文档自动化

- 品牌演示文稿生成
- 从多个来源编译报告
- 跨格式文档转换

## 性能技巧

1. **使用渐进式披露**：技能分阶段加载以最小化 token 使用量
2. **批量操作**：在单次对话中处理多个文件
3. **技能组合**：结合多个技能以处理复杂工作流
4. **缓存重用**：使用容器 ID 来重用已加载的技能

## 故障排除

### 常见问题

**找不到 API 密钥**

```
ValueError: ANTHROPIC_API_KEY not found
```

→ 确保你已将 `.env.example` 复制为 `.env` 并添加了你的密钥

**缺少技能 Beta 标头**

```
Error: Skills feature requires beta header
```

→ 确保你使用了 Notebook 中所示的正确 beta 标头

**超出 Token 限制**

```
Error: Request exceeds token limit
```

→ 将大型操作分解为较小的块，或使用渐进式披露

## 资源

### 文档

- 📖 [Claude API 文档](https://docs.anthropic.com/en/api/messages)
- 🔧 [技能文档](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

### 支持文章

- 📚 [使用技能教会 Claude 你的工作方式](https://support.claude.com/en/articles/12580051-teach-claude-your-way-of-working-using-skills) - 使用技能的用户指南
- 🛠️ [如何通过对话与 Claude 一起创建技能](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation) - 交互式技能创建指南

### 社区与支持

- 💬 [Claude 支持](https://support.claude.com)
- 🐙 [GitHub Issues](https://github.com/anthropics/claude-cookbooks/issues)

## 贡献

我们欢迎贡献！请参阅 [CONTRIBUTING.md](../CONTRIBUTING.md) 了解指南。

## 许可证

本秘籍在 MIT 许可证下提供。详情请参阅 [LICENSE](../../../LICENSE)。

## 致谢

特别感谢 Anthropic 团队开发技能功能并提供 SDK。

---

**有问题？** 查看 [FAQ](docs/FAQ.md) 或提出 issue。

**准备开始了吗？** 打开 [Notebook 1](notebooks/01_skills_introduction.ipynb)，让我们一起构建令人惊叹的东西！🎉

---
