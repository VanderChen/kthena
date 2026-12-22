# ModelServing API 与可观察行为契约修订稿

[总览](README.md) · [创建与兼容](identity.md) · [对外状态](states.md) · [复合场景](scenarios.md) · [版本与预算](rollout.md) · [身份与恢复](lifecycle.md) · [调谐与 DFA](state-machine.md) · [验收](verification.md)

本稿规定双模式的目标行为，待评审。**沿用**指 [main @ a8e74f660](https://github.com/volcano-sh/kthena/tree/a8e74f66063ed0e679f0800dc69d3023e9d26a83) 的接口和约束，**修订**指 Hash 相对基线的差异，**新增**指新字段、保护或证据。API 的通用约束和 MODE 族适用于两路，API-05 的新零规模行为只适用于 Hash。IDX 单独定义 Index 的兼容边界。其余各族以 Hash 为适用对象，不反向改变 Index。编号用于关联场景、断言和评审意见。此稿不改写已有 runner 断言，也不代表候选版本已经通过验证。

**对照范围。** runner 2.12 的 `docs/specs/modelserving-api-reference.zh-CN.md`，快照 `d62364daa5319748989dad5dc474b9ea237b4efa`。第 1 节对应 API，第 2–4 节对应 REV 和 ROL，第 5–7 节对应 CO、REC、EVI，第 8–10 节对应 SCH，第 11 节的分支差异见 MODE-04，第 12 节对应 PLG。ID 和 OBS 补充身份及对外状态。稳定编号用于指向规则，预期结果还须与[逐事件场景](scenarios.md)同时满足。另见[多副本换主的版本差异](decisions.md)。

## 用一次请求串起这些规则

假设评审意见是“发布过程中调高分区到底能否回滚”。不要孤立引用 ROL-06。按下面的顺序判断，同一个 `partition: 3` 可以有三种结果。

1. **谁收到请求？** API-07/08 和 MODE 先确定对象身份。Index 保留绝对序号语义，缺省创建的对象也走这条路。Hash 才按稳定份额回滚。
2. **这次请求能否落盘？** ROL-01…04 确定在哪一层解释 3。协调角色再过 CO-02/03。被拒时不能用新目标推导任何创建或退场。
3. **3 份指哪个版本？** 按 REV-03 找稳定引用。N=5 且 A 仍稳定时，2A+3B 要换回一份 A，3A+2B 不动。若 B 已晋升，单独提高 P 不会再出现 A。
4. **何时算实现了？** ROL-08/09 约束每一步，OBS-01…04 约束结果。一份 B 进入终止还没有释放物理位置。分区完成时引用可以不同，不能要求旧版数归零。

### 旧编号与本次设计如何对应

下方 12 族、70 条带编号的规则逐行保留[实施前的对照稿](https://github.com/VanderChen/kthena/blob/505f9a865627424f78a31e3b8eeebad9353c271d/docs/proposal/modelserving-deployment/contract.md)，供追踪原始要求。评审当前 Hash 行为时，请把表前的 **028 评审说明**、**029 评审说明** 和 [C1–C6](constraints.md) 一起读。特别注意 ROL-10 的切换前提在 Hash 已不成立，REC-03 的两个概念在实现中用一个键编码。外部 runner 的文件和断言保持原样。

| 原编号 | 在 028 中先核对什么 | 容易漏掉的边界 |
| --- | --- | --- |
| ROL-10、MODE | [C1](constraints.md#c1--创建时确定替换的单位) 比较 Hash 更新前后的有效粒度 | 省略与显式默认值等价。单独改变更新方法仍须按原地更新规则处理 |
| REV-03、CO-05 | [C2](constraints.md#c2--谁要一起保留上一个稳定版本) 先排除零份 Role，再按依赖连通分量看晋升 | 已有独立稳定引用的 Role 与仍受依赖保护的 Role，主动回退的版本未必相同 |
| SCH、CO-04 | [C3](constraints.md#c3--先验证能否冷启动再看替换进度) 把冷启动、实际净增长和原规模内替换分开 | 有新缺口仍要核对依赖和种子，净增长不借用替换进度 |
| ROL-04、EVI-04 | [C4](constraints.md#c4--调整规模以后哪种动作失去了预算) 区分完整对象准入与 `/scale` 落盘后的运行时校验 | 新替换预算双零可能只限制换版。保护下限非法则不能清空 |
| ROL-12、REC-02 | [C5](constraints.md#c5--原地更新期间冻结多大范围) 先看在途版本是否仍有份额 | 禁止因超时强杀，与安全退出过时盈余是两件事 |
| API-05、REV-03、OBS-04 | [C6](constraints.md#c6--无法证明过去发生了什么时如何决策) 区分整对象清空、单个 Role 休眠和有歧义的缩容 | 全零不晋升。在服部分全量完成可以晋升。不能从多余的未就绪副本反推它一定来自缩容 |

**查字段时注意版本。** 下文指向 `a8e74f66` 的链接用于对照旧接口。新字段以[开发版本的 API](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/model_serving_types.go)和[受保护的标签与注解](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/labels.go#L34-L37)为准。下文的 g、r、rank 分别是组身份、组内实例身份和实例内的成员位置。

## API · 对象、规模与模板

字段以 [ModelServing](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go)、[ServingGroup 与 Role](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/servinggroup_types.go)、[CRD](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/crds/workload.serving.volcano.sh_modelservings.yaml) 和启用的 [validating webhook](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go) 为准。下文用 `R` 表示字段路径 `spec.template.roles[]`，`Sg` 表示 `spec.rolloutStrategy.rollingUpdateConfiguration`，`Strategy` 表示 `spec.rolloutStrategy`。默认值包含省略父对象时控制器使用的有效值。未列为不可变的业务字段可随合法更新改变。

| 编号 | 输入 | 必须满足的行为 |
| --- | --- | --- |
| API-01 沿用 | `workload.serving.volcano.sh/v1alpha1`，`kind=ModelServing` | 命名空间内按 MS UID 区分代际。保留 `/status`、`/scale`。SG、Role 实例是逻辑单元。Pod、专用 Service、PodGroup（PG）和 ControllerRevision 仍直接由 MS 控制。MS 删除时停止补建，沿 owner 链回收 |
| API-02 沿用 | `metadata.name`、`spec.template.roles`、`R.name` | 1…4 个互异的 Role。`R.name` 是最多 12 字符的 DNS-1035 标签。此 12 字符限制不适用于 MS 的 `metadata.name`。创建后名称集合不变，允许重排，缩零也不能增删或改名。保留基线含生效层 surge 位宽的派生名校验。旧合法名称不能因新 ID 变长而被拒 |
| API-03 沿用 | `spec.replicas`、`R.replicas` | 非负 int32，各默认 1。前者决定 SG 数，后者决定每组内该 Role 的实例数。可独立扩缩。无在途和额外容量时，期望 Pod 数为按每个目标实例 i 的有效布局求和 `Σ(1+W_i)`。仅当各版本对应 Role 的 worker 数与当前模板一致时，可简化为 `spec.replicas × Σ(R.replicas × (1 + R.workerReplicas))`。例见 SG-R01，1A+2B、每组两个实例、W 分别为 1 和 2 时，合计 16 个 Pod |
| API-04 沿用 | `R.entryTemplate`、`R.workerReplicas`、`R.workerTemplate` | 每实例恰一 entry。worker 数 W 必填，非负 int32，W>0 必须有 workerTemplate，W=0 时可保留。两种模板均用 `metadata.labels`、`metadata.annotations` 和 PodSpec。每个已给模板都要通过[原生模板校验](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/pod_template_validation.go)与镜像校验，包括零副本和未使用的 workerTemplate。校验在副本上默认化，不回填提交对象 |
| API-05 修订 | 显式零规模 | 某 Role 为零只清该池。SG 数为零或全部 Role 为零时清空实物，不建空 PG、空组或额外副本。无服务的空范围不能晋升稳定版。恢复正数后按保留的稳定版与当前模板重新配比 |
| API-06 沿用与新增 | 创建、更新与准入失败 | 更新须读取有效旧对象。任一字段违规，整次请求拒绝并指出字段，不部分应用同次改量或镜像更新。准入通过后仍可能因插件、Pod 准入、资源或调度受阻。绕过校验的存量非法值按范围报告并停止相关危险操作，不擅自截断。新增受管字段保护见 ID-03 |
| API-07 新增 | `spec.replicaIdentity` | 可选枚举 Index、Hash。旧对象缺省与新建省略均为 Index，Hash 仅创建时显式指定，作用于两层。空串、未知值拒绝。模式不参与模板比较。适配器约束见 MODE-03 |
| API-08 新增 | 更新、子资源和无效输入 | 按[规范值矩阵](identity.md)在资源根校验 spec 存在及身份不可变，覆盖字段添加、清空、父控制器 PUT 和整段 spec 移除。Index 与缺省间等价。Hash 被旧客户端丢字段必须拒绝。调量、缩零、重启和合法滚动粒度变更不改变模式。已存非法值停止写入并告警 |

## IDX · Index 的独立兼容契约

| 编号 | 输入 | 必须满足的行为 |
| --- | --- | --- |
| IDX-01 沿用 | 旧发布和日常运维 | 同 UID 始终由 Index 处理。保留原名称、rank、历史、owner、PG 和 DNS 规则。升级不强加新标签、重启或历史。旧目标未完成时继续原流程 |
| IDX-02 沿用 | 两层分区 | [按绝对序号保护](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L1007-L1102)。序号低于 P 的已有位置免于模板替换。上调 P 不主动替换已在该位置的新版。补空位时按原层次、分区和可用历史取版。保护不豁免缩量和故障恢复 |
| IDX-03 沿用 | 缩量、补位和 surge | 仍按健康、成本和原顺序选退。允许出现稀疏序号，扩量时找空位。[临时位](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/surge_rollout.go#L37-L160)依原标记管理。未标记高号不能仅按位置视为临时。需要归位时先补正式位再回收，协调进度按原口径 |
| IDX-04 沿用 | 重启、故障、驱逐、原地更新 | 依据在用版本的故障范围、宽限、应用历史、原 UID 和进度判断。不得套用 Hash 的删除标记、补缺与按份数回滚语义。事件入口调整后须对照旧镜像逐步回归 |
| IDX-05 沿用 | 状态与采样 | 沿用原条件、版本进度及 `/scale` 首 Role 的 0 号 entry 规则，含空组清单路径。首 Role 为零或 0 号不在时保留原采样行为。不得给旧 Pod 回填 Hash 代表标签。内置采样沿用用户过滤 |

**Index 回归时另外看两点。** 仅丢失 Ready 后，控制器要刷新可用组数，不能为此替换 Pod。驱逐预演不能留下真实预约。两处都可能改变与 027 比较时看到的状态或写入次数。关于同名重建时 Index 旧预约的例外，见[驱逐与恢复](lifecycle.md)和[实际验证范围](verification.md)。

## REV · 发布、等价与历史

> **028 评审说明**　REV-03 的逐 Role 晋升适用于无依赖的独立 Role。同一活动依赖分量必须在所有期望组内都达到全量目标，才共同提交新基线。期望数为零的 Role 不充当就绪证据，也不阻断在服分量。详见 [C2 和 C6](constraints.md)。

| 编号 | 判定对象 | 契约 |
| --- | --- | --- |
| REV-01 沿用 | [历史内容](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/revision_data.go) | 整 MS 快照保存有效 scheduler、规范化插件序列、按名排序的 Role 名、entry 模板、worker 数和模板。两层 replicas、滚动与驱逐参数、恢复、历史上限、gang、网络拓扑、引导策略和 MS 自身元数据不产生模板版本。Pod 模板内用户标签、注解和规约可改变版本 |
| REV-02 沿用 | [语义比较](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/revision_comparison.go) | 每个 Role 只比较适用的模板和插件输入，整 MS 比较各投影。忽略控制器覆盖的 scheduler、GROUP_SIZE、WORKER_INDEX，适用 headless 时忽略受管 ENTRY_ADDRESS。W=0 忽略闲置 worker 内容，仍保留影响发现的模板存在性。不能把所有 Pod 缺省值一概抹掉。hash 相等或不同都不能替代语义比较 |
| REV-03 修订 | 稳定 A、目标 B | A 取上次已提交的全量成功历史，B 取当前已持久化的目标。各 Role 在所有期望组都存在、该 Role 正规模且全部精确为 B、完整 Ready、无相关旧实例和在途后，可按 Role 名单独提交稳定引用。整 MS 全量收敛才推进 `currentRevision`。禁止以多数、最大序号、到达顺序或迟到 Ready 推断晋升 |
| REV-04 修订 | `spec.revisionHistoryLimit` | 非负 int32，默认 10。只裁剪未引用历史，0 也保留稳定和目标、Role 基线、过渡版、终止成员、辅助物、原地更新和已知未决请求引用。重启清点完成前不裁剪。元数据与状态交错时保护并集。历史丢失、异主或不可解码时隔离受影响范围，报告历史名，不推断为过量旧版 |

## ROL · 两层策略与分区

> **028 评审说明**　下表是原约束，审阅 Hash 时带入三个条件。
>
> - **ROL-04** 描述完整对象准入。`/scale` 改变分母后，按 [C4](constraints.md#c4--调整规模以后哪种动作失去了预算) 重算。双零仅限制需预算的新换版。
> - **ROL-10** 讨论的是“准入允许时”的推演。C1 禁止在线更换 Hash 有效粒度。SG 与 Role 间的修改在准入时拒绝，不能执行表中的迁移步骤。
> - **ROL-12** 中的补建前提是 B 仍有份额。C5 只暂缓扩容正在打补丁的 Role（029 修订，028 稿是冻结整个单元内部伸缩）。B 变成过时盈余时，按[两道安全门](state-machine.md#原地更新遇到下一次发布)判断等待或申请退出。禁用故障恢复不会使过时份额永久受保护。

> **029 评审说明**　以下修订已批准，`1e8a1a24` 尚未实现。
>
> - **ROL-05** 的 P 与 N−P 是终点份额。发布途中建谁、留谁按[本轮份额](rollout.md#13-发布中的本轮份额)，新版顶上来几份，旧版才让出几份。
> - **ROL-02** 的新组按各 Role 当时的本轮份额创建，发布途中不一定是终点配比。
> - **ROL-09** 中借用的位置在旧版低于本轮份额时先给旧版。
> - **CO-04** 加一条例外：为守住可用下限而建的稳定版不受偏差上限限制，见[协调](rollout.md#同一-sg-内的协调)。
> - **ROL-08、ROL-09** 之外另加一条：创建被明确拒绝时只阻塞该池的该版本，缩容、修复和另一版本继续，见[创建被拒](rollout.md#32-创建被明确拒绝)。

| 编号 | 字段 | 契约 |
| --- | --- | --- |
| ROL-01 沿用 | `Strategy.type=ServingGroupRollingUpdate`，默认 | N=`spec.replicas`。只用 `Sg` 下的预算，整 SG 是替换单位。保留组按其已应用历史和最新合法 Role 数扩缩，旧 A 组新增实例也用 A 的 worker 布局 |
| ROL-02 沿用 | `Strategy.type=RoleRollingUpdate` | 每个保留组、每个 Role 名独立计算，N=`R.replicas`。预算字段直接在 R 下。顶层只调组数，新组按每个 Role 的目标配比创建。各池不借额度，多个组可同时受影响。禁止与 `ServingGroupRecreate` 组合 |
| ROL-03 沿用 | 两处 `maxUnavailable`（U）、`maxSurge`（S）、`partition`（P） | 依次默认 1、0、0。非负整数或整百分数字符串，百分比依次向下、向上、向上取整。U、P 百分比为 0%…100%，S 可超过 100%。拒绝字符串整数、负数和小数百分比 |
| ROL-04 沿用 | 生效层校验 | N>0 时 U、P 不得大于 N，N+S ≤ 2147483647，解析后 U、S 不得同时为 0，P=N 也适用。N=0 或非生效层的普通预算只验格式，协调、gang、驱逐和派生名另验。N=3、U=25% 得 0，此时 S=0 拒绝，S=1% 得 1 可通过本项 |
| ROL-05 修订 | 精确份数 | N=0 取空集。可证初建没有 A 或 A 与 B 等价时全部取 B。否则目标是 P 份 A 和 N−P 份 B，不绑定任何序号、流量或具体 UID。N=5、P=40% 得 2A+3B，扩到 6 得 3A+3B，整数 P=2 则得 2A+4B |
| ROL-06 修订 | 双向调整 | 始终按版本实数与目标差额行动。2A+3B 调到 P=3 主动把一份 B 换成 A。已有 3A+2B 则不动。P=N 经准入后全部恢复 A，B 仍是待发布目标。B 已晋升后单改 P 不复活 A，完整回退要重发所需模板并取 P=0 |
| ROL-07 修订 | A → B 未完成又发 C | 同一池只有 A、C 有配额。等价者归并，只匹配 B 的过渡版可继续服务、占物理容量、保留必要依赖，但不再新建整份 B。3A+1B+2C、P=4 时只换 1B → A。若该 Role 已独立晋升 B，该池的两版就是 B、C |
| ROL-08 修订 | 创建和退出 | 先结算已承诺动作，父级先选保留组，净改量优先于主动换版。同类合法补建先补稳定版。只退有盈余的版本，再按不可调度、其他未就绪、健康排序，同档优先过渡版，再比删除成本、装箱及稳定身份。2A+2B 缩到 3 且 P=2 只准退 B |
| ROL-09 修订 | 容量与可用 | 仅生效层有换版需求时可用 S。预约、未就绪、原地更新、终止和身份未知都占物理容量，每单位只计一次。额外创建的 B 直接占 B 份额，Ready 后参与进度。停止新增超出上限的动作。主动退出按[两项额度](rollout.md)逐项预演，健康下限为 `max(0,N−U)`。受保护 A 故障、驱逐预约也扣可用。已低于下限不再主动减少健康数 |
| ROL-10 修订 | 切换粒度 | 准入允许时先结算已发操作。SG 转 Role 先按新组数处理多余组，再投影各 Role。Role 转 SG 先安全去除多余成员，按整 MS 稳定历史判断，仍混版者按整组过渡版处理。不得只改标签宣告完成 |
| ROL-11 沿用与修订 | `Strategy.updateMethod`、`Strategy.progressDeadlineSeconds` | 默认 Recreate。InPlace 仅适用于普通容器镜像差异、兼容的插件和重启策略且 U>0，保留 Pod UID。不支持时回退 Recreate 并报 InPlaceUpdateFallback。临时健康余量不足或历史不明时等待。时限仅用于原地更新，默认 1800 秒，显式值至少 60 秒 |
| ROL-12 修订 | 部分原地更新 | 已提交单元只占一份目的版，不给 Ready 信用。成员全部实际生效且 Ready 才结清。更新中又发 C，原操作先完成或按超时策略恢复。可证目的版 B 时，局部缺员按 B 补，新 UID 不接收旧补丁。None 或宽限 −1 不因超时强删 |

**ROL-08 待核对的两处差异。** 上表是设计目标。[当前 Hash 比较函数](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L235-L263) 先看原许可重试、不可调度和 Ready，再按[整个版本顺序](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L30-L35)比较过渡版 X、稳定版 A、目标版 B，最后比较成员删除成本之和和池内 ID。[读取成本](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/binpack_scaledown.go#L112-L120)用 Pod 注解，[实例汇总](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pools.go#L138-L147)后再做[组汇总](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pools.go#L210-L221)。这里没有额外的装箱评分。

用一个静态反例区分两种预期。2A+2B 全部健康，缩到 N=2、P=1、S=1、U=0，无依赖、驱逐或未决许可。两版都多一份。若每份 A 的成本为 100、B 为 −100，按[数量算法第 4 步](rollout.md#3-从配额得到唯一操作)的设计排序应当先退 B。当前比较函数先比较 A 与 B 的类别，第一份会选 A。即使最终都是 1A+1B，实际退场顺序也会改变。检查保留份数无法证明候选顺序一致。这里依据代码推演，尚无这组输入的独立集群观测。

## CO · 同组 Role 协调

> **029 评审说明**　**CO-04** 的实际净增长按[本轮份额](rollout.md#13-发布中的本轮份额)划分版本，`1e8a1a24` 尚未实现。例如两个各 2 份的 Role 在发布中扩到 10，U=1、S=0 时总数立即到 10，版本最终停在 4A+6B。此前的预期是 1A+9B。

| 编号 | `Strategy.roleCoordination` 下的输入 | 契约 |
| --- | --- | --- |
| CO-01 沿用 | 对象、`roles`、`maxSkew`、`dependencies[].role/dependsOn` | 默认无协调。仅 Role 模式可配。省略或空 roles 选全部，至少两个已定义且不重复的 Role。maxSkew 必填，仅 1%…100% 整百分比。依赖两端都须参与，拒绝重复记录、重复边、自环和环。对象存在性和策略创建后不变，集合与映射重排允许 |
| CO-02 沿用 | [共同名义分区](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/coordination_partition.go) | 参与者必须存在共同占比 q。显式百分比固定 q，整数要求 `ceil(q×N)=P`，N=0 时 P 必须解析为 0 且不作分母。N=3 的整数 1 与 N=5 的 20% 可共存。旧不一致对象可做无关更新，参与者改模板、规模或分区时重新校验 |
| CO-03 沿用 | [依赖容量准入](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/role_coordination_validator.go) | 更新时检查变化的依赖能否在保留必要旧调用路径的同时建立目标容量。状态落后或协调条件仍在进行时，修改依赖规模或分区须满足 `max(P,1)<N`。因而提升到 P=N 可能被拒，不能靠临时 surge 绕过 |
| CO-04 修订 | 启动与偏差 | 每组、每个切入方向独立计算。参与且该方向有变化的正规模 Role 含停点者，进度为完整 Ready 的切入版数除以 N，上限 1。多个参与者时，普通换版启动上限为 `min(N,ceil((最慢进度+maxSkew)×N))`。含借 S 创建、原地更新和先退待补，兑现不重复扣。实际净增长和同版补缺仍验依赖与容量。超前只停发，不杀回 |
| CO-05 修订 | 调用路径与阻塞 | 根调用者首次启动切入版前，依赖闭包各有匹配的 Ready 容量。内部节点可并行。最后一个旧依赖退出前，核清仍在场、创建或修复中的调用者。仅[全量尾批](rollout.md)规定的双版、全 P=0 等条件成立时允许一次上游例外。无合法动作就报告具体阻塞，不能擅自放宽阈值 |

## ID · 身份与发现

| 编号 | 接口 | 契约 |
| --- | --- | --- |
| ID-01 修订 | `modelserving.volcano.sh/` 标签 | 保留适用的 name、group-name、role、role-id、entry、revision、role-template-hash。新建加 group-instance-id、role-instance-id、rank。组 g 和实例 r 使用各自的 128 位 ID。换组换 g 和 r，保留组只换实例时沿用组名和 g、换 r。局部补员保留可证的 g、r、rank，Pod UID 更新 |
| ID-02 沿用与修订 | 地址和成员 | entry rank=0，worker rank=1…W，WORKER_INDEX 等于 rank，GROUP_SIZE=W+1。仅实例内有序。Hash 身份缺失时禁止从数字旧名推导。整份替换可改变名字、DNS 和 PG UID。新名过长按[短名与摘要规则](lifecycle.md)处理，禁止截断原组名或接管异主资源 |
| ID-03 新增 | 权限与冲突 | 开放 Hash 前独立保护版本引用、子对象身份、原地和删除标记。模板、插件或未经授权客户端不得写入内部意图。保护启用前的同名注解不能自动获信。异主、混代、重复 rank 或矛盾历史均不获健康信用，隔离受影响范围。不阻止正常外部删除和 owner GC |

## REC · 故障与重启

> **028 评审说明**　REC-03 中的 scope 和 target 是概念名称。查看实际 Pod 时请用 `modelserving.volcano.sh/deletion-target` 查找[单键编码](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L40-L45) `<MS UID>/<Pod UID>/<role 或 group>`，再核对受控成员的身份与所属范围。不要按旧表里的名字寻找第二个注解。
>
> **REC-01** 的“按当前配额选版”在发布中指[本轮份额](rollout.md#13-发布中的本轮份额)，旧版可用份数不足时先补旧版（029 设计修订，`1e8a1a24` 尚未实现）。

| 编号 | 输入或证据 | 契约 |
| --- | --- | --- |
| REC-01 沿用 | `spec.recoveryPolicy` | 已确认的外部丢失立即处理。默认 RoleRecreate 换受损实例，ServingGroupRecreate 换整组，None 仅补缺。仍需保留的局部成员按实际应用历史恢复，整个滚动单元退出后按当前配额选版。已获准安全退出者无需先补齐 |
| REC-02 沿用 | `spec.template.restartGracePeriodSeconds` | 默认 0 立即评估，正数从本进程首次连续观察故障起计，Ready 取消，换主重计。−1 持续容忍失败，低于 −1 拒绝。普通路径先认 Ready，再检查 Failed 或意外重启。原地更新先排查异常。纯 NotReady、Pending 的 init 重试、成功 init 的旧重启数和预期换镜像重启不触发重建。None 不主动删失败 Pod |
| REC-03 新增 | `workload.kthena.io/deletion-scope` 与 `deletion-target` | scope 为 Role 或 ServingGroup，target 绑定 MS UID、范围、实例和原 Pod UID。首标明确拒绝就重算，回执未知先锁定核查，首标成功后本进程冻结原集合，标齐核实后才删。换主仅续删有可信标记的原 UID，即使改为 None 或调高 P。未标兄弟和同名新 UID 均不继承授权 |
| REC-04 修订 | 离线缺员 | 若仅见 entry、rank 1，已应用布局还需要 rank 2，无其他证据时只补 rank 2。初建未完与停机期间丢失同样处理，即便配置整组恢复。若当前进程确认外部删除且复查仍缺，执行 REC-01。整个 r 消失、g 仍有证据时补新 r |
| REC-05 修订 | 只剩 PG 或专用 Service | 本进程已预约初建或正在替换唯一 r 时保留 g 和 PG。换主失去保留证据后，核对 owner、原 UID、终止成员、在途和引用，确认无用后先清专用 Service 再清 PG，按缺口补新 g。原组 Pod 在而 PG 丢失则核实后按原组名补 PG。读失败时不清孤儿 |
| REC-06 修订 | 超时与换主 | 同进程用确定名核对未知请求，不因一次 404 释放占用。重启只从实物和可信证据重算，不重放内存批次。旧请求迟到可能暂超上限、偏差或损失预算，先停止新增不安全动作，再按当前目标收敛。禁止把控制器自身删除和旧 UID 事件再算作外部故障 |

## SCH · 调度与拓扑

| 编号 | 字段 | 契约 |
| --- | --- | --- |
| SCH-01 沿用 | `spec.schedulerName` | 省略默认 volcano，显式空串解析为 default-scheduler。有效值不可变，覆盖模板内 schedulerName。仅 volcano 且有 PG CRD 时为组维护共享 PG。继承 MS 的 `scheduling.volcano.sh/queue-name`。缺少相关调度能力时不承诺 gang 或拓扑生效 |
| SCH-02 沿用 | `spec.template.gangPolicy.minRoleReplicas` | 可选 map，键为现有 Role，值为 0…该 Role 期望数，未列者取全部。已设 gangPolicy 不得移除，前后均有 minRoleReplicas 时值不可改。基线 CEL 未封闭所有可选字段的存在性变化。缩容仍须满足显式最小值。稳定布局下 PG 的 `minMember=Σ(最小实例数×(1+W))`，同时派生资源要求 |
| SCH-03 修订 | 子组和协调扩容 | 支持时按 Role 生成子组，依 role-id 区分实例，TaskSpecKey 与 role-id 一致。混合布局取已应用最小布局作过渡调度下限，健康与驱逐仍看每份真实布局。仅依赖门控的协调扩容可分阶段推进默认最小集合，不能降低显式值。互等时报 GangDependencyBlocked |
| SCH-04 沿用 | `spec.template.networkTopology.groupPolicy`、`rolePolicy` | 分别作用于 PG 和支持子组的 Role 实例。mode 默认 hard，另可选 soft。最高层用非负整数 highestTierAllowed 或不超过 253 字符的 highestTierName 表达，按接口约定互斥。基线 MS 准入未完整校验二者组合，未冻结整个拓扑。更新同步 PG，不主动迁移既有 Pod。最终约束取决于调度器与集群拓扑 |

## PLG · 插件与引导

| 编号 | 字段或插件 | 契约 |
| --- | --- | --- |
| PLG-01 沿用 | `spec.plugins[]` | 默认空，按声明顺序执行。name 必填，type 仅 BuiltIn 且默认 BuiltIn，config 为插件 JSON。scope.roles 空选全部，scope.target 默认 All，另可选 Entry、Worker。Pod 钩子按范围生效。重名、未注册名称、无效私有配置或不支持的范围可能在构建或执行时报错，不能用 MS 创建成功推定插件可运行 |
| PLG-02 沿用 | [插件不可变](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/plugin_validation.go) | 即使规模为零或当前未命中也比较全部声明。省略与空列表、默认值、Role 白名单去重重排、空白与 JSON 对象键序、config 省略与 null 等价。插件顺序和私有数组顺序有意义，空对象与省略不保证等价。实质修改需新建 MS |
| PLG-03 沿用与修订 | headless-service | target 仅省略或 All。选中且有 workerTemplate 时每实例维护两个 headless Service，分别选 entry 和全部成员，发布未就绪地址，维护 hostname、subdomain 与 ENTRY_ADDRESS。W=0 也依模板存在性判定。只修复可证归属的资源。PD 路由按 group-name 相等分组，不解析序号 |
| PLG-04 沿用 | demo-pod-tweaks、lws-standard-labels、drain | 分别按配置定制 Pod、仅对 Index 适配 LWS 标准身份、注入排空钩子。drain 由 MS 的 `modelserving.volcano.sh/drain-timeout` 管理，省略或 0 关闭，正时长至少 60 秒。保留已有 preStop。entry 模板同前缀 drain-kv-buffer 最多 30 秒。MS 注解变化不单独触发滚动 |
| PLG-05 沿用 | `spec.bootstrapAccelerateStrategy` | 默认不启用，配置后 provider 默认且仅 ModelExpress。roles 为空选全部，否则须是已知且互异的 Role。initialSeedReplicas 默认 1，正整数或 1%…100% 的 SG 数向上取整。任一相关池无可用权重源且种子已满时暂停新组准入，已获准组可继续。零规模不建种子 |
| PLG-06 沿用 | `spec.bootstrapAccelerateStrategy.modelExpress` | 省略时自行配置引擎环境。配置时 engineContainers 非空且互异，各选中 Role 的 entry 和已给 worker 模板须各匹配至少一个普通容器。readyURL 如给出须为绝对 HTTP(S) URL，保留已设的 MX_ARTIFACT_READY_URL。禁止显式注册 modelexpress。受管插件在用户插件之后执行 |

## EVI · 驱逐

| 编号 | `Strategy.evictionStrategy` 下的输入 | 契约 |
| --- | --- | --- |
| EVI-01 沿用 | `protectionLevel` | 省略整个策略不启用这项保护。启用驱逐 webhook 后仅处理当前 MS 所属 Pod 的 eviction 子资源。保护层独立于滚动粒度。普通 DELETE、节点故障和控制器发起的直接删除不经过此准入 |
| EVI-02 沿用 | ServingGroup，默认 | 在 minAvailable、maxUnavailable 中任选且只选一项，基数为期望 SG 数。Role 层字段不能替代本层必需值。按 g 计完整可用组 |
| EVI-03 沿用 | Role | roleMinAvailable、roleMaxUnavailable 两张 map 必须恰有一张非空。键为有效 Role 名，按目标所在组的同名 Role 实例计，基数为该 Role 期望实例数。未配置 Role 的最低数为 0，其他 SG 不能借出额度 |
| EVI-04 沿用 | 门槛与拒绝 | 非负整数或 0%…100%，两类百分比都向上取整。最低数不得超过基数。最大不可用整数可超基数，换算最低数为 `max(0,基数−允许损失)`。基数为零放行。其余情况下新损失要求可用数严格大于最低数。例如 3 份、驱逐 maxUnavailable=25% 可损失 1 份，同值滚动 U 为 0 |
| EVI-05 沿用与修订 | [预约与去重](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go) | 已不可用单元内，目标 Pod 已不 Ready 或单元已有有效预约可放行，否则仍检查余量。Hash 须按完整历史布局判断可用性，缺员不能因幸存者 Ready 提前释放预约。因门槛或预约写入失败拒绝时返回 429 和原因。预约按逻辑单元绑定触发 Pod，默认 TTL 60 秒。根和 webhook 将可见预约、退出、终止、故障按适用层去重。跟踪 ConfigMap 只记驱逐，未启用时不依赖它。并发驱逐和滚动缺少跨对象原子保证 |

**预约和预演。** `?dryRun=All` 和 `deleteOptions.dryRun` 都要校验是否可以驱逐。允许预演不会消耗下一笔真实驱逐的额度。同名新建的 MS 必须重新核对 UID。涉及 Hash 时，旧预约不能转交新对象。对 Index 到 Index 的旧行为单独留有回归记录。

## OBS · 状态、扩缩与诊断

> **028 评审说明**　OBS-04 的改量有一个需要单独看的例外。同版纯缩容、健康容量已足且无更高优先级阻塞时可保持 `Available / ScalingDown`。这时可能还有额外的 Pod 等待删除，详见[实测轨迹](states.md#同版缩容时保留可用条件)。

| 编号 | 字段 | 契约 |
| --- | --- | --- |
| OBS-01 沿用与修订 | `status.observedGeneration`、`replicas`、`availableReplicas` | 分别为实际处理的 generation、有 Pod 实体且未完全退出的组数、完整可服务组数。处理过不保证成功。终止残留计实体，纯预约或仅有辅助物不计。额外失败实例不抹掉已满足的服务容量 |
| OBS-02 修订 | `currentRevision`、`updateRevision`、`currentReplicas`、`updatedReplicas`、`collisionCount` | 版本指针指向整 MS 稳定与目标历史。两计数分别要求非退出组完整应用对应模板，无需 Ready。等价可同时计，混组、缺员或未确认原地更新可两边都不计。仅一组中同名 Role 为 1A+2B 全 Ready 时，实际和可用各 1，两版本数各 0。collisionCount 用于历史命名冲突重试 |
| OBS-03 修订 | `unschedulableReplicas`、`unschedulableSince` | 仅必要成员的不可调度阻塞按组去重，与可用集合互斥。取当前阻塞中的最早时刻，归零清除时间 |
| OBS-04 修订 | `conditions` | 主条件按优先级恰一项为 True。未收敛的换版或配比调整为 UpdateInProgress，其余初建、改量、恢复、收尾或阻塞为 Progressing，精确收敛为 Available。灰度停点写 UpdateInProgress=False/PartitionReached。显式零规模清空后 Available=True/ScaledToZero，可用数 0。协调条件 CoordinatedRoleRolloutBlocked 独立，阻塞为 True，推进为 False/ProgressAvailable，停点或完成为 False/RolloutComplete |
| OBS-05 修订 | `/scale`、`status.labelSelector` | 写 `spec.replicas`，读 `status.replicas`。Hash selector 用 MS 名、entry 和同前缀 scale-owner=MS UID。每组最多一个非退出代表。保留现任，否则按首个非空 Role、Ready、实例 ID 和 UID 选择。先撤旧再加新，无 entry 可无样本。内置 autoscaler 仍采所有符合用户选择器的 entry |
| OBS-06 新增 | 事件与重试 | 同一 MS UID 统一归并事实，按根级决定授权并反馈状态。阻塞给出作用域、目标、实数及首个原因。无变化不重复写状态。事件不能充当删除、晋升或恢复授权。涉及历史、读失败和身份冲突的操作等待核清，独立安全范围可继续 |

## MODE · 模式选择与独立调谐

> **028 评审说明**　MODE-02 为设计目标。当前两个分支均按根身份分派，Index 仍有[直接回调写入](design.md#当前实现的边界)。涉及 Hash 时拒绝旧的异主预约。Index → Index 仍可能重绑旧的非 controller 预约。此处须对照[实际验证边界](verification.md#存量模式与未验证的边界)，不能把目标直接当作升级保证。

| 编号 | 时点 | 用户可核查的承诺 |
| --- | --- | --- |
| MODE-01 修订 | 升级 | 先限制创建 Hash，完成 CRD、校验、写保护、RBAC 和所有可当选写者的升级。核对 Index 稳态零额外删建及在途行为对等后再放行显式创建。正常发版不改变任何对象的模式 |
| MODE-02 修订 | 分派 | 启动扫描、子对象事件、定时到期和回执统一送 Q0。按 UID 单飞，依[无状态分派表](state-machine.md)每轮最多调用一条路径。两路驱逐预约均须[复查 UID，禁止重置异主跟踪对象](lifecycle.md)，冲突时拒绝并重试。两路不共用业务缓存、授权、历史回收、执行器或状态写入。分支报错、超时和冲突都不能改投另一分支 |
| MODE-03 修订 | 父级与插件 | LWS 生成对象固定 Index。Hash 配 LWS owner 或序号插件拒绝。父级必须规范化缺省，不得替换模式。更新和清理复查原 owner、UID 和模式，删除带 UID 前提。父对象不得重建子 MS 来绕过模式校验 |
| MODE-04 范围 | 旧 runner 契约对照 | 仅对 Hash，两层按序号保护、稀疏补洞、临时 surge 转正和正式序号进度由 ROL、CO、MODE 替代。零规模预算按 ROL-04，gang 与拓扑按 SCH-02/04。其他分支的 servingGroupAntiAffinity、roleAffinity、roleAntiAffinity、pod-discovery、ranktable 及其模板保护不属于本主线新增接口。原生 Pod affinity 仍按 Pod 模板处理 |
| MODE-05 新增 | 创建边界 | 仅 API Server 新建 MS 时可显式选择 Hash。判据与首个 Add、generation、是否有 Pod、历史数量和启动时刻无关。Index 新增 SG、Role 实例或缩零后再扩仍按序号运行。Hash 从零首次扩容若从未晋升稳定版，全用当前目标 |
| MODE-06 新增 | 持续调谐 | 只限制 Hash CREATE 时，已有 Hash 的更新、恢复、扩缩及子资源创建继续执行。换主后直接按当前 MS 分派。不新增绑定记录，不从别的 MS 借历史或认领成员。有 Hash 对象或未决工作时不可回退到纯 Index 写者 |

验收同时记录请求是否通过、各作用域的版本数、Pod 与辅助物 UID、Ready、状态和事件。单看最终镜像不能证明过程中没有额外重建，也不能证明宽限、排序和预算正确。
