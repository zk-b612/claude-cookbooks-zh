# 幕僚长代理架构

```mermaid
graph TD
    User[用户] --> Chief[幕僚长代理]
    Chief --> Memory[CLAUDE.md]
    Chief --> FinData[financial_data/]
    Chief --> Tools
    Chief --> Commands[斜杠命令]
    Chief --> Styles[输出样式]
    Chief --> Hooks[钩子]

    Tools --> Task[任务工具]
    Task --> FA[财务分析师]
    Task --> Recruiter[招聘人员]

    FA --> Scripts1[Python 脚本]
    Recruiter --> Scripts2[Python 脚本]

    style Chief fill:#f9f,stroke:#333,stroke-width:3px
    style Task fill:#bbf,stroke:#333,stroke-width:2px
    style FA fill:#bfb,stroke:#333,stroke-width:2px
    style Recruiter fill:#bfb,stroke:#333,stroke-width:2px
```
## 预期的代理通信流程

```mermaid
sequenceDiagram
    participant User
    participant Chief as 参谋长
    participant Task as 任务工具
    participant FA as 财务分析师
    participant Scripts as Python 脚本
    participant Hooks as 写入后钩子
    User->>Chief: /budget-impact 招聘 5 名工程师
    Chief->>Chief: 展开斜杠命令
    Chief->>Task: 委托财务分析
    Task->>FA: 分析招聘影响
    FA->>Scripts: 执行 hiring_impact.py
    Scripts-->>FA: 返回分析结果
    FA->>FA: 生成报告
    FA-->>Task: 返回调查结果
    Task-->>Chief: 子代理结果
    Chief->>Chief: 将报告写入磁盘
    Chief->>Hooks: 触发写入后钩子
    Hooks->>Hooks: 记录到审计跟踪
    Chief-->>User: 执行摘要
```

---
