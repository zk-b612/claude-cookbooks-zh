# 使用 Promptfoo 进行评估



### 前提条件  
要使用 Promptfoo，你需要在系统上安装 node.js 和 npm。更多信息请参考[本指南](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)  

你可以通过 npm 安装 promptfoo，或直接使用 npx 运行。在本指南中，我们将使用 npx。  

*注意：本示例中你无需运行 `npx promptfoo@latest init`，因为本目录中已有一个初始化好的 `promptfooconfig.yaml` 文件*  

详见官方文档 [此处](https://www.promptfoo.dev/docs/getting-started)



### 快速开始
评估流程由 `promptfooconfig.yaml` 文件驱动。该文件中我们定义了以下部分：

- 提示词（Prompts）
    - Promptfoo 支持以多种格式导入提示词。更多详情请参阅[此处](https://www.promptfoo.dev/docs/configuration/parameters)。
    - 本示例将加载 3 个提示词——与 `guide.ipynb` 中从 `prompts.py` 文件获取的相同：
        - 这些函数与 `guide.ipynb` 中使用的完全一致，区别在于它们不再直接调用 Claude API，而是仅返回提示词内容。Promptfoo 将负责调用 API 并存储结果。
        - 更多关于提示函数的信息可查阅[此处](https://www.promptfoo.dev/docs/configuration/parameters#prompt-functions)。使用 Python 可让我们复用 VectorDB 类，这对 RAG 至关重要，该类在 `vectordb.py` 中定义。
- 提供商（Providers）
    - 使用 Promptfoo，你可以连接来自不同平台的多种 LLM，详见[此处](https://www.promptfoo.dev/docs/providers)。在 `guide.ipynb` 中我们使用了 Haiku 模型并设置默认温度为 0.0。现在我们将借助 Promptfoo 尝试不同的温度值，以找出最适合我们场景的配置。
- 测试项（Tests）
    - 我们将使用与 `guide.ipynb` 相同的数据集，数据位于此[Google Sheet](https://docs.google.com/spreadsheets/d/1UwbrWCWsTFGVshyOfY2ywtf5BEt7pUcJEGYZDkfkufU/edit#gid=0)。
    - Promptfoo 内置了丰富的测试方法，详见[此处](https://www.promptfoo.dev/docs/configuration/expected-outputs/deterministic)。
    - 本示例中，我们将在 `dataset.csv` 中定义一个测试（因为每行数据的评估条件各不相同），并在 `promptfooconfig.yaml` 中定义另一个适用于所有测试案例的通用测试条件。更多说明见[此处](https://www.promptfoo.dev/docs/configuration/parameters/#import-from-csv)
- 转换（Transform）
    - 在 `defaultTest` 部分，我们定义了一个转换函数。这是一个 Python 函数，用于从 LLM 的响应中提取我们希望进行测试的具体输出内容。
- 输出（Output）
    - 我们指定了输出文件的路径。Promptfoo 支持多种输出格式，详见[此处](https://www.promptfoo.dev/docs/configuration/parameters/#output-file)。此外，你也可以使用 Promptfoo 的网页界面，详见[此处](https://www.promptfoo.dev/docs/usage/web-ui)。


### 运行评估

要开始使用 Promptfoo，请打开终端并进入当前目录（`./evaluation`）。

在运行评估之前，必须先设置以下环境变量：

`export ANTHROPIC_API_KEY=YOUR_API_KEY`  
`export VOYAGE_API_KEY=YOUR_API_KEY`

在 `evaluation` 目录下，运行以下命令：

`npx promptfoo@latest eval`

如果你想提高请求的并发数（默认为 4），可运行以下命令：

`npx promptfoo@latest eval -j 25`  

评估完成后，终端会打印出数据集中每一行的评估结果。

现在你可以返回 `guide.ipynb` 分析结果了！

---
