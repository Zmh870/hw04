实验记录：开源语音识别（ASR）实践



&#x20;1. 基本信息

实验日期：2026年3月26日

操作系统：Windows 10/11

Python版本：3.11.5

Whisper版本： 20250625

实验环境：Jupyter Notebook

使用的ASR工具：OpenAI Whisper

模型类型：base（基础模型，约150MB）



&#x20;2. 音频文件信息

音频文件：jianying.mp4

文件大小：587 KB
音频时长：15 秒

音频来源：剪映APP生成（使用内置音色/克隆音色）

3. 实验步骤

环境准备：安装 `openai-whisper` 包 (`pip install openai-whisper`)

模型加载：首次运行自动下载 `whisper-base` 模型

音频识别：使用 `whisper.load\_model("base").transcribe()` 方法

参数设置：指定语言为中文 (`language="zh"`)



&#x20;4. 识别结果

"大家好，欢迎来到人工智能通识课。今天我们要学习如何使用AI进行语音识别。"

5\. 性能指标

置信度：92.34%

处理时间：43 秒

音频时长：15秒

识别速度：实时率的 0.35 倍


6. 结果分析

准确性评估

优点：识别准确率较高，对标准普通话支持良好

不足：对背景噪音、口音、方言的识别仍有提升空间

无明显识别错误

性能评估

速度：首次加载模型较慢（需下载），后续识别速度可接受

资源占用：CPU占用较高，内存占用约500MB-1GB

适用场景：适合短音频、教育场景、普通话内容识别



 遇到的问题与解决方案

问题1：ModuleNotFoundError: No module named 'whisper'

原因：未安装 `openai-whisper` 包

解决方案：`pip install openai-whisper`



问题2：\[WinError 2] 系统找不到指定的文件

原因：缺少 FFmpeg 依赖

解决方案：安装 FFmpeg 并添加到系统 PATH



8. 结论

通过本次实验，成功实现了：

1\.  使用 OpenAI Whisper 完成中文语音识别

2\.  对剪映生成的音频文件进行准确转录

3\.  保存识别结果并记录实验数据

4\.  评估了开源 ASR 工具的实际性能



Whisper 在标准普通话识别任务中表现出色，准确率高，但需注意其依赖（FFmpeg）和资源消耗。对于教育、会议记录等场景具有实用价值。





