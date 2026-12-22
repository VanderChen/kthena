# ModelServing 有几个状态，谁来切换

[提案](README.md) · [简化约束](constraints.md) · [整体设计](design.md) · [内部状态机](state-machine.md) · [字段契约](contract.md)

## 从一次查询读出服务处境

接手一个“发布卡住”的服务，首先确认观察的代际，再看能提供多少容量，最后看控制器是否还有换版工作。先用目标对象的名称和命名空间设置 `MS_NAME`、`MS_NAMESPACE`。下面的查询只读 MS 本身。后续核对 Pod 和端点时，还要确保它们属于同一个 MS UID。

```bash
kubectl get modelserving "$MS_NAME" -n "$MS_NAMESPACE" -o json | jq '{
  uid: .metadata.uid,
  identity: (.spec.replicaIdentity // "Index"),
  generation: .metadata.generation,
  observed: .status.observedGeneration,
  desiredGroups: .spec.replicas,
  readyGroups: (.status.availableReplicas // 0),
  stable: .status.currentRevision,
  roleBaselines: (.status.roleCurrentRevisions // {}),
  target: .status.updateRevision,
  conditions: [.status.conditions[]? | select(.status == "True") |
    {type, reason, observedGeneration, message}]
}'
```

1. 若 `observedGeneration` 落后，旧的 `Available=True` 只能说明前一份规格的观察结果。读取失败时不能猜测新一代已经成功。
2. 若 `Available=True` 且 `reason=PartitionReached`，到达的是用户设定的配比。此时继续等全量不会自动消除分区。若 `reason=ScaledToZero`，清空已经完成，服务没有可用组。
3. 若 `UpdateInProgress=True`，再查原因和 `CoordinatedRoleRolloutBlocked`。发布中的这一轮可能在等待、修复或扩容。不要据此推断刚刚发出了一次换版请求。

### 同样是两份 A 和四份 C，为什么计数不同

在 Kind 中让 A → B 尚未完成时收到 C，最终停在 2A+4C。下面两行取自两个独立 MS 在 `Available=True / PartitionReached` 时的状态。各实例只有一个 entry。

| 布局 | `replicas` | `availableReplicas` | `currentReplicas` | `updatedReplicas` |
| --- | ---: | ---: | ---: | ---: |
| 六个组，每组一份 decode，按组更新 | 6 | 6 | 2 | 4 |
| 一个组，内部六份 decode，按 Role 更新 | 1 | 1 | 0 | 0 |

四个字段都以**组**为单位。第二个 MS 的组完整可用，组内同时存在 A 和 C，无法算作纯 A 组或纯 C 组。两个零值在 JSON 中可以省略。把 `currentReplicas + updatedReplicas` 当作现存组数，或者当作目标流量比例，都会在这里得出错误结论。核对[组计数的实现](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L347-L395)时，应分别看 `complete` 和 `ready` 的来源。

## 1. 两种身份模式，Hash 有三个互斥的主状态

**先看 `spec.replicaIdentity`。** 该字段决定谁负责写状态，创建后不能换路。省略或 Index 使用原条件更新逻辑，包括某些路径主条件未完全互斥的行为。028 另行修复了 Index 在容器未重启但 readiness 探针失败时继续高报可用组数的问题，见[验证对照](verification.md)。升级不会为满足新投影批量修复 Index 状态。分派隔离时保留最近一次状态，用事件和指标说明原因。模式、滚动粒度、业务阶段三个概念彼此独立。

**Index 灰度的实际对照。** 同样六个 Pod 全部 Ready、保留旧版的停点上，Index 按组更新显示 `Available / AllGroupsReady`，按 Role 更新显示 `UpdateInProgress / GroupsUpdating`。这两条旧路径都不能套用 Hash 精确份额达标后的 `PartitionReached`。

一个已成功投影状态的 Hash ModelServing（MS）在 **Progressing、UpdateInProgress、Available** 三者中恰有一个为 True。沿用 [v1alpha1 的四个 Condition 类型](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L405-L478)。第四个 `CoordinatedRoleRolloutBlocked` 独立说明协调阻塞，不参与三选一。不新增 `status.phase`。

| 主状态 | 进入条件 | 典型离开条件 |
| --- | --- | --- |
| `Progressing` | 初建未齐、扩缩中必要容量尚不足、同版修复、代表调整或清理尚未结束，且没有更高优先级的版本工作 | 目标全部满足进入 Available。此时收到要换版的模板则进入 UpdateInProgress |
| `UpdateInProgress` | 当前需要换版、双向调整版本份数、回收过渡版，或相应操作尚未完成。即使预算阻塞、正在优先处理扩容也保持此状态 | 版本配比和健康均满足且相关工作结束进入 Available。撤销发布而只剩同版恢复时进入 Progressing |
| `Available` | 已达到当前合法目标，全部必要成员完整可用，没有影响该目标的未决操作和清理。全量、分区停点和显式清空是三个终点。同版缩容且容量充足时还可维持可用，见下文 | 新一轮换版进入 UpdateInProgress。无版本工作时，普通扩缩、同版缺员或失去 Ready 进入 Progressing。独立目标版失去所需 Ready 份额时进入 UpdateInProgress。重新观察仍满足目标时自环 |

`Available` 要结合 reason 解读。灰度停点可能仍有两个版本，缩零后没有可路由副本。判断当前是否能提供容量，还要核对 `observedGeneration`、`availableReplicas` 和实际服务端点。`Progressing` 或 `UpdateInProgress` 也可能仍有很多可服务的副本。初次未写 status、缓存未完成同步、控制器停止、MS 正在删除均不会产生新的业务状态。

### 1.1 读图时先看目标，再看动作

```text
初次有效观察 ── 初建未齐 ───► Progressing ── 同版就绪 ───► Available
                                  ▲                      │   ▲
                                  └── 同版扩缩或修复 ─────┘   │
                                                             │
Available ── 版本配额变化 ────► UpdateInProgress ── 达到配比 ───┘
                                      │
Progressing ── 开始版本替换 ────────────►│
                                      └── 撤销发布、仍需修复 ──► Progressing
```

观察可以跳过中间状态。上图是常见路径，完整转移及自环按第 2.1 节判定。

### 同版缩容时保留可用条件

四个健康组已在同一稳定版本，`U=25%`、`S=0`。用户通过 `/scale` 缩到三组。下表按 Kind 的 MS watch 顺序列出关键变化。第一行中 spec 已经改变，旧状态尚未追上，单看 True 会漏掉这一步。

| 时刻 | 期望组数 | status 中的现存组数 | Available | reason |
| --- | ---: | ---: | --- | --- |
| 规模写入，控制器尚未发布新观察 | 3 | 4 | True | AllGroupsReady |
| 同版健康容量达到新目标，仍有退出要收尾 | 3 | 4 | True | ScalingDown |
| 原组已退出，数量和目标一致 | 3 | 3 | True | AllGroupsReady |

中间这一步适用 C4。必须有正的目标规模，健康组数至少为 N，稳定引用与目标相同，没有版本工作或优先报告的阻塞，并且能确认正在缩容。它允许控制器保留可用条件，同时继续清理。丢失必要的健康容量就不能再用这个理由。例如只有两组健康，目标三组，即便当前还有四个组，也要报告未满足目标。比较[状态选择分支](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L393-L420)时先找 `exact` 和 `blocker`，再找 `ScalingDown`。

## 2. 唯一投影规则

**状态机输入是同一轮核实的事实。** 不读取队列长度作为状态，不把“本轮准备执行的动作”当成结果。纯观察函数计算下列谓词，并按从上到下首个命中选择唯一符号。以下使用 Hash 的数量规划器判定目标满足情况。

| 顺序 | 输入 | 充分判据 | 该轮唯一输出 |
| --- | --- | --- | --- |
| 1 | skip | MS UID 变化、删除、失租、缓存不完整、读取失败或无法形成可信快照 | 原 UID 停写或等待重读。保留上一次已发布值，不推进 observedGeneration |
| 2 | update | 存在下述版本工作，且尚未达到可发布的终点 | UpdateInProgress |
| 3 | pending | 没有命中前两项，仍有未满足的必要目标、进行中工作、已知阻塞或待收尾资源，且不符合上文的同版健康缩容例外 | Progressing |
| 4 | ready | 可信且达到终点，或满足同版健康缩容的可用条件 | Available |

**怎样认定版本工作。** 对每个生效池，把已应用的非退出实例按模板等价性归并。版本差额的计算采用可观察到的实例，不用单独的 Q、G 代替已完成的实例。以下任意一条成立即为版本工作。

1. 有已核实的原地换版、正在执行的模板替换、过渡版本 X 或尚待清理的换版盈余，包括已标记或终止中的替换来源。目标版本的创建和切入尚未完整时也不提前结束。
2. 已有独立稳定版，当前目标与它不等价，生效池的应用份数偏离 D，或者本次切入的目标份数仍未完整 Ready。**仅有两个不同的历史引用不足以判定仍在发布。** 全部 Ready 的精确分区可以停止。灰度中失去整份导致份数变化，按配比工作处理。只有已保留的稳定版失去 Ready 而应用份数未变时属同版修复。
3. 目标改变已确认，但因为缺少某份历史、依赖未满足或最后的基线提交尚未完成，还不能结束这次发布。能确认“历史名存在但对象缺失”时允许报告阻塞，API 读取失败走 skip。首版无旧模板可换时归初建。缩到零直接按清空处理，仍有可证的换版操作时先完成其必要收尾。

**终点检查。** 全量要求各层数量、必要布局、Ready、状态引用和收尾一致。若本轮可用一次 MS 状态条件写完成全量晋升，晋升与 Available 一起生效，冲突则两者均不算成功。独立 Role 引用需要先行完成时用 `meta`。分区要求保留稳定版的池恰好达到 D，其他池也已完成，不能残留 X 或本轮需要继续处理的操作。零规模要求应该清空的对象与相关预约已清空，全局没有可服务目标，不晋升历史。单个 Role 为零不等于整个 MS 缩零。能确认阻塞但不可判明版本工作的场景归 pending 并报告原因。

**休眠 Role 不阻断在服晋升（[约束 C6](constraints.md#c6--无法证明过去发生了什么时如何决策)）。** 根按 Zero、Partition、Full 的顺序检查。取消 028 初稿的 `Full` 与 `canPromote` 分裂及 `DormantRevisionPending` 特例：

- 全部 Role 均为零规模时走清空终点（`ScaledToZero`），不晋升稳定引用。
- 仍保留不同稳定版份额时，达到配比报 `PartitionReached`，保留各自的稳定和目标引用。以后全量应用目标版本并满足就绪与完整性要求时才推进整版。
- 全部在服 Role 已全量应用 B 且 Ready、没有过渡版和相关未决操作时，报 `Available / AllGroupsReady` 并推进 `currentRevision`。休眠 Role 不阻止晋升。若 B 已晋升且没有后续发布，休眠 Role 从零唤醒就使用 B。若期间又发布 C，仍须按稳定历史、模板等价性和当前分区重新算份额。

### 2.1 对外状态的完整 DFA

初始 `Unreported` 表示从未发布过唯一主条件，属于控制器的初始观察，不写入 CR。接管时取已发布的唯一主条件，缺失或旧对象有多个主条件为 True 则从 Unreported 重新计算。列是已经互斥归约的输入，单元格给出 `δ(当前状态, 输入)`。主条件达到 Available 后，还要看 reason、版本和数量。ScalingDown 可能仍有额外实物，ScaledToZero 没有可用组。skip 只保留值，不表示新一代已经完成。

| Public | skip | update | pending | ready |
| --- | --- | --- | --- | --- |
| Unreported | Unreported | UpdateInProgress | Progressing | Available |
| Progressing | Progressing | UpdateInProgress | Progressing | Available |
| UpdateInProgress | UpdateInProgress | UpdateInProgress | Progressing | Available |
| Available | Available | UpdateInProgress | Progressing | Available |

四行在非 skip 列的后继相同，skip 让每行保持原值。上一轮即使在发布，只要最新模板已撤回且实际成员全部符合，就可以直接回到 Available。无需逐个经过“暂停、恢复、回滚完成”。同一输入只对应一个后继。状态更新失败时已发布值不变，重新入队后重读。状态机不靠“恢复旧状态”推断下一笔删除。

## 3. 条件如何写入

[基线的主条件更新](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/utils.go#L419-L529)只对部分组合互斥。新投影在一次 status 更新中确保三项齐全且恰有一个 True。保留其他控制器负责的条件。主条件取以下建议值，沿用常用 reason，新增值在本提案中定义。

表中列出常见 reason。先排除终点，再看是否有需要报告的专用阻塞原因。若存在 `blocker`，使用具体原因，例如 `InvalidRolloutStrategy`。没有专用阻塞且只剩待清理项时还可能出现 `CleanupPending`。详见 [publish 中的判定顺序](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L392-L416)。

| 输出 | 为 True 的 reason | 其余两个主条件 | 基线动作 |
| --- | --- | --- | --- |
| 同版缩容仍有足额健康容量 | Available / ScalingDown | False，不推断清理已完成 | 不变 |
| 初建、容量未齐的扩缩、一般修复 | Progressing / GroupProgressing | False，说明当前在处理的原因 | 不变 |
| 换版、回滚或配比调整进行中，无专用阻塞原因 | UpdateInProgress / GroupsUpdating | False，说明当前在处理的原因 | 不变。独立完成的 Role 可先晋升 |
| 全量终点（含存在休眠 Role 的在服全量达标） | Available / AllGroupsReady | False，UpdateInProgress 的 reason 为 RolloutComplete | 所有在服（`replicas > 0`）生效层满足时同步推进稳定引用；存在休眠 Role 时可在消息或事件中说明 |
| 分区停点，含 P=N 且目标独立 | Available / PartitionReached | False，UpdateInProgress 的 reason 为 PartitionReached | 保留独立稳定引用和目标 |
| 清空终点 | Available / ScaledToZero | False，UpdateInProgress 的 reason 为 ScaledToZero | 保留最后成功引用 |

- MS 根 worker 是唯一 status 写者。按 UID、resourceVersion 和 generation 核对，旧快照不得覆盖新一代。同步 `status.observedGeneration` 和本控制器更新的各条件的 `observedGeneration`。后者表示已处理，不能用来证明成功。只有 Status 真值变化才推进 `lastTransitionTime`。Reason、Message 和计数变化仍可写入。全字段语义不变则不写。
- [协调条件](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/role_rolling_update_coordinator.go#L266-L301)独立投影。协调未启用且原来没有此条件时不补写。因为依赖或偏差没有合法下一步时置 True 并给出首个稳定的阻塞 reason。可前进置 False/ProgressAvailable，达到分区或全量终点后置 False/RolloutComplete。沿用[协调准入对 reason 的判断](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/role_coordination_validator.go#L271-L329)，不能把因缺空间等待简单报告成协调完成。消息最多 512 个字符，给出首个受阻组、Role、版本及实际值和上限。
- 阻塞、故障、不可调度和回滚不新增主条件。单个 Pod 不可调度时按实际影响更新 `unschedulableReplicas`，不把不能服务的同一组计入 `availableReplicas`。有关计数和混版见[状态投影](identity.md)。
- [ModelBooster 当前读取 Available](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_booster_controller.go#L233-L252)。该适配路径继续使用 Index。接入 Hash 的新消费者要区分清空、配比达标与实际可路由容量。

### 3.1 从被拒的候选解释等待

只对**实际有需求**且被拒的动作保留原因。先按根类别和合法候选的决胜顺序，再按 g、Role、目的历史、动作和原因排序。当前可以推进的协调方向优先于旁路阻塞。消息只用稳定字段，不嵌入本轮时间、轮次或不断增长的等待秒数。独立协调条件与主条件分别归约。

| 观察 | 输出与解锁事件 |
| --- | --- |
| 读失败或无法信任快照 | skip，不发布新代状态。重读或缓存同步后重算 |
| 滚动预算 `U=0 && S=0`（[约束 C4](constraints.md#c4--调整规模以后哪种动作失去了预算)） | 纯扩缩 `Scale`、同版修复 `Repair` 与状态发布不受影响，收敛后保持 `Available=True`。仅在存在真实版本替换且 `Roll` 被阻时，保持 `UpdateInProgress` 并将 reason 置为 `InvalidRolloutStrategy`。若独立的保护下限导致结构非法，则另报 `InvalidHashSpec` |
| 原地操作到期但不可继续 | 保持 update，消息含原范围、承诺版、阻塞成员和可解锁条件。发去重事件 InPlaceRecoveryBlocked，等待实际进展 |
| 创建被明确拒绝（400、403、422） | 主条件按版本和数量照常归约。reason 或消息写明被拒的池、版本和 API 返回的原因。退避到期、目标或分区变化、本池有实例退出后再试。若先退后建的补建也被拒，不再自动退 A，消息要写明需要改目标、分区、副本数或 U/S（029 设计修订，见[第 3.2 节](rollout.md#32-创建被明确拒绝)） |
| 有真实启动或退出需求，但所有协调路径被阻 | 仅启用协调时将阻塞条件置 True。说明所需历史、剩余依赖、计算上限或 GangDependencyBlocked，等待依赖、配置或 PG 变化 |
| 正向有缺口，反向无缺口，或相反 | 空方向不产生阻塞。存在可执行协调动作时 False/ProgressAvailable。仅缺空间或健康时给出真实等待原因，不能误报协调完成 |
| 协调确已完成或清空 | 清除旧阻塞与旧消息。协调终点使用 False/RolloutComplete，不藉此晋升休眠或分区中的整体版本 |

例如 P=50%、F 只有一份、向上取整保留一份 A 时，F-B 没有启动需求。不能因 D-B 未 Ready 报 F 等启动。若 D 有其他真实需求，单独评估 D。未启用协调的 MS 通过主条件消息和事件解释等待。

## 4. 具体怎么走

下表只有 Ready 变化的两例假设成员完整、无其他可执行动作、未确认故障。此时唯一动作是 Wait。若后续确认触发恢复的故障且宽限到期，满足恢复条件后再选 Repair。仅凭 Ready 变为 False 不发起重建。

| 观察顺序 | 根的本轮动作举例 | 观察到的主状态 |
| --- | --- | --- |
| 初建三组，尚未建齐 → 全部就绪 | Scale → Full | Progressing → Available |
| A 稳定，发 B 且 N=5、P=2 → 2A+3B Ready | Roll → Partition | UpdateInProgress → Available，保留 A 和 B |
| 上例把 P 提到 3 → 3A+2B Ready | Roll → Partition | UpdateInProgress → Available，主动回滚一份 |
| P 降为 0，尚未完成又扩容 | 先 Scale，再 Roll | 两轮都可以是 UpdateInProgress。动作优先级不改变发布事实 |
| 发 C，已换一部分，协调受阻 → 放行 → 全 C | Wait → Roll → Full | UpdateInProgress 保持，协调条件 True → False。最后 Available |
| 分区停在 1A+2B，份数不变，只有 A 不再 Ready | Wait | Progressing，旧版修复后回到 Available |
| 相同分区，只有一份 B 不再 Ready | Wait | UpdateInProgress，独立目标版必要 Ready 数恢复后回到 Available。若 A 和 B 已等价则按同版修复归 Progressing |
| A 稳定时失去一个 worker，重启无证据 → 补齐 | Repair → Full | Progressing → Available，兄弟 UID 保留 |
| 改为零 → 终止成员消失，辅助物清完 | Scale → Resume → Zero | Progressing → Available，availableReplicas=0 |
| 已有可用状态，LIST 失败 → 恢复读取 | Wait → Observe | 沿用旧值且不推进 generation，下一次可信观察再投影 |
| MS 被删除或同名新建 | Stop，旧 UID 机停止 | 不写 Deleted 条件。新 UID 单独初始化 |

## 5. Hash 的四张状态表

Q0 只读当前对象并选择一个 reconcile，不维护分派阶段。下列四张表都属于 Hash。对外只有上面的三种主状态。下表按单台机器计数，不能把各台机器的状态数相加当作 MS 的 phase 数。

| 机器 | 状态 | 管理者与粒度 |
| --- | --- | --- |
| Public | 3 个主状态和 1 个未上报初始值 | 每个 MS 一份。只投影条件 |
| 根调谐 | Observe、Bind、Resume、Scale、Repair、Roll、Wait、Full、Partition、Zero、Stop，共 11 个 | 每个 MS 同时只有一个根 worker。Observe 选择一个动作类，工作后经 next 回到 Observe，Stop 吸收 |
| 单元 | Scan、Reserve、Build、Unready、Ready、Lost、Patch、Marked、Drain、Cleanup、SealGuard、Guard、Gone，共 13 个 | 每个 g 或 r 独立分类。没有子级写入授权。换主重新 Scan |
| 写请求 | New、Sent、Accepted、Doubt、Check、Applied、Rejected，共 7 个 | 每个进程内请求。Accepted 等待实物，Doubt 保守占用。Applied 和 Rejected 终止本次请求 |

入口分派表、三张内部完整矩阵及输入优先级见[内部状态机](state-machine.md)。同一轮可以出现“对外正在发布，根决定优先扩容，一个实例正在退出，某次 DELETE 已受理”这四个同时成立的事实。
