# 11. [API](../../glossary.md#api) 与数据规范

[规范目录](../README.md) · [English](../../en/02-development/api-data-standards.md) · [P1](../../glossary.md#priority)


**适用范围与责任人：** [REST](../../glossary.md#rest)、[gRPC](../../glossary.md#grpc) 及其他 [RPC](../../glossary.md#rpc) 契约、数据库和[数据迁移](../../glossary.md#migration)。契约所有者协调消费方，数据所有者批准迁移和恢复方案。

## 规范

- **API-01 MUST（必须）** 定义契约真源：[REST](../../glossary.md#rest) 用 [OpenAPI](../../glossary.md#openapi)，[gRPC](../../glossary.md#grpc) 用 [Protobuf](../../glossary.md#protobuf)，其他 [RPC](../../glossary.md#rpc) 用等效 [Schema](../../glossary.md#schema)。与实现、示例同步版本管理，在 [CI](../../glossary.md#ci-cd) 验证客户端生成和兼容性。[REST](../../glossary.md#rest) 优先用资源名词、一致命名和正确 [HTTP](../../glossary.md#http) 语义（如 `GET /v1/orders/{orderId}`）；记录过滤条件、允许排序字段和带稳定排序的[有界分页](../../glossary.md#pagination)。[Protobuf](../../glossary.md#protobuf) 保留已删除字段的编号和名称。

  对外公开的每个应用用例均在其[契约](../../glossary.md#contract)中显式声明操作及可预期[结果](../../glossary.md#operation-result)。即使文件流、[Cookie](../../glossary.md#cookie) 或其他传输形式需要手工[输入绑定](../../glossary.md#model-binding)或响应呈现，该要求仍然适用。传输适配器可读取这些输入、调用已声明的操作并呈现输出。属于该用例的身份、存储逻辑及业务编排通过应用操作及其依赖完成；协议处理按 [COD-10](coding-standards.md) 留在适配器内。使用所选契约技术表达业务输入与结果，共享业务 Contract 模型不包含原始宿主请求／响应类型及纯协议数据。按 [TST-02](../03-quality/testing-standards.md) 验证手工适配的路径，并按 API-03 保持受支持契约的兼容性。

  文件仅随资源创建或更新提交时，可通过同一个 [multipart/form-data](../../glossary.md#multipart) 请求提交结构化资料与文件部分，由传输适配器绑定到已声明的操作。明确各部分名称、编码及文件替换／省略的含义。单个请求本身不保证数据库与外部文件存储更新的原子性：按 API-04 明确部分失败时的清理和重试行为。单独读取文件及具有独立生命周期的文件，仍按实际使用方式设计接口，并保留 [SEC-02](../03-quality/security-standards.md) 的校验与授权要求。

- **API-02 MUST（必须）** 记录校验、[鉴权](../../glossary.md#authentication-and-authorization)、[限流](../../glossary.md#rate-limit)、超时和稳定的机器可读错误。[REST](../../glossary.md#rest) 使用 [RFC 9457 Problem Details](../../glossary.md#rfc) 或已记录的既有错误结构。请求无效用 400，未[认证](../../glossary.md#authentication-and-authorization)或[认证](../../glossary.md#authentication-and-authorization)无效用 401，无权限用 403，资源不存在或有意隐藏用 404，状态冲突用 409，[限流](../../glossary.md#rate-limit)用 429，服务端故障用 5xx。[gRPC](../../glossary.md#grpc) 使用标准状态码和安全错误详情。不得暴露堆栈、密钥或[跨租户](../../glossary.md#tenant-isolation)数据。

  在各操作的[契约](../../glossary.md#contract)中声明调用者可处理的预期业务失败；[NOF](../../glossary.md#nof) 项目使用 `FailureCase`。Application 将领域[结果](../../glossary.md#operation-result)映射为声明的分支，Domain 保持独立于 Contract。技术异常与取消由基础设施策略处理，不将其凑入业务失败分支。

  框架能按契约将已声明类型的失败映射为标准 [HTTP](../../glossary.md#http) 错误响应时，优先复用该映射，并验证其保留了声明的语义。端点语义和 HTTP 状态已足以确定客户端恢复动作时，避免增加仅重复表达该结果的自定义字段。面向用户的标题和详情作为展示文本，不解析其措辞来决定程序行为。客户端确需区分同一状态下的多种失败时，定义并记录稳定的机器可读标识。采用 [Problem Details](../../glossary.md#rfc) 时，以 `type` 作为问题的主要标识；采用既有错误结构时，复用合适且已有文档说明的错误码。受支持错误响应的变更遵循 API-03。

- **API-03 MUST（必须）** 兼容性增量应保留对现有受支持客户端的支持。删除、改变语义或默认值、新增必填输入、改变不兼容类型均视为[破坏性变更](../../glossary.md#breaking-change)；通过版本或分阶段迁移处理，通知所有者并走[弃用流程](../05-maintenance/maintenance-standards.md)。协调受影响的 [Schema](../../glossary.md#schema)／包、服务、[UI](../../glossary.md#ui)、[CLI](../../glossary.md#cli)、[SDK](../../glossary.md#sdk)、测试和文档；验证各受影响客户端实际使用的契约版本。

  是否可直接修订未发布契约而不支持已放弃的内部中间方案，按[首次部署基线条件](#first-deployment-baseline)判断。

  对外可见的[联合类型](../../glossary.md#union-type)须在契约中定义明确、稳定的[判别字段](../../glossary.md#union-type)或协议规定的分支标记、其取值及各分支的数据结构。消费者按该判别标记匹配已声明分支，不根据无关可空字段推断分支，也不通过展示文案识别分支。记录受支持客户端如何处理未知分支，分支增删、判别值及载荷变更均按兼容与迁移流程评估。

  例如，`NotificationTarget` 可通过稳定的 `kind` 值区分 `{"kind":"email","address":"recipient@example.com"}` 与 `{"kind":"webhook","url":"https://hooks.example.com/events"}`。

  对外以可读形式表达的[枚举](../../glossary.md#enum)，在框架支持时复用其统一字符串序列化能力，并在契约中列明合法传输值。集中定义大小写及未知值处理方式。源码重命名时保持传输值稳定，变更按 API-03 处理；保留既有契约、二进制协议或生成器要求的编码，不将字符串强加给所有传输形式。

- **API-04 MUST（必须）** 重复副作用有风险的可重试写入须去重。定义[幂等键](../../glossary.md#idempotency)的范围、有效期、请求不匹配时的行为及重放结果，原子处理并发重复请求。客户端只在总时间预算内重试符合条件的操作，并遵循重试提示。
- **DAT-01 MUST（必须）** 使用一致的 [Schema](../../glossary.md#schema) 命名（新 [SQL](../../glossary.md#sql) [Schema](../../glossary.md#schema) 默认 [snake_case](../../glossary.md#naming-case)）、[稳定主键](../../glossary.md#primary-key)及显式空值、约束和[事务边界](../../glossary.md#transaction)。按真实查询设计索引并评估写入开销。持久化时间点使用 [UTC](../../glossary.md#utc)；按需保留业务时区并记录公开时间和 [ID](../../glossary.md#id) 编码。

  项目可通过明确记录的命名约定，采用 [EF Core](../../glossary.md#ef-core) 及其提供程序默认的列、键和索引名称，无需在每处映射中重复声明这些默认值。未选择此类约定时，保留共享 snake_case 默认。仅在约定明确要求表名随实体类型名联动时，才优先使用 [nameof 表达式](../../glossary.md#nameof)，例如 `ToTable(nameof(Order))`，替代重复字符串字面量。须明确记录此类型联动策略，因为 EF Core 的默认表名约定还会考虑 `DbSet` 属性。类型重命名此时可能改变目标数据库名称：按 DAT-02–03 审查实际迁移和手写 SQL，并按 API-03 保留受到既有兼容承诺约束的名称。`nameof` 不会更新已部署数据库或 SQL 文本。

  记录各主键的[生成来源](../../glossary.md#id-generation)与唯一性范围。不得让应用生成器与独立的数据库 [identity 或序列](../../glossary.md#id-generation)竞争生成同一个主键。数据库侧生成仍是项目可选的有效策略。验证多实例并发及重启时的唯一性，并配置生成方案所需的协调机制；确保新值不与既有 ID 冲突。变更策略时按 DAT-02–03 和 API-03，通过迁移与兼容流程保留既有 ID、[外键引用](../../glossary.md#primary-key)及公开编码。

  持久化的[枚举](../../glossary.md#enum)可沿用 [ORM](../../glossary.md#orm) 支持的整数映射。新增、重排或重命名成员时，保持已存数值的语义，避免意外重新编号或复用。表示变更遵循 DAT-02–03 与 API-03，与对外可读编码分别处理。

  属于值或模型契约的稳定长度约束，在负责的[值对象](../../glossary.md#value-object)或共享模型中声明一次。通过项目支持的 [ORM](../../glossary.md#orm) 约定或读取同一元数据的集中适配器投影，避免在各处映射中抄写数值。验证投影后的限制适合存储表示；此投影不替代 [COD-02](coding-standards.md) 的运行时校验。仅与存储有关的限制留在持久化层，并按 COD-10 保持 Domain 独立于 ORM 类型。

  仅在具有明确记录的查询或约束收益时保留[派生列](../../glossary.md#derived-column)。明确权威输入及计算或刷新机制，验证一致性及存储／写入开销。变更已有列时遵循 DAT-02–03 及适用的兼容规则。

- **DAT-02 MUST（必须）** 将迁移入库审查，并验证空库安装。除满足[首次部署基线条件](#first-deployment-baseline)外，还须验证有代表性的旧库升级场景。检查模型／[Schema](../../glossary.md#schema) 漂移。[EF Core](../../glossary.md#ef-core) 使用批准工具和项目启动路径；审查生成 [SQL](../../glossary.md#sql) 及为保护数据而手工调整的部分。增加必填字段、唯一索引或[外键](../../glossary.md#primary-key)前检查历史行。

  **条件性示例——服务启动时迁移：** 项目选择在启动时自动应用 [Schema](../../glossary.md#schema) 迁移时，将其接入所选宿主框架已批准的正常启动流程。等待迁移成功完成后，再启动依赖该结构的请求监听器或后台任务。迁移失败时，不启动依赖组件，也不得将服务报告为[就绪](../../glossary.md#health-and-readiness)。验证空库启动及已有库重启，保留数据且不重复应用已完成的迁移；DAT-02 要求时还须验证受支持的升级场景。DAT-03–04 及[部署控制](../04-delivery/cicd-standards.md)仍然适用。其他项目仍可选择独立且经批准的迁移步骤作为交付策略。

- **DAT-03 MUST（必须）** 明确迁移顺序、锁／耗时预算、分批、续跑及安全[回滚](../../glossary.md#rollback)／[向前修复](../../glossary.md#roll-forward)。需要继续支持既有状态时，采用[扩展 →](../../glossary.md#expand-and-contract) 部署兼容读写方 → [回填](../../glossary.md#backfill)与校验 → 旧客户端退出后收紧或清理的顺序。保留身份和数据；首个兼容版本不做破坏性清理。
- **DAT-04 MUST（必须）** 定义备份保留期、[RPO](../../glossary.md#rpo)（可接受的数据损失）和 [RTO](../../glossary.md#rto)（[恢复时间目标](../../glossary.md#rto)）；保护备份，在隔离环境演练恢复。恢复后检查 [Schema](../../glossary.md#schema)、数据行／不变量完整性和关键操作。不可逆变更前确认近期可用恢复点及决策人。

## 共享契约与关系型模型

- **API-05 MUST（必须）** 与消费方协调共享契约变更。先确认请求与响应行为，再验证服务提供方的实际映射，按契约包的发布流程授权发布。将消费方更新到经验证的确切包版本，并针对兼容的提供方测试实际调用、权限和错误行为。关联契约、提供方和消费方的变更。软件包发布与服务部署各自保留验证和交付记录。
- **DAT-05 MUST（必须）** 记录独立[聚合](../../glossary.md#aggregate)之间所选的[引用完整性](../../glossary.md#reference-integrity)策略及适用范围。由数据库维护的关系型一对多关系使用映射的集合和关系约束。子记录的生命周期从属于父记录时使用[拥有型集合](../../glossary.md#owned-entity)，独立管理的聚合按所选引用策略处理。受影响的 [EF Core](../../glossary.md#ef-core) 服务构建后，针对所配置的上下文检查是否仍有未生成迁移的模型变更。使用项目工具生成缺失的迁移，并结合有代表性的既有数据审查迁移操作。

  选择由 Application 维护跨聚合引用的项目，在独立聚合之间使用标量或强类型 [ID](../../glossary.md#id) 值，不配置跨聚合的 [ORM](../../glossary.md#orm) 外键关系映射或导航属性。生命周期确实从属的组成部分仍可采用[拥有型映射](../../glossary.md#owned-entity)；此选项不取消选择数据库维护引用的项目所需的关系约束。

  采用该选项时，Application 校验目标存在性及允许的作用域，在明确的[事务](../../glossary.md#transaction)与并发边界内维护所声明的一致性。覆盖引用的创建、变更、移除，以及目标删除和作用域变更，包括这些操作之间的竞态。明确如何预防[孤立引用](../../glossary.md#reference-integrity)，或如何发现并处理它们。保留所需查询索引、唯一性及业务并发约束。引用策略或映射的变更遵循 DAT-02–03 和 API-03。

  默认持久化映射无法表达领域类型时，在持久化层提供显式[映射或转换](../../glossary.md#persistence-mapping)，例如类型与提供方支持时采用 [EF Core 值转换器](https://learn.microsoft.com/en-us/ef/core/modeling/value-conversions)。明确存储表示、约束及查询需求，据此选择单列、多列或其他受支持的表示。针对受支持的领域状态与兼容要求，验证旧数据、迁移及[往返转换](../../glossary.md#persistence-mapping)。

  同一映射类型同时需要自定义转换与[变更跟踪比较器](../../glossary.md#change-tracking-comparer)时，将实现放在同一文件或职责完整的模块内，一并审查转换、相等、哈希及快照行为。

  [ORM](../../glossary.md#orm)／提供程序默认行为经验证已满足所需语义时，复用默认行为，省去重复的逐属性配置。保留维护既有结构或已记录的非默认行为所需的显式配置。

  需要数据库能力的持久化操作可使用手写、[参数化的 SQL](../../glossary.md#sql)，并封装在对应仓储或其他持久化实现中。用例与后台作业通过这些方法表达数据操作，语句及数据库专有的[锁定](../../glossary.md#transaction)细节留在该边界内。查询安全遵循 [SEC-02](../03-quality/security-standards.md)，事务所有权及持久化作用域遵循 [COD-10](coding-standards.md)。属于迁移的架构 SQL 由该迁移按 DAT-02–03 管理。按 [TST-02](../03-quality/testing-standards.md) 在实际数据库上验证受影响的 SQL 与锁定行为。

项目工具支持时，使用配置好的启动项目和上下文执行 `dotnet ef migrations has-pending-model-changes`，检查模型是否仍有变更需要生成迁移。按[首次部署基线条件](#first-deployment-baseline)判断，DAT-02 要求升级验证时，另行执行升级测试，确认迁移保护了既有数据。参见 [EF Core 迁移工具](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/managing)。

<a id="first-deployment-baseline"></a>

## 首次部署基线

按 API-03 和 DAT-02，仅对从未分发或部署的内部版本，且不存在需要支持的已部署数据、已发布[制品](../../glossary.md#artifact)或已承诺支持的消费方时，才可采用[首次部署基线](../../glossary.md#first-deployment-baseline)。资格取决于实际分发、部署及支持承诺，而非“尚未上线”的标签。核对发布与支持承诺时，还须包含受影响组件的以往版本。

满足这些条件时，可将临时、未发布的迁移整理为当前首次安装基线，并直接修订未发布契约。无需仅为已放弃的中间方案保留迁移或兼容分支。使用整理后的迁移和当前契约验证空环境安装。

存在上述依赖时，继续按 DAT-02–04、API-03 及[发布政策](../04-delivery/release-standards.md)处理迁移、兼容和恢复。基线调整通过正常[变更请求](../../glossary.md#change-request)修改当前文件，不授予改写已发布迁移、Git 历史、已发布[标签](../../glossary.md#tag)或不可变制品的权限。其他审查、验证和发布控制仍然适用。

## 流程：安全新增必填列

对需要继续支持的既有结构采用以下流程。

1. 先增加可空列或提供安全默认值。部署能容忍过渡 [Schema](../../glossary.md#schema) 的读取方，以及能够写入新字段的写入方。
2. 按可续跑批次[回填](../../glossary.md#backfill)并保留 [ID](../../glossary.md#id)；核对行数与不变量，测量锁影响，确认没有无效历史行。
3. 用单独经过验证的变更收紧约束；仅在兼容窗口结束后移除旧数据路径。保留可用恢复点，在破坏性操作前演练恢复或[向前修复](../../glossary.md#roll-forward)。

**验收证据：** [Schema](../../glossary.md#schema) 差异、[契约测试](../../glossary.md#contract-test)与消费方矩阵、生成的迁移／[SQL](../../glossary.md#sql)、升级与恢复结果、生产验证及[发布记录](../04-delivery/release-standards.md)。
