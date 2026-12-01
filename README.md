# 深度学习课程大作业 · Lab4 · 可追溯的课程答疑助手

深度学习课程结课大作业，选题二「可追溯的课程答疑助手」。三人组队，NeurIPS 2026 格式英文报告，周四（2026-12-03）提交。

## 课题简介

不是把 RAG 跑起来，而是证明「检索有用还是重排有用」：固定生成模型（Qwen2.5-0.5B-Instruct）+ 自训练小型重排网络，四种条件（direct / RAG / rerank / gold）组成诊断链，把增益归因到具体环节。

## 目录结构

```
lab4/
├── doc/
│   ├── 课题二_任务解析与三人分工.md       # 任务解析 + 三人分工 + 排期
│   └── requirement/                      # 课程任务书
│       ├── 深度学习课程结课大作业任务书.pptx
│       └── 深度学习课程结课大作业任务书.md
├── attachments/                          # NeurIPS 2026 官方 LaTeX 模板
│   ├── Formatting_Instructions_For_NeurIPS_2026.zip
│   └── Formatting_Instructions_For_NeurIPS_2026/
│       ├── neurips_2026.tex
│       ├── neurips_2026.sty
│       └── checklist.tex
├── references/
│   ├── rag/                              # RAG 参考论文 + 官方示例代码
│   │   ├── RAG_NeurIPS_2020.pdf
│   │   ├── RAG_arxiv_2005.11401.pdf
│   │   └── rag_code/
│   │       ├── finetune.py
│   │       ├── eval_rag.py
│   │       ├── use_own_knowledge_dataset.py
│   │       └── ...
│   └── ppt/可参考风格/                    # 答辩 PPT 风格参考
│       ├── 2026-7-21-上午-生态概述-指令集.pptx
│       └── 2026-7-21-下午-软件栈.pptx
├── .gitignore
└── README.md
```

## 三人分工

| 成员 | 负责 |
|---|---|
| 成员 1 | 数据（快检 84 题）+ PPT + 答辩主讲 |
| 成员 2 | 训练与验证 |
| 成员 3 | 论文 + 精细标注（36 题）+ 复现验证 + 打包 |

详见 `doc/课题二_任务解析与三人分工.md`。

## 关键时间点

- 周四 2026-12-03 提交
- 测试集周三晚冻结，之后不改配置

## 参考论文

Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks（Lewis et al., NeurIPS 2020）

- 论文：`references/rag/RAG_NeurIPS_2020.pdf`
- 代码：`references/rag/rag_code/`
