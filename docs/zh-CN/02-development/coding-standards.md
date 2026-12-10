# 02. 代码开发规范

[规范目录](../README.md) · [English](../../en/02-development/coding-standards.md) · [P0](../../glossary.md#priority) · [统一代码写法与文件组织](coding-style.md)


**适用范围与责任人：** 手写代码、构建输入和共享运行行为。组件所有者维护技术栈细则；贡献者遵守最近一层的格式配置与架构约定。

## 规范

- **COD-01 MUST（必须）** 使用项目配置的[格式化器](../../glossary.md#formatter)、[Lint](../../glossary.md#lint) 和导入排序。遵守[统一代码写法](coding-style.md)，文本使用 [UTF-8](../../glossary.md#utf-8)、[LF](../../glossary.md#lf) 及末尾换行。纯格式变更单独提交。命名采用业务术语，操作用动词、类型用名词短语，布尔值用肯定式名称；大小写遵循语言惯例。
- **COD-02 MUST（必须）** 在信任边界完成校验与[鉴权](../../glossary.md#authentication-and-authorization)，在负责的领域层或等效模块维护业务不变量。分离契约与存储模型。保持函数职责集中，让副作用清晰可见；当独立行为、重复或复杂度妨碍测试和审查时再提取，避免预设未来需求的抽象。

  对具有自身业务规则、比较语义或业务标识含义的值，显式建模为[值对象](../../glossary.md#value-object)。框架提供成熟能力时复用；[NOF](../../glossary.md#nof) 项目使用固定版本的值对象机制，例如 `IValueObject<T>` 及其生成器。不得仅为引入类型而包装每个原始值。

  [聚合](../../glossary.md#aggregate)在自身状态及方法签名中直接使用有领域语义的[值对象](../../glossary.md#value-object)类型。原始表示在持久化、传输及框架适配边界通过显式转换处理。验证受影响的映射，并遵循项目的[迁移](../../glossary.md#migration)与[兼容](api-data-standards.md)流程。

  优先使用最能表达聚合业务不变量的受支持类型，包括用于互斥状态的[联合类型](../../glossary.md#union-type)。不得仅为适应持久化框架的默认映射，将其退化为多组可空字段或并行标志。映射差异由持久化层按 [DAT-05](api-data-standards.md) 处理。

  对于领域明确规定的封闭选项集合（如固定状态、用途、渠道或角色），优先使用[枚举或其他封闭类型](../../glossary.md#enum)，并按需使用[判别联合](../../glossary.md#union-type)，避免不受约束的字符串或数字。运行时可扩展的目录保持可扩展，不因当前条目数量有限而要求改为枚举。在传输和存储边界集中处理表示转换。按已声明契约校验输入值，包括契约记录的未知值处理方式；对外及存储表示遵循 [API-03 与 DAT-01](api-data-standards.md)。

- **COD-03 MUST（必须）** 显式建模缺失值，校验外部输入，将已知业务失败表示为显式[结果](../../glossary.md#operation-result)。[技术异常](../../glossary.md#runtime-exception)、编程错误与取消按基础设施策略处理，不转成业务失败分支。保留有用的错误上下文，在传输边界映射错误。只为恢复、转换或补充上下文捕获异常；传播取消，避免静默回退。

  技术故障优先使用平台或标准库中语义合适的[异常类型](../../glossary.md#runtime-exception)。只有调用方确实需要区分且标准类型无法表达的语义，才引入自定义异常。不得为移除自定义异常而扩大捕获范围、吞掉取消、向外部调用方暴露内部异常消息，或将已知业务失败改成异常。变更既有异常类型时，保持调用方处理语义并遵循[公开兼容规范](api-data-standards.md)。稳定的对外错误码按 [API-02](api-data-standards.md) 在传输边界映射，不依赖内部异常类名或消息。

  确实适合抛异常且调用方预期处理时，在接口或方法的公开[契约](../../glossary.md#contract)中记录精确异常类型、触发条件，以及调用方如何识别与处理。按异常类型或底层系统有文档说明的[结构化错误标识](../../glossary.md#structured-error-identifier)处理，不用异常消息或临时字符串标签决定内部分支。[HTTP](../../glossary.md#http) 状态码在传输边界解释，不用于驱动 Domain 或 Application 的控制流；稳定的对外错误码仍按 API-02 在边界映射。

  对于调用方只需区分成功或失败的可预见失败路径，优先使用 [Try 形式的 API](../../glossary.md#try-pattern)，例如创建、查找或变更操作。C# 的 `TryXxx` 方法可使用 `bool`/`out` 或具名结果；按语义和调用方可读性选择，不硬套固定的参数数量规则。调用方需要区分多个有意义的失败时，在接口或方法契约中声明[类型化结果](../../glossary.md#operation-result)及其封闭的失败分支集合，并用可对这些分支进行穷尽处理的[联合类型](../../glossary.md#union-type)表达。

  对于预期领域失败，各操作或策略优先采用有明确含义的[强类型失败分支](../../glossary.md#operation-result)，适用时使用[联合类型](../../glossary.md#union-type)。Domain 自行定义这些类型，与应用失败声明和传输错误结构分离。不得用跨领域的通用异常或仅靠 code/message 区分的万能拒绝类型替代它们。共享失败类型须具有共享语义，不能仅因载荷形状相同或性能收益而共享。应用失败声明与统一传输错误格式继续承担各自既有职责。

  对互斥且数据形态不同的有限分支，优先使用项目固定版本的语言或框架支持的[联合类型](../../glossary.md#union-type)，避免组合标志位和无关的可空字段。各分支只携带自身需要的数据，必需字段必须提供。仅对同一分支内确实可独立缺省的值使用可空字段，不用可空字段容纳其他分支的数据。对外可见的分支及其[判别值](../../glossary.md#union-type)遵循[契约兼容规范](api-data-standards.md)。

- **COD-04 MUST（必须）** 使用结构化日志，在可用时带[关联 ID](../../glossary.md#correlation-id)。Debug 用于诊断，Information 用于有意义的状态变化，Warning 用于可恢复异常，Error 用于失败操作。避免传播链上重复记错，所有[遥测](../../glossary.md#telemetry)遵循 [SEC-01](../03-quality/security-standards.md)。保持[指标维度及其取值集合有限](../../glossary.md#metric-cardinality)，不将逐请求、链路、作业或业务资源标识、原始 URL 或来自载荷的文本作为指标标签。

  对影响服务可用性或排障的业务与后台流程，在关键边界记录可关联且能区分业务结果及最终结果的遥测。优先复用框架已有的请求与依赖[插桩](../../glossary.md#instrumentation)，补充其未覆盖的业务结果、重试、队列等待测量和最终失败，不重复采集同一信号。通过受支持的[链路上下文传播或关联链接](../../glossary.md#distributed-tracing)，保持异步工作之间可关联。明确各信号的采集责任方，以及测量的是单次尝试还是整个逻辑操作。

  使用有代表性的合成流程，通过实际采集、导出及查询链路验证所需日志、[调用链](../../glossary.md#distributed-tracing)和指标，适用时覆盖恢复与最终失败场景。检查关联、结果分类、测量语义及脱敏，包括 SEC-01 要求的上游组件。验证证据按 [TST-06](../03-quality/testing-standards.md) 保存。参见[队列流程示例](../reference-patterns.md#correlated-process-telemetry)。

- **COD-05 MUST（必须）** 为 [I/O](../../glossary.md#io) 设置超时与取消，限制并发。仅对可安全重复的暂态失败重试，限制次数并使用[退避与随机抖动](../../glossary.md#backoff-and-jitter)。通过事务、锁或条件更新保护共享状态；有风险时验证重放与竞态。
- **COD-06 SHOULD（推荐）** 注释解释原因、不变量及外部限制；[公共契约](../../glossary.md#contract)应说明错误行为和资源归属。延期工作用 [TODO](../../glossary.md#todo) 标记，例如 `TODO(#123): 原因` 或等效任务链接追踪，清理失效注释。
- **COD-07 MUST（必须）** 说明新增依赖的理由，审查许可证、维护状态、漏洞和传递依赖影响。固定工具链；可部署项目用入库[锁文件](../../glossary.md#dependency-lock)或等效机制锁定解析结果。同步更新清单与[锁文件](../../glossary.md#dependency-lock)，依赖升级应可独立审查。

## 主要技术栈

| 工作类型 | 参考技术栈 |
| --- | --- |
| .NET 服务与软件库 | 使用 C# 和 .NET，适合托管服务时采用 [ASP.NET Core](../../glossary.md#asp-net-core)。已采用 [NOF](../../glossary.md#nof) 的应用沿用其已注册的应用操作及调用管道。采用 [EF Core](../../glossary.md#ef-core) 的关系型数据服务，可参考 EF Core 与 [PostgreSQL](../../glossary.md#postgresql) 的组合。 |
| 内部管理界面 | 默认采用 [Blazor](../../glossary.md#blazor)。通常由后端团队在开发服务时一并完成管理页面，沿用项目选定的[组件库](../../glossary.md#component-library)。 |
| 公开产品界面 | 默认采用 [Vue](../../glossary.md#vue)，搭配 [TypeScript](../../glossary.md#ts) 与 [Vite](../../glossary.md#vite)。 |
| 面向 JavaScript 使用者的软件库 | 以 [TypeScript](../../glossary.md#ts) 为源码，使用 [Node.js](../../glossary.md#node-js) 工具链。公开类型接口的软件包同时发布 JavaScript 和匹配的类型声明。 |
| Web 样式 | 使用 [CSS](../../glossary.md#css)，沿用项目主题与组件样式隔离机制。 |

在项目 [README](../../glossary.md#readme) 中记录选定的技术栈、受支持的版本与验证命令。引入新技术栈或大幅更换框架时，评估交付、兼容性和维护需求，并将重大决策记入 [ADR](../../glossary.md#adr)。

### C# 与 .NET

- **COD-08 MUST（必须）** 声明目标框架及支持的 .NET [SDK](../../glossary.md#sdk)。构建依赖特定 SDK 选择时，用 `global.json` 固定。将共享构建设置放入 `Directory.Build.props`，多项目仓库优先使用 `Directory.Packages.props` 集中管理 [NuGet](../../glossary.md#nuget) 包版本。同仓库内使用项目引用，独立构建的仓库之间通过带版本的软件包依赖。
- **COD-09 MUST（必须）** 遵守仓库的 `.editorconfig`，新项目启用[可空引用类型](../../glossary.md#nullable-reference-types)。类型和公开成员用 [PascalCase](../../glossary.md#naming-case)，局部变量和参数用 [camelCase](../../glossary.md#naming-case)。参考格式使用四空格缩进和带花括号的控制块，适用时使用文件范围命名空间。接口允许时，异步方法使用 `Async` 后缀。对可取消的 [I/O](../../glossary.md#io) 传递 `CancellationToken`，并等待异步操作完成。
- **COD-10 MUST（必须）** 保持依赖边界。采用[分层架构](../../glossary.md#layered-architecture)时，Domain 管理业务规则，Application 编排用例。Domain 独立于传输和持久化，传输模型与领域实体分离。由 Host 或 Infrastructure 承担相应的运行时注册与持久化装配。[UI](../../glossary.md#ui) 通过契约或批准的客户端调用。[NOF](../../glossary.md#nof) 项目复用框架注册的操作、调用管道及请求上下文。[EF Core](../../glossary.md#ef-core) 变更按项目的[迁移](../../glossary.md#migration)流程执行，并在服务实际使用的数据库引擎上验证行为。

  框架已提供应用操作注册、调用管道和结果建模能力时，默认将可独立调用的业务[用例](../../glossary.md#use-case-handler)实现为该框架的应用操作。[NOF](../../glossary.md#nof) 项目将其实现为已注册 `ApplicationService` 容器中的操作。传输端点负责协议细节、输入绑定和响应映射；只有本身属于协议或宿主职责的操作，才可由适配层直接处理。仅为协议安全或传输机制服务的数据，例如[防伪令牌](../../glossary.md#csrf)响应，归传输适配层，不进入共享业务 Contract 模型。调整既有归属时遵循[契约兼容规范](api-data-standards.md)。

  Application 按操作注册处理器时，由该操作的处理器或用例实现持有专属的[编排](../../glossary.md#use-case-handler)，包括[授权](../../glossary.md#authentication-and-authorization)协调、[事务](../../glossary.md#transaction)边界及领域调用顺序。职责、策略或不变量确实跨用例共用时，将共享实现提取到其所属层。不得仅为让各处理器转发调用而引入与处理器操作一一对应的应用服务。保留必要的框架适配及明确的外部依赖边界。

  框架或[对象关系映射（ORM）](../../glossary.md#orm)已提供统一[工作单元](../../glossary.md#unit-of-work)或业务[事务](../../glossary.md#transaction)边界时，应用编排优先复用。明确所有者、参与操作及提交与回滚行为，仓储接口不得重复承担该事务控制职责。使用项目固定的已发布依赖版本实际提供的 API，[NOF](../../glossary.md#nof) 也按此核对。

  领域规则确实需要持久化事实时，由 Domain 持有该规则及所需的最小[领域仓储接口](../../glossary.md#domain-repository)。接口表达领域语义，不向 Domain 暴露[查询提供器契约及 ORM 类型](../../glossary.md#orm)，持久化实现同样放在 Domain 之外。Application 的存储接口可继承领域接口，只增加应用需要的查询或持久化能力。授权、业务事务边界及用例协调仍由 Application 负责。

  对采用可组合存储与会话接口的技术栈，Application [写入 Store](../../glossary.md#persistence-session) 若扩展了 Domain 仓储接口，还须继承共享的[持久化会话接口](../../glossary.md#persistence-session)，框架已有契约时优先复用。用例通过同一个注入的 Store 访问数据、保存变更，并在需要时开启显式事务。参与同一业务事务的写入 Store 将数据访问与会话操作委托给同一作用域内的同一个基础设施会话。该持久化范围内的跨 Store 写入由用例在同一事务中编排并一次提交，各 Store 不独立提交。此组合复用会话能力，不新增事务所有者。纯查询接口无需继承写入或事务能力，Domain 仓储接口仍不承担会话控制。

- **COD-15 MUST（必须）** 明确共享内部协议的维护责任，并将其放在各消费方的实现之外。分离线上传输模型及校验、客户端会话策略、服务端持久化及公开 [SDK](../../glossary.md#sdk) 声明。记录各边界的依赖方，并验证受影响的消费方。
- **COD-16 MUST（必须）** 实现通用传输、序列化或生命周期能力前，先检查项目固定版本的框架是否已提供同类能力。现有能力能保持[契约](../../glossary.md#contract)时须复用。确需专用适配器时，记录框架与需求的差异，并验证适配器保障的行为，例如响应大小限制、取消或认证重试策略。

  框架已提供符合所需语义的默认[依赖注入注册](../../glossary.md#dependency-injection)时，复用该注册，不重复注册相同的默认实现。只有明确需要变更行为时，才通过框架支持的替换机制覆盖。说明替换原因，并验证解析及生命周期行为；有意提供多个实现或让多个别名指向同一实例，不属于重复默认注册。

  对已选用应用侧分配 `long` [ID](../../glossary.md#id) 的 [NOF](../../glossary.md#nof) 项目，优先在强类型 ID 上使用 `[NewableValueObject]` 及其生成的工厂，例如 `OrderId.New(idGenerator)`，由宿主配置 `IIdGenerator`。遵循 DAT-01 的[生成来源](../../glossary.md#id-generation)、唯一性与迁移要求；此专项约定不替其他项目选择主键生成策略。

### TypeScript

- **COD-11 MUST（必须）** 新 [TypeScript](../../glossary.md#ts) 项目在 `tsconfig.json` 开启 `strict`，已开启的项目保留严格检查。将不可信数据视为 `unknown`，通过运行时校验后再使用。使用 `any` 时说明理由并限制其范围。类型和组件使用 [PascalCase](../../glossary.md#naming-case)，值和函数使用 [camelCase](../../glossary.md#naming-case)。使用项目配置的 [Lint](../../glossary.md#lint) 与[格式化器](../../glossary.md#formatter)。声明受支持的 [Node.js](../../glossary.md#node-js) 版本与包管理器，提交其[锁文件](../../glossary.md#dependency-lock)，并在 [CI](../../glossary.md#ci-cd) 中执行锁定安装。
- **COD-12 MUST（必须）** 公开软件包的行为及类型声明须源自同一实现。软件包入口、生成的声明及消费方示例须与编译后的 JavaScript 一致。C# 与 [TypeScript](../../glossary.md#ts) 客户端共享[接口契约](../../glossary.md#contract)时，同步更新受影响的客户端，并针对兼容的服务或宿主验证实际调用及错误行为。

### CSS 与 Web 界面

- **COD-13 MUST（必须）** 将 [CSS](../../glossary.md#css) 作用域限制在负责的组件或功能内。添加覆盖样式前，优先使用已有组件库和主题。[Blazor](../../glossary.md#blazor) 使用对应的 `.razor.css`，[Vue 单文件组件](../../glossary.md#vue-single-file-component)使用 `<style scoped>`。全局样式用于重置、[设计变量](../../glossary.md#design-token)、公共布局和明确的集成样式。全局类名带功能前缀。需要表达运行时数值时可使用内联样式，覆盖组件库样式时使用项目支持的主题或扩展点。
- **COD-14 MUST（必须）** 受影响的界面在支持的视口尺寸下应可用，并支持键盘操作。保留可见的焦点提示及文本对比度，确保内容换行或缩放后仍可读。纯视觉布局变更使用响应式样式，新增动画时尊重减少动态效果的偏好。按需验证弹层、窄屏布局和受支持主题下的实际效果。

### 按技术栈验证

| 技术栈 | 适用的验收证据 |
| --- | --- |
| C# / .NET | 依次执行依赖还原、格式校验、Release 构建、适用的 [EF Core](../../glossary.md#ef-core) 模型检查和测试。步骤失败时先解决再继续。变更涉及真实持久化或宿主行为时，运行对应的[集成测试](../../glossary.md#integration-test)。 |
| [TypeScript](../../glossary.md#ts) | 按声明的[锁文件](../../glossary.md#dependency-lock)安装依赖，执行类型检查、[Lint](../../glossary.md#lint)、受影响的测试和生产构建。[Vue](../../glossary.md#vue) 项目使用 `vue-tsc` 检查组件类型。发布软件包时检查打包后的导出与声明。 |
| [CSS](../../glossary.md#css) | 执行已配置的样式检查和前端构建。在受影响的组件或页面验证视觉变更，并在[变更请求](../../glossary.md#change-request)提供截图或可复现的审查路径。 |

Python 与 Go 组件适用通用编码规范，并使用项目声明的工具。Python 通常运行 Ruff、配置好的测试与类型检查，Go 通常运行 gofmt、go vet 与 go test。

**流程与证据：** 从干净依赖还原开始执行项目检查，检查格式化差异，测试受影响行为，并在[变更请求](../../glossary.md#change-request)附检查结果。按上表顺序执行，并在各仓库记录确切的解决方案、项目和命令。另见[测试](../03-quality/testing-standards.md)、[安全](../03-quality/security-standards.md)及[参考实践](../reference-patterns.md)。
