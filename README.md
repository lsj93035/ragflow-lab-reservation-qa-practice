# RAGFlow Lab Reservation QA Practice

基于 RAGFlow 的实验室预约管理知识库问答系统实践项目。

本仓库不包含 RAGFlow 官方完整源码，主要用于记录本人围绕“实验室预约管理系统”业务场景完成的 AI 知识库问答应用落地过程，包括部署验证、知识库建设、Prompt 规则、效果评估和 Badcase 分析。

## 项目定位

实验室预约管理系统涉及技术架构、角色权限、预约申请、审批流转、冲突检测、数据库设计、设备报修和系统测试等多类说明文档。用户在查找规则或理解系统流程时，需要在多份文档中检索，效率较低。

本项目基于 RAGFlow 搭建知识库问答系统，实现：

- 自然语言提问
- 知识库文档检索
- Rerank 召回重排序
- LLM 生成回答
- 引用来源展示
- 知识库外问题拒答
- 测试用例评估与 Badcase 迭代

## 技术栈

- RAGFlow
- Docker Compose
- MySQL
- Elasticsearch
- MinIO
- Redis / Valkey
- Gemini API
- SiliconFlow BAAI/bge-m3
- SiliconFlow BAAI/bge-reranker-v2-m3

## 本人完成内容

- 完成 RAGFlow 本地私有化部署，并验证核心服务可用。
- 整理并导入 7 份实验室预约管理项目文档。
- 配置 Built-in 解析方式与 General 通用分块策略。
- 接入 Gemini 作为问答模型，使用 BAAI/bge-m3 作为 Embedding 模型。
- 启用 BAAI/bge-reranker-v2-m3 对召回结果进行重排序。
- 设计 30 条测试用例，覆盖常见问题、边界问题和知识库外问题。
- 复测正确回答 29/30，准确率 96.7%。
- 知识库外问题正确拒答 5/5。
- 归因错误拒答、信息不完整、引用格式不自然等 Badcase，并给出迭代方案。

## 核心数据

| 指标 | 结果 |
| --- | --- |
| 知识库文档数 | 7 份 |
| 测试用例数 | 30 条 |
| 复测正确数 | 29 / 30 |
| 复测准确率 | 96.7% |
| 知识库外拒答 | 5 / 5 |
| 引用正确性 | 24 / 25 |
| 主要 Badcase 类型 | 错误拒答、信息不完整、引用格式不自然 |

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

## 说明

RAGFlow 是开源项目，本仓库仅记录本人基于 RAGFlow 进行 AI 应用落地、知识库运营和产品效果评估的实践过程。项目重点不是自研 RAGFlow 底层框架，而是围绕真实业务文档完成知识库问答系统的部署、配置、评测和迭代。

