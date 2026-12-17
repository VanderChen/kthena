# 一 · 模式选择、升级与分批迁移

[总览](README.md) · [版本和预算](rollout.md) · [资源与恢复](lifecycle.md) · [DFA](state-machine.md) · [验证](verification.md)

## 1. 在创建时确定身份

**升级无需迁移。** 旧对象从未声明身份模式，读取时等价于 Index。新对象也以 Index 为兼容默认值。只有新建时显式写入 Hash 才启用无序调谐。`spec.replicaIdentity` 是唯一选择字段，覆盖 SG 和 Role 两层，不在 RolloutStrategy、Role、注解或命名空间配置中叠加开关。两种身份都可以使用现有两种滚动粒度。Hash 代表独立的随机身份，模板摘要只用于版本比较。

### 1.1 准入与读取

建议 v1alpha1 增加可选字符串枚举，CRD 默认 `Index`，控制器对缺字段同样按 Index 读取。显式空串、未知值、大小写错误一律拒绝。非 nullable 字段的 null 经 API Server 裁剪后按缺省处理。不要为存量对象批量回写字段。基线 [MS 的 spec 带 omitempty](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L491-L497)，故在**资源根**校验 spec 存在，并在同一层比较更新前后的规范值。参照 Kubernetes [状态转换校验规则](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#transition-rules)和[缺省与 null](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#defaulting-and-nullable)。两条 CEL 示意如下，第一条适用于创建和更新，第二条仅适用于更新。

```text
has(self.spec)

has(self.spec) &&
  ((has(self.spec.replicaIdentity) ? self.spec.replicaIdentity : 'Index') ==
   ((has(oldSelf.spec) && has(oldSelf.spec.replicaIdentity)) ? oldSelf.spec.replicaIdentity : 'Index'))
```

生效值取 API Server 合并、默认化并校验后的对象。只在字段上比较 `self == oldSelf` 会遗漏字段添加或删除，只在 spec 上比较会遗漏整段移除。删除或置空整个 spec 均拒绝。上线前盘点缺 spec 的异常存量，隔离并先按 Index 修复。启动前确认 CRD 每个可写版本和转换链都保留这个字段，校验覆盖 UPDATE、PUT、PATCH、apply 和父控制器同步。`/scale` 只改副本数，`/status` 不能改 spec。若同时提交非法模式和合法镜像变更，整次拒绝，在 `spec.replicaIdentity` 返回原因和新建对象的指引。

| 旧值 | 最终缺省 | Index | Hash | 空串或未知 |
| --- | --- | --- | --- | --- |
| CREATE | Index | Index | Hash | 拒绝 |
| 存储缺字段 | Index | Index | 拒绝 | 拒绝 |
| Index | Index | Index | 拒绝 | 拒绝 |
| Hash | 拒绝 | 拒绝 | Hash | 拒绝 |

表中 Hash 创建还需通过下节发布前提及适配器检查。PATCH 没有提及字段且合并后仍为 Hash 时走 Hash 列。旧客户端整对象 PUT 丢失 Hash、移除字段或置 null 则拒绝。若存储中出现无法解释的值，拒绝调谐并告警。缺字段只兼容完整 spec 中缺少 replicaIdentity，缺失整个 spec 不作同等推断。不能用 Pod 名、组号、`generation`、是否已清空、历史数量或默认行为猜一个模式。删除后同名重建按**新 UID**重新判定，旧 UID 的删除回执和预期全部隔离。

沿用[模板语义比较](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/revision_comparison.go#L29-L81)。模式字段不参与模板版本和 Pod 模板，缺省与显式 Index 等价。等价改写即使引起 generation 变化，也不创建新历史、不替换 Pod、不重标代表。模式只来自 spec，无迁移标记、首次发版检测、过渡身份或交接用历史。控制器重启后从 API 重新读取，正常路径依赖存储和不可变校验可信。绕过 API 直接篡改存储且已无任何实物时，无法靠内存证明此前模式。

### 1.2 控制面升级与兼容验收

1. **保留流量并建立基线。** 记录在用镜像、CRD、选主、父控制器、插件、驱逐和现存标记版本。按 UID 盘点发布中的 A/B、部分原地更新、宽限、临时位、零副本、稀疏布局和已有 HPA。对照应是同一套旧版本继续调谐的行为。控制器升级不要求暂停服务、触发模型发布或清空 Pod。
2. **先封住新建 Hash 的入口。** 先部署能在 CREATE 拒绝 Hash 的发布期准入策略，再升级 CRD、不可变校验、子对象标记保护和 RBAC。确认 discovery 及 schema 已就绪。放行前仅在隔离的验证环境或受控 dry-run 下检查字段往返。旧 CRD 可能裁剪未知字段，发布工具须核对返回对象，禁止把落成 Index 的对象当作 Hash 发流。
3. **切换写者。** 停止旧写者，交接选主，确认所有可能当选的 manager、webhook、插件和读写客户端已升级。切主后等待缓存和启用的预约同步，核实旧请求。旧主可能再当选时不能放开 Hash。旧代码不理解新模式，同一集群并存的新旧负载由**同一代双模式控制器**管理。
4. **先验证 Index。** 升级无独立业务写动机。影子比较只读，差异逐一解释并记录操作序列和 UID。稳定的千卡负载不得因升级新增 Pod、PG、Service 删建或全量标签补丁。原本应执行的发布、恢复和清理继续走原算法。验证后分范围允许创建 Hash，撤回放行只限制后续创建，已存在的 Hash 继续调谐。
**第 2 步的写入保护。** [现有 Chart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L66-L94)未保护受管 Pod 的内部标记。启用 Hash 前独立于驱逐开关建立保护，补齐 [ControllerRevision watch 权限](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/rbac/cluster-role.yaml#L155-L164)。只信受保护期间合法写入的意图。Index 旧注解不授予 Hash 删除权限，域间冲突先隔离再核清。

| 升级时或升级后的操作 | 同一旧 MS 的预期行为 |
| --- | --- |
| 稳定 A，升级时已提交 B，或日后发 B、C | 继续 Index。只按原模板差异和滚动预算动作，不接管成无序池 |
| 旧 P 停点、上调 P、稀疏号 0 和 3 | 继续按绝对序号保护。增大 P 不强制将该范围已有 B 改回 A。显式缩量仍可留下空洞 |
| 旧全量已开始，临时位已 Ready，只剩恢复正式位 | 原临时位仍按原计划归位回收，不因启用 Hash 功能改判为正式副本 |
| 只改 decode、InPlace 中途、故障、宽限、换主 | 按 Index 自己的应用历史、进度和原 UID 处理。新删除标记和 Hash 代表规则不参与 |
| `replicas=0` 后换模板、改滚动粒度、再拉起 | 保持 Index，零副本不解锁字段。旧 HPA 选择器不变 |
| 新旧对象同名先后存在，或发现模式与资源矛盾 | 核实 UID、对象归属和写前提。旧事件不能清理新代，冲突停止对应写入并报警 |

### 1.3 可选迁移，按容量和流量分批

**保留原 MS 就能继续服务。** 需要试用 Hash 时，在另一个名字下创建新的原生 MS，使用独立路由选择器、Service、PG、预算、版本历史、驱逐预约和扩缩目标。先核实路由可按对象隔离，PD 调用链在各自完整组内闭合，且无上层控制器会把副本数改回去。暂停相互竞争的自动调量或指定单一发布方。禁止复制 owner、已有 UID、资源状态、内部标记和父控制器选择标签，尤其是 MS 及 Pod 模板上的 `workload.serving.volcano.sh/model-uid`。两个 MS 的 P、U、S 互不抵扣。切流、观测及调整两个对象的先后次序由外部发布系统或值班人员控制。

**验证整个放量和回退序列。** 对每一步的两份完整规格做服务端 dry-run 或等价业务校验，实际执行前再查当前约束。除了卡数和 gang，还要看 P、U、S、协调和驱逐门槛。例如 minAvailable=128 的旧对象不能直接缩至 127，U=25%、S=0 到 N=3 时两者均为零，固定 P 也可能大于缩量后的 N。见[预算与准入](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L240-L263)和[驱逐门槛](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L577-L611)。[现有 webhook 注册](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L66-L74)不含 `modelservings/scale`，不能以 /scale 返回成功替代检查。若下一步或回退不可行，暂停并保留原容量，不自动修改保护规则。

假设有 128 个同构 SG，每组 8 卡，全部在服，目标容量 1,024 卡。集群有额外 8 卡且满足 gang 和拓扑约束。新侧从同一模型模板建立自己的历史，双方使用 P=0、U=1、S=0，无额外固定最小规模约束，迁移窗口内无其他滚动或故障。令 k 为已迁入且承接流量的组数，每轮开始时 k=0…127。每一批最多调整一个完整组。

| 检查点 | Index 组 | Hash 组 | 实际占卡上界与下一步 |
| --- | --- | --- | --- |
| 起点 | 128 | 0 | 1,024 卡。没有整组余量或路由能力时停在这里 |
| 扩新 | 128−k | k+1 | 1,032 卡。等待新组完整 Ready、模型预热、探测成功，超时保持旧规模 |
| 验流 | 128−k | k+1 | 最多 1,032 卡。先导少量流量，按实测容量逐步增加，检查错误率、尾延迟、队列和有效吞吐 |
| 退旧 | 127−k | k+1 | 确认少一个旧组仍有足够服务能力，旧侧按原策略排空并缩一组。终止未完成仍按 1,032 卡计。核实已释放、服务健康后才令 k 增一 |
| 终点 | 0 | 128 | 1,024 卡。旧对象先留在零规模观察，确认无依赖和待办后再决定是否删除 |

1,032 是上述演算的条件峰值。两个调谐器没有联合预算，生产必须单独核算并发发布、终止拖尾、重试和 GPU 余量。单个千卡大组不能用 8 卡试迁。最小单位是满足同等服务语义、调度约束和依赖闭包的完整 SG。若缩量无法选定旧组，须保证**任一可能被选中的组**都支持排空，不能假设指定一组必被删除。

**暂停和回退。** 新组 Pending、未完成预热、监控越界或旧组迟迟不退出时冻结下一批。旧侧尚未缩容就把试验流量退回旧侧，再清理试验容量。已缩旧侧时，按反向小批次先补旧组，确认 Ready 和承载能力，再回切、排空并缩新组。旧容量已释放后需要重新申请和加载，余量不足就暂停，不能承诺一键回退。无额外容量且不能接受降容时继续使用 Index。

## 2. 外部接口

保留 [ModelServing v1alpha1 字段](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L204-L490)、子资源和业务默认值。仅新建 Hash 需要声明新字段。控制器写的受保护元数据、命名和下列行为会变更。更新字段描述和生成物属于获批后的实施工作。

| 项目 | 沿用 | Hash 模式的行为 |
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

沿用[业务准入](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L119-L265)。正 N 的生效层 P 和 U 不能超过 N，U 和 S 不得同时解析为零，S 可超过 100%，N+S 不越 int32。非生效层和 N=0 的普通预算只验格式，gang 和协调仍另验。角色名集合、插件等现有不可变规则保留。禁止 RoleRollingUpdate 配 ServingGroupRecreate。旧数据绕过校验时报告具体字段，拒绝危险动作，不能裁剪后继续。**Hash 增加控制器内部标记的写保护**，会影响直接修改这些保留键的客户端，见[可信边界](lifecycle.md)。

## 3. 下游兼容

- **HPA / KEDA。** Index 保持首个 Role 的 0 号 entry 选择器。首 Role 为零或留洞导致的缺样本按基线记录。Hash 的 [正常和空清单路径](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2748-L2767)都要移除[首个 Role 的 0 号假设](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2980-L2995)。新 selector 用 MS 名、entry、`modelserving.volcano.sh/scale-owner=<MS UID>`。按 SG 优先保留现任非退出代表，否则按 spec 第一个非空 Role、Ready 优先、实例 ID 和 Pod UID 选一个非退出 entry。Hash 从初建起使用该 selector。换代表先去旧标签、确认旧 UID 不再匹配、再加新标签。崩溃重算，发现重复先去多余。无 entry 则无代表。允许短时少样本，不能保证外部缓存无延迟。
- **内置 autoscaler。** [PodSource 过滤](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/autoscaler/util/client.go#L92-L118)继续按 MS、entry 和用户选择器采样，不套用每组单代表。显式写死旧 role-id 的筛选需迁移。
- **LWS。** [适配插件](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/lws_labels_plugin.go#L57-L130)由组号构造 hostname、group-index 和 leader 地址。识别真实 controller owner 的 GVK 与 UID，保留现有组号和 rank。[LWS 转换器](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/lws_controller.go#L335-L410)只生成 Index。Hash 与该 owner 或 lws-standard-labels 插件组合时拒绝。来源有冲突时隔离，不能仅凭插件名或字符串前缀切换。普通原生 MS 没有这项外部合同。
- **父控制器。** [ModelBooster](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L58-L78) 等整体覆盖 spec 的调用方须保持子对象的有效模式。首版不透传 Hash 创建选项，沿用 Index。[LWS 逐字段比较前](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/lws_controller.go#L253-L284)和[旧子对象规范化](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/legacy_child.go#L34-L143)都要对齐缺省与显式 Index，避免重复 PUT 或误报 MigrationRequired。缺 headless 的旧子对象仍只允许按旧规则做等价同步及安全缩量，扩容和模板变更仍须走既有迁移流程。
- **父级清理。** [按标签列举](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L138-L146)只能产生候选。父控制器更新或[删除旧子对象](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L84-L94)前须重查父子 UID、真实 controller owner 和有效模式，更新带 RV，删除带 UID 前提。异主、旧名单和误复制标签均不给操作权。冲突时报告，禁止删除重建以绕过不可变约束。
- **PD 路由与插件。** [ModelBooster](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/convert/model_server.go#L273-L285) 和 [Router](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/kthena-router/datastore/model_server.go#L95-L124)仍以组名相等分组。双 headless Service、entry 地址、rank 环境、drain、ModelExpress、历史和清理插件统一消费结构化身份。新旧组不拼接调用路径。
- **外部用户。** 发布前列出依赖 `-0-`、连续组号、固定 DNS、固定 role-id、ordinal 分区或临时 surge 标记的客户端。改用 MS UID、组名、Role 名、实例 ID、rank 和服务发现。无法通过扫描集群自动发现所有外部脚本。

## 4. Hash 状态投影与回退

同一快照投影状态。`replicas` 计已具实体且尚未完全退出的 SG，包括有残留成员的退出组，不计纯预约、仅残留 PG 和 Service 的清理项。保留组零 Pod 的短窗可小于 N。`availableReplicas` 计能提供完整服务的组。`unschedulableReplicas` 和 `unschedulableSince` 按阻碍必要成员的调度失败去重、取最早时刻，和可用集合互斥。额外的失败副本不能抹掉已有完整服务。

`currentReplicas`、`updatedReplicas` 分别计全部必需实例已完整应用整 MS 的 current、update 模板的非退出组，不要求 Ready。缺员、混版和未确认 InPlace 不计整版，等价时两者都可计。例如一个组有 1A+2B decode，prefill 未改且全部 Ready，P=1。`replicas=availableReplicas=1`，`currentReplicas=updatedReplicas=0`。只有全量完成才推进 `currentRevision`。灰度停点保留稳定版、目标版两指针。A 尚为稳定版、B 发布未完成时发 C，指针为 A、C。仅匹配 B 的完整组计入实际组数，能服务就计入可用组数，两个版本计数均不包含它。是否属于过渡版按生效的池判断。若 decode 已独立晋升 B，B 就是它在下一次发布的稳定版，仍可占用该 Role 的 P。各池的过渡版未清完不能报 `PartitionReached`。`observedGeneration` 只确认本轮实际处理的 generation，冲突时重读重算。

按以下优先级只置一个主条件为 True，其他已存在的主条件显式置 False。

1. 有尚未收敛的模板替换或版本配比调整时为 `UpdateInProgress`，含因依赖、历史、预算卡住的发布。
2. 只有初建、改量、恢复、收尾或其他阻塞时为 `Progressing`。
3. 精确配比、必要容量 Ready、无相关在途时为 `Available`。分区停点把 `UpdateInProgress=False` 的 reason 写作 `PartitionReached`。显式零规模且物理清空按收敛态报告 `Available=True, reason=ScaledToZero`，可用副本数为 0，保留版本基线。该条件表示目标收敛，[ModelBooster 的 Active 映射](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_booster_controller.go#L233-L252)需专测，不能当作有可路由实例的证明。

协调条件单列。阻塞时 `True` 加稳定原因，仍在推进时 `False/ProgressAvailable`，达到配比停点或全量完成时 `False/RolloutComplete`，与[准入对 Reason 的读取](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/role_coordination_validator.go#L271-L329)一致。条件消息给出作用域、目标、实数和首个阻塞原因，限制长度，不枚举全量 ID。不变不写。

**版本回退**只作用于同一 Hash MS。灰度中增大 P 主动回滚。通过[协调准入](rollout.md)后，P=N 全部回到稳定版并保留待发目标。要撤销发布或恢复已晋升前的版本，显式提交所需模板，全量恢复取 P=0。跨对象的流量回退按第 1.3 节执行。

**控制器降级**优先回到理解两种模式和现有标记的兼容版本。回到纯 Index 二进制前先禁止创建 Hash，盘点所有命名空间，包括缩零、终止中和上层自动生成的对象。逐个完成业务回迁并清退 Hash 对象和关联资源、预约及未决写。确认无 Hash 对象、无新格式残留、旧端可识别剩余状态且不会额外删建，才可交接旧写者。最后评估 CRD 和 webhook 降级。若任一条件不满足就保留兼容版本，禁止先移除字段、保护或直接让旧控制器接管 Hash。
