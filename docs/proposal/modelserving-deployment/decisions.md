# 设计决定、社区先例与待评审项

[提案](README.md) · [简化约束](constraints.md) · [详细设计](design.md) · [行为契约](contract.md) · [复合场景](scenarios.md) · [简化目标](simplification.md)

这里保留 D01–D21 的讨论编号。第 1 节给出设计前提，第 2 节解释每项决定及代价，第 3 节对照其他实现，第 4 节限定规范版本。评审 028 时还要看第 5 节，那里列出早期方案在哪些输入下会失败。[第 6 节](#6-029-追加的决定)是之后追加的 D22–D27，尚未实现。这些建议已有[可运行的实现](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go)，社区评审、外部规范及上游合入状态另行确认。

**本次范围。** Hash 只在新建原生 ModelServing 时显式选择。D01、D04、D06、D19–D21 规定创建、兼容和分派边界。D02、D03、D05 以及数量算法、分层授权和新状态投影只约束 Hash。Index 的长期弃用另议。

## 为什么选择现在的方案

### 能否只修改临时副本的回收顺序

如果调用方把序号 0 解析到固定 DNS，原来占 3 号位的 Pod 变成 Ready 后，序号 0 的服务契约依然存在。调换回收顺序可以改变等待时间，不能自动让 3 号获得 0 号的身份。修改默认语义还会影响从未升级客户端的用户。D01 和 D06 因此把是否放弃序号交给创建者。代价是两条路径必须同时维护。

### 能否给每个组增加一个资源来记录连续历史

可以，而且有助于证明最后一个成员消失前的组身份。再看离线丢 worker 的情形，单有一个组对象仍不足以证明某一代实例曾经建齐。还需要定义实例边界、持久化时点、删除次序，以及升级时如何从 MS 直接管理迁移。D05、D10、D11 先保留逐 UID 证据和可解释的退化范围。若业务要求离线丢员后也要严格按原整组恢复，应重新讨论这个选择。

### 为什么不让下游先完成回滚基线

假设 F 调用 D。D 先全部到 B，F 仍有一份 A，随后用户要求退回 A。如果 D 已丢掉回滚所需的 A 基线，单调高分区只会让 D 保留 B，F 需要的旧路径却无法恢复。C2 把保存基线的单位放到有依赖的活动分量。D 可以先启动和就绪，稳定引用要等 F。没有这条依赖的另一个 Role 仍可先完成。

### 单写者是否保证滚动和驱逐永远不会相撞

控制器刚读完驱逐预约，Webhook 可能立刻接受一个新请求。二者写入的是不同对象。批前复核和 UID、resourceVersion 前置条件可以拒绝已经观察到的冲突，不能把两次提交合并成一个事务。D12 和 D17 要求下一轮识别已经发生的损失、停止继续消耗额度。评估严格的跨请求互斥时，需要额外的协调协议和故障处理。

## 1. 已定的约束

| 编号 | 决定 | 直接后果 |
| --- | --- | --- |
| D01 | 单一字段选择两套独立的 reconcile，Hash 仅可在 MS 创建时选择 | 旧对象缺字段、新建缺省和显式 Index 均沿用序号。新建 Hash 对象的两层无序身份在整个 UID 生命周期中生效 |
| D02 | P 为本池稳定版份数。灰度中调高 P 主动回滚 | 看当前缺口，不能按 P 的差值机械回滚。已晋升后重发历史模板才能回到更早版本。新版顶不上来时稳定版可以多于 P（D22） |
| D03 | 每个池最多两版有配额 | A → B 未结束发 C，稳定 A、当前 C 有配额。B 只作过渡容量。固定配比下保留尽可能多的同版实例 |
| D04 | 统一入队和按 MS UID 唯一分派。Hash 根授权，分层管理子工作，一轮一类动作 | Hash 回调提交事实，调量优先于新滚动，区分续办与等待。Index 保留[部分直接写入的回调](design.md#当前实现的边界) |
| D05 | 跨重启允许退化，保留缺员与 PG-only 案例 | 不增加恢复日志。只按可信原 UID 标记续删。不能证明离线故障时补缺。只有更多独立需求出现后才再讨论 ServingGroup CR |

## 2. 逐项设计与验证入口

| 编号 | 尚需评审的问题 | 本版采用的建议 | 取舍与验证 |
| --- | --- | --- | --- |
| D06 | 字段名、默认值和生效时点 | `spec.replicaIdentity: Index / Hash`。旧存储和新建缺省都用 Index，创建后按有效值不可变 | 两层同时选择，用 replica 避免只影响 SG 的误解。允许旧客户端照旧创建，代价是默认值会延长旧路径寿命。拒绝会丢失 Hash 字段的更新。验收 API-07/08 和 DM-01…03 |
| D07 | 分区旧版是否可从历史多数决定 | 整 MS 用最后全量成功引用。Role 基线按名跨组记录，每个名称至多一条。C2 要求活动依赖分量共同晋升，独立 Role 可单独晋升 | 避免无依赖的 decode 因 prefill 灰度而被回滚。有依赖时要多等待。稳定引用记录在 `status.roleCurrentRevisions`。测 P11–P13 和 REV-03/04 |
| D08 | 多余容量和急需扩容谁先使用物理空间 | 先将已在场实例计入新目标。只有确实还有换版或其收尾时，才用 N+S 作上限。终止仍占物理位置 | 纯伸缩不能越过 N。比分开计算普通和临时实例更少重建，长终止会延后扩容。见 SG-S04、SG-C03/12、[交错算例](design.md) |
| D09 | 是否为了最少换版把所有非目标版合并 | 否。固定稳定基线后才最小化动作。先滤安全约束，再选合法动作，同类双缺口先稳定版。首次恢复优先当前真实需要 | 1A+3B+2C 变 2A+4C 时必须补 A。个别场景多换一次，换来确定的补建历史。见 ROL-05…09 |
| D10 | 重启要不要精确恢复整组删除 | 采用逐 Pod 的范围加原 UID 标记。当前进程首标成功后标齐原集合才删。换主只续删仍有有效标记的 UID | 标记有写成本。允许部分标记时只替换部分成员。上游基线需新增支持，不能直接信任存量同名注解。验收 REC-03 和 F4–F6 |
| D11 | 只剩 PG 是否复用 | 能证明本进程正在初建或换员才保留同一 g。仅有无引用 PG 且无其他证据时先核验清理，按最新缺口创建新 g | 减少持久写，接受少数额外创建和 DNS 变化。见 REC-05、F7–F9。保留为未来评估案例 |
| D12 | 是否把滚动与驱逐改成一个跨资源事务 | 保留现有驱逐预约，控制器核对可见损失并去重，停用驱逐时没有相关依赖。异主预约要求拒绝并重试，不清零或改绑。Index → Index 存量例外见[回归记录](verification.md#存量模式与未验证的边界) | 并发可能突破瞬时预算，不能宣称端到端原子性。需复测原地、驱逐、延迟 PATCH 的交错。若生产必须严格互斥，单独评审授权协议 |
| D13 | 哪些对象继续固定身份 | LWS 适配和未透传字段的父控制器继续 Index。Hash 的外部 scale 每组选一个 entry，内置采样保留用户过滤 | 无需保留清单。固定 DNS 和序号依赖未解除的对象保持 Index。Hash 代表变更可短时缺样本。验收 OBS-05、MODE-03 和 DM-07 |
| D14 | 灰度停点和零副本应如何报告 | 保留现有三主条件。精确灰度用 PartitionReached，零目标清空后用 ScaledToZero，不推进基线 | 默认沿用 ModelBooster 对 Available 的读取语义。若产品把 Active 用作发流依据，必须另行要求正可用数。验收 OBS-04、ModelBooster、路由和缩零拉起，不暗改下游语义 |
| D15 | 分区导致 maxSkew 进度不可达 | 使用完整 N 的实际就绪比例，含已到停点的参与者。普通上限无法通过时明确阻塞，不自动放宽（029 的例外见 D27） | N=2/10、P=10%、skew=10% 的 1/6 停点可复现。仅全量尾批在规定条件下放行。见 CO 族 |
| D16 | 大组如何避免吞掉整轮 | 同 MS 单写，一批可含独立动作，当前按序执行。每轮 16 个逻辑授权、64 次受控子写、32 次受控读，按批次让出 | 写上限不能保证延迟上限。验证两个拓扑、300 个空 PG、限流、批次截断和持续扩缩。没有实测前不写入 SLA |
| D17 | 多副本交接和极迟请求怎么处理 | 开放 Hash 创建前确保单活写者。多副本必须有效选主。单副本关闭选主时部署升级必须避免新旧同时写。失租后停止发新请求，接管后缓存同步加实时重读 | 旧请求晚到仍可能暂时超量或超出损失预算。未假设一个固定静默时间可证明网络已排空。上线前验证 Chart、租约丢失、延迟请求和新旧版本回退 |
| D18 | 发生版本与调量冲突时如何解释状态 | 动作按根机选，状态按实际目标投影。发布中可优先扩容且仍报告 UpdateInProgress。终止收尾、辅助物清理和同版缺员按[外部状态表](states.md)归约 | 需要修正基线部分主条件未互斥的路径，验收一次写入、重读冲突、条件时间和重复观测零写入 |
| D19 | 两套 reconcile 共享到哪里 | 共享事实入口、根串行、UID 安全校验、客户端和纯工具。分开规划、授权、执行、重试状态、历史回收和状态投影 | 不给旧算法套新规划器，不给 Hash 加序号分支。需要两套回归和安全修复核查。验收 MODE-02、DM-06/08 |
| D20 | “新建”如何识别 | 由 API 准入校验 CREATE 和 UPDATE。Q0 只校验归属、核对当前字段并分派，不维护模式状态机 | 首次 LIST、创建 SG、模板变更和零副本扩容都不会重选模式。省去绑定缓存和重启恢复。验收 MODE-05/06、DM-09/10 |
| D21 | 暂停接受新 Hash 或计划弃用 Index 时怎么处理 | 只对新的 MS CREATE 限制 Hash 选择。已存在的两类 MS 都要继续服务。缺省始终为 Index。弃用策略独立评审 | 避免把发布期限制混进 reconcile。已有 Hash 对象时，所有可当选的控制器都须理解 Hash |

## 3. 社区项目能说明什么

### 3.1 LWS 的边界

对照 [LWS v1.1.0](https://github.com/kubernetes-sigs/lws/commit/0ce2de029226c83d73dee53b95e7a385325131ca)。Kthena 基线[依赖的 LWS 为 v0.7.0](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/go.mod#L41)，这里借鉴上游设计，不要求升级桥接协议。

| 上游做法 | ModelServing 采用的部分 |
| --- | --- |
| [API](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/api/leaderworkerset/v1/leaderworkerset_types.go#L261-L271) 用 `spec.groupIdentity` 区分默认 Ordinal 与 Hash。[更新校验](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L181-L191)先规范化再检查不可变。[身份指南](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L18)要求更换对象才能换模式 | 保留缺省行为和每 UID 固定身份。Kthena 用 Index 对应序号。把作用域扩展到两层，选择独立属性，避免与整组或分 Role 的滚动粒度混在一起 |
| [上游 Reconcile](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/controllers/leaderworkerset_controller.go#L172-L217)共用对象读取和删除处理，命中 Hash 立即返回 [reconcileHash](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/controllers/leaderworkerset_hash.go#L48-L75)，其他对象继续原 StatefulSet 路径。上游还[共用子资源监听](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/controllers/leaderworkerset_controller.go#L564-L581)和 [Pod 控制器](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/controllers/pod_controller.go#L401-L445) | Kthena 也在当前轮直接分派并返回。旧回调也必须隔离。两套业务逻辑独立，Pod、PG 和 Service 仍直接归 MS，无需实际 Deployment 或 StatefulSet |
| [Hash 限制](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L652)包括非零 partition 以及指定 leader hostname 等组合 | 借鉴身份和调谐入口。Kthena 保留非零 P、主动回滚、两版配额和自身协调逻辑，不将 LWS 的全部功能限制搬入原生 MS |

### 3.2 其他参考

| 一手来源 | 借鉴的行为 | 在 ModelServing 中的边界 |
| --- | --- | --- |
| Kubernetes [控制循环](https://kubernetes.io/docs/concepts/architecture/controller/)与 [ReplicaSet v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/replicaset/replica_set.go#L579-L719) | 根据当前事实收敛，进程内登记创建与删除预期 | 一个副本可跨多个 Pod，必须按完整单元统计。单个成员失踪不能证明应重建整组 |
| Kubernetes [Deployment 滚动](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment)及 [rolling.go v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/rolling.go#L86-L204) | 按版本容量调节，健康损失另外检查 | 这里还有非零 P、两层选择、存量 owner 和物理占用限制。不能直接套用 Deployment 的终止副本口径 |
| Kubernetes [StatefulSet 分区](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#partitions) | 序号保护适合固定身份场景 | 保留给确有序号合同的对象。无序池中的 P 只表达数量 |
| RBG v0.9.0 [无序差额](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L145-L153)、[回滚方向](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L65-L119)、[状态](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/status.go#L101-L129) | 由实际份数决定双向调整 | 本版独立定义稳定晋升条件和中间版本退出。该类比只限 RBG 无序模式 |
| [#2148 的队列与持久化建议](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7441230474)、[长期使用 SG CR 的意见](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7504325855) | 并发、独立身份和写入成本分别评估 | 本轮采用内存层级队列和无证据补缺。单个恢复案例不足以决定新增 API |

这些材料为选择提供参考。固定配额、过渡版和重启三者组合的保证由本设计定义，不能从其他项目的单项行为推出。

## 4. 与 runner 版本的关系

- 对照基准为 runner `d62364daa5319748989dad5dc474b9ea237b4efa` 的 2.12 版。沿用编号，逐项改写序号、临时位、作用域、恢复首个补建版本及混版状态的判据。`contract.md` 与 `scenarios.md` 是双模式评审新稿，既有 55 个编号的修订预期用于 Hash，另加双路对照。字段能力以 Kthena 目标主线为界。
- 另一个 SG CR 工作分支 `6b0af07ec21926824b0d813456985e736831d9c9` 的 2.13/2.14 增强了 HA 交接期间的丢失识别，并允许在 SG 记录实例事实。**本稿明确存在差异**。多副本升级、换主期间没有可靠丢失证据也只补缺，不要求继任者还原整个原始删除集合。此项不会更改那个分支的承诺。
- 本提案没有改写外部 runner 的规范或断言。若后续采纳，需对上面的差异逐项确认，再同步对应 runner 的双语规范、来源清单和断言。实施不得通过放宽现有断言获得通过。

## 5. 028 修订与 6 条简化约束（C1–C6）确认项

下表汇总 028 设计修订在吸收 [6 条简化约束（C1–C6）](constraints.md) 后相对 027 实测或 025 契约的边界变化。通过显式约束裁剪极端组合，**撤销了 028 初稿中复杂且高风险的 `settled-quotas` 注解、净扩容 `maxSkew` 限流、`DormantRevisionPending` 分裂、在线切换滚动粒度混组推断及 `Patch` 期内子扩缩**。实施前须逐项确认，未批项仍按原契约验收。

| 主题 | 已有行为 / 028 初稿方案 | 现行决定（C1–C6）及收益 |
| --- | --- | --- |
| **C1 · R-09 滚动粒度** | 原允许运行中 `SG ↔ Role` 切换，须引入混组布局推断与多套特例 | **Hash 模式下 `rolloutStrategy.type` 创建后不可变**，按有效值比较，免去在线换粒度的布局推断和基线折算。按 Role 灰度仍会出现同组混版 |
| **C2 · R-04 反向依赖** | 允许协调内下游 D 先独自晋升 B，导致上游 F 调高 P 时永久回滚死锁，且反查历史 `H'` 域无界 | **同一 `RoleCoordination` 连通分量共同晋升稳定基线**（无依赖独立 Role 仍独立晋升），且反查历史 `H'` 严格有界于活跃引用集合 |
| **C3 · R-05 协调与 gang** | 028 初稿拟将净扩容纳入 `maxSkew` 并新增单次丢失豁免账本，导致新组卡死在 `7/10`；显式 gang 死锁推迟到运行期报错 | **CREATE 准入直接拒绝必现冷启动死锁的 `RoleCoordination + 显式 gang` 组合**（运行期保留 `GangDependencyBlocked` 兜底）；**保持 025 `CO-04` 语义，`maxSkew` 仅限换版替换，不限制净扩容 `H`**（扩出部分的版本按 D22 划分） |
| **C4 · R-02 动态校验** | 027 观察前返回错误；028 初稿 5 档降级矩阵仍会卡死 `4→3` 纯缩容或误判 `Available=False` | **单独判断纯扩缩 `Scale`、同版修复 `Repair` 与新换版 `Roll`**，运行期钳位 `P_eff = min(P, N)`；`U=0 && S=0` 仅阻断 `Roll`（报 `InvalidRolloutStrategy`），保护 ModelBooster 流量 |
| **C5 · R-03 原地更新与期限** | 028 初稿 `Patch` 9 规则含组内子 `reduce / supply`，引发优先级反转且 `None / -1` 可能让过时版本长期占用容量 | **单元处于 `Patch(I)` 期间冻结其内部子 Role 扩缩**（其余组照常扩缩）；`Patch` 收敛为 8 条严格确定规则，过时 `I[B]` 满足 Gate A（`R>=N`）或 Gate B（到期/切 Recreate + 独立预算，**适用于 `None / -1`**）即可安全退出，未满足门时经 `hold_obsolete` 让给 `Roll(CREATE C)`。冻结范围其后由 D24 收窄 |
| **C6 · R-06 与 R-12** | 初稿希望用 `settled-quotas` 记录上次配比，还让休眠 Role 阻断整版晋升 | 不写配额注解。半灰度全未就绪时保守等待，改变分区或合法预算后按[等待证据](rollout.md#31-未就绪半灰度缩容的保守边界约束-c6)重算。休眠 Role 不阻塞在服全量晋升，全零不晋升。B 晋升后没有其他发布时，唤醒从 B 启动 |
| **Phase 2 · R-01 / R-07** | 旧 `PreviewParents` 仅在 `S==0` 生效，导致 `U>0 && S>0` 仍为可退旧组补建旧 A | 改为 [`directVictims` 与 `classifyFates`](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L193-L327) 的只读判断（`FATE_EXITING / FATE_DISPENSABLE / FATE_RETAINED`），统一覆盖所有 `U/S` 组合；配合 `Unit` epoch 化 `SealGuard → Gone` 交接与 `change/booked/loss` 守卫前置。划为可淘汰的条件其后由 D25 补充 |
| **R-11 新组冷启动** | 检查 B 却按 P 启动 A | 整组在首笔写前检查全部实际冷池并按 `(g, 池)` 去重登记，可能更早等待，已接纳组继续完成 |

R-01 沿用逐 UID 证据，`REC-03` 的概念键与 027 的单键编码 `modelserving.volcano.sh/deletion-target=<MS UID>/<Pod UID>/<role|group>` 见[生命周期](lifecycle.md)。R-08 保留驱逐规则。R-09 同步保持有效调度器不可变。R-10 的批次参数及[请求量窗口](verification.md#怎样读请求量)已经单独列出。R-13 保留标准服务账号和两套采样语义。没有外推定制部署的兼容性。

## 6. 029 追加的决定

白盒检视发现，新版起不来、创建被拒绝或原地更新卡住时，扩缩和修复会跟着停住，可用数可能降到预算以下。下面六项只改设计，`1e8a1a24` 尚未实现，社区评审另行确认。复现和推演见[验收记录](verification.md#8-029-设计修订复现推演和待验收场景)。

| 编号 | 问题 | 本版采用 | 代价与未选方案 |
| --- | --- | --- | --- |
| D22 | 发布没走完时，缺口补哪一版 | [本轮份额](rollout.md#13-发布中的本轮份额)。新版就绪几份，稳定版才让出几份 | 发布中扩容和新建组先用稳定版，多一次模型加载。故障期间稳定版可多于 P。未选：新版在别处就绪过就直接按终点份额（只有部分节点起得来时原问题复发）；在 status 持久化各版份数（要新增状态，与 C6 不记账本冲突）；保持现状（缩容无动作，删掉稳定版后可用数归零） |
| D23 | 创建被明确拒绝后怎么办 | [只让开被拒的那一种](rollout.md#32-创建被明确拒绝)。先退后建也被拒时补回稳定版，不再自动退 | S=0 时，配额或准入修好后还要改一次目标、分区、副本数或预算。记录只在内存。未选：按长退避自动再试（每次让一个健康实例下线） |
| D24 | 原地更新期间挡住哪些扩缩 | 只暂缓给打补丁的 Role 加成员（[C5](constraints.md#c5--原地更新期间冻结多大范围)） | 单组服务在原地更新期间该 Role 扩不出来。未选：完全解冻（要区分新成员和替补）；超过期限后解除；保持整单元冻结 |
| D25 | 有退出资格、本轮却退不掉的旧组 | 按保留组补员和修复（[命运划分](state-machine.md)） | 未选保持现状：与 D23 的情形叠加后，缺员旧组长期无人处理 |
| D26 | 灰度卡住时把 P 调到端点，放行退谁 | [只退超出本轮份额的版本](rollout.md#31-未就绪半灰度缩容的保守边界约束-c6)，稳定版不够再借位置补回 | `abb` 放行后多一次新版加载。有一份 B 已就绪时放行不退任何实例。未选：保持现有结果（退掉的稳定版马上又要建回来，要避免就得持久化放行状态）；放行后什么都不做（改 P 不再能解卡） |
| D27 | 协调发布里，为守下限而建的稳定版是否受 `maxSkew` 限制 | [不受限制](rollout.md#同一-sg-内的协调)。依赖检查照旧 | 故障期间两个 Role 的版本进度差可能超过 `maxSkew`。未选保留限制：扩容要等新版修好 |
