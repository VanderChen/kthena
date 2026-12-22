# 一 · 创建时选择模式与升级兼容

[总览](README.md) · [简化约束](constraints.md) · [版本和预算](rollout.md) · [资源与恢复](lifecycle.md) · [DFA](state-machine.md) · [验证](verification.md)

## 先把三个配置问题分开

同一个 Pod 因更新发生变化，可能有三种原因。判断影响范围时，先看用户在变更哪一个字段。三个字段的完整定义见[副本身份](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/model_serving_types.go#L53-L64)和[滚动策略](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/model_serving_types.go#L231-L281)。

| 问题 | 用户配置 | 一个常见误解 |
| --- | --- | --- |
| 替换后是否还要求回到原序号 | `spec.replicaIdentity` | `Hash` 不会把同模板的两个副本变成同一个身份 |
| 更新一份意味着换整组还是一个 Role 实例 | `spec.rolloutStrategy.type` | 打开 Hash 仍需选择粒度。整组模式默认生效 |
| 已经选中的一份能否保留原 Pod UID | `spec.rolloutStrategy.updateMethod` | 选择 `InPlace` 仍可能回退为重建。更新方式不能用来切换粒度 |

例如一组里有两份 prefill 和三份 decode，只改 decode 的镜像。整组滚动时，若使用重建，每次退出一个旧组会连同其中的 prefill 一起退出。按 Role 滚动时，同组的 prefill 没有模板变化，可以留在原处。若目标应用还要求固定的 `decode-0` 地址，应在选择身份时评估 Index，不能指望某次原地更新保留 UID 就能保证下一次故障恢复也保留地址。

## 1. 在创建时确定身份

**仅对创建请求开放 Hash 选择。** 新建 ModelServing（MS）时显式声明 `spec.replicaIdentity: Hash` 才采用无序身份。存量无字段的对象及新建省略字段的对象均为 Index。MS 的身份作用于 SG 和 Role 两层，与滚动粒度无关。Hash 表示随机副本身份，模板摘要只用于版本比较。

| 输入 | 由谁决定 | 唯一结果 |
| --- | --- | --- |
| API Server 接受 CREATE | 准入校验并保存有效模式 | 显式 Hash 生效，其余合法输入为 Index |
| 更新已有 MS，含 apply、模板发布和子资源写入 | 资源根比较新旧有效模式 | 相同则沿用，改变则整次拒绝 |
| 首次收到 Add、重试、重新 LIST、换主或首次从 0 扩容 | Q0 读取当前 MS | 每次只调相应的 reconcile。无需识别创建事件或判断对象年龄 |

例如新建 `replicas=0` 的 Hash 对象，控制器在任何子资源出现前重启。首次 LIST 就应按 Hash 处理。之后扩至 3 时按当前模板建三份，后续更新继续走 Hash。旧 Index 对象即使已缩零，也不能通过写入 Hash 改变模式。

### 1.1 准入与读取

建议 v1alpha1 增加可选字符串枚举，CRD 默认 `Index`，控制器对缺字段同样按 Index 读取。显式空串、未知值、大小写错误一律拒绝。非 nullable 字段的 null 经 API Server 裁剪后按缺省处理。不要为存量对象批量回写字段。基线 [MS 的 spec 带 omitempty](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L491-L497)，故在**资源根**校验 spec 存在，并在同一层比较更新前后的规范值。参照 Kubernetes [状态转换校验规则](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#transition-rules)和[缺省与 null](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#defaulting-and-nullable)。两条 CEL 示意如下，第一条适用于创建和更新，第二条仅适用于更新。

```text
has(self.spec)

has(self.spec) &&
  ((has(self.spec.replicaIdentity) ? self.spec.replicaIdentity : 'Index') ==
   ((has(oldSelf.spec) && has(oldSelf.spec.replicaIdentity)) ? oldSelf.spec.replicaIdentity : 'Index'))
```

生效值取 API Server 合并、默认化并校验后的对象。只在字段上比较 `self == oldSelf` 会遗漏字段添加或删除，只在 spec 上比较会遗漏整段移除。删除或置空整个 spec 均拒绝。上线前盘点缺 spec 的异常存量，隔离并先按 Index 修复。启动前确认 CRD 每个可写版本和转换链都保留这个字段，校验覆盖 UPDATE、PUT、PATCH、apply 和父控制器同步。`/scale` 只改副本数，`/status` 不能改 spec。若同时提交非法模式和合法镜像变更，整次拒绝，在 `spec.replicaIdentity` 报告不可变错误。

| 旧值 | 最终缺省 | Index | Hash | 空串或未知 |
| --- | --- | --- | --- | --- |
| CREATE | Index | Index | Hash | 拒绝 |
| 存储缺字段 | Index | Index | 拒绝 | 拒绝 |
| Index | Index | Index | 拒绝 | 拒绝 |
| Hash | 拒绝 | 拒绝 | Hash | 拒绝 |

表中 CREATE 指 API Server 实际执行的创建操作。apply 命中已有对象按更新校验。Hash 创建还需通过适配器检查。PATCH 没有提及字段且合并后仍为 Hash 时走 Hash 列。旧客户端整对象 PUT 丢失 Hash、移除字段或置 null 则拒绝。若存储中出现无法解释的值，拒绝调谐并告警。缺字段只兼容完整 spec 中缺少 replicaIdentity，缺失整个 spec 不作同等推断。不能用 Pod 名、组号、`generation`、是否已清空、历史数量或默认行为猜一个模式。删除后同名重建按**新 UID**重新判定，旧 UID 的删除回执和预期全部隔离。

沿用[模板语义比较](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/utils/revision_comparison.go#L29-L81)。模式字段不参与模板版本和 Pod 模板，缺省与显式 Index 等价。等价改写即使引起 generation 变化，也不创建新历史、不替换 Pod、不重标代表。模式只来自 spec，不增设绑定缓存、注解或历史记录。控制器重启后从 API 重新读取，正常路径依赖存储和不可变校验可信。绕过 API 直接篡改存储且已无任何实物时，无法靠内存证明此前模式。

### 1.2 控制面升级

部署顺序保证第一份 Hash 对象出现时，所有可能当选的写者都已支持双模式。

1. 在 CRD 开始接受并持久化该字段之前，先确保发布期间拒绝新建 Hash MS，再升级 CRD、身份校验、子对象写保护和 RBAC。旧 CRD 可能裁剪未知字段。面向 Hash 的客户端必须确认 schema 支持，校验服务端 dry-run 和创建后读回的有效模式。若结果为 Index，报告错误，不能当作 Hash 创建成功。
2. 停止旧写者并完成选主交接，确认所有候选 manager、驱逐准入和插件都识别两种身份。等待缓存和已启用的预约同步。升级过程中已有 Index 发布、恢复及清理仍按原规则执行，不对存量 Pod、PG 或 Service 补标签、改名或重建。
3. 验证旧写者全部退出、Index 兼容用例通过后，才放开显式 Hash 创建。此后两个分支独立管理各自对象。若需暂停新增，只限制 MS 的 Hash CREATE，不能拦截子资源创建。已有 Hash 即使缩零仍依赖支持 Hash 的控制器。集群存在 Hash 对象、资源或在途写入时，不能回退到仅支持 Index 的版本或移除相应的 schema 和保护。

**写入保护。** [上游分叉点的 Chart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L66-L94)未保护受管 Pod 的内部标记。启用 Hash 前独立于驱逐开关建立保护，补齐 [ControllerRevision watch 权限](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/rbac/cluster-role.yaml#L155-L164)。[开发版本的准入规则](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L107-L122)和[角色权限](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/charts/kthena/charts/workload/templates/kthena-controller-manager/rbac/cluster-role.yaml#L158-L163)已经包含相应变更。升级时仍须核对实际部署。只信受保护期间合法写入的意图。Index 旧注解不授予 Hash 删除权限，域间冲突先隔离再核清。

| 升级时或升级后的操作 | 同一旧 MS 的预期行为 |
| --- | --- |
| 稳定 A，升级时已提交 B，或日后发 B、C | 继续 Index。只按原模板差异和滚动预算动作，不接管成无序池 |
| 旧 P 停点、上调 P、稀疏号 0 和 3 | 继续按绝对序号保护。增大 P 不强制将该范围已有 B 改回 A。显式缩量仍可留下空洞 |
| 旧全量已开始，临时位已 Ready，只剩恢复正式位 | 原临时位仍按原计划归位回收，不因启用 Hash 功能改判为正式副本 |
| 只改 decode、InPlace 中途、故障、宽限、换主 | 按 Index 自己的应用历史、进度和原 UID 处理。新删除标记和 Hash 代表规则不参与 |
| `replicas=0` 后换模板、改滚动粒度、再拉起 | 保持 Index，零副本不解锁字段。旧 HPA 选择器不变 |
| 新旧对象同名先后存在，或发现模式与资源矛盾 | 核实 UID、对象归属和写前提。旧事件不能清理新代，冲突停止对应写入并报警 |

### 1.3 怎样验证升级真的安全

**先区分两个开关。** 在[开发分支的升级步骤](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/docs/kthena/docs/user-guide/model-deployment.md#L26-L36)中，`workload.controllerManager.webhook.allowHashCreation=false` 只暂停新建 Hash。`workload.controllerManager.webhook.enabled=false` 则撤掉控制器所需的写保护。后者会使 Hash 调谐停止，不能拿它当作仅暂停创建的办法。

在旧控制面仍可能接收请求时先让客户端暂停提交 Hash。新 webhook 未接管前，旧 CRD 可能静默裁掉它不认识的字段。升级各组件时逐一检查下面的反例。

| 核验步骤 | 观察点 | 不应据此作出的推断 |
| --- | --- | --- |
| 升级前记录一个已有 Index 的 MS UID 和 Pod UID | 仅升级后逐个核对，保持默认身份和存量 UID | 看到 API 返回 Index，无法单独证明没有重建 |
| 暂停创建时，对新对象发服务端 dry-run | 应被创建开关拒绝，原 Hash 对象的扩缩仍能进行 | 旧 webhook 不认识开关时，客户端局部配置不足以形成保护 |
| 确保旧写者停止，启用创建，对[示例](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/examples/model-serving/hash-rollout.yaml)做服务端 dry-run | 响应中确有 `spec.replicaIdentity: Hash`。正式创建后还要读回 | HTTP 成功无法排除字段被裁掉 |
| 对已有 Hash 用旧客户端整对象 PUT | 丢失身份字段导致有效模式变化，应拒绝 | 同一客户端发送仅改镜像的局部 PATCH 可以成功，两次请求的合并结果不同 |
| 计划回退 controller-manager | 先清点所有命名空间中 Hash 对象、附属资源和在途操作 | 仅观察不到运行的 Pod，不能证明没有已缩零的 Hash 对象 |

```bash
# 在开发分支的仓库根目录，选择尚未创建示例对象的测试命名空间
kubectl create --dry-run=server -n "$MS_NAMESPACE" \
  -f examples/model-serving/hash-rollout.yaml -o jsonpath='{.spec.replicaIdentity}{"\n"}'
kubectl get modelservings.workload.serving.volcano.sh -A -o json |
  jq -r '.items[] | select(.spec.replicaIdentity == "Hash") |
    [.metadata.namespace, .metadata.name, .metadata.uid, .spec.replicas] | @tsv'
```

开放创建期间，受保护的标记只能由配置中的控制器身份写入。标准 Chart 使用发布命名空间内的 `kthena-controller-manager`。另一个命名空间中同名的 ServiceAccount 不具备相同身份。单改 Deployment 账号而不核对 RBAC 和准入配置，会让这些写入受到影响。

## 2. 外部接口

保留 [ModelServing v1alpha1 字段](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/apis/workload/v1alpha1/model_serving_types.go#L204-L490)、子资源和业务默认值。仅新建 Hash 需要声明新字段。控制器写的受保护元数据、命名和下列行为会变更。开发提交已提供[字段定义](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/model_serving_types.go#L36-L62)和[生成的 CRD](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/charts/kthena/charts/workload/crds/workload.serving.volcano.sh_modelservings.yaml)。

| 项目 | 沿用 | Hash 模式的行为 |
| --- | --- | --- |
| `spec.replicas`、`roles[].replicas` | 各默认 1，可为 0 | 只决定份数。`workerReplicas` 仍决定单实例 rank 集合，属于模板布局 |
| `rolloutStrategy.type` | 默认 ServingGroupRollingUpdate。RoleRollingUpdate 使用每个 Role 的设置 | 只有一个层次做模板替换；**在 Hash 模式下创建后不可修改**（按有效值比较，见[约束 C1](constraints.md#c1--创建时确定替换的单位)）。角色池之间不借 P、S 或 U |
| 两层 `partition` | 默认 0，整数或百分数，向上取整 | 只给稳定版和当前目标版分配份数。灰度期增大 P 后主动补足稳定版，缩容先按版本盈余筛选。过渡版不占 P。新版顶不上来时稳定版可以多于 P（[本轮份额](rollout.md#13-发布中的本轮份额)） |
| `maxUnavailable / maxSurge` | 默认 1 / 0，百分比分别向下 / 向上取整 | 未就绪的受保护成员也占用预算。终止计入物理上限，不给任何实例永久附加 surge 身份 |
| `updateMethod / progressDeadlineSeconds` | 默认 Recreate。InPlace 限普通容器镜像差异，默认 1800 秒，最小 60 | 以一个更新单元扣减，部分 patch 不算完成。不支持时按原有回退事件处理 |
| `recoveryPolicy / restartGracePeriodSeconds` | 默认 RoleRecreate / 0，−1 容忍失败。None 只补真实丢失 | 原地补成员沿用身份。整实例重建使用新 ID。重启只续删有可信标记的原 UID，离线无证据只补缺 |
| `roleCoordination` | 参与者、DAG 和策略不可变，共同名义分区校验保留 | 启动从第一份新容量算，反向改用切入版，见[协调规则](rollout.md) |
| `schedulerName / gangPolicy / plugins / evictionStrategy` | 默认 volcano，保留显式门槛、不可变约束和驱逐保护层次 | PG 和任务名按身份，滚动扣除可见的驱逐损失。零 Pod 的 PG 先核对保留依据和引用 |
| `revisionHistoryLimit` | 默认 10，允许 0 | 引用中的历史永不按非活跃上限裁剪 |
| `status.*`、`/scale` | 字段和类型保留 | 版本完整性、灰度停点、空态、代表选择按下文定义 |

沿用[业务准入](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L119-L265)。正 N 的生效层 MS UPDATE 准入仍校验 P 和 U 不超过 N、U 和 S 不同时解析为零，S 可超过 100%，N+S 不越 int32。非生效层和 N=0 的普通预算只验格式，gang 和协调仍另验。角色名集合、插件、有效调度器和协调策略分别遵循自己的更新校验。禁止 RoleRollingUpdate 配 ServingGroupRecreate。

对 Hash，UPDATE 不能改变有效滚动粒度。使用 Volcano 的 CREATE 还要检查显式 `spec.template.gangPolicy.minRoleReplicas`。对有依赖且无人依赖它的最外层调用方，显式正数下限会导致冷启动互等，准入直接拒绝。`minMember` 是控制器为 PG 派生的值。详细算例见 [C3](constraints.md#c3--先验证能否冷启动再看替换进度)。Hash 还保护受管对象的内部标记，直接修改保留键的客户端会受到影响，见[可信边界](lifecycle.md)。

**调量校验（受[约束 C4](constraints.md#c4--调整规模以后哪种动作失去了预算)简化）。** [现有 webhook 注册](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml#L66-L74)不含 `modelservings/scale`，`/scale` 只改变 `N` 而不会自动改写 `P / U / S`。Index 延续现有预算检查。Hash 按[简化约束 C4](constraints.md)将**纯扩缩/同版修复与滚动预算解耦**：运行期将有效分区钳位为 `P_eff = min(P, N)`（MS 本体 UPDATE 仍校验显式 `P <= N`）；当 `/scale` 把 `N` 调小导致 `U=0 && S=0`（例如 `U=25%, S=0` 从 4 缩到 3）时，仅阻断需要滚动换版的 `Roll` 动作并报告 `InvalidRolloutStrategy`，不阻断无换版的纯扩缩 `Scale`、同版修复 `Repair` 和 status 发布。`N=0` 和非生效层的普通滚动预算只验格式，整数 `P=1` 不会阻止缩零。`minAvailable > N` 等驱逐约束、gang 和协调仍独立校验。

### 2.1 让校验结果约束具体动作

保留父资源现有准入和 `/scale` 写入口。以下精简矩阵规定各异常范围对可执行动作的边界（取代 028 初稿的 5 档局部降级表）：**不能以损失恢复为由引入新的损失，也不能因滚动预算为 0 误阻无换版的纯扩缩或破坏 `Available=True`。**

| 首个适用的范围 | 可继续的工作 | 绝对限制 |
| --- | --- | --- |
| 根身份、选主、写保护或全量观察不可信 | 按 Q0 或根 `fence` 保留事实并重查，无法可信发布时 `skip` | 无新业务写，不推进 `observedGeneration` |
| 已确认单元身份或历史冲突 | 计入最坏占用，隔离该单元（`Guard`）和依赖它的授权；独立池可继续 | 不给健康信用，不猜版本或删除目标 |
| `/scale` 导致 `P > N`（运行期） | 自动钳位 `P_eff = min(P, N)`，纯扩缩、修复和换版均基于 `P_eff` 正常计算 | MS 本体 UPDATE 仍拒绝显式 `P > N`；不改写 spec |
| 正 N 的活动池 `U=0 && S=0` | **纯扩缩 `Scale`（`A ≡ B` 或健康超量 `R > N` 缩回 `N`）、同版修复 `Repair`、原承诺 `Resume` 与状态发布均正常执行**；收敛后保持 `Available=True` | **仅阻断需要换版的 `Roll`**，在 `UpdateInProgress` 上报告 `InvalidRolloutStrategy`，不借 `S`、不主动换版 |
| 驱逐下限、存量 gang 或协调约束失效 | 保留已有保护，核实承诺并报告字段；只放行能独立证明不违反相关约束的动作 | 禁止新增受影响损失和绕过启动条件；`minAvailable=1, N=0` 时禁止新清空 |

以 U=25%、S=0 的 4→3 为例，四个同版健康副本通过 `/scale` 缩容到三组时可保持 `Available=True`。若**先**在 N=4 发布 B，B 尚未收敛，再通过 `/scale` 改为 3，新的主动替换报 `InvalidRolloutStrategy`。恢复有效 U 或 S 后才能继续。反过来，已经缩至 3 时保留双零预算，再提交换版的完整 UPDATE 会被准入拒绝。

另一种输入是 P=U=2，从 2 缩到 1 时有效值均取 1。改为 0 且驱逐等约束合法时允许清空。若 `minAvailable=1` 使清零非法，主因是结构校验失败，报 `InvalidHashSpec`。

## 3. 下游兼容

- **受管写者。** 027 标准 Chart 在发布命名空间以 `kthena-controller-manager` 为服务账号。部署、webhook 身份判断和 RBAC 必须一致。定制账号须先验证三处一致，不放宽保留字段写保护。有效调度器保持不可变，默认值和显式等价值可互换。发现异常存量 PG 仍需按 owner、UID 及引用核查，不能仅凭当前调度器做删除。
- **HPA / KEDA。** Index 保持首个 Role 的 0 号 entry 选择器。首 Role 为零或留洞导致的缺样本按基线记录。Hash 的 [正常和空清单路径](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2748-L2767)都要移除[首个 Role 的 0 号假设](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2980-L2995)。新 selector 用 MS 名、entry、`modelserving.volcano.sh/scale-owner=<MS UID>`。按 SG 优先保留现任非退出代表，否则按 spec 第一个非空 Role、Ready 优先、实例 ID 和 Pod UID 选一个非退出 entry。Hash 从初建起使用该 selector。换代表先去旧标签、确认旧 UID 不再匹配、再加新标签。崩溃重算，发现重复先去多余。无 entry 则无代表。允许短时少样本，不能保证外部缓存无延迟。
- **内置 autoscaler。** [PodSource 过滤](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/autoscaler/util/client.go#L92-L118)继续按 MS、entry 和用户选择器采样，不套用每组单代表。固定旧 role-id 的过滤条件只适用于 Index。
- **LWS。** [适配插件](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/lws_labels_plugin.go#L57-L130)由组号构造 hostname、group-index 和 leader 地址。识别真实 controller owner 的 GVK 与 UID，保留现有组号和 rank。[LWS 转换器](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/lws_controller.go#L335-L410)只生成 Index。Hash 与该 owner 或 lws-standard-labels 插件组合时拒绝。来源有冲突时隔离，不能仅凭插件名或字符串前缀切换。普通原生 MS 没有这项外部合同。
- **父控制器。** [ModelBooster](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L58-L78) 等整体覆盖 spec 的调用方须保持子对象的有效模式。首版不透传 Hash 创建选项，沿用 Index。[LWS 逐字段比较前](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/lws_controller.go#L253-L284)和[旧子对象规范化](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/legacy_child.go#L34-L143)都要对齐缺省与显式 Index，避免重复 PUT 或误报 MigrationRequired。缺 headless 的旧子对象仍只允许按旧规则做等价同步及安全缩量，扩容和模板变更仍按原规则返回 MigrationRequired。
- **父级清理。** [按标签列举](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L138-L146)只产生候选，`workload.serving.volcano.sh/model-uid` 不授予写权限。父控制器更新或[删除旧子对象](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/controller/model_serving_handler.go#L84-L94)前须重查父子 UID、真实 controller owner 和有效模式，更新带 RV，删除带 UID 前提。异主、旧名单和误复制标签均不给操作权。冲突时报告，禁止删除重建以绕过不可变约束。
- **选择器隔离。** [ModelBooster 生成的 ModelServer](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/convert/model_server.go#L90-L104)可以用 `model-uid` 选择 Pod。父级写入时的 owner 校验无法阻止流量误选。独立创建的 Hash MS 及其 Pod 模板应避免复用其他服务的选择标签。验收时分别检查 owner 和路由实际匹配的 Pod 集合。
- **PD 路由与插件。** [ModelBooster](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-booster-controller/convert/model_server.go#L273-L285) 和 [Router](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/kthena-router/datastore/model_server.go#L95-L124)仍以组名相等分组。双 headless Service、entry 地址、rank 环境、drain、ModelExpress、历史和清理插件统一消费结构化身份。新旧组不拼接调用路径。
- **外部用户。** 创建 Hash 前识别依赖 `-0-`、连续组号、固定 DNS、固定 role-id、ordinal 分区或临时 surge 标记的客户端。此类依赖沿用 Index，Hash 客户端使用 MS UID、组名、Role 名、实例 ID、rank 和服务发现。

### 3.1 同一组 Pod，为什么能有三种采样数

取两组，每组有两份 prefill 和一份 decode，各一份 entry。这里共有六个入口。下表按[指标 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L612-L648)的布局计算。

| 读取方 | 选择条件 | 稳态结果 |
| --- | --- | ---: |
| 使用 Hash `/scale` 的外部伸缩器 | MS 名、`entry=true` 和 `scale-owner=<MS UID>` | 每组一个代表，共 2 个 |
| 内置采集，用户未限制 Role | 目标 MS 的 entry | 6 个 |
| 内置采集，用户只选 prefill | 在 entry 条件上叠加 `role=prefill` | 4 个 |

代表用于按组采样。若原代表退出，控制器先撤掉旧代表的标签，再让新代表接任。因此交接时一个组可能短暂无样本。要验证没有重复采样，应按组 ID 检查随时间变化的代表集合，不能只看交接完成后的总数。内置采集继续保留用户过滤条件。如果错误地套用代表选择器，某个 Role 的流量指标就可能完全消失。

可对照[代表交接](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L519-L550)和[内置选择器](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/autoscaler/util/client.go#L92-L118)。另一套真实采集实验中，每组两份 decode 和一份带 worker 的 prefill。单组时逐 Pod 检查请求，扩到三组时检查 selector 的范围。两种统计口径见[验收记录](verification.md#代表选择与指标采样)。

## 4. Hash 状态投影与回退

同一快照投影状态。`replicas` 计已具实体且尚未完全退出的 SG，包括有残留成员的退出组，不计纯预约、仅残留 PG 和 Service 的清理项。保留组零 Pod 的短窗可小于 N。`availableReplicas` 计能提供完整服务的组。`unschedulableReplicas` 和 `unschedulableSince` 按阻碍必要成员的调度失败去重、取最早时刻，和可用集合互斥。额外的失败副本不能抹掉已有完整服务。

`currentReplicas`、`updatedReplicas` 分别计全部必需实例已完整应用整 MS 的 current、update 模板的非退出组，不要求 Ready。缺员、混版和未确认 InPlace 不计整版，等价时两者都可计。例如一个组有 1A+2B decode，prefill 未改且全部 Ready，P=1。`replicas=availableReplicas=1`，`currentReplicas=updatedReplicas=0`。只有全量完成才推进 `currentRevision`。灰度停点保留稳定版、目标版两指针。A 尚为稳定版、B 发布未完成时发 C，指针为 A、C。仅匹配 B 的完整组计入实际组数，能服务就计入可用组数，两个版本计数均不包含它。是否属于过渡版按生效的池判断。若 decode 已独立晋升 B，B 就是它在下一次发布的稳定版，仍可占用该 Role 的 P。各池的过渡版未清完不能报 `PartitionReached`。`observedGeneration` 只确认本轮实际处理的 generation，冲突时重读重算。

按以下优先级只置一个主条件为 True，其他已存在的主条件显式置 False。

1. 有尚未收敛的模板替换或版本配比调整时为 `UpdateInProgress`，含因依赖、历史、预算卡住的发布。
2. 同版纯缩容只剩多余容量、已满足健康目标且无更高优先级阻塞时可为 `Available / ScalingDown`。仍要等实物清理完再认定完成。其余初建、改量、恢复、收尾或阻塞时为 `Progressing`。
3. 精确配比、必要容量 Ready、无相关在途时为 `Available`。分区停点把 `UpdateInProgress=False` 的 reason 写作 `PartitionReached`。显式零规模且物理清空按收敛态报告 `Available=True, reason=ScaledToZero`，可用副本数为 0，保留版本基线。仅凭 Available 不能推断有可路由的实例，也不能证明清理已经完成。

协调条件单列。阻塞时 `True` 加稳定原因，仍在推进时 `False/ProgressAvailable`，达到配比停点或全量完成时 `False/RolloutComplete`，与[准入对 Reason 的读取](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/role_coordination_validator.go#L271-L329)一致。条件消息给出作用域、目标、实数和首个阻塞原因，限制长度，不枚举全量 ID。不变不写。

**版本回退**只作用于同一 Hash MS。灰度中增大 P 主动回滚。通过[协调准入](rollout.md)后，P=N 全部回到稳定版并保留待发目标。要撤销发布或恢复已晋升前的版本，显式提交所需模板，全量恢复取 P=0。
