# 五 · 架构取舍、交付和验证

[总览](README.md) · [兼容](identity.md) · [预算](rollout.md) · [生命周期](lifecycle.md) · [DFA](state-machine.md)

## 1. 本次选择及保留案例

**首版使用逻辑 SG，重启按实物收敛。** 不引入 ServingGroup CR、私有成员表或批次日志，驱逐跟踪对象保持原用途。版本和模式是业务事实，保存在 MS 和已有历史中。恢复动作的作用范围由幸存证据决定。以下用例单独保留，后续评审可沿用相同输入对比。

| 证据边界 | 本版接受的结果 | 更强的保证需要什么 |
| --- | --- | --- |
| 初建缺最后一个 worker 与建齐后离线丢失呈现相同快照 | Hash 接管后都按恢复策略处理，可能额外重建尚未完成的初建副本 | 独立于缺失成员、能证明该代实例曾建齐的事实 |
| 唯一 Pod 消失只剩 PG，或最后一个 r 换员时父组无实物 | 无引用的辅助物可清理。存在缺口时用新身份补，可能多一次冷启动或换 DNS | 独立于子资源的组身份和这一代的保留依据 |
| 标记部分成员后换主 | 只续删标记覆盖的原 UID | 能证明完整范围和提交时点的额外证据 |

这些是同一类恢复问题的不同表现。SG CR 可以自然表达组身份、生命周期和 Pod/PG 的归属，仍需明确组内哪些 Role 曾建齐。**保留案例，暂不启动 CR 化。** 日后出现其他独立场景，再一起评估收益、兼容和 API 成本。届时仍需保证已有 MS 直接管理的存量对象平滑接管，不强制改写活 Pod 的 owner，不让两个写者同时接管同一组。

## 2. 可以借鉴的实现和差异

| 一手资料 | 借鉴 | 本设计需要补充 |
| --- | --- | --- |
| Kubernetes v1.37.4 [Deployment](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/deployment_controller.go#L617-L657)、[新版份额上限](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/util/deployment_util.go#L813-L836)、[ReplicaSet](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/replicaset/replica_set.go#L579-L719) | 缩放分流、目标版本不超过期望数、限批与 expectations | [终止时实际消耗可能高于 replicas+surge](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#terminating-pods)。这里主动把 T 计入上限，代价是可能等待终止。内存 expectations 不提供换主后的操作证明 |
| client-go v0.37.4 [workqueue](https://github.com/kubernetes/client-go/blob/v0.37.4/util/workqueue/queue.go#L224-L302) | 同键去重、处理期间变脏、Done 后再入队 | 不同子键没有互斥保证，最终授权回到 M |
| LWS v1.1.0 [Hash 身份](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L55)、[分区限制](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643)、[DisaggregatedSet](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/disaggregatedset/rollout-strategy/_index.md#L49-L76) | 组身份与 rank 分开，默认沿用序号。一个入口对不同身份分派，见[代码对照](decisions.md) | LWS Hash 不支持非零 P。这里的 Hash 支持双向调整份数，LWS 适配器仍用 Index |
| RBG v0.9.0 [Stateless 分配与缩量](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/scale.go#L311-L370)、[计数](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L110-L153)、[反向更新](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L65-L119)、[外层](https://github.com/sgl-project/rbg/blob/v0.9.0/api/workloads/v1alpha2/rolebasedgroupset_types.go#L81-L91) | 无序实例、按版本筛选候选和调高 P 后主动回滚 | 本设计只给已确认的稳定版和当前目标版分配份数，单独处理过渡版。外层也需去序号 |
| [Grove #918](https://github.com/ai-dynamo/grove/pull/918)、[LWS #1319](https://github.com/kubernetes-sigs/lws/pull/1319)、[Volcano 2006640 的 PG 处理](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/controllers/podgroup/pg_controller_handler.go#L69-L135) | 空洞与退出分开、worker UID 证据、PG 清理的实际边界 | 不能依靠 leader 永远存活或其他控制器替 MS 回收 PG |

在这些资料中未找到同时覆盖两层无序、非零精确 P、直接管理 Pod 与 PG 和按原 UID 的重启续删的完整先例。

## 3. 容量与并发成本

以下为 Hash 的成本假设。设 M 有 G 个组、K 个 Role 名、I 个 Role 实例、P 个 Pod、V 个历史引用，B 为同时未完成的授权数，本节 P、B 仅指规模。冷接管按索引预计扫描 O(G+I+P+V)，另计依赖边和候选排序。稳态最小重算范围为脏实例、所属 Role 的候选和受影响依赖、组与 MS 的计数增量。全局预算、变更目标与接管仍可能触发全量扫描。最坏候选排序 O(I log I)，按每个候选重复 LIST 全 MS 不可接受。

每次重启重建索引，创建预期、许可和批次的额外内存随实际在途数量 B 增长。每个 MS 的长期版本元数据至多随 K 增长，无逐实例进度写入。若整组退出涉及 k 个 Pod、s 个专用 Service 和一个 PG，通常需要 k 次 Pod 标记和最多 k+s+1 次删除，不包含重试、核验与插件操作。没有按批写的恢复 ConfigMap。减少持久写的代价是冷启动重扫、部分标记恢复和极端情况下的额外创建。

| 拓扑 | 正常清点规模 | 需要测的极端 |
| --- | --- | --- |
| T1，1,000 组，每组两个实例，每实例两个 Pod | 4,000 Pod、2,000 实例 | 冷接管、组批次、驱逐并发和长尾 PG 清理 |
| T2，4 组，每组 300+600 个实例，每实例一个 Pod | 3,600 Pod、3,600 实例 | 单池调量、大组持续续办时无冲突首笔扩容延时、依赖重算 |
| T3，1 组、3,600 个单 Pod 实例 | 3,600 Pod、3,600 实例 | 整组标记跨批次、首标和末标之间换主、观察积压和内存峰值 |

**混合部署成本另测。** 在 T1–T3 上分别运行基线、升级后的 Index、独立 Hash、两路共存。控制相同总 Pod 规模，分别测单个大对象占满执行线程、两路轮换、同命名空间和交叉命名空间的限速。记录业务路径、缓存、退避及 API 请求，量化共享入口和独立数据结构的成本。确认每个 UID 只分配所选分支的数据，只有一份原始 watch 流。

批次上限只限单轮。按进程内未完成请求数限流，优先消化回执和续办，不用 TTL 释放结果不明的请求。对照同一模板和故障序列比较基线与逻辑 SG。采集各资源 CREATE/PATCH/DELETE/LIST 次数、watch 字节、409 次数、内存、重试、排队 P50/P95/P99、扩容请求到首个有效 CREATE 的延时、最小 Ready、重启后额外启动次数、峰值 Pod 和 GPU。记录限速、节点和调度策略。规模模拟先用 KWOK，真实 gang 和双版本控制面验收用 Kind。用户流量和真实 GPU 成本另测。

## 4. 验证与发布顺序

**设计期可验证部分。** 在基线运行现有定向 Go 测试，确认两层恢复序号、旧历史、分区、PG 和协调边界。离线读取 Hash 的对外状态表和三张内部转移表，逐行验证符号唯一、全定义、闭包、结构可达、终态与关键轨迹。对单池 Recreate 从所有全健康 A/B/X 组合（总数 0…N+2）探索。N=1…4，P、U=0…N，S=0…2，过滤 U=S=0。每步最多授权一项，环境可让任一 Q 变 W、W 变 R、T 消失。需要检查以下性质。

- 创建不突破上限和版本目标，主动退完不低于该版应保留数，健康不低于 `min(动作前健康,N−U)`。
- 固定目标且所有环境动作能成功时，`(Σ abs(C−D), 2ΣQ+ΣW+T)` 按字典序严格下降。无后继只发生在目标全 Ready、无残留时。该结论仅覆盖模型的状态范围。

**创建与分派分别验证。** 对照[准入矩阵](identity.md)枚举缺字段、显式值、旧客户端 PUT、PATCH 和非法值，检查同一 UID 的有效模式不可改变。独立核对[入口分派表](state-machine.md)中的每格及前置条件优先级。无写资格时两个处理器均不得执行，合格对象只执行匹配分支。对 N=0 的新建 Hash 与缩零的已有 Hash 分别验证首次扩容配比。离线检查不执行 API Server 的裁剪、默认化、CEL 和 webhook，实施时用真实 CRD 和旧客户端逐项重放。

**动作下界单独验证。** 取 N=1…6，P=0…N，(U,S) 为 (0,1)、(1,0)、(1,1)。从总数 0…N+2 的全健康稳定版、目标版和过渡版组合开始，目标固定。每次创建或退出只消耗对应的一份剩余动作，环境回执不改变它，收敛时两项余量均为零。因此这些路径的 Recreate 创建数、退出数分别等于[动作下界](rollout.md)中的 N−K、m−K。九个具体算例从变更后的快照开始，包括 P 增减、切回 B 以及 P=0、P=N。

**恢复边界单独验证。** 将单一删除范围内 1…5 个成员分别设为缺失、未标记、已标记、同名新 UID。检查部分标记和整范围退出互斥、未标记的兄弟不获续删授权、同名新 UID 不继承旧授权。对照初建、离线缺员、当前进程已证实外部丢失、只剩 PG 和无任何身份时的分支。

DFA 轨迹使用给定的输入符号。离线检查未覆盖真实对象到守卫的全部归约、目标改变时 Q 和 G 的续办、实际并发、API 权限、控制器实现、协调图的普遍活性和集群性能。

**实施后必须覆盖的场景。** 每项比较事件序列和原 UID，不能只断言最后 Ready。U、DM、I 覆盖双模式，其他算法用例针对 Hash。Index 还须独立运行旧契约。

| 组 | 注入点 | 通过标准 |
| --- | --- | --- |
| U1–U3 兼容 | 从实际旧版本建稳定组、P 停点、带 surge 及原地进行中的 MS，升级后整组、局部、原地发版并重启 | Index 对照同镜像未升级的动作。稳定组额外删建和批量改标为零。需要归位时照旧归位。旧 selector、DNS、恢复和缩零后重建行为保持。无身份转换 |
| U4–U6 身份 | 同名新 MS、迟到旧 Delete、短码冲突、长 MS 名、同组多份 Role、补员与整份替换 | 旧动作只影响原 UID，无异主接管。两份同名 Role 的 roleHash 不同；补员同名换 UID，整份替换保留组前缀。最长 10 位 rank 时仍不超过 63 字符，核对保留键、PG 和双 Service 名称 |
| P1–P4 数量 | 3A、U=0、S=1，N=P=2 只剩两个不同 ID，P 上下调、百分比调量、缺 A、A→B→C、回退、缩零再扩 | 两层均只启动所需 B，稳定版补足，C 不误用 B，空态不晋升 |
| P5–P7 主动回滚 | 两层各测 N=5，P 从 2 增至 3。分别从 2A+3B、3A+2B、4A+1B 开始。再测 P=N、B 全量晋升后调高 P | 从以上三种初态分别反向换一份、不换、正向换一份。覆盖先建后退、先退后建和原地更新。P=N 只在灰度期间回到 A，晋升后不复活 A |
| P8–P10 连续发布 | N=6，A → B 未完成又发 C，按[第 1.2 节](rollout.md)切换 P 和目标。在 leader 切换、A 或 B 缺员、B 的旧请求未决、依赖尚需 B 时重复 | 对照原 UID 和每步历史。无干扰时只换下界要求的份数。过渡版不占 P，不新发整份 B。本进程未决请求按原身份核清，重启只认存活证据，最后一份必要依赖不能提前退。切回 B 时复用尚在场且可保留的 B |
| P11–P13 竞争 | 两版均缺时分别走原地、先退预留和先建。任一盈余版缺员。decode 先全量，prefill 灰度时再发 C。协调期间设依赖 Role 的 P=N | 同一合法动作优先稳定版。只跳过本轮选退者的局部补员。decode 以已晋升的 B 为稳定版，prefill 仍用 A。被准入拒绝的修改零动作 |
| B1–B4 预算 | 保护范围故障、两组争 1 额度、3→2→3、目标 B 不 Ready 再发 C | 每一步检查 R、W、Q、I、T、G、物理峰值和依赖。失败缩量不可偷交，Terminating 不提前释放 |
| G1–G5 生命周期 | Volcano 单 Pod 消失、PG-only、Service-only、旧 PG 同名新 UID、无 PG 的默认调度器 | 分三种策略核对 g、r、PG UID、rank、DNS、补建历史及清理。外部 PG 丢失只修同组。新 SG 不复用旧 PG 名。只建成 PG 就缩零时能直接清理 |
| CO 分区协调 | 双模式对照 N=(2,10)、分区和偏差均为 10%，B Ready=(1,6)。另测反向 P=8、零配额、放量及在途请求 | Index 大池上限 6，Hash 为 7，已启动第 7 份但未 Ready 时不再放行。按数量章验证反向上限 2、零配额不作分母但仍验依赖、放量重算且不因超前删副本 |
| F1–F3 恢复 | 对照本任期 Creating、初建中断换主、建齐后离线丢员和 Running 意外缺员。分别验证三种合法策略及原 UID | 本任期 Creating 只续建。中间两种 Index 只补 rank，Hash 按策略兜底。Running 意外缺员按策略恢复。None 保留兄弟，RoleRecreate 只换 r，ServingGroupRecreate 换 g |
| 接管守卫 | 首次 Add 不全、LIST 失败、复查时缺员已补齐、部分标记续删、连续重复观察、仍可见 Failed Pod | 不完整读取和已填补缺口均不触发删除。续删造成的缺口不触发二次重建，同一缺口不重复授权。Failed 按宽限处理，换主重新计时 |
| F4–F6 标记 | 首标被拒、回执丢失、部分标记、标齐后和首个 DELETE 后换主。再改策略和 P | 明确拒绝则重算。未知先占用。部分标记重启只续删带标记原 UID，不删兄弟或共享 PG。同进程冻结原集合并标齐再删。全标后不吸纳同名新 UID |
| F7–F9 零 Pod | 创建 PG 后、换唯一 r 时、无 PG 或 Service 时分别有无换主。再缩零或发 C | 本进程按已知意图保留父身份。换主丢失依据时复核引用、清孤儿，按新份额补新身份。已有足额组或 N=0 不多建。API 不可读不当成空 |
| F10–F13 API | 409、迟到 CREATE、丢 watch、finalizer、原地改一半、驱逐并发、停用驱逐 | 单进程未决占用不释放。跨进程额外副本可测且按预算收敛。可证的原地操作沿目的版修复。停用驱逐且无驱逐 CM 仍可运行。无新增操作日志。Pending init 重试、成功 init 遗留次数、预期镜像重启不触发故障恢复 |
| F14–F16 接管 | 升级前伪造同名标记、清孤立 PG 期间迟到 Pod、旧主标记或原地 PATCH 晚到 | 旧字段不产生删除权。旧清理机器不能复活，新实体重建投影，UID 去重。迟到写占入预算后停止继续消耗，核对偏差和最小 Ready |
| C1–C5 协调 | 2/10 固定与扩容两例、8/4/10 尾批、反向配比、DAG 保留、灰度中扩组、角色间独立晋升 | 阻塞原因可解释，不突破许可。本进程不重复扣 G，换主不继承旧许可。未改等价 Role 不因整 MS hash 改变被滚动 |
| I1–I5 集成 | 混 worker 布局、显式 gang、bootstrap、drain、双 Service、Index LWS、PD、Hash 的 /scale 代表变更、内置 autoscaler、驱逐并发 | PG 调度不冒充 Ready。Index 沿用原选择器，Hash 每组最多一个代表，保留内置采样合同。同一损失不重复计费。缩零无残留 |
| DM-01…05 准入与分派 | [双模式对照](scenarios.md)覆盖准入各操作、旧客户端、父控制器、两层升降 P 和临时副本 | 旧 CRD 裁剪字段时客户端报告失败。核对实际存储和版本往返，按身份分派。升级前无字段的对象多次发版仍是 Index，显式 Hash 才可按份数回滚 |
| DM-06…08 隔离 | 交错 watch、启动清点、宽限、重试、驱逐、PG 和 Service 清理、状态及历史 GC，插入选主和同名新 UID | 同 UID 每轮至多一路写，无队列外副作用。旧模式的预约、排队和重试不消耗另一对象的业务额度。适配器冲突和错误枚举禁止调谐 |
| DM-09…10 创建边界 | 显式 Hash 零副本创建，与全量成功后缩零的 Hash、已有 Index 并存。暂停后续 Hash 创建、换主、改模板再扩容 | 首次 LIST 和创建子对象均按当前 MS 字段分派，不重新决定模式。无稳定历史者全部用当前模板，有稳定历史者服从 P，Index 仍补正式位。已有 Hash 的恢复和子资源写不受新增限制 |

**交付顺序。** 验证 API 兼容性和旧客户端，再验证统一入口上的 Index 行为对等，随后验收新建 Hash 的初建、扩缩、滚动、恢复与两路共存。对每个根记录实际调用的处理器、写入的 UID 及结果。队列外业务写、跨分支补偿或升级导致的额外重建均为阻断项。控制器兼容要求见[创建与兼容](identity.md)。

实施阶段在项目内执行定向单测、并发测试、`make generate`、`make gen-check`、`make lint`、`make test`。旧契约与新预期分别列出，经批准后再改断言与生成文档。Kind 用旧镜像建立基线，再按节点架构构建任务镜像、加载、部署并核对运行 Pod imageID。至少覆盖启用 Volcano 的 gang 场景和无 PG 场景，记录 manifest、日志、UID、revision、授权与每步 Ready，试验后清理。完整 E2E 按项目约定另行授权。

### 4.1 Hash 辅助资源的交错场景

| 输入顺序 | 必须观察到的结果 |
| --- | --- |
| PG 创建成功，第二个 Service 写超时，重试 | 未确认两个 Service 前不发 Pod；同一任期重读原名，不重复建组 |
| 两份同名 Role，其中一份丢 entry，worker 仍在 | 补 entry 前后两份的 Service UID 和 PG UID 不变，Discovery 仍选中原 worker |
| 缩掉一份，最后一个 worker 卡在 finalizer | 终止期间保留该份 Service；实际消失后仅清这一对，保留另一份和 PG |
| 同一任期保留组换员短暂零 Pod，再整组缩零 | 换员沿用 PG；缩零核销在途请求、清完专用 Service 后才删 PG |
| 清理中换主，旧 Service 同名重建或 PG 暂时无法列举 | 不凭内存缺失删除；不同 UID 不继承旧删除授权，读取失败重查 |

## 5. 共存期的维护边界

Index 保持原有行为并接收必要的安全和正确性修复，新增调谐能力优先在 Hash 验证。以有效模式汇总对象数、错误、重试和队龄，缺字段与显式 Index 合并统计。UID 和业务名只放日志或事件，避免高基数指标。Index 的弃用时间和删除条件不在本期评审范围。
