# 一 · 接管与外部契约

[总览](README.md) · [版本和预算](rollout.md) · [资源与恢复](lifecycle.md) · [DFA](state-machine.md) · [验证](verification.md)

## 1. 升级与发布是两件事

把升级日的状态固定为 `(MS UID, sourceTarget, stable, mode)`。`sourceTarget` 是旧控制器已接受的模板历史，`stable` 是上次确认完成的基线，两者在灰度中可以不同。新控制器先解码历史、核对 owner 和两层实物，再允许首次写入。**不得把刚读到的最新 spec 无条件存为旧目标**，否则升级过程中用户刚提交的首个新版本会被吞掉。

使用 [现有规范化模板比较](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/revision_comparison.go#L29-L81)。generation 变化、history 名漂移、默认值等价、仅改数量、预算、恢复策略或元数据均不算新模板。Role 模式按各 Role 的语义投影判定。`sourceTarget` 优先取可验证的 `status.updateRevision`，其次是唯一可证实的旧目标。`currentRevision` 不能由非目标版多数票、最大 index 或最近创建时间补出。

| 首次接管时的观察 | 如何处理 |
| --- | --- |
| 可证实的新建 MS，没有旧控制器记录、历史、子资源或进行中的旧请求 | 直接走 Count。没有两版时建 N 份当前模板。初始化前先核对完整清单，禁止把尚未同步当新建 |
| 稳定的旧 A，含稀疏编号 | 记为 Legacy(A)。只升级不重启、不改名、不重新分配 P，不改变已有 owner 和服务选择器 |
| 旧目标 A 可证实，停机期间已经提交 B | 第一轮直接准备切换，再执行 B。不能先按 A 补回所有旧位置 |
| 旧 A → B 仍在发布，目标 B 未变 | 继承原有序计划及其旧分区，不把已有 B 判为迁移垃圾。若旧计划正在全量 Recreate、P=0、所有授权及历史可核清，可在下一次本来就要发生的替换前切换，保留已有合格 B。各条件同时满足时固定走此分支。若 B 已达配额、只剩恢复 0 号再删首个 B 的旧操作，且不存在已承诺退出，则在该旧操作之前切到 Count，绝不触发修号。若旧计划已完全结束，只接管。旧分区停点和无法证明已发动作的窗口留在 Legacy，后续发布 C 再切 |
| 旧计划已经部分标记、Terminating、InPlace 或有旧 surge | 先续办可证明的原 UID 范围，完成或依原策略处理已开始的原地操作，等待未知回执核清。切换时按历史计入实际版本，旧 surge 标签只供解码。无退出承诺且仍需的 B 直接保留，不先恢复旧序号 |
| 旧规模为零 | 已有历史或绑定说明它是存量，保留可证实的引用。新模板可切模式但不启动实例。恢复正规模后按当时配额建 |
| 旧控制器信息不足、两个可能的 A、对象被改写 | 停止依赖这些事实的操作，事件给出冲突历史、UID 和修复条件。可证实的旧退出、独立安全补缺和显式清空照常。不能用“旧版本没有写”推导出“从未发生” |
| 真实 LWS owner，或管理员在升级前将依赖固定 index 的对象列入有序保留清单 | 保留有序身份和 DNS。清单按 namespace、name、UID 精确匹配，由部署配置提供，同一套事件入口处理。原生对象移出清单后从 Legacy 进入下次发布。Count 对象不允许在线改回 |

没有可信新建证明的空对象可保持 Legacy，直到首个可证实的新目标。接管检查和恢复策略只处理当前仍需的工作，不能仅因部署新二进制触发一次模板替换。原升级时已在执行且无任何可恢复记录的删除不可能事后精确还原。建议发布前先盘点此类对象，短暂排空旧写请求，保留 Pod 服务。

**存量标记的信任边界。** [当前 Chart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L66-L94)没有受管 Pod 的 CREATE/UPDATE 标记保护。启用新标记前先部署独立于驱逐开关的准入保护并盘点存量同名字段。不能仅凭字符串、owner 或 UID 匹配，把保护前的同名注解认作删除授权。有冲突时隔离受影响范围，核清来源后显式迁移或清除冲突再启用，不能追认用户预填的意图。启用 ControllerRevision informer 时还需补齐[现有 RBAC](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/rbac/cluster-role.yaml#L155-L164)缺少的 watch 权限。

### 1.1 切换的唯一生效点

1. **双读。** 所有 controller-manager、驱逐校验、PG/Service 插件和关联消费者都能读取两种身份后，运营方才打开新写入能力。先停旧写者、完成选主交接、同步缓存及已启用的驱逐预约。禁止仅靠 leader election 假设旧进程永不重新当选。切换前旧身份读写照常，升级不要求用户重建 MS。
2. **准备。** Legacy 碰到上表定义的切换输入后，在内存中固定已核实的旧目标和存量身份。Preparing 只做检查。此时中断就从现有 MS、历史和存量资源重新判定，无需恢复准备进度。准备期间停止发新的有序替换。核对旧操作、目标 ControllerRevision、所有关联对象和代表标签。无需给每个在服 Pod 重写实例 ID。
3. **提交。** 核对 MS UID、generation 和 resourceVersion，以一次带版本条件的 MS 元数据更新写入受管的 `mode=Count`、切换 generation 及交接所需的历史引用。读回相同 MS 上的 Count 标志后才可使用新身份。冲突重读，回执丢失先查 MS。交接完毕后清除临时引用，保留模式与必要版本基线。若目标又变，重验后用最新目标。若在提交前恢复原目标且不存在中途切换依据，撤销准备。提交以后即使回到 A 也沿用 Count。
4. **合并旧新。** 先切换 `/scale` 选择器，再给新副本发 ID。已切模式但选择器尚未切好的重启点只允许完成交接。逻辑 SG 不拆成“旧池”和“新池”分别算预算。旧组内新 Role 必须复用该组原 `group-name`，同一实例补 worker 也沿用原名规则。
5. **收口。** 不保留按序号恢复、临时位转正、填洞等后台任务。所有旧名的实物消失后可以清掉兼容诊断，Count 标志与当前稳定历史引用保留到 MS 删除。对象同名重建以新 UID 重新开始。

切换时旧混版不等于新目标配比。仅升级和停在旧分区都不触发纠偏。**从切换提交开始按当前 P 纠偏**，包括首次新发布伴随的改量。切换发生在 MS 层，未改 Role 只有在新配额、故障或显式改量确实要求动作时才会动。存在旧分区比例不符的其他 Role 时，在切换前输出按 Role 的增减预览，不能声称所有未改模板都绝对不动。

### 1.2 一次滚动的验收

| 原有实例与变更 | 成功标准 |
| --- | --- |
| A0、A3，N=P=2，发布 B | 切到 Count，仍保留这两个 A，无删建。P 降到 1 时从两者中按成本选一个退出。首个 B 使用新 ID |
| 3 个 A，P=0，整组 Recreate | 只起 3 个 B，旧 PG 随旧组清理。无旧名，不跑专门的迁移发布 |
| 旧 SG `m-0` 内 prefill 不改，只换 decode | 原组号只作为字符串。PG、prefill、其服务和 UID 不变。新 decode 使用旧 `m-0` 加新实例 ID。后续扩 SG 使用新组 ID |
| 仅改普通容器镜像，InPlace 成功 | UID、Pod 名和寻址不变。下一次真正需要整体新建才换实例 ID |
| 旧 P 停点、故障、回退或再次切换 leader | 不由“还有数字名”推断有序。读持久模式和应用历史，补确切缺口，无第二次迁移动作 |

## 2. 外部接口

保留 [ModelServing v1alpha1 字段](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L204-L490)、子资源和业务默认值。无需在用户 YAML 里增加管理模式。控制器写的受保护元数据、命名和下列行为会变更。更新字段描述和生成物属于获批后的实施工作。

| 项目 | 沿用 | Count 模式的行为 |
| --- | --- | --- |
| `spec.replicas`、`roles[].replicas` | 各默认 1，可为 0 | 只决定份数。`workerReplicas` 仍决定单实例 rank 集合，属于模板布局 |
| `rolloutStrategy.type` | 默认 ServingGroupRollingUpdate。RoleRollingUpdate 使用每个 Role 的设置 | 只有一个层次做模板替换。角色池之间不借 P、S 或 U |
| 两层 `partition` | 默认 0，整数或百分数，向上取整 | 只给稳定版和当前目标版分配份数。灰度期增大 P 后主动补足稳定版，缩容先按版本盈余筛选。过渡版不占 P |
| `maxUnavailable / maxSurge` | 默认 1 / 0，百分比分别向下 / 向上取整 | 未就绪的受保护成员也占用预算。终止计入物理上限，不给任何实例永久附加 surge 身份 |
| `updateMethod / progressDeadlineSeconds` | 默认 Recreate。InPlace 限普通容器镜像差异，默认 1800 秒，最小 60 | 以一个更新单元扣减，部分 patch 不算完成。不支持时按原有回退事件处理 |
| `recoveryPolicy / restartGracePeriodSeconds` | 默认 RoleRecreate / 0，−1 容忍失败。None 只补真实丢失 | 原地补成员沿用身份。整实例重建使用新 ID。重启只续删有可信标记的原 UID，离线无证据只补缺 |
| `roleCoordination` | 参与者、DAG 和策略不可变，共同名义分区校验保留 | 启动从第一份新容量算，反向改用切入版，见[协调规则](rollout.md) |
| `schedulerName / gangPolicy / plugins / evictionStrategy` | 默认 volcano，保留显式门槛、不可变约束和驱逐保护层次 | PG 和任务名按身份，滚动扣除可见的驱逐损失。零 Pod 的 PG 先核对保留依据和引用 |
| `revisionHistoryLimit` | 默认 10，允许 0 | 引用中的历史永不按非活跃上限裁剪 |
| `status.*`、`/scale` | 字段和类型保留 | 版本完整性、灰度停点、空态、代表选择按下文定义 |

沿用[业务准入](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L119-L265)。正 N 的生效层 P 和 U 不能超过 N，U 和 S 不得同时解析为零，S 可超过 100%，N+S 不越 int32。非生效层和 N=0 的普通预算只验格式，gang 和协调仍另验。角色名集合、插件等现有不可变规则保留。禁止 RoleRollingUpdate 配 ServingGroupRecreate。旧数据绕过校验时报告具体字段，拒绝危险动作，不能裁剪后继续。**新增的是控制器内部标记的写保护**，会影响直接修改这些保留键的客户端，见[可信边界](lifecycle.md)。

## 3. 下游兼容

- **HPA / KEDA。** [正常和空清单路径](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2748-L2767)都要移除[首个 Role 的 0 号假设](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2980-L2995)。新 selector 用 MS 名、entry、`modelserving.volcano.sh/scale-owner=<MS UID>`。按 SG 优先保留现任非退出代表，否则首选原 0 号匹配者，再按 spec 第一个非空 Role、Ready 优先、实例 ID 和 Pod UID 选一个非退出 entry。首次切换先补齐原组标签并复核每组至多一个，再发布新 selector。此后换代表先去旧标签、确认旧 UID 不再匹配、再加新标签。崩溃重算，发现重复先去多余。无 entry 则无代表。允许短时少样本，不能保证外部缓存无延迟。
- **内置 autoscaler。** [PodSource 过滤](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/autoscaler/util/client.go#L92-L118)继续按 MS、entry 和用户选择器采样，不套用每组单代表。显式写死旧 role-id 的筛选需迁移。
- **LWS。** [适配插件](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/lws_labels_plugin.go#L57-L130)由组号构造 hostname、group-index 和 leader 地址。识别真实 controller owner 的 GVK 与 UID，保留现有组号和 rank。来源有冲突时隔离，不能仅凭插件名或字符串前缀切换。普通原生 MS 没有这项外部合同。
- **PD 路由与插件。** [ModelBooster](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/convert/model_server.go#L273-L285) 和 [Router](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/kthena-router/datastore/model_server.go#L95-L124)仍以组名相等分组。双 headless Service、entry 地址、rank 环境、drain、ModelExpress、历史和清理插件统一消费结构化身份。新旧组不拼接调用路径。
- **外部用户。** 发布前列出依赖 `-0-`、连续组号、固定 DNS、固定 role-id、ordinal 分区或临时 surge 标记的客户端。改用 MS UID、组名、Role 名、实例 ID、rank 和服务发现。无法通过扫描集群自动发现所有外部脚本。

## 4. 状态投影与回退

同一快照投影状态。`replicas` 计已具实体且尚未完全退出的 SG，包括有残留成员的退出组，不计纯预约、仅残留 PG 和 Service 的清理项。保留组零 Pod 的短窗可小于 N。`availableReplicas` 计能提供完整服务的组。`unschedulableReplicas` 和 `unschedulableSince` 按阻碍必要成员的调度失败去重、取最早时刻，和可用集合互斥。额外的失败副本不能抹掉已有完整服务。

`currentReplicas`、`updatedReplicas` 分别计全部必需实例已完整应用整 MS 的 current、update 模板的非退出组，不要求 Ready。缺员、混版和未确认 InPlace 不计整版，等价时两者都可计。例如一个组有 1A+2B decode，prefill 未改且全部 Ready，P=1。`replicas=availableReplicas=1`，`currentReplicas=updatedReplicas=0`。只有全量完成才推进 `currentRevision`。灰度停点保留稳定版、目标版两指针。A 尚为稳定版、B 发布未完成时发 C，指针为 A、C。仅匹配 B 的完整组计入实际组数，能服务就计入可用组数，两个版本计数均不包含它。是否属于过渡版按生效的池判断。若 decode 已独立晋升 B，B 就是它在下一次发布的稳定版，仍可占用该 Role 的 P。各池的过渡版未清完不能报 `PartitionReached`。`observedGeneration` 只确认本轮实际处理的 generation，冲突时重读重算。

按以下优先级只置一个主条件为 True，其他已存在的主条件显式置 False。

1. 有尚未收敛的模板替换或版本配比调整时为 `UpdateInProgress`，含因依赖、历史、预算卡住的发布。
2. 只有初建、改量、恢复、收尾或其他阻塞时为 `Progressing`。
3. 精确配比、必要容量 Ready、无相关在途时为 `Available`。分区停点把 `UpdateInProgress=False` 的 reason 写作 `PartitionReached`。显式零规模且物理清空按收敛态报告 `Available=True, reason=ScaledToZero`，可用副本数为 0，保留版本基线。该条件表示目标收敛，[ModelBooster 的 Active 映射](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_booster_controller.go#L233-L252)需专测，不能当作有可路由实例的证明。

协调条件单列。阻塞时 `True` 加稳定原因，仍在推进时 `False/ProgressAvailable`，达到配比停点或全量完成时 `False/RolloutComplete`，与[准入对 Reason 的读取](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/role_coordination_validator.go#L271-L329)一致。条件消息给出作用域、目标、实数和首个阻塞原因，限制长度，不枚举全量 ID。不变不写。

**回退分三类。** 切换前可撤销内存中的准备，保留旧 selector，等已知未决请求完成再交回旧版本。切换后，灰度中可以调高 P 主动回滚。通过[协调准入](rollout.md)后，P=N 全部回到稳定版并保留待发目标。若要撤销发布或恢复已被晋升替代的旧版，显式提交所需模板，按该次发布的 P 执行，全量恢复取 P=0。保留的实例沿用 ID。控制器降级先回到支持双读和 Count 的兼容版本。必须回到纯序号版本时，先停新发布、清完已提交动作、解除无法用旧分区表达的多版本配比，按正常预算和依赖迁回有序布局。先移除占名冲突，再核对旧版 dry-run 无额外删建、原 selector 一组一份、PG 和 Service 可识别、无新格式在途，最后交回旧写者。无法满足时停留兼容版本。裸降级不受支持，反向迁移可能需要再次冷启动。
