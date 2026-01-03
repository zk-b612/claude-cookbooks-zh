# 1. 简介

目的：围绕要解决的问题和交付的价值来组织笔记本内容，而不是围绕正在构建的机制。

### 结构

用问题吸引注意力（1-2 句话）
为什么这很重要（1-2 句话）
你将能够做什么（2-4 个要点作为学习目标）
可选：这开启了什么可能（1 句话关于更广泛的应用）
你可以以问题或价值开头，但不要以机制开头。首先列出终端学习目标 (TLOs) 和使能学习目标 (ELOs)，然后在结论中回溯它们。这会与用户建立一种学习契约。

好：
你的工程团队的 GitHub Actions 工作流会因几十种原因而失败：不稳定的测试、依赖冲突、基础设施问题或真正的 Bug。

手动区分哪些故障需要立即关注、哪些可以等待，这每周都会浪费高级工程师数小时的时间。

一个 AI 可观测性代理可以全天候监控你的 CI/CD 管道，区分信号与噪音，并只升级重要的事项——在将人工分类时间减少 60-80% 的同时，确保关键故障绝不会漏掉。

坏：
在本笔记本中，我们将构建一个研究代理。研究代理很有用，因为它们可以搜索互联网并分析信息。我们将使用 Claude Code SDK 创建一个带有 WebSearch 工具的代理。

你将学习如何：
- 使用 `query()` 函数
- 设置 `ClaudeSDKClient`
- 启用 WebSearch 工具
- 处理多轮对话

### 模板

```
## Introduction

[2-3 sentences: What's the problem? Why is it hard/important?]

[1-2 sentences: Why solving this problem matters / what value it unlocks]

**By the end of this cookbook, you'll be able to:**
- [Action verb] [specific capability] [context/constraint]
- [Action verb] [specific capability] [context/constraint]
- [Action verb] [specific capability] [context/constraint]
- [Optional 4th point for advanced outcome]

[1-2 sentences: How this pattern extends to other use cases]
```

# 2. 先决条件与设置
设置本项目的一般要求，用户需要这些要求才能成功。这既包括软件要求（例如 python >= 3.11, anthropic>=0.71），也包括非软件要求（Python 的实用知识，熟悉 RAG 架构）。

当使用 pip 安装时，使用 %%capture 以避免将 pip install 打印到 jupyter 标准输出（这可能会非常嘈杂）。

```markdown
## Prerequisites

Before following this guide, ensure you have the following:

* [Must-have knowledge/tools - without these, the cookbook won't work]


## Setup

[Step-by-step instructions with explanations]
[Prefer `dotenv` over `os.setenv`]
```

好：
```markdown
%%capture
%pip install -U anthropic scikit-learn voyageai

--- 

import anthropic
import dotenv

# Teaches good habits
dotenv.load_dotenv()

# constant model name is easier to change 
MODEL = "claude-haiku-4-5"

client = anthropic.Anthropic()
```

坏：

```markdown
%pip install anthropic
%pip install foo
%pip install bar
%pip install baz
%pip install this
%pip install that

--

# Teaches bad habits
os.environ["ANTHROPIC_API_KEY"] = "YOUR_ANTHROPIC_API_KEY"

# redundant
client = Anthropic(api_key=os.getenv('ANTHROPIC_API_KEY')
```

### 模板

```markdown
## Prerequisites

Before following this guide, ensure you have:

**Required Knowledge:**
- Python fundamentals - comfortable with functions, loops, and basic data structures
- Basic understanding of APIs and JSON

**Required Tools:**
- Python 3.11 or higher
- Anthropic API key ([get one here](https://console.anthropic.com))

**Recommended:**
- Familiarity with async/await patterns in Python
- Basic knowledge of RAG architecture concepts

## Setup

First, install the required dependencies:

~~~python
%%capture
%pip install -U anthropic scikit-learn numpy python-dotenv
~~~


**Note:** Ensure your `.env` file contains:
ANTHROPIC_API_KEY=your_key_here


Load your environment variables and configure the client:

~~~python
import anthropic
from dotenv import load_dotenv

load_dotenv()

MODEL = "claude-sonnet-4-5"

client = anthropic.Anthropic()
~~~
```


# 3. 核心Notebook章节
每个功能/概念都有自己的章节，通过演示而不是文档来进行教学。

你可能希望包含架构概览，展示整个项目，或者构建一个更大的项目。请随意包含视觉元素以帮助分解冗长的内容。优先使用内联图片而不是链接到外部内容。

避免功能堆砌、过度解释显而易见的事情以及没有上下文的代码。

代码块应该在引入之前解释它们即将做什么，并在运行之后解释我们刚刚学到了什么。

4. 结论
结论应该回溯学习目标，并引导读者进行其他阅读、链接或探索的想法。

好：
```
## Recap of what we did in this guide

In this guide, we explored how to build MCP tools that can be called programatically via the SDK, enabling scalable and fault-tolerant workflows. We covered:

* Setting up the MCP Server
* An unoptimized example
* A better example
* Considerations for production use cases 

You can further apply these lessons in real projects. Consider the following:

1. Add additional observability through X and Y
2. Consider the performance characteristics of this problem at scale

And so on..
```
坏：

这较少强调如何将读者学到的东西应用到他们的具体情境中。
```
We've demonstrated how the Claude Code SDK enables you to build sophisticated multi-agent systems
```

---
