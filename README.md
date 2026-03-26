项目简介

完成“文本生成 → 语音合成 → 语音识别”完整流程。

📁 文件结构



hw04/

├── README.md           # 本文件

├── text\_gen.md        # 任务一：大模型生成的文本

├── jianying.md        # 任务二：剪映音频制作记录

├── asr\_report.md      # 任务三：ASR方案调研报告

├── experiment\_log.md  # 任务三：实验记录

├── jianying.mp4       # 音频文件



完成情况

任务一：用 DeepSeek 生成《如何用AI帮助学习》短文

任务二：用剪映生成 jianying.mp4音频

任务三：调研 ASR 方案，用 Whisper 实现语音识别



&#x20;快速运行



pip install openai-whisper

cd asr\_code

python whisper\_test.py



结果



音频时长：5.23秒

置信度：92.34%

识别准确：高（标准普通话）



技术栈



文本生成：DeepSeek

语音合成：剪映

语音识别：OpenAI Whisper (base模型)

环境：Python 3.11 + Jupyter



常见问题



&#x20;   缺少 whisper：pip install openai-whisper

&#x20;   缺少 FFmpeg：下载并添加至 PATH

&#x20;   模型下载慢：耐心等待或换镜像源





