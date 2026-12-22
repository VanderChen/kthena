# 三 · 身份、生命周期与重启恢复

[总览](README.md) · [简化约束](constraints.md) · [兼容](identity.md) · [数量与预算](rollout.md) · [DFA](state-machine.md) · [验证](verification.md)

本章只适用于 Hash。Index 按[原身份契约](contract.md)独立管理已有工作负载。模式由不可变 spec 确定，与下述故障恢复证据分开处理。任何一方都不认领另一方的资源。

## 接到一次删除事件，先核对四种身份

假设控制器先收到一个 entry 的删除通知，随后又看到同名 entry 已经 Ready。要判断能否继续旧删除，建议先把证据写成两行。下表省略命名空间，所有名字和 UID 都是示意值。

| 时刻 | 根 UID | 组 ID | 实例 ID | rank | Pod UID | 能够说明什么 |
| --- | --- | --- | --- | ---: | --- | --- |
| 上次选退 | m1 | g7 | r9 | 0 | e1 | 许可只覆盖这次确定的原成员 |
| 随后观察 | m1 | g7 | r9 | 0 | e2 | 逻辑位置相同，实际对象已经替换。e1 的许可不再适用 |

把第二行的 r9 改成 r10，就变成一个新实例。若连 g7 也发生变化，组级 PG 和发现地址都要重新核对。若根 UID 已换成 m2，即使整个命名空间和所有可见名称都相同，旧 MS 的预约、补建和删除意图也不能赋予 m2 删除权。

审阅删除路径时建议反向追问。发出 DELETE 的客户端使用了哪个 UID 前提？这份 UID 从哪一轮进入原集合？换主后仍有什么实物能够证明？只要有一步只能回答“名字相同”，就应停止扩大删除范围。

## 1. 能定位、能区分代际、能重试

| 键 | 组成 | 生命周期 |
| --- | --- | --- |
| M | namespace、MS name、MS UID | 同名重建是新 M，旧事件不能改变新 M |
| g | M、group-instance-id | 整组替换换 g。只换 Role 时有保留依据则沿用 g |
| r | g、roleName、role-instance-id | 整 Role 实例替换换 r。仍能确定原实例时，补成员沿用 r |
| 成员 | r、rank、Pod UID | entry=0，worker=1…workerReplicas。rank 可复用，原 UID 的删除意图不可复用 |

模板 hash 只判等价，不能标识副本。为每个新 g、r 分配 128 位 ID，编码为 DNS 安全的小写 base32。分配器按已排序的计划顺序提供新 ID，分配结果是输入。DFA 和候选选择不依赖随机分支。请求前在内存中保留 ID 和确定名称，同一请求重试沿用原 ID。重启从存活资源读取，不能从缺口反推旧 ID。兼容 [#2126 的两级身份思路](https://github.com/volcano-sh/kthena/pull/2126)，不假设该 PR 已合入。

- 新子对象保留 `modelserving.volcano.sh/{name,group-name,role,role-id,entry,revision,role-template-hash}` 中适用的键，增加同前缀的 `group-instance-id`、`role-instance-id` 和显式 `rank`。PG 写 MS、组名和 g。Role Service 写 g、r 和布局引用。新 Pod 的组名、role-id 使用包含非数字前缀的短串，例如 `m-gx7k2p`、`decode-rh4q9m`，Pod 形如 `m-gx7k2p-decode-rh4q9m-0`。实际短串初始取 12 位，例中省略。Pod 上的 Volcano TaskSpecKey 注解与 role-id 一致，保留[子组的 MatchLabelKeys](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L637-L663)。
- 命名函数统一服务于 Pod、PG、双 headless Service、hostname、ENTRY_ADDRESS 与清理。旧[名称校验](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L163-L189)按十进制宽度估算，不能直接追加长 ID。保持旧合法输入。新 group-name 与 PG 名超长时一起降为 `g-<完整组 ID>`，role-id 独立回退到 `r-<完整实例 ID>`。例如旧 55 字符 MS 名加单字母 Role 在三段单位数下恰好 63 个字符，不能再拼 12 位后缀。保留组内新增实例不能截断原组名。将超长新 Pod 名降为 `m-<完整路径的 128 位摘要>-<rank>`，为 discovery 名保留[现有短名回退](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/headless_service_plugin.go#L67-L106)。所有名称及标签独立验长。发起前检查同名对象、在途名及同组 role-id 唯一性。冲突且尚未有任何副作用时换一个 ID，有部分实体后冻结冲突范围，不重命名或接管异主。
- 只解码当前 MS UID 下的 Hash 实物。核对受保护的实例 ID、组名、Role、成员布局、rank 和 owner。只见序号对象、伪造标记或不同身份指向同名资源时隔离并报告，不派生新 ID，不按旧名字修补。另一个 MS 的对象即使模板相同也不计为本池实例。
- 插件运行后再次校验保留键。Hash 不能沿用[按数字判断资源](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2566-L2595)、从 role-id 反解角色、按[序号范围清孤儿](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/auxiliary_cleanup.go#L75-L144)等所有入口。分组、历史、驱逐和状态需要对同一身份达成一致。候选并列时的装箱问题另见 [ROL-08](contract.md#rol--两层策略与分区)。缺失、重复 rank、混 owner、混实例、矛盾历史均不给健康信用，不能按模糊前缀删除。

### 1.1 从成员得到组布局（受[约束 C1](constraints.md#c1--创建时确定替换的单位)简化）

给每个 r 建立 `(g,role,r,实际历史,所需 rank 集,已见 UID 集,原地承诺)`。用实际历史解出 worker 数和模板，副本数量另取最新有效声明。先按身份分桶，再核对桶内一致性。标记与原地更新分别解释。除已证原地过渡外，同 r 出现不等价的成员配置走 Guard。不同 r 在 `RoleRollingUpdate` 下合法混版可以各自服务。由于[约束 C1](constraints.md#c1--创建时确定替换的单位)规定 Hash 模式下 `rolloutStrategy.type` 创建后不可变，**不再存在运行期从 Role 模式切换到 SG 模式产生的异质混组布局推断**。

| 本轮需要决定的事 | 取值规则 |
| --- | --- |
| 补一个 rank | 延用该实例的已应用布局；已提交原地操作按目的版 B 补。rank 对应新 UID，不改变幸存者 |
| `ServingGroupRollingUpdate` 保留组扩充实例 | 组内所有实例共享该组唯一的已应用组历史（无跨模式混版），新增实例沿用该组历史；若父组获判 `FATE_DISPENSABLE`，或扩充的正是 `Patch(I)` 中打补丁的 Role（[约束 C5](constraints.md#c5--原地更新期间冻结多大范围)），不发起子扩充 |
| `RoleRollingUpdate` 保留组扩充实例 | 各 Role 池独立按自身的[本轮份额](rollout.md#13-发布中的本轮份额)缺口决定新实例历史（029；`1e8a1a24` 按终点份额 D），彼此互不借用；不从任意首个 Pod 推断整组历史 |
| 异常存量历史矛盾 | 若绕过准入导致 SG 模式下同一组内出现不等价成员历史，按身份/历史矛盾隔离（`Guard`）并禁用整组 InPlace，不凭 LIST 顺序猜测模板 |

## 2. 跨重启的恢复边界

控制器只对能核实的事实采取行动。[#2148](https://github.com/volcano-sh/kthena/issues/2148) 中讨论的离线缺员采用退化处理。**观察到缺口可以补缺，仅凭缺口不能触发 RoleRecreate 或 ServingGroupRecreate。** 不引入新的持久化操作日志、逐成员状态表或专用的单 Pod 完成标记。

| 信息 | 保存位置 | 重启后做什么 |
| --- | --- | --- |
| 模式、稳定和目标版本、单独完成的 Role 基线 | MS spec、受管版本元数据、status 和 ControllerRevision | 核验 UID、不可变模式和本对象版本历史。不能误把未完成的版本当稳定版 |
| 对象身份、已应用版本、主动删除意图、原地更新进度 | 存活资源上的身份字段、绑定原 UID 的 Pod 删除标记和原地更新注解 | 按实际 UID 逐项核实。已有驱逐跟踪只用于驱逐 |
| 分层队列、初建预期、待补许可、冻结的候选集合、超时请求、故障宽限起点 | 当前进程内存 | 换主后丢弃。等待缓存同步，再按实物和现行 spec 重算。故障宽限从本进程重新观察开始 |

### 2.1 保留案例 · 两条历史，相同的实物

同一个 MS 期望一组，组内一个实例应有 entry、worker-1、worker-2。恢复策略为 ServingGroupRecreate。重启后实物只剩 entry 和 worker-1，二者身份和历史可信，均无删除标记。

| 实际历史 | 新进程能够证明什么 | 唯一决定 |
| --- | --- | --- |
| 首次创建只完成了两个 Pod | worker-2 缺失 | 按原 r 和已应用布局补这个 rank |
| 曾经建齐，worker-2 在控制器离线时被删 | 仍然只能证明 worker-2 缺失 | 同样只补这个 rank，保留两个原 UID。接受本次没有触发整组重建 |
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
| 本进程正替换唯一的 r，父 g 仍需保留 | 父级计 W，保留 g、p，子级补新 r。若没有受控换员或已确认意外丢失的证据，零成员时要继续检查下列分支 |
| 本进程确认唯一 Pod 意外丢失 | 因 `Unit` 守卫中 `loss` 优先于 `tail / absent`，精确命中 `Lost`：None 按原 g、r、rank 补一个 Pod；RoleRecreate 保留 g、p 并换 r；ServingGroupRecreate 换 g 和 PG。沿用准入允许的策略组合 |
| PG 丢失但原组 Pod 还在 | 核实所有关联 Pod 均属于原 M、g 且仍需 PG，再以原组名修复 PG。新 PG UID 不继承旧删除意图 |
| 换主后只剩 p 或专用 Service，无法证明初建、换员还是退出尾声 | 不从辅助物推导整组故障或复活旧身份。确认无引用后清孤儿，再按最新缺口补新 g、新 r 和适用的 PG。已有其他组满足目标就只清理 |
| 原 g 的全部对象和进程内证据均消失 | 从当前缺口建新 g，不保证旧名字、DNS 或 PG UID。若仅 r 消失且其他成员仍能证明 g 存在，则保留 g |

**清孤儿的条件。** 核对 MS UID、控制器 owner、g、r、历史和对象 UID。实时复查同组 Pod、终止成员、已知未决写、组名引用、Service selector 和插件引用。任一项冲突或读取失败就等待。只清理本控制器拥有且已无用途的专用资源，先专用 Service 后 PG，删除附 UID 前提。共享 PG 只由父层处理。PG API 尚未同步或运行中失联时禁止猜测为空。无 PG 的安装不等待该 API。

同一进程和换主后的分支可能不同。例如首次创建 PG 成功后立即换主，若没有任何存活 Pod 或已知请求，新进程可能多创建一次 PG。接受这一成本。若清理期间或之后迟到的未标记 Pod 才出现，按[epoch 代际交接规则](state-machine.md)处理：退场机 `(id, k)` 进入 `SealGuard`，停止尚未发送的新辅助物删除，先把迟到 Pod 按 UID 去重计入物理占用（不计入 `R`），继续结清 `(id, k)` 冻结的 `S_marked` 与已发清理请求，完成后经 `absent → Gone` 永久终结；父键随即以 `(id, k+1)` 从 `Scan` 启动新机接管幸存 Pod，仍需该组时按原名补 PG，超额时走正常选退，绝不复活旧 epoch 或将其加入新 g。

### 2.3 唯一的 Pod 消失，四种可复查的结果

实际复验把变量减到最少。一个 Hash MS，一组，一份 decode，只有一个 entry，没有 worker，使用 Volcano。等待 Pod Ready 后记下 Pod UID、两个实例 ID 标签和 PG UID，再删除入口。前三次控制器持续运行，最后一次先停写者，删除入口并确认 PG 仍在，再重启写者。四次都出现了一个新的 Pod UID。

| 观察条件和恢复策略 | 组 ID | Role 实例 ID | PG UID | 为什么 |
| --- | --- | --- | --- | --- |
| 在线，`None` | 保留 | 保留 | 保留 | 知道缺的是原实例的 rank 0，按原布局补回 |
| 在线，`RoleRecreate` | 保留 | 改变 | 保留 | 替换实例时可以证明父组仍需保留 |
| 在线，`ServingGroupRecreate` | 改变 | 改变 | 改变 | 恢复边界覆盖整个组 |
| 停机期间删除，`None` | 改变 | 改变 | 改变 | 重启后孤立 PG 无法证明原实例成员，核对无引用后清理，按当前缺口重建 |

最后一行的关键是**所有成员都消失了**。若仍有带可信身份和历史的 worker，组和实例可由它定位，恢复边界会不同。若换主时有原 UID 的删除标记，又要按下一节先履行已经承诺的退出。PG 名复用也不能说明是原 PG，复验应比较 `metadata.uid`。

[最后一个 Pod 的 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L312-L348)和[Gang 恢复 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L349-L438)覆盖相邻路径。上表来自独立的 v1.35.0 对照，具体控制条件见[验证章节](verification.md)。

## 3. 只续办可证明的删除

[基线只在进程内冻结原 Pod UID](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/pod_deletion_targets.go#L34-L49)。025 的 REC-03 用两个键表达范围和目标。028 按 027 已有编码 `modelserving.volcano.sh/deletion-target=<MS UID>/<Pod UID>/<role 或 group>` 读取。组、Role、实例、rank 另核对受保护身份和 owner。两种表述只对应一项删除意图，不引入第二套可独立授权的键。Hash 禁止按 Index 名字或保护前的同名注解续删，模板和插件不得注入或传播标记。标记是对应 **Pod UID** 的删除意图。仅凭相同组名、实例名或范围值不能扩大它。

| 观察点 | 当前进程 | 换主或重启后 |
| --- | --- | --- |
| 尚未成功写入任何标记 | 核对当前 spec、预算、驱逐和原成员。首个标记明确拒绝就重算。回执不明先锁范围、预扣一次损失并核查 | 没有标记就没有可续删的 UID。重新判断本轮需求 |
| 首个标记成功，原集合只标了一部分 | 冻结本次选定的原 UID 集合，继续标齐仍存活的原成员，全部核实后才发 DELETE。不得追加新 UID | 只续删仍有合法标记的原 UID。未标记的兄弟保留，共享 PG 不动。部分退出按 W 计，缺员待标记清完后重算 |
| 当前范围内所有剩余成员均有合法同范围标记 | 整单元按 T 占物理空间，按原 UID 删除 | 重新核对每一个存活 UID 和范围。仅在整个单元都可证明退出时按 T 计。子 r 全退不能据此删除父 g |
| 原 UID 已消失，或同名对象 UID 已变 | 旧 UID 的删除完成。新对象独立观察 | 不继承旧标记、旧事件或旧授权。按当前历史和缺口判断是否要补 |

**部分标记示例。** 原 r 包含 entry 和一个 worker。只标了 entry 就换主，worker 没有标记。新进程在本次续办中只删原 entry，等待原 UID 消失，按仍存活的 worker 确定 r 的实际布局。若仍需这个 r，就补 entry，worker UID 保持不变。若新目标要求缩量，必须重新选退和授权。即使切到 None 或调高 P，已标记的原 UID 仍需完成删除。

根每次只授权一个有界批次。同一进程从首标成功开始先扣一次整个选定范围的损失，不重复计算子成员。首标回执未知时保守锁定并核对，未证实退出前不借出空间。所有 DELETE 带原 UID 前提。标记和原地 PATCH 同时核对 UID 与 resourceVersion。旧进程已发出的 PATCH 仍可能在新进程授权其他操作后生效，导致暂时超出 U 或偏差。发现迟到标记或原地更新时立即重算损失，暂停新增不安全动作，不保证跨进程严格维持可用下限。控制器自身导致的删除、旧 UID 的迟到事件和正常缩量不得再次触发故障恢复。并发到达的外部损失单独核算。

### 一个真实请求需要哪些条件

以作用域 `role`、根 UID 为 m1、入口 UID 为 e1 为例，Pod 上的单个 `modelserving.volcano.sh/deletion-target` 注解值为 `m1/e1/role`。组 ID、Role 实例 ID 和 rank 仍要从受保护字段核对。这里有三道独立检查。

1. [写首个标记](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L40-L64)时在 PATCH 元数据中附上 UID 和 `resourceVersion`。控制器刚读过的 Pod 若已被替换，不能继续按原先决策写。
2. [登记退出](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L83-L147)时固定原集合。若请求超时，保留同一份未决意图。不能扩大到重试时新看见的 UID。
3. [续办](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L157-L176)时先核对原 UID 应有的标记。需要补标就先补标。标记已确认后 DELETE 仍携带 UID 和资源版本前提。即使 API 接受删除，原 UID 仍在时也占物理空间。

具体代次如何结束，参看[迟到的 Pod 属于哪一次退出](state-machine.md#迟到的-pod-属于哪一次退出)。

## 4. 创建、更新和恢复

- **创建。** 发起前在内存登记父身份、目标历史、确定名和占用。整组或实例只计一次。看到实体后由实物替代预约。创建失败或被最新目标淘汰时，停止未发请求并核清已发结果。只剩无用辅助物时直接清理，不必先补出一个无用 Pod。已有部分 Pod 的实例按 W 和预算处理。CREATE 返回 400、403 或 422 时，按[数量章 3.2](rollout.md#32-创建被明确拒绝)只阻塞该池的该版本，其他动作继续（029 设计修订）。
- **请求超时。** 同一进程收到 2xx 仍需观察效果。超时保留占用，重试沿用确定名，AlreadyExists 先核对 owner、身份、rank 和版本。单次 404 或本地超时不能证明早先请求未生效。失租即停发。重启后先同步缓存和实时复核，无实物证据时不重放旧请求。已发出的 CREATE 仍可能晚到，短时出现额外副本。重算后停止新增并按盈余、依赖和可用预算收敛，不直接强删。
- **原地更新。** 依靠[已有 Pod 更新注解](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L62-L111)、真实容器状态、历史和原 UID 判断。可确定目的版时按[原地规则](rollout.md)续办。只剩互相矛盾的版本时隔离范围，不凭缺员强制覆盖。若记录随全部成员消失，按当前[本轮份额](rollout.md#13-发布中的本轮份额)补缺。
- **缺员时先看父组命运再决定是否补员。** 按 Phase 2 命运划分（[内部状态机](state-machine.md)），当父组获判 `FATE_EXITING` 或 `FATE_DISPENSABLE`（已具备直接安全退出条件且本轮换版确实能退到，含 `U > 0 && S > 0` 场景）时，跳过未发起的旧版子扩缩与非依赖关键局部补员，按原有调量或滚动规则推进。若父组获判 `FATE_RETAINED`（含新版建不出来、这一轮退不掉的旧组），按原策略修复必要成员，沿用实际应用的历史。若目标为零的过渡版仍是调用者的最后一个必要依赖，可按策略局部补员。策略只允许整单元重建又不能安全退出时，报告依赖阻塞，保留现有成员，不新建整份过渡版。既有退出、未知 CREATE 和已提交 Patch 先按原操作核清。不得因目标为零跳过退出预算或把未决请求当作已取消。
- 只在原单位被确认受损时走恢复。外部真实删除不等 grace。None 仅补真实缺员。RoleRecreate 删该实例全部原成员。ServingGroupRecreate 删整 g。局部修复用已应用布局，完整滚动单元退出后按最新[本轮份额](rollout.md#13-发布中的本轮份额)选版。按[现有顺序](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L430-L456)沿用 [UnexpectedRestart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L212-L245)。InPlace 中先识别 Failed 与意外重启，再判断更新完成。普通路径先认 Ready，再对 Failed 或意外重启启动宽限。Pending 时 init 重试、已成功退出的 init 遗留计数和原地换镜像的预期重启不能触发恢复。纯 NotReady 只扣健康。−1 或 None 不主动清失败 Pod，0 立即评估，正数从本进程首次连续观察计时，恢复 Ready 取消，换主重新计时。到期重新核 UID、健康、策略及原地状态，不在定时回调中删。

### 4.1 以整次原地操作为单位计时（受[约束 C5](constraints.md#c5--原地更新期间冻结多大范围)简化）

1. 首次 PATCH 前核准范围、源 UID、目的历史和健康预算。首个成功写入的 `modelserving.volcano.sh/inplace-update-state` 确立承诺。操作键取 MS UID、g、原 `groupUpdate` 所指范围（组或具体 r）和目的历史。每个原成员沿用同一 `startedAt`，更换策略或目标不改变键。旧记录时间不同取存活有效记录最早值，互斥目的版报冲突。按该起点和当前有效 `progressDeadlineSeconds` 计算期限。故障宽限另算，切主不得把原地开始时间改成接管时间。
2. 按已承诺版的成员布局和原作用域数量判断缺口，按范围聚合补丁、容器镜像和重启证据。**按[简化约束 C5](constraints.md#c5--原地更新期间冻结多大范围)，当单元 `u` 处于 `Patch(I)` 期间，只暂缓给 `u` 中正在打补丁的 Role 加成员。** 缩容随时执行，缩掉的原成员从记录移除、不重建，之后按缩过的数量判断缺口。`u` 的其他 Role 和其他组照常扩缩（029 设计修订，`1e8a1a24` 仍冻结整个单元内部的扩缩）。组级记录保留各 Role 数量、版本和起点。每笔补丁绑定当时的 UID 和资源版本，跨轮按现存成员重算。退出才需要一个只减不增的 UID 集合。组内因局部故障恢复产生的新实例、无原地注解的替代 Pod 也参加完成检查。成员未齐时不能因剩余成员全成功而清空原标记。分批结清时保留至少一个有效标记至全范围核实，最后一个写入前重查。成功只说明本次操作完成，退出 `Patch` 后下一轮立即按最新 Role 副本数补上暂缓的扩容，晋升另验最新目标。
3. 换主按仍存活的承诺、被保护身份、目的历史的 rank 布局重新清点。原记录不包含历史副本数，不反推已消失的实例 ID。未标且仍为旧版的成员（且 B 仍为目标所需）须重新核验身份、变更适用性并取得针对当前 UID 的许可才能继续 `patch_next`，已按 B 创建者只核验。无存活承诺时按普通实物归约，不继承旧期限或删除权。
4. 用[8 规则 Patch 归约表](state-machine.md)统一处理完成、过时淘汰、故障恢复与期限。B 仍需时，原失败成员经 `fault` 走 `Repair` 处理，已删除 UID 不再触发恢复，仅替代者 Pending 且超期时走 `overdue` 报 `InPlaceRecoveryBlocked`，不循环重建。若 B 已被 C 或回退淘汰（`C[B] > D[B]`），绝不再为 B 补员或打补丁：未满足退出安全门时经 `hold_obsolete` 让出根机去建 C；满足 Gate A（`sum(R) >= N`）或 Gate B（到期/切 Recreate 且通过独立预算/依赖/G 核验，**适用于 `None / -1`**）时经 `exit_obsolete` 走 `Scale / Roll` 退出。若所有原成员消失，转入普通缺口处理。

**复现轨迹。** SG 的 decode 成功，prefill 镜像不可用。到期后 RoleRecreate 经 `Patch.fault → Repair` 只换 prefill 并按承诺版补 B。替代者仍 Pending 时整组保持 I，收到 C 后 `C[B] > D[B]`：① 若 `U=0, S=1`，`Patch` 返回 `hold_obsolete` 主动让出根机，根机立刻执行 `Roll(CREATE C)`；待 C Ready 后满足 Gate A（`sum(R) >= N`），经 `exit_obsolete` 退出坏 B；② 若 `N=1, U=1, S=0` 且期限已到（或已切 Recreate），无论恢复策略是否为 `None / -1`，均满足 Gate B 为 C 留 `G` 后经 `exit_obsolete` 退出坏 B，原 UID 核销后再补 C。禁止把补 B 的失败报成 B 已完成。

## 5. 驱逐、权限与可观测性

[现有驱逐 ConfigMap](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L213-L301)只保存原有驱逐预约。启用时，根在授权前把有效预约、带标记的退出、终止和实际不可用按生效单元去重，webhook 也应按可见损失核算。不把普通发布、补建和批次进度写进去。未启用驱逐保护时无需为 Hash 建立此对象。进程间的读取和写入不是原子操作，同时驱逐和滚动仍有竞争窗口。看到额外损失即停发不安全动作。

**两路都必须保护预约归属。** [当前跟踪 ConfigMap 按 MS 名创建，owner 不同会重置数据](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L764-L834)。为兼容现有预约保留原名，但关闭自动改绑和清空。每次尝试先校验实时 MS UID、模式、Pod UID 与 controller owner，写入时还要校验 ConfigMap 的原 UID、owner 和 RV。发生冲突从头重读。若同名对象已属不同 UID，禁止更新、重置或删除它，返回可重试的拒绝和诊断，等旧对象 GC 或核实归属后处理。对旧对象还在清理的同名新 MS，可能暂时无法驱逐。迟到的旧请求不能覆盖新预约。此安全约束也适用于 Index。

Hash 在[重查可用性](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L494-L517)时按实际应用历史核齐必需成员。所有幸存者 Ready 仍可能缺 worker。此时不因幸存者就绪提前释放预约，预约到期也要独立计算真实损失。两组最低可用数为 1，若一组只剩 Ready 的 entry 且应有 worker，不能再放行另一健康组的新损失。

**驱逐请求仍检查目标 Pod。** 已不可用的组内，目标本身未 Ready 或已有同单元有效预约时沿用 EVI-05。没有预约的 Ready entry 继续检查余量。三组恰有两组可用且下限为二时，受损组的 Ready entry 拒绝，未就绪 worker 可放行。不能用组的 W 分类给所有成员一次性授权。

在 [开放 Hash 创建前](identity.md)建立独立于驱逐开关的写保护，覆盖 MS 版本字段、子对象身份及内部删除和原地标记。核对受管字段的写者、原值和新值，防止模板伪造删除意图。不阻止合法外部删 Pod 或 owner GC。无法验证的标记只触发隔离和事件，不授予删除权。

### 需要单独审议的 Index 兼容差异

上面的异主预约隔离是设计目标。开发提交仍保留一处旧行为。设一个 MS 被删除，同名新 MS 在旧驱逐 ConfigMap 回收前创建。若前后任一方是 Hash，实测会拒绝使用旧预约，待回收后重试。若两边都是 Index，[旧兼容测试](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/eviction_handler_test.go#L725-L769)要求可重绑特定非 controller 预约，[当前处理](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/eviction_handler.go#L811-L844)仍保留该路径。旧 ConfigMap 已排定的回收可能带走新预约。

审阅时请把这项差异与驱逐预演分开。两种身份的预演都应运行可用性检查，同时不创建或更新预约。实际驱逐仍可能产生预约。预演通过无法证明同名重建期间旧预约的归属安全。若要收紧纯 Index 的兼容行为，需要对原契约另作决定。

建议对可观察的退化恢复发去重事件，写明作用域、可用证据、保留或清理的资源与补建依据。例如 `RecoveryEvidenceMissing` 说明“只观察到缺员，按已应用版本补齐”。这不是判定曾发生故障。完全无痕的旧身份无法逐一报告。观测重启后的补缺次数、PG 重建、迟到超量和阻塞原因，不将事件用作恢复凭证。
