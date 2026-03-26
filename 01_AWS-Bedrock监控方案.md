# Claude Code + Amazon Bedrock 监控方案

> 参考资料：[guidance-for-claude-code-with-amazon-bedrock / MONITORING.md](https://github.com/aws-solutions-library-samples/guidance-for-claude-code-with-amazon-bedrock/blob/main/assets/docs/MONITORING.md)

---

## 整体架构

通过 **OpenTelemetry (OTEL) Collector** 收集 Claude Code 的使用指标，数据流转链路如下：

```
Claude Code
    └─→ Application Load Balancer (ALB)
            └─→ ECS Fargate（运行 ADOT Collector）
                    └─→ Amazon CloudWatch（可视化仪表盘）
```

---

## 收集的指标

| 指标类型 | 具体内容 |
|----------|----------|
| **Token 用量** | 输入 / 输出 / 总 token 数 |
| **使用统计** | 会话数、活跃时间、成本估算 |
| **性能指标** | 请求次数、响应时间、错误率 |

每个指标均携带以下维度标签，便于分组分析：

- 用户邮箱
- 部门 / 团队
- 成本中心

---

## 功能模块

### 1. 配额监控（Quota Monitoring）

可选功能，用于跟踪每个用户的月度 token 消耗。

- 持续追踪用户级别的 token 使用量
- 当用户**接近或超过限额**时，通过 **Amazon SNS** 自动发送告警通知

### 2. 分析管道（Analytics Pipeline）

可选的高级分析功能，构建长期数据分析能力。

- 将指标通过 **Kinesis Data Firehose** 流式写入 **S3 数据湖**（Parquet 格式）
- 支持长期历史数据查询
- 实现用户 / 部门级别的成本分摊

---

## 部署方式

通过以下命令进行交互式部署：

```bash
poetry run ccwb init
```

该命令将自动创建所需的全部 AWS 基础设施：

- VPC
- ECS 集群
- Application Load Balancer
- CloudWatch Dashboard
- 自定义域名 + HTTPS（自动申请 ACM 证书）

---

## 用户端体验

- **对用户完全透明**：安装时自动完成监控配置，无需手动操作
- **自动提取用户信息**：通过 OTEL helper 二进制文件从 JWT token 中提取
- **隐私优先**：仅采集**使用量指标**，不采集任何对话内容

---

## 安全设计

| 层面 | 措施 |
|------|------|
| **网络隔离** | ECS 任务运行在**私有子网**，ALB 面向公网接收指标 |
| **传输加密** | 支持 HTTPS 全链路加密 |
| **访问控制** | 安全组限制访问端口 |
