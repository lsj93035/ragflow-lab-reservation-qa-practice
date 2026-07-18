# RAGFlow 实验室预约知识库问答实践

> 基于 RAGFlow 的实验室预约管理知识库、问答评测与 Badcase 迭代项目。

[![RAGFlow](https://img.shields.io/badge/RAGFlow-Private%20Knowledge%20Base-111827)](https://ragflow.io/)
[![Docker](https://img.shields.io/badge/Docker%20Compose-deployment-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Evaluation](https://img.shields.io/badge/evaluation-96.7%25-2ea44f)](./docs/05-evaluation-report.md)

## 项目定位

实验室预约系统涉及技术架构、角色权限、预约申请、审批流转、冲突检测、数据库设计、设备报修和系统测试等多类文档。用户需要在多份资料中查找规则，容易出现检索慢、理解不一致和引用不清晰的问题。

本项目使用 RAGFlow 搭建面向实验室预约管理的知识库问答系统，重点记录私有化部署、知识库建设、Prompt 规则、效果评估和 Badcase 迭代过程。

## 一句话架构

**业务文档 → RAGFlow 解析与切分 → Embedding 召回 → Rerank 重排 → LLM 回答 → 引用来源 / 拒答**

```mermaid
flowchart LR
    A[实验室预约管理文档] --> B[RAGFlow 知识库]
    B --> C[文档解析与分块]
    C --> D[Embedding 召回]
    D --> E[Rerank 重排序]
    E --> F[Gemini LLM]
    F --> G[中文回答与引用来源]
    F --> H[知识库外问题拒答]
    I[测试用例] --> J[效果评估]
    G --> J
    H --> J
    J --> K[Badcase 分析与规则迭代]
    K --> B
```

## 技术栈

- RAGFlow
- Docker Compose
- MySQL
- Elasticsearch
- MinIO
- Redis / Valkey
- Gemini API
- SiliconFlow `BAAI/bge-m3`
- SiliconFlow `BAAI/bge-reranker-v2-m3`

## 已完成内容

- 完成 RAGFlow 本地私有化部署并验证核心服务可用。
- 整理并导入实验室预约管理项目文档。
- 配置 Built-in 解析和 General 通用分块策略。
- 接入 Gemini 作为问答模型。
- 使用 `BAAI/bge-m3` 作为 Embedding 模型。
- 使用 `BAAI/bge-reranker-v2-m3` 对召回结果进行重排序。
- 设计覆盖常见问题、边界问题和知识库外问题的测试用例。
- 分析错误拒答、信息不完整、引用格式不自然等 Badcase。
- 给出 Prompt、知识库和评测迭代方案。

## 评测结果

| 指标 | 结果 |
| --- | --- |
| 知识库文档数 | 7 份 |
| 测试用例数 | 30 条 |
| 复测正确数 | 29 / 30 |
| 复测准确率 | 96.7% |
| 知识库外拒答 | 5 / 5 |
| 引用正确性 | 24 / 25 |
| 主要 Badcase | 错误拒答、信息不完整、引用格式不自然 |

## 作品集价值

这个项目体现的不是简单的“接入一个大模型”，而是一条完整的 AI 应用落地链路：

- 能够部署和验证本地 RAG 系统。
- 能够设计知识库文档结构、分块和召回策略。
- 能够通过 Prompt 与拒答规则控制回答边界。
- 能够设计测试集并用数据评估问答质量。
- 能够根据 Badcase 归因并提出下一轮迭代方案。

## 仓库结构

```text
.
├── README.md
├── docs
│   ├── 01-project-background.md
│   ├── 02-deployment-notes.md
│   ├── 03-knowledge-base-design.md
│   ├── 04-prompt-and-rules.md
│   ├── 05-evaluation-report.md
│   └── 06-badcase-analysis.md
└── data
    └── test-case-design.md
```

## 文档导航

- [项目背景](docs/01-project-background.md)
- [部署记录](docs/02-deployment-notes.md)
- [知识库设计](docs/03-knowledge-base-design.md)
- [Prompt 与规则](docs/04-prompt-and-rules.md)
- [评测报告](docs/05-evaluation-report.md)
- [Badcase 分析](docs/06-badcase-analysis.md)
- [测试用例设计](data/test-case-design.md)

## 项目边界

RAGFlow 是开源项目，本仓库不包含 RAGFlow 官方完整源码，也不等同于自研 RAG 框架。仓库重点是围绕真实业务文档完成知识库问答系统的部署、配置、评测和迭代。

API Key、模型供应商和本地部署环境属于运行配置，不提交到仓库。
