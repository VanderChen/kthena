# 设计决定、社区先例与待评审项

[提案](README.md) · [详细设计](design.md) · [行为契约](contract.md) · [复合场景](scenarios.md) · [简化目标](simplification.md)

本记录仅对这份设计生效。“已定”指本轮设计方向已经给定。“建议”给出可直接评审和编写测试的唯一默认行为。建议尚未获得社区或受保护契约的实施批准。没有把未决选项放到运行时让控制器自行选择。

## 1. 已定的约束

| 编号 | 决定 | 直接后果 |
| --- | --- | --- |
| D01 | 两层无序。升级只接管，一次正常模板发布切换 | 数量不依赖组号和实例号。旧名可随保留或原地更新存活。完整重建后新身份自然替代旧身份 |
| D02 | P 为本池稳定版份数。灰度中调高 P 主动回滚 | 看当前缺口，不能按 P 的差值机械回滚。已晋升后重发历史模板才能回到更早版本 |
| D03 | 每个池最多两版有配额 | A → B 未结束发 C，稳定 A、当前 C 有配额。B 只作过渡容量。固定配比下保留尽可能多的同版实例 |
| D04 | 同一根入队和授权，分层管理子工作，一轮一类动作 | 调量优先于新滚动，续办与等待区分。所有决定有可重放的输入和唯一后继 |
| D05 | 跨重启允许退化，保留缺员与 PG-only 案例 | 不增加恢复日志。只按可信原 UID 标记续删。不能证明离线故障时补缺。只有更多独立需求出现后才再讨论 ServingGroup CR |

## 2. 逐项设计与验证入口

| 编号 | 尚需评审的问题 | 本版采用的建议 | 取舍与验证 |
| --- | --- | --- | --- |
| D06 | 旧灰度已经在运行，什么时候切换 | 旧分区停点保持 Legacy。下一次语义模板变化前提交 Count。旧全量 Recreate 只有满足[交接条件](migration.md)才可中途切 | 避免控制器升级触发额外重启。检查升级中发版、缩零、停点、最后修号和反复换主，见 MIG-01/02 |
| D07 | 分区旧版是否可从历史多数决定 | 整 MS 用最后全量成功引用。Role 独立晋升按 Role 名跨保留组记录，每个名称至多一条 | 避免先完成的 decode 因 prefill 灰度而被回滚。代价是维护少量受保护的 MS 元数据。测 P11–P13 和 REV-03/04 |
| D08 | 多余容量和急需扩容谁先使用物理空间 | 先将已在场实例计入新目标。只有确实还有换版或其收尾时，才用 N+S 作上限。终止仍占物理位置 | 纯伸缩不能越过 N。比分开计算普通和临时实例更少重建，长终止会延后扩容。见 SG-S04、SG-C03/12、[交错算例](design.md) |
| D09 | 是否为了最少换版把所有非目标版合并 | 否。固定稳定基线后才最小化动作。先滤安全约束，再选合法动作，同类双缺口先稳定版。首次恢复优先当前真实需要 | 1A+3B+2C 变 2A+4C 时必须补 A。个别场景多换一次，换来确定的补建历史。见 ROL-05…09 |
| D10 | 重启要不要精确恢复整组删除 | 采用逐 Pod 的范围加原 UID 标记。当前进程首标成功后标齐原集合才删。换主只续删仍有有效标记的 UID | 标记有写成本。允许部分标记时只替换部分成员。上游基线需新增支持，不能直接信任存量同名注解。验收 REC-03 和 F4–F6 |
| D11 | 只剩 PG 是否复用 | 能证明本进程正在初建或换员才保留同一 g。仅有无引用 PG 且无其他证据时先核验清理，按最新缺口创建新 g | 减少持久写，接受少数额外创建和 DNS 变化。见 REC-05、F7–F9。保留为未来评估案例 |
| D12 | 是否把滚动与驱逐改成一个跨资源事务 | 保留现有驱逐预约，控制器核对可见损失并去重，停用驱逐时没有相关依赖。沿用现有准入失败口径 | 并发可能突破瞬时预算，不能宣称端到端原子性。需复测原地、驱逐、延迟 PATCH 的交错。若生产必须严格互斥，单独评审授权协议 |
| D13 | 哪些负载必须保持有序和稳定 DNS | 可核实的 LWS owner 和升级前显式配置的有序保留对象继续原路径。原生 Count 用每组一个 entry 供外部 scale，内置采样保持原语义 | 有序兼容代码暂不能删除。新旧代表交接可短时缺样本。验收 OBS-05、MIG-03 和真实 HPA 采样 |
| D14 | 灰度停点和零副本应如何报告 | 保留现有三主条件。精确灰度用 PartitionReached，零目标清空后用 ScaledToZero，不推进基线 | 默认沿用 ModelBooster 对 Available 的读取语义。若产品把 Active 用作发流依据，必须另行要求正可用数。验收 OBS-04、ModelBooster、路由和缩零拉起，不暗改下游语义 |
| D15 | 分区导致 maxSkew 进度不可达 | 使用完整 N 的实际就绪比例，含已到停点的参与者。普通上限无法通过时明确阻塞，不自动放宽 | N=2/10、P=10%、skew=10% 的 1/6 停点可复现。仅全量尾批在规定条件下放行。见 CO 族 |
| D16 | 大组如何避免吞掉整轮 | 同 MS 单写，独立步骤有界并发。首轮 16 个逻辑授权、64 次子写、32 次主动读作为调优起点，按批次让出 | 写上限不能保证延迟上限。验证两个拓扑、300 个空 PG、限流、批次截断和持续扩缩。没有实测前不写入 SLA |
| D17 | 多副本交接和极迟请求怎么处理 | 启用 Count 前确保单活写者。多副本必须有效选主。单副本关闭选主时部署升级必须避免新旧同时写。失租后停止发新请求，接管后缓存同步加实时重读 | 旧请求晚到仍可能暂时超量或超出损失预算。未假设一个固定静默时间可证明网络已排空。上线前验证 Chart、租约丢失、延迟请求和新旧版本回退 |
| D18 | 发生版本与调量冲突时如何解释状态 | 动作按根机选，状态按实际目标投影。发布中可优先扩容且仍报告 UpdateInProgress。终止收尾、辅助物清理和同版缺员按[外部状态表](states.md)归约 | 需要修正基线部分主条件未互斥的路径，验收一次写入、重读冲突、条件时间和重复观测零写入 |

## 3. 社区项目能说明什么

| 一手来源 | 借鉴的行为 | 在 ModelServing 中的边界 |
| --- | --- | --- |
| Kubernetes [控制循环](https://kubernetes.io/docs/concepts/architecture/controller/)与 [ReplicaSet v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/replicaset/replica_set.go#L579-L719) | 根据当前事实收敛，进程内登记创建与删除预期 | 一个副本可跨多个 Pod，必须按完整单元统计。单个成员失踪不能证明应重建整组 |
| Kubernetes [Deployment 滚动](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment)及 [rolling.go v1.37.4](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/rolling.go#L86-L204) | 按版本容量调节，健康损失另外检查 | 这里还有非零 P、两层选择、存量 owner 和物理占用限制。不能直接套用 Deployment 的终止副本口径 |
| Kubernetes [StatefulSet 分区](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#partitions) | 序号保护适合固定身份场景 | 保留给确有序号合同的对象。无序池中的 P 只表达数量 |
| RBG v0.9.0 [无序差额](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L145-L153)、[回滚方向](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L65-L119)、[状态](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/status.go#L101-L129) | 由实际份数决定双向调整 | 本版独立定义稳定晋升条件和中间版本退出。该类比只限 RBG 无序模式 |
| LWS v1.1.0 [组身份](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L55)与 [webhook](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643) | 区分组身份和内部 rank | 其 Hash 模式不能直接提供本方案的非零分区行为。Kthena 既有适配器另有固定编号要求 |
| [#2148 的队列与持久化建议](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7441230474)、[长期使用 SG CR 的意见](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7504325855) | 并发、独立身份和写入成本分别评估 | 本轮采用内存层级队列和无证据补缺。单个恢复案例不足以决定新增 API |

这些材料为选择提供参考。固定配额、过渡版和重启三者组合的保证由本设计定义，不能从其他项目的单项行为推出。

## 4. 与 runner 版本的关系

- 对照基准为 runner `d62364daa5319748989dad5dc474b9ea237b4efa` 的 2.12 版。沿用编号，逐项改写序号、临时位、作用域、恢复首个补建版本及混版状态的判据。`contract.md` 与 `scenarios.md` 是供 Count 评审的新稿。字段能力以 Kthena 目标主线为界。
- 另一个 SG CR 工作分支 `6b0af07ec21926824b0d813456985e736831d9c9` 的 2.13/2.14 增强了 HA 交接期间的丢失识别，并允许在 SG 记录实例事实。**本稿明确存在差异**。多副本升级、换主期间没有可靠丢失证据也只补缺，不要求继任者还原整个原始删除集合。此项不会更改那个分支的承诺。
- 工作区规范、测试、生成物和线上行为均保持原样。若后续采纳，需对上面的差异逐项确认，再同步对应 runner 的双语规范、来源清单和断言。实施不得通过放宽现有断言获得通过。
