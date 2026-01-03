# 使用 Promptfoo 进行评估

### 先决条件
要使用 Promptfoo，您需要在系统中安装 node.js 和 npm。有关更多信息，请遵循[本指南](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)。

您可以使用 npm 安装 promptfoo，或者直接使用 npx 运行它。在本指南中，我们将使用 npx。

*注意：对于此示例，您无需运行 `npx promptfoo@latest init`，因为此目录中已经有一个初始化好的 `promptfooconfig.yaml` 文件。*

请参阅[此处](https://www.promptfoo.dev/docs/getting-started)的官方文档。

### 入门
评估由 `promptfooconfig...` `.yaml` 文件编排。在我们的应用程序中，我们将评估逻辑分为 `promptfooconfig_retrieval.yaml`（用于评估检索系统）和 `promptfooconfig_end_to_end.yaml`（用于评估端到端性能）。在这些文件中，我们定义了以下部分：

### 检索评估

- Prompts（提示词）
    - Promptfoo 允许您以多种不同格式导入提示词。您可以在[此处](https://www.promptfoo.dev/docs/configuration/parameters)阅读更多相关内容。
    - 在我们的例子中，我们跳过每次提供新提示词的步骤，仅将 `{{query}}` 传递给每个检索“提供者”（provider）进行评估。
- Providers（提供者）
    - 我们没有使用标准的 LLM 提供者，而是为 `guide.ipynb` 中的每种检索方法编写了自定义提供者。
- Tests（测试）
    - 我们将使用 `guide.ipynb` 中使用的相同数据。我们将其拆分为 `end_to_end_dataset.csv` 和 `retrieval_dataset.csv`，并为每个数据集添加了一个 `__expected` 列，这使我们可以自动为每一行运行断言。
    - 您可以在 `eval_end_to_end.py` 中找到我们的检索评估逻辑。

### 端到端评估

- Prompts（提示词）
    - Promptfoo 允许您以多种不同格式导入提示词。您可以在[此处](https://www.promptfoo.dev/docs/configuration/parameters)阅读更多相关内容。
    - 我们的端到端评估配置中有 3 个提示词：每个对应一种方法的使用。
        - 这些函数与 `guide.ipynb` 中使用的函数相同，只是它们不调用 Claude API，而是直接返回提示词。然后，Promptfoo 负责调用 API 和存储结果的编排工作。
        - 您可以在[此处](https://www.promptfoo.dev/docs/configuration/parameters#prompt-functions)阅读更多关于提示词函数的信息。使用 Python 允许我们重用 VectorDB 类，这对于 RAG 是必要的，该类定义在 `vectordb.py` 中。
- Providers（提供者）
    - 使用 Promptfoo，您可以连接到来自不同平台的许多不同的 LLM，详见[此处](https://www.promptfoo.dev/docs/providers)。在 `guide.ipynb` 中，我们使用了默认温度为 0.0 的 Haiku。我们将使用 Promptfoo 来试验不同的模型。
- Tests（测试）
    - 我们将使用 `guide.ipynb` 中使用的相同数据。我们将其拆分为 `end_to_end_dataset.csv` 和 `retrieval_dataset.csv`，并为每个数据集添加了一个 `__expected` 列，这使我们可以自动为每一行运行断言。
    - Promptfoo 拥有广泛的内置测试，可以在[此处](https://www.promptfoo.dev/docs/configuration/expected-outputs/deterministic)找到。
    - 您可以在 `eval_retrieval.py` 中找到检索系统的测试逻辑，在 `eval_end_to_end.py` 中找到端到端系统的测试逻辑。
- Output（输出）
    - 我们定义了输出文件的路径。Promptfoo 可以输出多种格式的结果，[请参阅此处](https://www.promptfoo.dev/docs/configuration/parameters/#output-file)。或者，您可以使用 Promptfoo 的 Web UI，[请参阅此处](https://www.promptfoo.dev/docs/usage/web-ui)。

### 运行评估

要开始使用 Promptfoo，请打开终端并导航到此目录（`./evaluation`）。

在运行评估之前，您必须定义以下环境变量：

`export ANTHROPIC_API_KEY=YOUR_API_KEY`
`export VOYAGE_API_KEY=YOUR_API_KEY`

在 `evaluation` 目录中，运行以下命令之一。

- 要评估端到端系统的性能：`npx promptfoo@latest eval -c promptfooconfig_end_to_end.yaml --output ../data/end_to_end_results.json`

- 要单独评估检索系统的性能：`npx promptfoo@latest eval -c promptfooconfig_retrieval.yaml --output ../data/retrieval_results.json`

评估完成后，终端将打印数据集中每一行的结果。您也可以运行 `npx promptfoo@latest view` 以在 promptfoo UI 查看器中查看输出。

---
