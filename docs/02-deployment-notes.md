# 部署记录

## 部署方式

本项目采用本地 Docker Compose 部署方式，完成 RAGFlow 私有化运行环境搭建与端到端功能验证。

## 核心服务

- RAGFlow
- MySQL
- Elasticsearch
- MinIO
- Redis / Valkey

## 模型配置

- 问答模型：Gemini API
- Embedding 模型：SiliconFlow / BAAI/bge-m3
- Rerank 模型：SiliconFlow / BAAI/bge-reranker-v2-m3

## 验证链路

1. 启动 Docker Compose 服务。
2. 登录 RAGFlow 控制台。
3. 创建知识库。
4. 上传实验室预约管理项目文档。
5. 配置文档解析与 Chunk 策略。
6. 配置问答模型、Embedding 模型和 Rerank 模型。
7. 创建 Assistant 并配置 Prompt。
8. 执行测试用例，记录回答、引用和拒答情况。

## 部署边界

当前部署为本地私有化部署和可演示验证，不是面向大量真实用户的生产级上线。若后续正式上线，需要进一步补充：

- 服务器部署
- 域名与 HTTPS
- 用户权限体系
- 日志与监控
- 用户反馈入口
- 数据安全与脱敏策略

