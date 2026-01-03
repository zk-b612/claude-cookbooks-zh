# 技能手册 - Claude Code 指南

## 项目概述

这是一个全面的 Jupyter notebook 手册，演示了 Claude 的技能功能，用于文档生成（Excel、PowerPoint、PDF）。专为学习将技能集成到应用程序中的开发者而设计。

## 快速入门命令

### 环境设置
```bash
# 创建并激活虚拟环境
python -m venv venv
source venv/bin/activate  # 在 Windows 上：venv\Scripts\activate

# 安装依赖项（必须使用本地 whl 文件以支持 Skills）
pip install -r requirements.txt

# 配置 API 密钥
cp .env.example .env
# 编辑 .env 文件并添加您的 ANTHROPIC_API_KEY
```

### 运行 Notebook
```bash
# 启动 Jupyter
jupyter notebook

# 或者使用安装了 Jupyter 扩展的 VSCode
# 确保在 VSCode 中选择 venv 内核：Cmd+Shift+P → "Python: Select Interpreter"
```

### 测试与验证
```bash
# 验证环境和 SDK 版本
python -c "import anthropic; print(f'SDK Version: {anthropic.__version__}')"

# 检查输出目录中的生成文件
ls -lh outputs/
```

## 架构概览

### 目录结构
```
skills/
├── notebooks/              # 3 progressive Jupyter notebooks
│   ├── 01_skills_introduction.ipynb
│   ├── 02_skills_financial_applications.ipynb  # WIP
│   └── 03_skills_custom_development.ipynb      # WIP
├── sample_data/           # Financial datasets for examples
├── custom_skills/         # Custom skill development area
├── outputs/               # Generated files (xlsx, pptx, pdf)
├── file_utils.py          # Files API helper functions
└── docs/                  # Implementation tracking
```

### 关键技术细节

**Beta API 要求：**
- 所有技能功能使用 `client.beta.*` 命名空间
- 必需的 beta 头部：`code-execution-2025-08-25`、`files-api-2025-04-14`、`skills-2025-10-02`
- 必须使用带有 `container` 参数的 `client.beta.messages.create()`
- 代码执行工具 (`code_execution_20250825`) 是必需的
- 通过引用 `skill_id` 使用预构建的 Agent 技能，或通过技能 API 创建并上传您自己的技能

**Files API 集成：**
- 技能生成文件并返回 `file_id` 属性
- 必须使用 `client.beta.files.download()` 下载文件
- 必须使用 `client.beta.files.retrieve_metadata()` 获取文件信息
- `file_utils.py` 中的辅助函数处理提取和下载

**内置技能：**
- `xlsx` - 带有公式和图表的 Excel 工作簿
- `pptx` - PowerPoint 演示文稿
- `pdf` - PDF 文档
- `docx` - Word 文档

## 开发注意事项

### 1. SDK 版本
**重要**：确保您拥有支持技能的 Anthropic SDK 版本 0.71.0 或更高版本
```bash
pip install anthropic>=0.71.0
# 如果正在升级，请在安装后重启 Jupyter 内核！
```

### 2. 必需的 Beta 命名空间
**问题**：无法识别 `container` 参数，files API 失败
**解决方案**：使用 `client.beta.messages.create()` 和 `client.beta.files.*`
```python
# ❌ 错误
response = client.messages.create(container={...})
content = client.files.content(file_id)

# ✅ 正确
response = client.beta.messages.create(container={...})
content = client.beta.files.content(file_id)
```

### 3. Beta 头部位置
**问题**：在 default_headers 中设置 Skills beta 要求所有请求都包含 code_execution
**解决方案**：改为使用每个请求的 `betas` 参数
```python
# ❌ 错误（影响所有请求）
client = Anthropic(default_headers={"anthropic-beta": "skills-2025-10-02"})

# ✅ 正确（针对每个请求）
response = client.beta.messages.create(
    betas=["code-execution-2025-08-25", "files-api-2025-04-14", "skills-2025-10-02"],
    ...
)
```

### 4. 文件 ID 提取
**问题**：响应结构不同于标准 Messages API
**解决方案**：文件 ID 位于 `bash_code_execution_tool_result.content.content[0].file_id`
```python
# 使用 file_utils.extract_file_ids() - 处理 beta 响应结构
from file_utils import extract_file_ids, download_all_files
file_ids = extract_file_ids(response)
```

### 5. Files API 响应对象
**问题**：`'BinaryAPIResponse' object has no attribute 'content'`、`'FileMetadata' object has no attribute 'size'`
**解决方案**：使用 `.read()` 获取文件内容，使用 `.size_bytes` 获取文件大小
```python
# ❌ 错误
file_content = client.beta.files.download(file_id)
with open(path, 'wb') as f:
    f.write(file_content.content)  # 没有 .content 属性！

# ✅ 正确
file_content = client.beta.files.download(file_id)
with open(path, 'wb') as f:
    f.write(file_content.read())  # 使用 .read()

# FileMetadata 字段：id, filename, size_bytes（不是 size）, mime_type, created_at, type, downloadable
metadata = client.beta.files.retrieve_metadata(file_id)
print(f"Size: {metadata.size_bytes} bytes")  # 使用 size_bytes，而不是 size
```

### 6. Jupyter 内核选择
**问题**：错误的 Python 解释器 = 错误的依赖项
**解决方案**：始终在 VSCode/Jupyter 中选择 venv 内核
- VSCode：Cmd+Shift+P → "Python: Select Interpreter" → 选择 venv
- Jupyter：Kernel → Change Kernel → 选择 venv

### 7. 需要重新加载模块
**问题**：对 `file_utils.py` 的更改未反映在正在运行的 notebook 中
**解决方案**：重启内核或重新加载模块
```python
import importlib
importlib.reload(file_utils)
```

### 8. 文档生成时间
**问题**：文件创建比典型的 API 调用耗时更长，用户可能认为单元格已卡死
**实际观察时间：**
- Excel：约 2 分钟
- PowerPoint：约 1-2 分钟（简单的 2-3 页演示文稿）
- PDF：约 1-2 分钟

**解决方案**：在文件创建单元格之前添加明确的时间预期
```markdown
**⏱️ Note**: Excel generation typically takes 1-2 minutes.
Be patient - the cell will show [*] while running!
```
**重要**：保持示例简单且重点突出。对于范围明确的示例，生成时间始终为 1-2 分钟。

## 常见任务

### 添加新的 Notebook 部分
1. 遵循 `01_skills_introduction.ipynb` 中的现有结构
2. 包含带有导入和 beta 头部的设置单元格
3. 展示 API 调用、响应处理、文件下载
4. 添加错误处理示例
5. 更新 `docs/skills_cookbook_plan.md` 检查清单

### 创建示例数据
1. 将真实的财务数据添加到 `sample_data/`
2. 表格数据使用 CSV，结构化数据使用 JSON
3. 包含标题和适当的格式
4. 在 notebook 中使用 pandas 引用
5. 保持文件大小合理（<100KB）

### 测试文件下载
1. 运行 notebook 单元格以生成文件
2. 检查响应中的 file_id
3. 使用 `download_all_files()` 辅助函数
4. 验证 `outputs/` 目录中的文件
5. 在原生应用中打开文件进行验证

**注意**：默认情况下文件会被覆盖。当文件已存在时，您会在下载摘要中看到 `[overwritten]`。设置 `overwrite=False` 可防止此行为。

### 调试 API 错误
1. 检查 SDK 版本：`anthropic.__version__` 应为 `0.69.0`
2. 验证每个请求都传递了 beta 头部
3. 确保包含 code_execution 工具
4. 使用 `print(response)` 检查响应结构
5. 在 `response.stop_reason` 中查找错误详情

## 测试检查清单

在提交 notebook 更改之前：
- [ ] 重启内核并运行所有单元格
- [ ] 验证所有文件下载正常工作
- [ ] 检查 outputs/ 中的生成文件
- [ ] 验证文件在原生应用中正确打开
- [ ] 更新 skills_cookbook_plan.md 检查清单
- [ ] 在新的虚拟环境中测试

## 资源

- **API 参考**：https://docs.claude.com/en/api/messages
- **Files API**：https://docs.claude.com/en/api/files-content
- **技能文档**：https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview

## 项目特定说明

- **重点领域**：金融与分析，具有实际业务应用
- **目标受众**：中级开发者和业务分析师
- **Notebook 1**：已完成并测试（文件下载正常工作）
- **Notebook 2**：金融应用 - 下一优先级
- **Notebook 3**：自定义技能开发 - 在 Notebook 2 之后

## 环境变量

`.env` 中必需：
```bash
ANTHROPIC_API_KEY=your-api-key-here
```

可选（用于高级示例）：
```bash
ANTHROPIC_BASE_URL=https://api.anthropic.com  # 如果使用代理
```

---
