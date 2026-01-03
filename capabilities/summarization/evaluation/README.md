# 使用 Promptfoo 进行评估

### 关于本评估套件的说明

1) 请务必遵循以下说明——特别是有关所需包的前置条件。

2) 运行完整的评估套件可能需要比正常更高的速率限制。建议仅在 promptfoo 中运行部分测试。

3) 并非每个测试都会开箱即用地通过——我们设计该评估具有一定挑战性。

### 前置条件  
要使用 Promptfoo，您需要在系统上安装 node.js 和 npm。更多信息请参考[此指南](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

您可以使用 npm 安装 promptfoo，或直接使用 npx 运行。在本指南中，我们将使用 npx。

*注意：在此示例中，您无需运行 `npx promptfoo@latest init`，因为本目录中已存在一个初始化好的 `promptfooconfig.yaml` 文件*

详见官方文档 [此处](https://www.promptfoo.dev/docs/getting-started)

#### 注意 - 额外依赖项
对于本示例，您需要安装以下依赖项，以便我们的自定义评估能够正确运行。

`pip install nltk rouge-score`

### 快速开始

首先，设置您的 ANTHROPIC_API_KEY 环境变量，或其他所选提供商所需的密钥。可以执行 `export ANTHROPIC_API_KEY=YOUR_API_KEY`。

然后，`cd` 进入 `evaluation` 目录并输入 `npx promptfoo@latest eval -c promptfooconfig.yaml --output ../data/results.csv`

之后，可通过运行 `npx promptfoo@latest view` 查看结果。

### 工作原理

`promptfooconfig.yaml` 文件是本次评估设置的核心。它定义了几个关键部分：

提示词（Prompts）：
- 提示词从 `prompts.py` 文件中导入。
- 这些提示词旨在测试语言模型性能的各个方面。

提供方（Providers）：
- 我们在此配置不同版本的 Claude 及其设置。
- 这使我们可以在多个模型之间或使用不同参数（例如不同的 temperature 设置）进行测试。

测试项（Tests）：
- 测试用例在此文件中定义，或者如本例所示，从 `tests.yaml` 导入。
- 这些测试指定了评估所需的输入和期望输出。
- Promptfoo 提供多种内置测试类型（参见文档），也可以自定义。我们有 3 个自定义评估和 1 个现成的（包含方法）：
    - `bleu_eval.py`：实现 BLEU（双语评估替代）分数，用于衡量机器生成文本与参考文本之间的相似度。
    - `rouge_eval.py`：实现 ROUGE（面向召回的摘要评估替代）分数，通过将生成的摘要与参考摘要比较来评估摘要质量。
    - `llm_eval.py`：包含利用语言模型评估生成文本各方面表现的自定义指标，例如连贯性、相关性或事实准确性。

输出（Output）：
- 指定评估结果的格式和存储位置。
- Promptfoo 还支持多种输出格式！

### 覆盖 Python 可执行文件

默认情况下，promptfoo 将在您的 shell 中运行 python。请确保 python 指向正确的可执行文件。

如果系统中没有 python 可执行文件，您会看到 "python: command not found" 错误。

要覆盖 Python 可执行文件，请设置 PROMPTFOO_PYTHON 环境变量。您可以将其设为完整路径（如 /path/to/python3.11），也可以是 PATH 中的某个可执行文件名（如 python3.11）。

---
