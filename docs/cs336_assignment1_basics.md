# CS336作业拆分
## 总览
### 我都需要实现什么
- [ ] Byte-pair encoding (BPE) tokenizer
    ==NOTE: 这个是什么鬼东西，现在还不知道==
- [ ] Transformer language model (LM)
    ==NOTE：这似乎是实现一个大语言模型？==
- [ ] The cross-entropy loss function and the AdamW optimizer
    ==NOTE：这个难道是我在机器学习中学过的，实现交叉熵损失函数和一个优化器？==
- [ ] The training loop, with support for serializing and loading model and optimizer state
    ==NOTE：训练循环，并支持序列化与加载模型和优化器状态==
    - 这里我的疑问：支持序列化是什么？
    - 训练循环的意义是什么？
### 我需要运行什么
- NOTE：“实现什么” && “运行什么”
    - 实现什么：让我写代码实现相应的功能
    - 运行什么：这部分功能已经提供，我只要调用运行即可
- 在TinyStories数据集上训练BPE分词器
- 对数据集进行训练分词器编码，将其转换为整数ID序列
    - 这个ID序列我的理解是：将问题转化为ID序列，进而利用线性代数——矩阵相关的工具进行训练？
- 在TinyStories数据集上进行TransformerLM训练
- 使用训练好的TransformerLM生成样本并评估困惑度
    - 这个似乎是一个指标什么的吧！
- 在OpenWebText上进行模型训练，并将您获得的困惑度提交到排行榜
### 代码具体在哪里写
- cs336_basics/*：在这个文件夹下写所有的代码
    ==NOTE：这个文件夹下什么也没有，需要我从零还是写==
- adapters.py：正如其名，在这里填入我在 cs336_basics/* 这个文件夹下实现的代码的接口
- test_*.py：此文件包含所有必须通过的测试，这些测试将调用adapters.py中定义的API。
    ==WARNING：不能编辑这里的代码==