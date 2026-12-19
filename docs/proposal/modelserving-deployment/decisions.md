# 设计决定、社区先例与待评审项

[提案](README.md) · [详细设计](design.md) · [行为契约](contract.md) · [复合场景](scenarios.md) · [简化目标](simplification.md)

本记录仅对这份设计生效。“已定”指本轮设计方向已经给定。“建议”给出可直接评审和编写测试的唯一默认行为。建议尚未获得社区或受保护契约的实施批准。没有把未决选项放到运行时让控制器自行选择。

**本次范围。** Hash 只在新建原生 ModelServing 时显式选择。D01、D04、D06、D19–D21 规定创建、兼容和分派边界。D02、D03、D05 以及数量算法、分层授权和新状态投影只约束 Hash。Index 的长期弃用另议。

## 1. 已定的约束

| 编号 | 决定 | 直接后果 |
| --- | --- | --- |
| D01 | 单一字段选择两套独立的 reconcile，Hash 仅可在 MS 创建时选择 | 旧对象缺字段、新建缺省和显式 Index 均沿用序号。新建 Hash 对象的两层无序身份在整个 UID 生命周期中生效 |
| D02 | P 为本池稳定版份数。灰度中调高 P 主动回滚 | 看当前缺口，不能按 P 的差值机械回滚。已晋升后重发历史模板才能回到更早版本 |
| D03 | 每个池最多两版有配额 | A → B 未结束发 C，稳定 A、当前 C 有配额。B 只作过渡容量。固定配比下保留尽可能多的同版实例 |
| D04 | 统一入队和按 MS UID 唯一分派。Hash 根授权，分层管理子工作，一轮一类动作 | 回调只提交事实。Hash 调量优先于新滚动，续办与等待分开。Index 有自己的业务动作和状态 |
| D05 | 跨重启允许退化，保留缺员与 PG-only 案例 | 不增加恢复日志。只按可信原 UID 标记续删。不能证明离线故障时补缺。只有更多独立需求出现后才再讨论 ServingGroup CR |

## 2. 逐项设计与验证入口

| 编号 | 尚需评审的问题 | 本版采用的建议 | 取舍与验证 |
| --- | --- | --- | --- |
| D06 | 字段名、默认值和生效时点 | `spec.replicaIdentity: Index / Hash`。旧存储和新建缺省都用 Index，创建后按有效值不可变 | 两层同时选择，用 replica 避免只影响 SG 的误解。允许旧客户端照旧创建，代价是默认值会延长旧路径寿命。拒绝会丢失 Hash 字段的更新。验收 API-07/08 和 DM-01…03 |
| D07 | 分区旧版是否可从历史多数决定 | 整 MS 用最后全量成功引用。Role 独立晋升按 Role 名跨保留组记录，每个名称至多一条 | 避免先完成的 decode 因 prefill 灰度而被回滚。代价是维护少量受保护的 MS 元数据。测 P11–P13 和 REV-03/04 |
| D08 | 多余容量和急需扩容谁先使用物理空间 | 先将已在场实例计入新目标。只有确实还有换版或其收尾时，才用 N+S 作上限。终止仍占物理位置 | 纯伸缩不能越过 N。比分开计算普通和临时实例更少重建，长终止会延后扩容。见 SG-S04、SG-C03/12、[交错算例](design.md) |
| D09 | 是否为了最少换版把所有非目标版合并 | 否。固定稳定基线后才最小化动作。先滤安全约束，再选合法动作，同类双缺口先稳定版。首次恢复优先当前真实需要 | 1A+3B+2C 变 2A+4C 时必须补 A。个别场景多换一次，换来确定的补建历史。见 ROL-05…09 |
| D10 | 重启要不要精确恢复整组删除 | 采用逐 Pod 的范围加原 UID 标记。当前进程首标成功后标齐原集合才删。换主只续删仍有有效标记的 UID | 标记有写成本。允许部分标记时只替换部分成员。上游基线需新增支持，不能直接信任存量同名注解。验收 REC-03 和 F4–F6 |
| D11 | 只剩 PG 是否复用 | 能证明本进程正在初建或换员才保留同一 g。仅有无引用 PG 且无其他证据时先核验清理，按最新缺口创建新 g | 减少持久写，接受少数额外创建和 DNS 变化。见 REC-05、F7–F9。保留为未来评估案例 |
| D12 | 是否把滚动与驱逐改成一个跨资源事务 | 保留现有驱逐预约，控制器核对可见损失并去重，停用驱逐时没有相关依赖。异主预约拒绝并重试，不清零或改绑 | 并发可能突破瞬时预算，不能宣称端到端原子性。需复测原地、驱逐、延迟 PATCH 的交错。若生产必须严格互斥，单独评审授权协议 |
| D13 | 哪些对象继续固定身份 | LWS 适配和未透传字段的父控制器继续 Index。Hash 的外部 scale 每组选一个 entry，内置采样保留用户过滤 | 无需保留清单。固定 DNS 和序号依赖未解除的对象保持 Index。Hash 代表变更可短时缺样本。验收 OBS-05、MODE-03 和 DM-07 |
| D14 | 灰度停点和零副本应如何报告 | 保留现有三主条件。精确灰度用 PartitionReached，零目标清空后用 ScaledToZero，不推进基线 | 默认沿用 ModelBooster 对 Available 的读取语义。若产品把 Active 用作发流依据，必须另行要求正可用数。验收 OBS-04、ModelBooster、路由和缩零拉起，不暗改下游语义 |
| D15 | 分区导致 maxSkew 进度不可达 | 使用完整 N 的实际就绪比例，含已到停点的参与者。普通上限无法通过时明确阻塞，不自动放宽 | N=2/10、P=10%、skew=10% 的 1/6 停点可复现。仅全量尾批在规定条件下放行。见 CO 族 |
| D16 | 大组如何避免吞掉整轮 | 同 MS 单写，独立步骤有界并发。首轮 16 个逻辑授权、64 次子写、32 次主动读作为调优起点，按批次让出 | 写上限不能保证延迟上限。验证两个拓扑、300 个空 PG、限流、批次截断和持续扩缩。没有实测前不写入 SLA |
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
- 工作区规范、测试、生成物和线上行为均保持原样。若后续采纳，需对上面的差异逐项确认，再同步对应 runner 的双语规范、来源清单和断言。实施不得通过放宽现有断言获得通过。

## 5. 028 修订需要单独确认的行为

下表比较 027 实测或 025 契约与本次建议。实施前须逐项确认，尤其是扩大或减少删除授权、引入受保护元数据、改变启动上限和可见状态的部分。提案没有增加用户可选的运行时分支。未批项仍按原契约验收。

| 主题 | 已有行为 | 建议及代价 |
| --- | --- | --- |
| R-02 动态校验 | 027 在观察前返回错误，连状态和可独立证明的补缺也暂停 | 保留 `/scale` 接口，发布受阻实数，允许无新增损失且可独立证明的同版补量。状态会更早观察非法代次。另加子资源 webhook 不能覆盖存量，暂不引入 |
| R-03 在途与期限 | 单一在途标志阻挡其他动作，替代者无注解可能失去期限 | 原范围共用起点，等待只锁冲突写。建议允许已到期且完成局部恢复的盈余 I 参加一次独立换版退出。可能提前释放旧组，需复核 ROL-12，绝不以超时直接删替代者 |
| R-04 反向依赖 | D 已晋升时可能按 D 自己的稳定版放行 F-A | 保留独立晋升，改验 F 对应历史。在无兼容容量的合法分区上明确阻塞，不能保证用户当前配比可达 |
| R-05 真实扩容 | CO-04 放行净增，K2 从 2/4 到 6/8。对外字段容易被读作持续的 Ready 差上限 | 建议有版差的协调净增也限制启动，本例到 4/8 等待。会延迟扩容及换主后失证的整份补量，已证同代同版损失可补一次。比例舍入和外部故障仍可超前。须同步评审 API 描述、CO-04 和扩容样例 |
| R-05 显式 gang | 出现 PG 和 Pending 后等待，未指出互等 | 能证明闭环时阻止首笔写并报告。已存在的对象保留显式门槛。无法靠默认门槛规则解锁显式冲突 |
| R-06 纯缩量 | 无跨代已达标配额，无法分辨同一组实物的来源 | 建议按[纯缩量谓词](rollout.md)保护最近一次达标配额。新增一项 MS 元数据、条件写和保护校验。缺证据保守等待。仅内存缓存会在换主后丢失区分能力 |
| R-07、R-09 保留组 | 可能先补可直接退出的 A，混组扩容取首个 Pod 的版 | 父级可直接退出才跳过补员。保留的混组无唯一 Role 历史时，建议新增实例取已核验目标模板，可能更早加载新版 |
| R-11 新组 | 检查 B 却按 P 启动 A | 整组在首笔写前检查全部实际冷池。可能更早等待，已接纳组继续完成 |
| R-12 休眠 | Available 与未晋升可同时出现，条件缺少具体说明 | 保留 Available 和原稳定引用，建议给出 DormantRevisionPending，需核对读取 reason 的客户 |

R-01 沿用逐 UID 证据，REC-03 的概念键与 027 的实际编码见[生命周期](lifecycle.md)。R-08 保留驱逐规则。R-09 不开放切换有效调度器。R-10 先比较 API 负载再确定批次参数。R-13 保留标准服务账号和两套采样语义。没有外推定制部署的兼容性。
