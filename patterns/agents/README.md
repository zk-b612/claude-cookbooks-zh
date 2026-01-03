# 构建高效 Agent 指南

这是 Erik Schluntz 和 Barry Zhang 撰写的 [Building Effective Agents](https://anthropic.com/research/building-effective-agents) 的参考实现。

本仓库包含博文中讨论的常见 Agent 工作流的示例最小化实现：

- 基础构建模块
  - 提示词链式调用
  - 路由
  - 多 LLM 并行
- 高级工作流
  - 编排器-子代理
  - 评估器-优化器

## 快速开始
请参阅 Jupyter notebook 以获取详细示例：

- [基础工作流](basic_workflows.ipynb)
- [评估器-优化器工作流](evaluator_optimizer.ipynb)
- [编排器-工作节点工作流](orchestrator_workers.ipynb)

---
