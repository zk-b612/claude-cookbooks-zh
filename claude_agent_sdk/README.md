# 使用 Claude Agent SDK 构建强大的智能体

本教程系列演示如何使用 [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) 构建复杂的多用途智能体系统，从简单的研究智能体逐步进阶到集成外部系统的多智能体编排。

## 入门指南

#### 1. 安装 uv、[node](https://nodejs.org/en/download/) 和 Claude Code CLI（如果尚未安装）

```curl -LsSf https://astral.sh/uv/install.sh | sh ```

```npm install -g @anthropic-ai/claude-code```

#### 2. 克隆并设置项目

```git clone https://github.com/anthropics/anthropic-cookbook.git ```

```cd anthropic-cookbook/claude_agent_sdk```

```uv sync ```

#### 3. 将 venv 注册为 Jupyter 内核，以便在 notebook 中使用

```uv run python -m ipykernel install --user --name="cc-sdk-tutorial" --display-name "Python (cc-sdk-tutorial)" ```

#### 4. Claude API 密钥
1. 访问 [console.anthropic.com](https://console.anthropic.com/dashboard)
2. 注册或登录您的账户
3. 点击 "Get API keys"
4. 复制密钥并将其粘贴到您的 `.env` 文件中，格式为 ```ANTHROPIC_API_KEY=```

#### 5. Notebook 02 所需的 GitHub Token
如果您打算学习 Observability Agent notebook：
1. 在[这里](https://github.com/settings/personal-access-tokens/new)获取 GitHub 个人访问令牌
2. 选择 "Fine-grained"（精细粒度）令牌并使用默认选项（公共仓库，无账户权限）
3. 将其添加到您的 `.env` 文件中，格式为 `GITHUB_TOKEN="<token>"`
4. 确保您的机器上正在运行 [Docker](https://www.docker.com/products/docker-desktop/)

## 教程系列概览

本教程系列将带您从基础智能体实现起步，逐步构建能够处理现实世界复杂性的高级多智能体系统。每个 notebook 都在前一个的基础上构建，引入新的概念和功能，同时保持实用、可用于生产的实现。

### 您将学到什么

通过本系列，您将接触到：
- **核心 SDK 基础**：Python SDK 中的 `query()` 以及 `ClaudeSDKClient` 和 `ClaudeAgentOptions` 接口
- **工具使用模式**：从基本的 WebSearch 到复杂的 MCP 服务器集成
- **多智能体编排**：利用专业子智能体进行协调
- **企业级功能**：通过 hooks 实现合规性跟踪和审计追踪
- **外部系统集成**：通过模型上下文协议 (MCP)

注意：本教程假设您对 Claude Code 有一定程度的了解。理想情况下，如果您一直在使用 Claude Code 来提升编码效率，并希望利用其原始的智能体能力处理软件工程以外的任务，本教程将帮助您入门。

## Notebook 结构与内容

### [Notebook 00：单行研究智能体](00_The_one_liner_research_agent.ipynb)

从一个仅用几行代码构建的简单而强大的研究智能体开始您的旅程。本 notebook 介绍了核心 SDK 概念，并展示了 Claude Agent SDK 如何实现自主信息收集与综合。

**核心概念：**
- 使用 `query()` 和异步迭代的基本智能体循环
- 用于自主研究的 WebSearch 工具
- 具有多模态能力的 Read 工具
- 使用 `ClaudeSDKClient` 管理对话上下文
- 用于智能体专业化的系统提示词

### [Notebook 01：幕僚长智能体](01_The_chief_of_staff_agent.ipynb)

为初创公司 CEO 构建一个全面的 AI 幕僚长，展示适用于生产环境的高级 SDK 功能。本 notebook 演示了如何创建具有治理、合规和专业领域知识的复杂智能体架构。

**探索的关键功能：**
- **记忆与上下文：** 使用 CLAUDE.md 文件持久化指令
- **输出风格：** 为不同受众量身定制的沟通方式
- **计划模式：** 针对复杂任务的战略规划而不执行
- **自定义斜杠命令：** 常见操作的用户友好快捷方式
- **Hooks：** 自动合规性跟踪和审计追踪
- **子智能体编排：** 协调专业智能体以获取领域专业知识
- **Bash 工具集成：** 执行 Python 脚本以获取程序性知识和进行复杂计算

### [Notebook 02：可观测性智能体](02_The_observability_agent.ipynb)

通过模型上下文协议将智能体连接到外部系统，从而突破本地能力的限制。将您的智能体从被动观察者转变为 DevOps 工作流程中的积极参与者。

**高级功能：**
- **Git MCP 服务器：** 13+ 个用于仓库分析和版本控制的工具
- **GitHub MCP 服务器：** 100+ 个用于完整 GitHub 平台集成的工具
- **实时监控：** CI/CD 流水线分析和故障检测
- **智能事件响应：** 自动化根因分析
- **生产工作流程自动化：** 从监控到可操作的洞察

## 完整的智能体实现

每个 notebook 都在其相应目录中包含一个智能体实现：
- **`research_agent/`** - 具有网络搜索和多模态分析功能的自主研究智能体
- **`chief_of_staff_agent/`** - 具有财务建模和合规功能的多智能体执行助手
- **`observability_agent/`** - 具有 GitHub 集成的 DevOps 监控智能体

**运行独立智能体：** 要在 notebook 之外导入智能体模块，请从 `claude_agent_sdk/` 目录运行，或者以可编辑模式安装包：
```bash
uv pip install -e .
```

## 背景
### Claude Agent SDK 的演进

Claude Code 已成为 Anthropic 最成功的产品之一，但这不仅仅归功于其最先进的编码能力。其真正的突破在于更基础的东西：**Claude 在智能体工作方面表现出色**。

Claude Code 的特别之处不仅在于代码理解，还在于其能够：
- 自主地将复杂任务分解为可管理的步骤
- 有效使用工具，并智能决定使用哪些工具以及何时使用
- 在长时间运行的任务中保持上下文和记忆
- 优雅地从错误中恢复，并在需要时调整方法
- 知道何时需要澄清，何时可以基于合理假设继续进行

这些能力使 Claude Code 成为最接近于 Claude 原始智能体能力的“裸机”驾驭工具：一个最小但完整且复杂的接口，让模型的能力以最小的开销得以展现。

### 超越编码：智能体构建者的工具包

最初是由 Anthropic 工程师构建的用于加速开发工作流程的内部工具，SDK 的公开发布带来了意想不到的潜力。在 Claude Agent SDK 及其 GitHub 集成发布后，开发者开始将其用于远超编码范围的任务：

- **研究智能体**：收集并综合来自多个来源的信息
- **数据分析智能体**：探索数据集并生成洞察
- **工作流程自动化智能体**：处理重复性的业务流程
- **监控和可观测性智能体**：监控系统并响应问题
- **内容生成智能体**：创建和优化各种类型的内容

模式很清晰：SDK 已成为一个有效的智能体构建框架。其设计用于处理软件开发复杂性的架构，被证明也非常适合通用智能体的创建。

本教程系列演示了如何利用 Claude Agent SDK 为任何领域或用例构建高效的智能体，从简单的自动化到复杂的企业系统。

## 贡献

发现问题或有建议？请提交 issue 或 pull request！

---
