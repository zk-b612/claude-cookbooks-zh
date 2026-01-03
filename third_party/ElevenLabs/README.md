# ElevenLabs <> Claude Notebook

[ElevenLabs](https://elevenlabs.io/) 提供由 AI 驱动的语音转文本和文本转语音 API，用于创建听起来自然的语音应用程序，具有语音克隆和流式合成等高级功能。

本Notebook演示了如何通过结合 ElevenLabs 的语音处理与 Claude 的智能响应来构建低延迟语音助手，并逐步优化以实现实时性能。

## 包含内容

* **[低延迟语音助手 Notebook](./low_latency_stt_claude_tts.ipynb)** - 一个交互式教程，指导您逐步构建语音助手，演示各种通过流式传输最小化延迟的优化技术。

* **[WebSocket 流式脚本](../../../../third_party/ElevenLabs/stream_voice_assistant_websocket.py)** - 一个生产就绪的对话式语音助手，具有连续麦克风输入、无缝音频播放，并使用 WebSocket 流式传输实现尽可能最低的延迟。

## 如何使用本Notebook

我们建议按照此顺序操作，以充分利用本Notebook：

### 步骤 1：设置您的环境

1. **创建虚拟环境：**
   ```bash
   # 导航到 ElevenLabs 目录
   cd /path/to/claude-cookbooks/third_party/ElevenLabs

   # 创建虚拟环境
   python -m venv venv

   # 激活它
   source venv/bin/activate  # 在 macOS/Linux 上
   # 或
   venv\Scripts\activate     # 在 Windows 上
   ```

2. **获取您的 API 密钥：**
   - **ElevenLabs API 密钥：** [elevenlabs.io/app/developers/api-keys](https://elevenlabs.io/app/developers/api-keys)

     创建 API 密钥时，请确保其具有以下最低权限：
     - Text to speech（文本转语音）
     - Speech to text（语音转文本）
     - Read access on voices（语音读取权限）
     - Read access on models（模型读取权限）

   - **Anthropic API 密钥：** [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)

3. **配置您的环境：**
   ```bash
   cp .env.example .env
   ```

   编辑 `.env` 并添加您的 API 密钥：
   ```
   ELEVENLABS_API_KEY=your_elevenlabs_api_key_here
   ANTHROPIC_API_KEY=sk-ant-api03-...
   ```

4. **安装依赖项：**
   ```bash
   # 在激活 venv 的情况下
   pip install -r requirements.txt
   ```

### 步骤 2：学习 Notebook

首先阅读 **[低延迟语音助手 Notebook](./low_latency_stt_claude_tts.ipynb)**。这个交互式指南将教您：

- 如何使用 ElevenLabs 进行语音转文本转录
- 如何生成 Claude 响应并测量延迟
- 流式传输如何减少首令牌时间
- 如何流式传输文本转语音以加快音频播放
- 不同流式传输方法之间的权衡
- 为什么 WebSocket 流式传输能在延迟和质量之间提供最佳平衡

该 Notebook 在每一步都包含性能指标和比较，帮助您理解每种优化的影响。

### 步骤 3：试用生产脚本

在理解了 Notebook 中的概念后，运行 **[WebSocket 流式脚本](../../../../third_party/ElevenLabs/stream_voice_assistant_websocket.py)** 以体验功能齐全的语音助手：

```bash
python stream_voice_assistant_websocket.py
```

**工作原理：**
1. 按下 Enter 开始录音
2. 向麦克风说出您的问题
3. 按下 Enter 停止录音
4. 助手将用自然的语音进行回复
5. 重复操作或按 Ctrl+C 退出

该脚本演示了以下功能的生产就绪实现：
- 使用 sounddevice 进行实时麦克风录音
- 保留上下文的连续对话
- 基于 WebSocket 的流式传输以实现最小延迟
- 用于无缝播放的自定义音频队列

## 故障排除

### 音频爆音或噼啪声

**症状：** 在播放过程中，您可能会偶尔听到短暂的爆音、咔嗒声或音频中断。

**解释：**

出现这种情况是因为脚本使用 MP3 格式的音频，这是 ElevenLabs 免费套餐所要求的。当以实时块流式传输 MP3 数据时，FFmpeg 偶尔会接收到无法解码的不完整帧。这通常发生在：
- 流式传输开始时（第一个块可能太小）
- 网络延迟期间
- 音频生成结束时（最后一个块可能不完整）

脚本会通过跳过失败的块（在音频解码逻辑中使用 try-except 模式）来自动处理这些情况，这可以防止错误出现在控制台中，但可能会导致短暂的音频间隙，表现为爆音或咔嗒声。

**影响：**
- 音频播放正常继续
- 短暂的爆音或咔嗒声通常无法察觉或很轻微
- WebSocket 连接保持稳定
- 不会丢失任何功能

**解决方案：**

这是在免费套餐上使用 MP3 格式时的预期行为。如果您想完全消除音频爆音：
1. 升级到付费的 ElevenLabs 套餐
2. 修改脚本以使用 `pcm_44100` 格式代替 MP3
3. PCM 格式提供更清晰的流式传输，没有解码问题

### API 密钥问题

**症状：** `AssertionError: ELEVENLABS_API_KEY is not set` 或 `AssertionError: ANTHROPIC_API_KEY is not set`

**解决方案：**
1. 验证您已将 `.env.example` 复制为 `.env`：`cp .env.example .env`
2. 编辑 `.env` 并确保两个 API 密钥都设置正确
3. 检查 API 密钥中是否有拼写错误或多余空格
4. 确认您的 ElevenLabs 密钥具有所需权限（见步骤 1）

### 依赖项问题

**症状：** `ImportError: PortAudio library not found` 等错误或音频播放失败

**解决方案：**

**macOS：**
```bash
brew install portaudio ffmpeg
```

**Ubuntu/Debian：**
```bash
sudo apt-get install portaudio19-dev ffmpeg
```

**Windows：**
- 从 [ffmpeg.org](https://ffmpeg.org/download.html) 安装 FFmpeg
- 将 FFmpeg 添加到您的系统 PATH
- 在 Windows 上，PortAudio 通常随 sounddevice 自动安装

然后重新安装 Python 依赖项：
```bash
pip install -r requirements.txt
```

### 麦克风权限

**症状：** `OSError: [Errno -9999] Unanticipated host error` 或无法访问麦克风

**解决方案：**
- **macOS：** 转到系统偏好设置 → 安全性与隐私 → 隐私 → 麦克风，并启用终端（或您的 Python IDE）
- **Windows：** 转到设置 → 隐私 → 麦克风，并为 Python/终端启用麦克风访问权限
- **Linux：** 检查您的用户是否在 `audio` 组中：`sudo usermod -a -G audio $USER`（然后注销并重新登录）

测试您的麦克风设置：
```bash
python -c "import sounddevice as sd; print(sd.query_devices())"
```

### WebSocket 连接失败

**症状：** 连接错误、超时或流中断

**解决方案：**
1. 检查您的网络连接是否稳定
2. 验证防火墙未阻止 WebSocket 连接（端口 443）
3. 尝试暂时禁用 VPN 或代理
4. 确保您未超过 API 速率限制（请参阅 ElevenLabs 仪表板以了解使用情况）

如果您继续遇到问题，请查看 [ElevenLabs Status](https://status.elevenlabs.io/) 获取服务更新。

## 项目创意

一旦您熟悉了语音助手，这里有一些您可以构建的启发式项目：

- **会议记录员** - 实时录制并转录会议，然后使用 Claude 从对话中生成摘要、行动项目和关键要点。

- **语言学习导师** - 通过实时反馈练习任何语言的对话。Claude 可以纠正发音，建议更好的措辞，并根据您的技能水平调整难度。

- **互动讲故事的人** - 创建“你自己的冒险”游戏，其中 Claude 叙述故事并对您的口头选择做出回应，为每个角色使用不同的语音角色。

- **免提编码助手** - 在双手保持在键盘上时口头描述代码更改、错误或功能。非常适合橡皮鸭调试或单人结对编程。

- **语音激活智能家居** - 构建用于控制家用设备的自然对话界面。询问诸如“天气是否足够冷以打开暖气？”之类的复杂问题，而不是简单的开/关命令。

- **个人语音日记** - 通过说出您的想法来记日记。Claude 可以按主题组织条目，随着时间的推移跟踪您的情绪，并在您需要时提供相关的过去条目。

## 关于 ElevenLabs 的更多信息

这里有一些有用的资源可以加深您的理解：

- [ElevenLabs 平台](https://elevenlabs.io/) - 官方网站
- [API 文档](https://elevenlabs.io/docs/overview) - 完整的 API 参考
- [语音库](https://elevenlabs.io/voice-library) - 探索可用的语音
- [API 游乐场](https://elevenlabs.io/app/speech-synthesis/text-to-speech) - 交互式测试语音
- [Python SDK](https://github.com/elevenlabs/elevenlabs-python) - 官方 Python SDK

---
