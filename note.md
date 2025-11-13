# 重掩码任务流程笔记

## 任务目标

### 背景

在 **Mask-based Diffusion Language Models (DLMs)** 中，模型往往难以对错误生成的 token 进行有效修正。一旦某个 token 被生成，它通常会在后续的扩散过程中保持固定，导致生成文本在质量和一致性上受到限制。

### 目标

希望设计一种重掩码机制，使基于扩散的文本生成中的文本修正更加灵活。本任务旨在设计一种**重掩码（Re-masking）机制**，以提升基于扩散的文本生成模型在生成过程中的**动态修正能力**，使模型能够在采样过程中灵活地重新掩盖并重生成潜在错误的 token，从而改进生成质量与可控性。

### 任务概览

1. **模型实现：RemeDi（Remasking-enabled Diffusion Language Model）**
    - 模型应包含 **TPS（Token Prediction Stream）** 与 **UPS（Unmasking Policy Stream）** 两个部分。
    - 需确保模型在**思想上与论文提出的重掩码机制一致**，即能够在扩散步骤中动态地重新掩盖不确定的 token。
2. **Remask SFT 训练**
    - 基于实现的 RemeDi 模型，利用加噪后的输入序列进行监督微调（SFT）训练，验证重掩码机制在有监督场景下的效果。
3. **Remask RL 理论理解**
    - 掌握参考论文中 Remask RL ****的数学原理。

### 参考论文

https://arxiv.org/abs/2509.23653，

</aside>

## TPS参考模型

LLaDA（Large Language Diffusion with mAsking）是一种基于扩散（diffusion）机制 的大型语言模型，由 GSAI‑ML（中国人民大学计算机学院／机器智能与社会分析研究院）提出。

**重要链接：**

- [Hugging Face 页面](https://huggingface.co/GSAI-ML/LLaDA-8B-Instruct)
- [论文](https://arxiv.org/abs/2502.09992)
- [GitHub 仓库](https://github.com/ML-GSAI/LLaDA)

## 可选数据集（非必须，可自由）

- S1K：[GitHub 仓库](https://github.com/simplescaling/s1)，[Hugging Face](https://huggingface.co/datasets/simplescaling/s1K-1.1)
- MATH-500：[Hugging Face](https://huggingface.co/datasets/HuggingFaceH4/MATH-500)
- opc-sft-stage2: [Hugging Face](https://huggingface.co/datasets/OpenCoder-LLM/opc-sft-stage2)
- 或者任何其他你认为合适的数据集

## 任务时间与要求

| **时间要求** | 5天内完成任务或尽可能取得进展 |
| --- | --- |
| **演示日要求** | 展示实际成果（实际进度，思维过程比展示形式更重要） |
| **计算预算** | 100元人民币（可报销），任何算力平台都可以，如有超出面试通过可考虑报销 |
| **辅助工具** | 允许并鼓励使用任何LLM、编码助手和个人/专业帮助。我们测试下来Gemini 2.5 Pro 数学表现不错 |

## 预期成果

<aside>

您需要完成以下任务：

- 模型架构设计：复现论文中的RemeDi或者自行设计RemeDi
- 数据的预处理：构造加入噪声的输入序列与所需的labels标签
- 监督微调：基于处理的数据集进行模型的监督微调
- 效果展示：demo展示模型效果
- 理解Remask RL的数学原理
- 记录和分析整个过程中的发现与挑战
- 各种报错的原因和反思
- 你对构架的理解与技术路线的选择
- 在终面当天展示您的实际进展和结果
</aside>