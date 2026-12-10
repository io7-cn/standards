# 参考实践

[规范目录](README.md) · [English](../en/reference-patterns.md)

选择适合项目的做法并记录决策。

| 场景 | 推荐做法 |
| --- | --- |
| 一个仓库包含多个组件 | 保持顶层目录和组件所有者清晰，分别记录构建指令与发布触发条件。共享依赖变更时验证受影响的组件。 |
| 已有集成或维护分支 | 记录各分支用途、保护方式、由谁[晋级](../glossary.md#promotion)，以及修复如何进入所有受支持版本。可行时让发布环境独立于分支名称。 |
| 配置跨越多个层次 | 按需同步更新安全默认值、绑定、[部署声明](../glossary.md#manifest)、验证及入门文档。 |
| [共享契约](../glossary.md#contract)发生变更 | 盘点消费方，按需分阶段引入兼容契约，针对消费方实际使用的版本验证。记录[上线](../glossary.md#rollout)顺序及旧版本支持情况。 |
| 构建与部署由不同团队负责 | 交付[不可变制品](../glossary.md#artifact)身份及构建证据。由部署负责人审批[晋级](../glossary.md#promotion)、使[实际状态](../glossary.md#desired-state)与期望一致，并核验实际运行版本。 |
| 迁移或恢复需要演练 | 使用隔离环境和有代表性的脱敏或合成数据。记录已验证版本、耗时、恢复结果及待验证的生产条件。 |

<a id="correlated-process-telemetry"></a>

## 可关联的流程遥测

本例以虚构的队列操作 `report.generate` 说明 [COD-04](02-development/coding-standards.md) 和 [SEC-01](03-quality/security-standards.md)。复用已有[插桩](../glossary.md#instrumentation)，仅补充缺失的业务语义。

| 边界 | 信号及其含义 |
| --- | --- |
| 请求及队列交接 | 复用框架请求调用链，通过[链路上下文或关联链接](../glossary.md#distributed-tracing)将经批准的关联信息传至后台处理；工作进程不必共用一条长时间持续的请求调用链。 |
| 工作进程开始并调用依赖 | 将队列等待测量为时长，并复用依赖调用链。区分队列等待与执行耗时。 |
| 安排重试 | 现有插桩未覆盖时，补充结构化 `retry_scheduled` 事件，携带尝试次数及经审查、取值有限的原因类别。区分单次尝试失败与最终操作结果。 |
| 操作完成 | 记录最终操作结果，例如 `succeeded`、`rejected`、`failed` 或 `cancelled`。为操作计数与耗时指定一个插桩责任方，避免多个包装层重复计数。 |

[指标维度](../glossary.md#metric-cardinality)使用取值有限的 `operation` 和 `outcome`。经批准且不敏感的关联标识放在日志或调用链中，不作为指标标签。排除凭据、带查询的原始 URL、文件内容及请求／响应／作业载荷。

验证时，按适用范围让合成的成功、拒绝、重试后恢复、最终失败及取消场景经过已配置的网关／代理、应用和采集目的端。查询已采集的日志、调用链与指标，核对关联、结果及已定义的尝试／操作测量语义。发送易识别的合成敏感值标记，确认其未出现在上游访问日志及所有已采集信号中。逐次运行证据按 [TST-06](03-quality/testing-standards.md) 和 [MNT-09](05-maintenance/maintenance-standards.md#验收记录不进入源码仓库) 保存在仓库之外。
