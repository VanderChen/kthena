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

- 新子对象保留 `modelserving.volcano.sh/{name,group-name,role,role-id,entry,revision,role-template-hash}` 中适用的键，增加同前缀的 `group-instance-id`、`role-instance-id` 和显式 `rank`。PG 写 MS、组名和 g。Role Service 写 g、r 和布局引用。新 Pod 的组名、role-id 使用包含非数字前缀的短串，例如 `m-gx7k2p`、`decode-rh4q9m`，Pod 形如 `m-gx7k2p-decode-rh4q9m-0`。实际短串初始取 12 位，例中省略。Pod 上的 Volcano TaskSpecKey 注解与 role-id 一致，保留[子组的 MatchLabelKeys](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L637-L663)。
- 命名函数统一服务于 Pod、PG、双 headless Service、hostname、ENTRY_ADDRESS 与清理。旧[名称校验](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L163-L189)按十进制宽度估算，不能直接追加长 ID。保持旧合法输入。新 group-name 与 PG 名超长时一起降为 `g-<完整组 ID>`，role-id 独立回退到 `r-<完整实例 ID>`。例如旧 55 字符 MS 名加单字母 Role 在三段单位数下恰好 63 个字符，不能再拼 12 位后缀。保留组内新增实例不能截断原组名。将超长新 Pod 名降为 `m-<完整路径的 128 位摘要>-<rank>`，为 discovery 名保留[现有短名回退](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/headless_service_plugin.go#L67-L106)。所有名称及标签独立验长。发起前检查同名对象、在途名及同组 role-id 唯一性。冲突且尚未有任何副作用时换一个 ID，有部分实体后冻结冲突范围，不重命名或接管异主。
- 只解码当前 MS UID 下的 Hash 实物。核对受保护的实例 ID、组名、Role、成员布局、rank 和 owner。只见序号对象、伪造标记或不同身份指向同名资源时隔离并报告，不派生新 ID，不按旧名字修补。另一个 MS 的对象即使模板相同也不计为本池实例。
- 插件运行后再次校验保留键。Hash 不能沿用[按数字判断资源](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2566-L2595)、从 role-id 反解角色、按[序号范围清孤儿](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/auxiliary_cleanup.go#L75-L144)等所有入口。本分支的分组、日志、binpack、历史、驱逐和状态使用同一解码器。缺失、重复 rank、混 owner、混实例、矛盾历史均不给健康信用，不能按模糊前缀删除。

### 1.1 从成员得到组布局

给每个 r 建立 `(g,role,r,实际历史,所需 rank 集,已见 UID 集,原地承诺)`。用实际历史解出 worker 数和模板，副本数量另取最新有效声明。先按身份分桶，再核对桶内一致性。标记与原地更新分别解释。除已证原地过渡外，同 r 出现不等价的成员配置走 Guard。不同 r 合法混版可以各自服务。

| 本轮需要决定的事 | 取值规则 |
| --- | --- |
| 补一个 rank | 延用该实例的布局，已提交原地操作按目的版补。rank 对应新 UID，不改变幸存者 |
| 将 Role 滚动切到 SG | 先结算原范围写。按每个在服 Role 的实际模板与 A、B 整体投影逐项比较。全部匹配一侧才归该侧，等价时合并。已知混版归 X，不完整且历史不可证归 Z。目标完整性另验数量和 rank |
| 保留组要增加一个完整实例 | 单一已应用组历史沿用该历史。混组中该 Role 的现存实例语义唯一时沿用其布局。缺整个 Role 或同名实例多版时，建议明确采用最新目标中该 Role 的模板，须核实历史、插件、依赖和 PG 兼容，否则阻塞该创建。新实例按自身历史记账，混组未齐前不得宣称完成 |
| 针对混组换版 | 按一份实际 g 计算健康、物理占用与盈余。无统一可验证源布局时禁用整组 InPlace。满足直接退出条件时无需先补，重建按根缺口选整份 A 或 B |

R-09 的同名 Role 原有 1A+1B，改为 SG 同时扩到三份。若父级仍保留，第三份按上表取 B，两种 LIST 次序都得到 1A+2B。原 A 缺 worker 仍按 A 补。若父级已能选退，两种次序都跳过补员。不得把任何一个 Pod 的 revision 当作整个组的来源。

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
| 本进程正替换唯一的 r，父 g 仍需保留 | 父级计 W，保留 g、p。子级按实际进度计费，补新 r。没有 PG 时也可依靠本进程的保留信息 |
| 本进程确认唯一 Pod 意外丢失 | None 按原 g、r、rank 补一个 Pod。RoleRecreate 保留 g、p 并换 r。ServingGroupRecreate 换 g 和 PG。沿用准入允许的策略组合 |
| PG 丢失但原组 Pod 还在 | 核实所有关联 Pod 均属于原 M、g 且仍需 PG，再以原组名修复 PG。新 PG UID 不继承旧删除意图 |
| 换主后只剩 p 或专用 Service，无法证明初建、换员还是退出尾声 | 不从辅助物推导整组故障或复活旧身份。确认无引用后清孤儿，再按最新缺口补新 g、新 r 和适用的 PG。已有其他组满足目标就只清理 |
| 原 g 的全部对象和进程内证据均消失 | 从当前缺口建新 g，不保证旧名字、DNS 或 PG UID。若仅 r 消失且其他成员仍能证明 g 存在，则保留 g |

**清孤儿的条件。** 核对 MS UID、控制器 owner、g、r、历史和对象 UID。实时复查同组 Pod、终止成员、已知未决写、组名引用、Service selector 和插件引用。任一项冲突或读取失败就等待。只清理本控制器拥有且已无用途的专用资源，先专用 Service 后 PG，删除附 UID 前提。共享 PG 只由父层处理。PG API 尚未同步或运行中失联时禁止猜测为空。无 PG 的安装不等待该 API。

同一进程和换主后的分支可能不同。例如首次创建 PG 成功后立即换主，若没有任何存活 Pod 或已知请求，新进程可能多创建一次 PG。接受这一成本。若清理期间或之后迟到的 Pod 才出现，先把实物计入占用。停止尚未发送的辅助物删除，已发出的清理请求先核销。核实 owner、g、r 和实际 UID 后按[新观察](state-machine.md)重新纳入清点，仍需该组时按原名补 PG，超额时走正常选退。不得把它加入新 g。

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

## 4. 创建、更新和恢复

- **创建。** 发起前在内存登记父身份、目标历史、确定名和占用。整组或实例只计一次。看到实体后由实物替代预约。创建失败或被最新目标淘汰时，停止未发请求并核清已发结果。只剩无用辅助物时直接清理，不必先补出一个无用 Pod。已有部分 Pod 的实例按 W 和预算处理。
- **请求超时。** 同一进程收到 2xx 仍需观察效果。超时保留占用，重试沿用确定名，AlreadyExists 先核对 owner、身份、rank 和版本。单次 404 或本地超时不能证明早先请求未生效。失租即停发。重启后先同步缓存和实时复核，无实物证据时不重放旧请求。已发出的 CREATE 仍可能晚到，短时出现额外副本。重算后停止新增并按盈余、依赖和可用预算收敛，不直接强删。
- **原地更新。** 依靠[已有 Pod 更新注解](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L62-L111)、真实容器状态、历史和原 UID 判断。可确定目的版时按[原地规则](rollout.md)续办。只剩互相矛盾的版本时隔离范围，不凭缺员强制覆盖。若记录随全部成员消失，按当前配额补缺。
- **缺员时先判断这个单元是否还需要保留。** 对任何版本，只有按[根机预演](state-machine.md)已选中安全退出、无未满足的依赖且没有未决写的单元，才跳过未发起的局部补员。按原有调量或滚动规则退出。若必须继续服务，按原策略修复必要成员，沿用实际应用的历史。若目标为零的过渡版仍是调用者的最后一个必要依赖，可按策略局部补员。策略只允许整单元重建又不能安全退出时，报告依赖阻塞，保留现有成员，不新建整份过渡版。既有退出、未知 CREATE 和已提交 Patch 先按原操作核清。不得因目标为零跳过退出预算或把未决请求当作已取消。
- 只在原单位被确认受损时走恢复。外部真实删除不等 grace。None 仅补真实缺员。RoleRecreate 删该实例全部原成员。ServingGroupRecreate 删整 g。局部修复用已应用布局，完整滚动单元退出后按最新配额选版。按[现有顺序](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L430-L456)沿用 [UnexpectedRestart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L212-L245)。InPlace 中先识别 Failed 与意外重启，再判断更新完成。普通路径先认 Ready，再对 Failed 或意外重启启动宽限。Pending 时 init 重试、已成功退出的 init 遗留计数和原地换镜像的预期重启不能触发恢复。纯 NotReady 只扣健康。−1 或 None 不主动清失败 Pod，0 立即评估，正数从本进程首次连续观察计时，恢复 Ready 取消，换主重新计时。到期重新核 UID、健康、策略及原地状态，不在定时回调中删。

### 4.1 以整次原地操作为单位计时

1. 首次 PATCH 前核准范围、源 UID、目的历史和健康预算。首个成功写入的 `modelserving.volcano.sh/inplace-update-state` 确立承诺。操作键取 MS UID、g、原 `groupUpdate` 所指范围（组或具体 r）和目的历史。每个原成员沿用同一 `startedAt`，更换策略或目标不改变键。旧记录时间不同取存活有效记录最早值，互斥目的版报冲突。按该起点和当前有效 `progressDeadlineSeconds` 计算期限。故障宽限另算，切主不得把原地开始时间改成接管时间。
2. 冻结本进程原成员和各自 rank 布局，按范围聚合补丁、容器镜像和重启证据。副本调量不扩大旧 PATCH 的 UID 集合。组内因局部恢复产生的新实例、无原地注解的替代 Pod 也参加完成检查。成员未齐时不能因剩余成员全成功而清空原标记。分批结清时保留至少一个有效标记至全范围核实，最后一个写入前重查。成功只说明本次操作完成，晋升另验最新目标。
3. 换主按仍存活的承诺、被保护身份、目的历史的 rank 布局和当前合法数量重新清点。原记录不包含历史副本数，不反推已消失的实例 ID。未标且仍为旧版的成员须重新核验身份、变更适用性并取得针对当前 UID 的许可才能继续，已按 B 创建者只核验。无存活承诺时按普通实物归约，不继承旧期限或删除权。
4. 用[Patch 输入表](state-machine.md)同时处理部分完成和期限。原失败成员按原策略处理，已删除 UID 不再触发恢复。替代 B 没有更新注解也不推迟期限。若仅替代者 Pending，仍需 B 时报告受阻，不循环重建。若 B 已被 C 淘汰，只有经过独立授权才能以整份换版退出。若所有原成员消失，转入普通缺口处理。

**组级承诺中改变子数量。** 同一进程和换主后使用同一完成判据。补丁权限按原 UID，rank 按承诺历史，组内各 Role 需要的实例数按最新合法数量。若仍保留该组，当前数量不足的完整实例由该组 I 提出 supply，按 B 新建并计入完成集合，不继承原补丁和超时删除权。该步骤是范围内的续办，须重验实际净缺口、PG 和依赖，不与独立子 Scale 重复申请。已有可执行整组退出时优先退出，不再增加 B。

明确缩减时对超出最新数量的子实例另提独立 Scale。仅在影响范围内的出网写均已核清时，才能按子层正常缩量规则选退，先扣父级影响并保留调用路径。退出首标确认后只取消对应原 UID 未发的补丁，等 T 清空后再验其余成员。该 Role 缩零时不反向补员。若该步骤移走最后一条组级原地标记，核销已发请求后，无论是否换主，都按其余实物重新归约，不再凭内存保留 I、旧期限或删除许可。若仍有证据，其他 Role 继续。整组清零优先走 clear。无合法数量时不猜旧数量、不凭缺员晋升，仍可核销有证据的写。例中 D 从 1 增到 2，即使原 D 已成功，也须等新增 D-B 真实 Ready 才结清这个组。

**复现轨迹。** SG 的 decode 成功，prefill 镜像不可用。到期后 RoleRecreate 只换 prefill，补 B。替代者仍 Pending 时整组保持 I，收到 C 后重新检查。N=1、U=1、S=0 且无其他冲突时，B 已无目标份额，可为 C 留 G 后退出。原 UID 全部核销后才能补 C。若 U=0、S=1，先建 C，C 未就绪时按普通退额等待。禁止把补 B 的失败报成 B 已完成。

## 5. 驱逐、权限与可观测性

[现有驱逐 ConfigMap](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L213-L301)只保存原有驱逐预约。启用时，根在授权前把有效预约、带标记的退出、终止和实际不可用按生效单元去重，webhook 也应按可见损失核算。不把普通发布、补建和批次进度写进去。未启用驱逐保护时无需为 Hash 建立此对象。进程间的读取和写入不是原子操作，同时驱逐和滚动仍有竞争窗口。看到额外损失即停发不安全动作。

**两路都必须保护预约归属。** [当前跟踪 ConfigMap 按 MS 名创建，owner 不同会重置数据](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L764-L834)。为兼容现有预约保留原名，但关闭自动改绑和清空。每次尝试先校验实时 MS UID、模式、Pod UID 与 controller owner，写入时还要校验 ConfigMap 的原 UID、owner 和 RV。发生冲突从头重读。若同名对象已属不同 UID，禁止更新、重置或删除它，返回可重试的拒绝和诊断，等旧对象 GC 或核实归属后处理。对旧对象还在清理的同名新 MS，可能暂时无法驱逐。迟到的旧请求不能覆盖新预约。此安全约束也适用于 Index。

Hash 在[重查可用性](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L494-L517)时按实际应用历史核齐必需成员。所有幸存者 Ready 仍可能缺 worker。此时不因幸存者就绪提前释放预约，预约到期也要独立计算真实损失。两组最低可用数为 1，若一组只剩 Ready 的 entry 且应有 worker，不能再放行另一健康组的新损失。

**驱逐请求仍检查目标 Pod。** 已不可用的组内，目标本身未 Ready 或已有同单元有效预约时沿用 EVI-05。没有预约的 Ready entry 继续检查余量。三组恰有两组可用且下限为二时，受损组的 Ready entry 拒绝，未就绪 worker 可放行。不能用组的 W 分类给所有成员一次性授权。

在 [开放 Hash 创建前](identity.md)建立独立于驱逐开关的写保护，覆盖 MS 版本字段、子对象身份及内部删除和原地标记。核对受管字段的写者、原值和新值，防止模板伪造删除意图。不阻止合法外部删 Pod 或 owner GC。无法验证的标记只触发隔离和事件，不授予删除权。

建议对可观察的退化恢复发去重事件，写明作用域、可用证据、保留或清理的资源与补建依据。例如 `RecoveryEvidenceMissing` 说明“只观察到缺员，按已应用版本补齐”。这不是判定曾发生故障。完全无痕的旧身份无法逐一报告。观测重启后的补缺次数、PG 重建、迟到超量和阻塞原因，不将事件用作恢复凭证。
