# Claude Code 官方 OpenTelemetry 监控指南

> 参考资料：[Claude Code 官方文档 — Monitoring Usage](https://code.claude.com/docs/en/monitoring-usage)

---

## 概述

Claude Code 原生支持通过 **OpenTelemetry (OTel)** 对使用情况、成本及工具活动进行全面监控，可无缝接入主流可观测性平台（Prometheus、Datadog 等）。

---

## 快速启用

### 第一步：开启遥测

设置以下环境变量以启用遥测功能：

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
```

### 第二步：选择导出器

根据实际需求选择一种或多种导出器：

| 导出器 | 适用场景 |
|--------|----------|
| **OTLP** | 接入 Jaeger、Tempo 等 OTLP 兼容后端 |
| **Prometheus** | Prometheus + Grafana 监控体系 |
| **Console** | 本地调试与快速验证 |

### 第三步：连接监控端点

将导出器指向目标监控平台地址，例如：

```bash
# 示例：接入 OTLP 端点
export OTEL_EXPORTER_OTLP_ENDPOINT=http://your-collector:4318
```

---

## 可采集数据

### 指标（Metrics）

| 指标 | 说明 |
|------|------|
| 会话数 | 总会话数量统计 |
| 代码行数 | 生成/修改的代码行数 |
| 成本 | 按会话或时间窗口的费用估算 |
| Token 使用量 | 输入 / 输出 token 消耗 |

### 事件（Events）

- **用户提示事件**：记录每次用户交互的元数据
- **API 调用事件**：记录工具调用频率与结果

> 注意：事件仅包含元数据（如时间戳、调用类型），不包含提示词或响应内容。

---

## 多团队组织支持

通过**自定义属性（Custom Attributes）**，可实现跨团队的成本追踪与分析：

```bash
# 注入部门/团队等维度信息
export OTEL_RESOURCE_ATTRIBUTES="team=backend,department=engineering,cost_center=cc-001"
```

支持的分析维度示例：

- 按团队 / 部门拆分成本
- 用户级别使用量统计
- 工具调用频率排行

---

## 典型集成方案

```
Claude Code
    └─→ OTel SDK（内置）
            └─→ OTLP / Prometheus / Console 导出器
                    └─→ Prometheus + Grafana
                    └─→ Datadog
                    └─→ AWS CloudWatch
                    └─→ 其他 OTel 兼容平台
```
