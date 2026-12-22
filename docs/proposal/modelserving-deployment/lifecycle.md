# 三 · 身份、生命周期与重启恢复

[总览](README.md) · [兼容](identity.md) · [数量与预算](rollout.md) · [DFA](state-machine.md) · [验证](verification.md)

本章只适用于 Hash。Index 按[原身份契约](contract.md)独立管理已有工作负载。模式由不可变 spec 确定，与下述故障恢复证据分开处理。任何一方都不认领另一方的资源。

## 1. 能定位、能区分代际、能重试

| 键 | 组成 | 生命周期 |
| --- | --- | --- |
| M | namespace、MS name、MS UID | 同名重建是新 M，旧事件不能改变新 M |
| g | M、group-instance-id | 整组替换换 g。只换 Role 时有保留依据则沿用 g |
| r | g、roleName、role-instance-id | 整 Role 实例替换换 r。仍能确定原实例时，补成员沿用 r |
| 成员 | r、rank、Pod UID | entry=0，worker=1…workerReplicas。rank 可复用，原 UID 的删除意图不可复用 |

模板 hash 只判等价，不能标识副本。为每个新 g、r 分配 128 位 ID，编码为 DNS 安全的小写 base32。分配器按已排序的计划顺序提供新 ID，分配结果是输入。DFA 和候选选择不依赖随机分支。请求前在内存中保留 ID 和确定名称，同一请求重试沿用原 ID。重启从存活资源读取，不能从缺口反推旧 ID。兼容 [#2126 的两级身份思路](https://github.com/volcano-sh/kthena/pull/2126)，不假设该 PR 已合入。

- 新子对象保留 `modelserving.volcano.sh/{name,group-name,role,role-id,entry,revision,role-template-hash}` 中适用的键，增加同前缀的 `group-instance-id`、`role-instance-id` 和显式 `rank`。PG 写 MS、组名和 g。Role Service 写 g、r 和布局引用。Pod 上的 Volcano TaskSpecKey 注解与 role-id 一致，保留[子组的 MatchLabelKeys](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L637-L663)。
- 只解码当前 MS UID 下的 Hash 实物。核对受保护的实例 ID、组名、Role、成员布局、rank 和 owner。只见序号对象、伪造标记或不同身份指向同名资源时隔离并报告，不派生新 ID，不按旧名字修补。另一个 MS 的对象即使模板相同也不计为本池实例。
- 插件运行后再次校验保留键。Hash 不能沿用[按数字判断资源](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2566-L2595)、从 role-id 反解角色、按[序号范围清孤儿](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/auxiliary_cleanup.go#L75-L144)等所有入口。本分支的分组、日志、binpack、历史、驱逐和状态使用同一解码器。缺失、重复 rank、混 owner、混实例、矛盾历史均不给健康信用，不能按模糊前缀删除。

<a id="role-sync"></a>

### 1.1 内存中的 Role 如何驱动辅助资源

例如同组有两份 decode，第一份的 entry 丢失，但 worker 仍在运行。补回 entry 时保留原来的两个 Service 和组内 PG；缩掉第一份时只清它的两个 Service，第二份和 PG 都不动。**entry 是服务选择的目标，不是 Service 的 owner。**

沿用[内存 Role 的状态词汇](../../../pkg/model-serving-controller/datastore/store.go)，不引入 RoleInstance CR、独立控制器或持久化状态表。`r` 只标识同一组内同名 Role 的一份副本。Hash 按 `(MS UID, g, roleName, r)` 归并成员、已应用布局、受管 Service 和本任期的在途请求，不读写 Index 缓存。状态变化只产生候选动作，仍由根核验并授权，不在 Pod 删除回调中清理。

| 内存 Role 状态 | 两类 headless Service 的处理 |
| --- | --- |
| `Creating` | 按该份已应用或已授权的新布局判断插件是否生效。有 `workerTemplate` 且插件选中时，即使 W=0，也要在首个 Pod 请求前确认两个 Service 均存在、归属和选择器正确且未终止。只建成一个时重读并补齐，不能先发 Pod |
| `Running` | 保持同一份的名称和选择器，修复缺失或漂移的受管 Service。补 rank、原地更新或暂时不 Ready 不触发回收。新模板关闭插件不影响仍使用旧布局的副本 |
| `Deleting` | 该份已获退出授权，停止新建成员。等待其原成员（含 Failed 和 Terminating）实际消失，核销未决创建并确认无引用后，按各自 UID 删除两个 Service。部分成功只续办剩余清理 |
| `NotFound` | 内存未命中不是退出证据。重新清点实物；仍有成员则恢复该份的观察，只有辅助物时按第 2.2 节核验孤儿 |

[Entry Service](../../../pkg/model-serving-controller/plugins/headless_service_plugin.go) 只选这一份的 entry，Discovery Service 选这一份的全部成员，均发布未就绪地址。补 entry 期间前者可以暂时没有端点，后者仍供 worker 发现。两个 Service 由 MS 直接控制；已有共享 Service 或用户指定的子域不纳入专用资源清理。EndpointSlice 由 Kubernetes 的 Service 相关控制器维护。

**PG 按组而非按 Role 同步。** 使用 Volcano 且启用 PG 时，先确认本组 PG，再确保适用的 Service，最后才发对应 Pod 请求。组仍保留时，按 SCH-02…04 更新调度要求；初建重试、唯一 Role 换员造成的短暂空组都保留 PG。只有整组确认退出、最后一个 Pod 已消失、无在途创建或引用且专用 Service 清理完成，才由组级逻辑删除 PG。换主后只有 PG 的情况另按第 2.2 节处理。MS 自身删除仍走 owner GC，不承诺 GC 顺序。将来若引入 SG CR，可由它接管组级 PG 的生命周期，存量 owner 交接另议。

**不随 Role 直接回收的资源。** ControllerRevision 按历史引用回收，过渡版仍有成员依赖时不能删。驱逐跟踪 ConfigMap 按 MS 管理，仅按预约协议核销条目。`/scale` 代表 entry 退出时由组重新选举，不因代表变更重建 Service。

<a id="pod-naming"></a>

### 1.2 用同一前缀识别同组 Pod

Hash 模式统一使用 **`msName-servinggroupHash-roleHash-roleindex`**。例如 `deepseek-v3` 的同一个 SG 有两份 decode：

```text
deepseek-v3-gx7k2p4am6bt               PodGroup / group-name
deepseek-v3-gx7k2p4am6bt-rh4q2m5v7kxa-0  第一份 entry
deepseek-v3-gx7k2p4am6bt-rh4q2m5v7kxa-1  第一份 worker
deepseek-v3-gx7k2p4am6bt-rb3n6w2c4jye-0  第二份 entry
```

| 字段 | 来源与变化时机 |
| --- | --- |
| `msName` | ModelServing 名称的可读前缀。`name` 标签保留完整名称 |
| `servinggroupHash` | 组 ID 的短码，同组共享，整组替换时重新分配。`msName-servinggroupHash` 同时用作 `group-name` 和 PG 名 |
| `roleHash` | 每份 Role 的独立短码，即 `role-id`。同组内跨 Role 名也必须唯一。不是模板摘要；同模板的两份副本不能共用。`role` 标签保留如 `decode` 的业务名 |
| `roleindex` | 该份 Role 内的十进制 rank，与 `WORKER_INDEX` 一致。entry 为 0，worker 为 1…W，不是同名 Role 的副本序号 |

局部补员复用原名，Pod UID 更新；保留组内整份替换只换 `roleHash`。两段短码各 12 字符，分别为 `g`、`r` 加对应完整 ID 的前 11 个 base32 字符。按 hostname 的 63 字符上限，为两个短码、三个分隔符和最多 10 位的 `roleindex` 预留空间，首次定组名时取 MS 名前最多 26 字符并去掉末尾连字符。此后不因增加 worker 或 Role 再次截短组名。

Pod、hostname、双 headless Service、`ENTRY_ADDRESS` 和清理逻辑共用同一命名函数。Entry Service 与 rank 0 的 Pod 同名，Discovery Service 沿用[现有短名回退](../../../pkg/model-serving-controller/plugins/headless_service_plugin.go#L67-L106)。各名称和标签独立校验。发起前检查同名对象、在途名及同组 `role-id` 唯一性。尚无副作用时可重新分配冲突的 ID；已有部分实体时隔离冲突范围，不重命名或接管异主。

[LWS](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md) 将 Leader Pod 名和组键分开，worker 使用组主机名加序号。[RBG](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/core/implement.go#L187-L190) 保留副本 ID、截短父名前缀，再[按模板拼成员编号](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstance/utils/instance_utils.go)。这里仅比较命名，不引入对应的资源层级。

未来 SG CR 可复用 `group-name` 和逻辑 g，不需再拼一个占位随机串。控制器从受保护标签和 owner UID 识别归属，不拆解 Pod 名。

## 2. 跨重启的恢复边界

**Hash 根据缺员前的生命周期状态判断是否触发 `recoveryPolicy`。** 这里讨论的是缺少必要 Pod，不是 Pod 尚未 Ready，也不是滚动更新的 `updateMethod: Recreate`。下面的兜底只适用于仍有成员、身份和已应用布局可核实、需要保留的那份 Role。

基线有两条路径：[收到外部删除事件](../../../pkg/model-serving-controller/controller/model_serving_controller.go#L488-L534)并排除计划内删除等情况后，[按策略确定重建范围](../../../pkg/model-serving-controller/controller/model_serving_controller.go#L2402-L2436)；冷启动时 [syncAll](../../../pkg/model-serving-controller/controller/model_serving_controller.go#L841-L861) 只能列举仍在场的 Pod，[成员不齐时补建](../../../pkg/model-serving-controller/controller/model_serving_controller.go#L1623-L1631)。序号能说明缺哪个成员，不能证明它曾经创建成功。仍能观察到的 Failed Pod 则有故障证据，按 REC-02 评估，不因重启一律按缺员处理。

**Index 保持基线行为。Hash 在接管时采用不同的兜底。** 不支持单个 worker 重新入组的模型需要按配置重建，即使这会让中断的初建多做一次重建。本期不增加操作日志或初始化完成标记。

1. 重启或取得新任期后，等待相关 informer 同步，按 MS UID 完整清点 SG、Role 和成员。按已应用布局核对缺失 rank，发起破坏性操作前实时复查。单个 Add、未读完的分页、读失败或身份冲突均不能授权恢复。
2. 先核清已知的创建、补建、缩量、换版和删除。计划内缺口只按原操作处理；部分标记续删造成的缺口按第 3 节补回，不在下一轮当作新故障。整组正在退出时禁止子层补建。
3. 对剩余缺口，使用**缺员前**的内存状态。SG 正在扩容不代表已有的 Role 也在创建。不得先把缺员的 Role 改为 `Creating` 再判定。`Unknown` 仅表示接管后无法还原先前状态，不是对外 Condition，也不是普通缓存未命中。

| 对应那份 Role 的先前状态 | `None` | `RoleRecreate`（默认） | `ServingGroupRecreate`（限允许的组合） |
| --- | --- | --- | --- |
| `Creating`，本任期确认正在创建 | 续建缺员 | 续建缺员 | 续建缺员 |
| `Deleting` 或父组退出 | 继续删除 | 继续删除 | 继续删除 |
| `Running`，确认意外缺员 | 补缺 | 换该份 Role | 换整组 |
| `Unknown`，接管后确认缺员 | 补缺 | 换该份 Role | 换整组 |

根按第 4 节重新核验并授权。同一范围多个缺口合并，已授权的补建或退出进入正常生命周期，后续观察不重复触发兜底。若仍在等待授权，保留原判定依据并复查缺口；成员已补齐则撤销未发的恢复动作。

| 信息 | 保存位置 | 重启后做什么 |
| --- | --- | --- |
| 模式、稳定和目标版本、单独完成的 Role 基线 | MS spec、受管版本元数据、status 和 ControllerRevision | 核验 UID、不可变模式和本对象版本历史。不能误把未完成的版本当稳定版 |
| 对象身份、已应用版本、主动删除意图、原地更新进度 | 存活资源上的身份字段、绑定原 UID 的 Pod 删除标记和原地更新注解 | 按实际 UID 逐项核实。已有驱逐跟踪只用于驱逐 |
| 分层队列、初建预期、待补许可、冻结的候选集合、超时请求、故障宽限起点 | 当前进程内存 | 换主后丢弃。等待缓存同步，再按实物和现行 spec 重算。故障宽限从本进程重新观察开始 |

### 2.1 保留案例 · 两条历史，相同的实物

同一个 MS 期望一组，组内一个实例应有 entry、worker-1、worker-2。恢复策略为 ServingGroupRecreate。重启后实物只剩 entry 和 worker-1，二者身份和历史可信，均无删除标记。

| 实际历史 | 新进程能够证明什么 | 唯一决定 |
| --- | --- | --- |
| 首次创建只完成了两个 Pod 就换主 | worker-2 缺失，先前状态未知 | 按配置重建整组，接受初建中断的额外成本 |
| 曾经建齐，worker-2 在控制器离线时被删 | 仍然只能证明 worker-2 缺失 | 同样按配置重建整组，不要求收到原删除事件 |
| 对照组，初建未换主，仍有 `Creating` 记录 | worker-2 尚未创建 | 只续建 worker-2，保留两个原 UID |
| 对照组，当前进程已观察过原 UID，收到真实外部删除并复查仍缺员 | 已确认损失，排除了主动删除、正常缩量和同名新 UID | 按当前恢复策略处理。本例由根授权整组重建 |

接管时的初始 Add、组内另一个健康实例、PG phase、缺少某个序号都不足以证明曾建齐。若已明确看到的 Pod 仍处于失败状态，按当前故障与宽限规则处理。身份冲突、历史不可解码或读失败先隔离相关范围，不能把不可信的观察当作缺口。若整个 r 消失但 g 仍存在，按所处滚动层的版本规则补一个新 r，禁止据此删除仍健康的 r。

### 2.2 保留案例 · 最后一个 Pod 消失，只剩 PG

[PG 依赖 Volcano 和相应 CRD](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L246-L349)。Pod 和 PG 仍直接属于 MS。[调度器按命名空间和组名归组](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/scheduler/api/job_info.go#L183-L191)。PG 可以定位资源，却不能证明这个组应继续存在、曾经完整或已经决定退出。

按 MS owner UID 建立 Pods（含终止和 Failed）、PG 和受管 Service 的并集，叠加当前进程有效的预约。先核对 g，再核对 r 和 rank。下表从上到下取首个成立的分支。示例中单组 g 只有一个 decode entry，PG 为 p。

| 当前证据 | 操作与身份 |
| --- | --- |
| MS 正在删除、资源异主或读取不完整 | MS 删除交给原 owner 链的 GC。异主和读失败不写入、不清孤儿 |
| 整 g 有可证退出范围，或最新目标已经不需要 g | 按第 3 节完成已标记的删除。新缩量另行授权。原成员消失、无引用后清专用 Service 和 p。缩零不补 |
| 本进程正创建 g，p 已创建，Pod 尚不可见 | 计一次 Q，按确定名称核对和续建，不能再申请一个 g |
| 本进程正替换唯一的 r，父 g 仍需保留 | 父级计 W，保留 g、p。子级按实际进度计费，补新 r。没有 PG 时也可依靠本进程的保留信息 |
| 本进程确认唯一 Pod 意外丢失 | None 按原 g、r、rank 补一个 Pod。RoleRecreate 保留 g、p 并换 r。ServingGroupRecreate 换 g 和 PG。沿用准入允许的策略组合 |
| PG 丢失但原组 Pod 还在 | 核实所有关联 Pod 均属于原 M、g 且仍需 PG，再以原组名修复 PG。新 PG UID 不继承旧删除意图 |
| 换主后只剩 p 或专用 Service，无法证明初建、换员还是退出尾声 | 不从辅助物推导整组故障或复活旧身份。确认无引用后清孤儿，再按最新缺口补新 g、新 r 和适用的 PG。已有其他组满足目标就只清理 |
| 原 g 的全部对象和进程内证据均消失 | 从当前缺口建新 g，不保证旧名字、DNS 或 PG UID。若仅 r 消失且其他成员仍能证明 g 存在，则保留 g |

**清孤儿的条件。** 核对 MS UID、控制器 owner、g、r、历史和对象 UID。实时复查同组 Pod、终止成员、已知未决写、组名引用、Service selector 和插件引用。任一项冲突或读取失败就等待。只清理本控制器拥有且已无用途的专用资源，先专用 Service 后 PG，删除附 UID 前提。共享 PG 只由父层处理。PG API 尚未同步或运行中失联时禁止猜测为空。无 PG 的安装不等待该 API。

同一进程和换主后的分支可能不同。例如首次创建 PG 成功后立即换主，若没有任何存活 Pod 或已知请求，新进程可能多创建一次 PG。接受这一成本。若清理期间或之后迟到的 Pod 才出现，先把实物计入占用。停止尚未发送的辅助物删除，已发出的清理请求先核销。核实 owner、g、r 和实际 UID 后按[新观察](state-machine.md)重新纳入清点，仍需该组时按原名补 PG，超额时走正常选退。不得把它加入新 g。

## 3. 只续办可证明的删除

[基线只在进程内冻结原 Pod UID](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/pod_deletion_targets.go#L34-L49)。本提案拟在主线增加逐 Pod 的 `workload.kthena.io/deletion-scope=Role|ServingGroup` 和 `workload.kthena.io/deletion-target` 标记，与工作区已验证的恢复约定保持一致。target 核对 M.uid、原 Pod UID、范围、组、Role 和实例身份。Hash 禁止按 Index 名字或保护前的同名注解续删，模板和插件不得注入或传播标记。标记是对应 **Pod UID** 的删除意图。仅凭相同组名、实例名或范围值不能扩大它。

| 观察点 | 当前进程 | 换主或重启后 |
| --- | --- | --- |
| 尚未成功写入任何标记 | 核对当前 spec、预算、驱逐和原成员。首个标记明确拒绝就重算。回执不明先锁范围、预扣一次损失并核查 | 没有标记就没有可续删的 UID。重新判断本轮需求 |
| 首个标记成功，原集合只标了一部分 | 冻结本次选定的原 UID 集合，继续标齐仍存活的原成员，全部核实后才发 DELETE。不得追加新 UID | 只续删仍有合法标记的原 UID。未标记的兄弟保留，共享 PG 不动。部分退出按 W 计，缺员待标记清完后重算 |
| 当前范围内所有剩余成员均有合法同范围标记 | 整单元按 T 占物理空间，按原 UID 删除 | 重新核对每一个存活 UID 和范围。仅在整个单元都可证明退出时按 T 计。子 r 全退不能据此删除父 g |
| 原 UID 已消失，或同名对象 UID 已变 | 旧 UID 的删除完成。新对象独立观察 | 不继承旧标记、旧事件或旧授权。按当前历史和缺口判断是否要补 |

**部分标记示例。** 原 r 包含 entry 和一个 worker。只标了 entry 就换主，worker 没有标记。新进程在本次续办中只删原 entry，等待原 UID 消失，按仍存活的 worker 确定 r 的实际布局。若仍需这个 r，就补 entry，worker UID 保持不变。若新目标要求缩量，必须重新选退和授权。即使切到 None 或调高 P，已标记的原 UID 仍需完成删除。

根每次只授权一个有界批次。同一进程从首标成功开始先扣一次整个选定范围的损失，不重复计算子成员。首标回执未知时保守锁定并核对，未证实退出前不借出空间。所有 DELETE 带原 UID 前提。标记和原地 PATCH 同时核对 UID 与 resourceVersion。旧进程已发出的 PATCH 仍可能在新进程授权其他操作后生效，导致暂时超出 U 或偏差。发现迟到标记或原地更新时立即重算损失，暂停新增不安全动作，不保证跨进程严格维持可用下限。控制器自身导致的删除、旧 UID 的迟到事件和正常缩量不得再次触发故障恢复。并发到达的外部损失单独核算。

## 4. 创建、更新和恢复

- **创建。** 发起前在内存登记父身份、目标历史、确定名和占用。整组或实例只计一次。看到实体后由实物替代预约。创建失败或被最新目标淘汰时，停止未发请求并核清已发结果。只剩无用辅助物时直接清理，不必先补出一个无用 Pod。已有部分 Pod 的实例按 W 和预算处理。
- **请求超时。** 同一进程收到 2xx 仍需观察效果。超时保留占用，重试沿用确定名，AlreadyExists 先核对 owner、身份、rank 和版本。单次 404 或本地超时不能证明早先请求未生效。失租即停发。重启后先同步缓存和实时复核，无实物证据时不重放旧请求。已发出的 CREATE 仍可能晚到，短时出现额外副本。重算后停止新增并按盈余、依赖和可用预算收敛，不直接强删。
- **原地更新。** 依靠[已有 Pod 更新注解](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L62-L111)、真实容器状态、历史和原 UID 判断。可确定目的版时按[原地规则](rollout.md)续办。只剩互相矛盾的版本时隔离范围，不凭缺员强制覆盖。若记录随全部成员消失，按当前配额补缺。
- **缺员时先判断这个单元是否还需要保留。** 对任何版本，只有按[根机预演](state-machine.md)已选中安全退出、无未满足的依赖且没有未决写的单元，才跳过未发起的局部补员。按原有调量或滚动规则退出。若必须继续服务，按原策略修复必要成员，沿用实际应用的历史。若目标为零的过渡版仍是调用者的最后一个必要依赖，可按策略局部补员。策略只允许整单元重建又不能安全退出时，报告依赖阻塞，保留现有成员，不新建整份过渡版。既有退出、未知 CREATE 和已提交 Patch 先按原操作核清。不得因目标为零跳过退出预算或把未决请求当作已取消。
- 只在原单位被确认受损时走恢复。外部真实删除不等 grace。None 仅补真实缺员。RoleRecreate 删该实例全部原成员。ServingGroupRecreate 删整 g。局部修复用已应用布局，完整滚动单元退出后按最新配额选版。按[现有顺序](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L430-L456)沿用 [UnexpectedRestart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L212-L245)。InPlace 中先识别 Failed 与意外重启，再判断更新完成。普通路径先认 Ready，再对 Failed 或意外重启启动宽限。Pending 时 init 重试、已成功退出的 init 遗留计数和原地换镜像的预期重启不能触发恢复。纯 NotReady 只扣健康。−1 或 None 不主动清失败 Pod，0 立即评估，正数从本进程首次连续观察计时，恢复 Ready 取消，换主重新计时。到期重新核 UID、健康、策略及原地状态，不在定时回调中删。

## 5. 驱逐、权限与可观测性

[现有驱逐 ConfigMap](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L213-L301)只保存原有驱逐预约。启用时，根在授权前把有效预约、带标记的退出、终止和实际不可用按生效单元去重，webhook 也应按可见损失核算。不把普通发布、补建和批次进度写进去。未启用驱逐保护时无需为 Hash 建立此对象。进程间的读取和写入不是原子操作，同时驱逐和滚动仍有竞争窗口。看到额外损失即停发不安全动作。

**两路都必须保护预约归属。** [当前跟踪 ConfigMap 按 MS 名创建，owner 不同会重置数据](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L764-L834)。为兼容现有预约保留原名，但关闭自动改绑和清空。每次尝试先校验实时 MS UID、模式、Pod UID 与 controller owner，写入时还要校验 ConfigMap 的原 UID、owner 和 RV。发生冲突从头重读。若同名对象已属不同 UID，禁止更新、重置或删除它，返回可重试的拒绝和诊断，等旧对象 GC 或核实归属后处理。对旧对象还在清理的同名新 MS，可能暂时无法驱逐。迟到的旧请求不能覆盖新预约。此安全约束也适用于 Index。

Hash 在[重查可用性](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L494-L517)时按实际应用历史核齐必需成员。所有幸存者 Ready 仍可能缺 worker。此时不因幸存者就绪提前释放预约，预约到期也要独立计算真实损失。两组最低可用数为 1，若一组只剩 Ready 的 entry 且应有 worker，不能再放行另一健康组的新损失。

在 [开放 Hash 创建前](identity.md)建立独立于驱逐开关的写保护，覆盖 MS 版本字段、子对象身份及内部删除和原地标记。核对受管字段的写者、原值和新值，防止模板伪造删除意图。不阻止合法外部删 Pod 或 owner GC。无法验证的标记只触发隔离和事件，不授予删除权。

建议对兜底恢复发去重事件，例如 `RecoveryEvidenceMissing` 说明“接管后确认缺 rank 2，先前状态未知，按 RoleRecreate 重建该份 Role”。记录实际策略、作用域和缺员，不声称已证实外部故障。观测接管后补缺和重建次数、PG 重建、迟到超量和阻塞原因，不将事件用作恢复凭证。
