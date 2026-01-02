# Claude Cookbooks 中文版 (claude-cookbooks-zh)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Original Repo](https://img.shields.io/badge/Original-Anthropic%20Cookbook-blue)](https://github.com/anthropics/anthropic-cookbook)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

欢迎来到 **Claude Cookbooks 中文版** 仓库。

本项目致力于为中文开发者提供 [Anthropic Claude Cookbooks](https://github.com/anthropics/anthropic-cookbook) 的高质量中文翻译与本地化实践指南。

---

## 💡 写在前面

> **关于本项目的初衷**
>
> 建立这个仓库的初衷，主要是为了方便自己深入学习 Claude 强大的 API 能力和 Prompt Engineering 技巧。我相信“输出是最好的输入”，亲手翻译文档并调试一遍代码是掌握新技术的最佳路径。

**⚠️ 关于勘误与交流：**作为一个正在探索 AI 领域的学习者，翻译和代码适配过程中**难免会有理解偏差、翻译生硬甚至代码错误的地方**。
* 如果您发现了错误，**请大家给予包容**，并非常欢迎您提交 Issue 或 Pull Request 进行批评指正。
* 如果您觉得这个项目对您的学习有所帮助，**请不要吝啬您的 Star ⭐️**，这将是我持续更新的最大动力！

---

## 📖 项目介绍

Claude Cookbooks 包含了一系列代码示例和指南，旨在帮助开发者利用 Claude 构建应用程序。本仓库 (`claude-cookbooks-zh`) 不仅提供了原版内容的中文翻译，还针对国内开发者的实际需求进行了适配和补充。

### 🇨🇳 本地化特色：引入通义千问 (Qwen)

为了更好地服务国内开发者，本仓库在部分示例中引入了阿里云 **通义千问 (Qwen)** 模型作为 Claude 的替代或补充方案。

这有助于：
* **降低门槛**：在无法访问 Claude API 的环境下，依然可以运行示例代码进行学习。
* **多模型对比**：探索多模型协作的可能性，或对比不同模型在特定任务上的表现。
* **实战落地**：尝试将 Claude 的优秀 Prompt 思路应用到国内模型中。

*注：在使用相关示例时，请留意代码中的模型配置说明。*

---

## 🛠️ 先决条件

要充分利用本 Cookbooks 中的示例，您通常需要：

1.  **Python 环境**：建议安装 Python 3.9 或以上版本。
2.  **API 密钥**：
    * **Claude API Key**：[在此免费注册](https://www.anthropic.com) (运行原版示例必需)。
    * **DashScope API Key**：[阿里云百炼控制台](https://bailian.console.aliyun.com/) (运行 Qwen 适配示例必需)。

虽然代码示例主要使用 Python 编写，但其中的 Prompt 设计思路和架构概念可以应用于任何编程语言。

---

## 📂 Cookbooks 目录

### 🧠 核心能力 (Capabilities)
* [分类 (Classification)](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/classification): 探索使用 Claude 进行文本和数据分类的技术。
* [检索增强生成 (RAG)](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/retrieval_augmented_generation): 了解如何利用外部知识增强 Claude 的回答。
* [摘要 (Summarization)](https://github.com/anthropics/anthropic-cookbook/tree/main/capabilities/summarization): 发现使用 Claude 进行有效文本摘要的技术。

### 🔧 工具使用与集成 (Tool Use)
* [工具使用基础](https://github.com/anthropics/anthropic-cookbook/tree/main/tool_use): 了解如何将 Claude 与外部工具和函数集成。
    * [客户服务代理](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/customer_service_agent.ipynb)
    * [计算器集成](https://github.com/anthropics/anthropic-cookbook/blob/main/tool_use/calculator_tool.ipynb)
    * [SQL 查询生成](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/how_to_make_sql_queries.ipynb)

### 🔌 第三方集成 (Third-Party Integrations)
* **检索增强生成 (外部数据源)**
    * [向量数据库 (Pinecone)](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/Pinecone/rag_using_pinecone.ipynb)
    * [维基百科 (Wikipedia)](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/Wikipedia/wikipedia-search-cookbook.ipynb/)
    * [网页内容读取](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/read_web_pages_with_haiku.ipynb)
* [使用 Voyage AI 的 Embeddings](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/VoyageAI/how_to_create_embeddings.md)

### 👁️ 多模态能力 (Multimodal)
* [Claude 视觉能力指南](https://github.com/anthropics/anthropic-cookbook/tree/main/multimodal):
    * [图像入门 (中文)](./multimodal/getting_started_with_vision_zh.ipynb)
    * [视觉最佳实践 (中文)](./multimodal/best_practices_for_vision_zh.ipynb)
    * [解读图表和图形 (中文)](./multimodal/reading_charts_graphs_powerpoints_zh.ipynb)
    * [从表格中提取内容 (中文)](./multimodal/how_to_transcribe_text_zh.ipynb)
* [图像生成 pipeline](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/illustrated_responses.ipynb): 使用 Claude 生成 Prompt 并调用 Stable Diffusion。

### 🚀 高级技术 (Advanced Techniques)
* [子代理 (Sub-agents)](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/using_sub_agents.ipynb): 了解如何结合使用不同尺寸的模型（如 Haiku 和 Opus）。
* [PDF 解析与摘要](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/pdf_upload_summarization.ipynb)
* [自动化评估 (Evals)](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/building_evals.ipynb): 使用 Claude 自动化评估 Prompt 的效果。
* [JSON 模式](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/how_to_enable_json_mode.ipynb): 确保输出一致的 JSON 格式。
* [内容审核过滤器](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/building_moderation_filter.ipynb)
* [Prompt 缓存 (Prompt Caching)](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/prompt_caching.ipynb): 学习高效的上下文缓存技术以降低成本。

---

## 🤝 贡献

Claude Cookbooks 依靠开发者社区的贡献而蓬勃发展。我们非常重视您的投入，无论是提交新想法、修复错别字、添加新指南还是改进现有代码。

**为了避免重复工作**，请在开始翻译或编写代码之前，先查看现有的 [Issue 列表](https://github.com/anthropics/anthropic-cookbook/issues) 和 Pull Requests。

## 🔗 更多资源

* [Anthropic 开发者文档](https://docs.claude.com/)
* [Anthropic 支持中心](https://support.anthropic.com)
* [Anthropic Discord 社区](https://www.anthropic.com/discord)
* [阿里云 Model Studio 文档](https://help.aliyun.com/zh/model-studio/)

---

<p align="center">
  Made with ❤️ for the Open Source Community.
</p>
