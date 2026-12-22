# ModelServing 控制器详细设计

[提案](README.md) · [简化约束](constraints.md) · [代码级实现](implementation.md) · [状态](states.md) · [字段契约](contract.md) · [场景契约](scenarios.md) · [简化评估](simplification.md) · [决策记录](decisions.md)

## 为什么要把决定收回到 MS

一次更新把 A 换成 B，同时把每组的 decode 从一份改为两份。组内观察者看到少了一份，组外观察者看到旧 A 已经可以退出。两者掌握的信息各自正确，若各自发起请求，就可能刚给 A 加完昂贵的实例，又把 A 整组删除。另一个更危险的例子是两个组各自看到只剩一份健康余量，各自选择退出，最终使用了两次同一份额度。

需要在**一份观察结果上决定哪些组会留下，再分配共享容量**。这就是同一 MS 单飞的理由。一个根 worker 从队列取出这个对象直到交还，本轮最多批准一类业务动作。它可以一次批准多个独立实例，也可以一个都不批准。同一服务中，某个 Pod 等待 Ready 或 finalizer，不需要让 worker 一直阻塞。外部变化会使根重新入队。

### 读图时区分三个阶段和七个步骤

| 一轮内的步骤 | 读取什么，或者得到什么 | 可以对外做什么 |
| --- | --- | --- |
| 0 入口核验 | namespace/name、缓存和实时的 MS UID、模式、写保护 | 选中一条路径。发现删除、身份失效或不可信时停止 |
| 1 观察资源 | 成员 UID、版本历史、PG、Service、驱逐预约、请求回执 | 读取并核对证据。读取失败不能当作空清单 |
| 2 自底向上计算 | 从 rank 到实例，从实例到 Role 池，再到组和根的容量 | 得到每个范围的健康、占位、承诺和缺口 |
| 3 自顶向下划分 | 根按共享预算判断每个组的命运 | 确定子层能否提出新动作，仍未取得写权限 |
| 4 选择和模拟 | 合法候选、上次真正发过的动作类别、共享资源 | 选定同一业务类别的安全前缀，不把模拟结果当实物 |
| 5 核验与提交 | 当前根、相关 Pod 的 UID 和资源版本、预约、剩余额度 | 可发送该批次中通过核验的请求，每个结果分开记录 |
| 6 状态与唤醒 | 可信观察、明确结果、仍需等待的条件 | 写必要状态，安排下一次观察。失败由队列退避 |

步骤 1、2 合为 **Phase 1 观察**，步骤 3 是 **Phase 2 划分**，步骤 4、5 是 **Phase 3 授权和提交**。0 和 6 是入口与收尾。若目标 ControllerRevision 尚未绑定，根只处理这次绑定，下一轮才规划副本。若必须先核实不确定的写，不能照常拿那份额度分配新工作。详细分支见[代码路径](implementation.md)。

后文用 Q0–Q3 表达职责，使用 `M` 代表由 UID 确定的一代 MS。表中的接口是设计抽象。文中旧入口链接固定在 [a8e74f66](https://github.com/volcano-sh/kthena/tree/a8e74f66063ed0e679f0800dc69d3023e9d26a83)，具体落地可与 [1e8a1a24 的调谐主流程](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L139-L210)对照。

## 1. 一个入口，两套独立的 reconcile

一个 ModelServing（MS）管理零到多个 ServingGroup（SG）。每个 SG 包含多个命名 Role，每个 Role 可以有多个实例。一个实例包含一个 entry 和 W 个 worker，rank 依次为 0…W。g 指逻辑组身份，r 指逻辑实例身份。g 和 r 只在所属父级内有意义，身份先绑定 MS UID。

```text
ModelServing ── owner ──► Pod、PodGroup、受管 Service、ControllerRevision
     │
     └── 控制器内的观察结果
         ├── g1
         │   ├── prefill ── r1 ── entry + worker
         │   └── decode  ── r2、r3
         └── g2 ── …
```

**一次分派决定整次根调用。** 逻辑身份是 `(namespace, name, MS UID)`。实际队列用 namespace/name 去重。[syncModelServing](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L754-L778) 先从 lister 取缓存对象，再按 `spec.replicaIdentity` 的有效值决定进入哪个实现。缺省和 Index 继续旧流程。未知非空值返回错误。Hash 才会在 [reconcileHash](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L73-L110) 开始时额外 GET 核对 UID。每次根调用只选择一条路径。

### 当前实现的边界

**下面的伪代码和职责表表示目标架构。** 028 重点落实 Hash 根的单写授权。不能由同一个分派入口推断 Index 的所有业务写都已搬进队列。评审者可以沿以下三个入口确认仍保留的 Index 行为。

| 事件 | Index 现有路径 | 核对 Hash 时应追踪什么 |
| --- | --- | --- |
| MS 更新 | [回调中清理 PG](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L348-L365) | 旧计划变脏，下一轮核对真实引用后才清理 |
| Pod 删除 | [事件处理](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L537-L585)和[按策略删除组或实例](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L2471-L2495) | 登记丢失证据，由根判断是否恢复、保留或退出 |
| 故障宽限到期 | [回调仍可直接请求删除](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L2427-L2463) | 到期唤醒调谐，按最新观察重验策略、成员和授权 |

现在可以分开审两个问题。一是同一次根调用会不会让两条实现都处理同一个对象。二是某一身份是否仍有队列外的写入。前者靠分派保证，后者须逐条检查回调。

```text
Reconcile(key, facts):
    ms, guard = ReadAndFence(key)
    if guard == Stop: return ForgetOldUID(key)
    if guard == Hold: return ReportAndRecheck(key, facts)

    switch ms.spec.replicaIdentity:
      absent, Index: return index.Reconcile(ms, facts)
      Hash:          return hash.Reconcile(ms, facts)
      default:       return ReportAndRecheck(key, facts)
```

[分派表](state-machine.md)只读取本轮事实，不保存模式状态。`Stop` 结束原 UID 本轮工作，`Hold` 保留脏事实并安排重查。Q0 不判断对象是否新建，不决定版本、预算和恢复动作。只有被选中的分支解析自己的子对象、历史和回执。分支失败后只重排该 UID，绝不尝试另一分支。

**创建校验和日常分派各做一次判断。** 准入层在创建 MS 时校验声明，在更新时比较前后有效值。Q0 每轮使用已存储的当前字段。模板发布、新增 SG、补建 Pod、缩零再扩、重启后首次观察都不构成 MS 创建。`replicaIdentity` 不进入两个 reconcile 的业务条件。

删除时间戳出现后停止发新业务请求，保留原 owner GC 语义。同名的新 MS 复用队列中的名字，使用独立的 UID 状态。网络回执绑定原 UID、原分支和操作身份。重试一律重新进 Q0。

| 责任 | 共用 | Index | Hash |
| --- | --- | --- | --- |
| 接收与并发 | 一组 informer、owner UID 索引、不可变原始事件、根排队和单飞、租约与失效通知 | 将事实送入旧数据结构，消费旧宽限与重试 | Q1–Q3 只保存本分支子工作，按层汇总 |
| 规划 | 可共用纯模板规范化和无状态工具 | 原序号保护、填洞、临时副本、恢复、协调和限额 | 版本份数、预算、依赖、执行和回执均由 Hash 管理 |
| 副作用 | 客户端、身份及 UID/RV 安全检查、通用观测设施 | 原命名、插件、PG、Service、状态、历史和 selector | 新 ID、单元生命周期、保护标记、独立状态投影、代表选择 |
| 进程内状态 | 只共享入口及生命周期所需的键和原始事实 | 独立的缓存、动作和退避数据 | 独立的快照、预算、候选、预期和批次 |

### 1.1 Index 的兼容边界与后续接线目标

以下五项描述统一入口应达到的边界。对照上表审阅 Index 时，要区分保留的旧处理流程和将来迁移回调所需的约束。

1. 保留[现有调谐主干](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L741-L815)和序号业务规则。将启动全量扫描、新旧对象更新、Pod tombstone、宽限到期等输入先交给 Q0。不能在登记 watch 时给两套 handler 各自放行。原始事件保留旧新快照、学习到的时间和 UID，不能只存一个“有变化”的位。
2. 把[更新时的 PG 清理和 Pod 回调](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L301-L534)、[宽限后的删除](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2297-L2440)等副作用移到 Index 分支内部。按原事件次序重放必要事实，做 UID、当前状态和宽限核验，再调用原路径。锁外超时只送到期事实，清理必须检查 owner 和删除前提，禁止[仅按 MS 名清 PG](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L417-L449)。核实原 UID 后才允许插件、历史 GC、status 或子对象写入。
3. 旧缓存[按名字索引](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/datastore/store.go#L54-L78)，[旧根删除](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L350-L367)也需核对代际。在 Index 内按 MS UID 隔离缓存、宽限和待办，Stop 只能取消、回收本代。失租再获选时使用新的本地任期，旧任期的回执不能在新任期登记许可。
4. 保留原分区、临时位、协调进度、恢复策略和状态含义。接线改变时序，须通过相同事件序列对比和实机回归。不得为复用 Hash 的执行器改变旧逻辑。**不要求 Index 满足 Hash 的一轮一类、按份数主动回滚或新状态互斥承诺。**
5. 单独的驱逐准入按实时 MS 身份选本分支的计数和预约解释。共用入口可做语法和权限校验，不得从准入发起任何一套业务 reconcile。控制器只通过 Q0 接收预约变化。两路受[预约 UID 保护](lifecycle.md)约束。计数、状态、插件和清理逻辑禁止互相兜底。

### 1.2 Hash 内部的职责

下面各节仅展开 `hash.Reconcile`。两种滚动粒度共用一套数量计算。整组滚动只在根的 SG 池换版。Role 滚动只在每个保留组的同名 Role 池换版。父组扩缩和子实例调量仍须执行，不借非生效层的滚动预算。两层规划和根授权都不需要读取 Index 规划结果。

| 责任 | 唯一负责者 | 必须拒绝的越界行为 |
| --- | --- | --- |
| Watch、回执、到期、租约 | 事件入口 | 回调和定时器不得增删资源、结算预算或写 status |
| 编制观察快照 | 每个 MS 的根 worker | 把缓存未同步、列举失败、身份冲突当成副本缺失 |
| 提出候选 | 组、Role、实例的纯计算函数 | 子层自行授权或自行重试过时的计划 |
| 选择批次、扣减预算 | 根 worker | 分组独立取用同一份父级额度，或调量和新滚动同轮发起 |
| 执行网络操作 | 受限并发执行器，通过 Kubernetes 客户端和插件 | 自行更换 UID、扩大删除范围、追加新候选或等待 Ready |
| 合并结果、投影条件 | 根 worker | 将请求已受理当成成员已存在、已消失或已 Ready |
| 同步驱逐准入 | 既有 webhook | 在准入请求中直接发起滚动或故障恢复 |

## 2. 事实、索引和无序身份

| 结构 | 键 / 重要字段 | 保存范围与失效条件 |
| --- | --- | --- |
| OwnerIndex | namespace/name → MS UID，子对象的 controller UID → 对象引用 | informer 索引。名称复用必须比 UID，旧根和新根分别结算 |
| Dirty | M → g → role → r → rank，原 Pod UID、事件序号、到期项 | 同 MS 合并，两轮交换。已被新 Add 覆盖的旧 Delete 仍保留 UID 供核验 |
| Snapshot | MS UID、generation、resourceVersion、模式、当前历史、稳定历史、实际对象、有效预约 | 每轮只读。禁止原地改变 informer 返回对象。不同资源没有跨对象快照隔离 |
| Pool | 生效层、父键、N/P/U/S、各版本 R/W/Q/I/T/G、Z、依赖、可用性 | 每个范围单独记。每次授权先在副本上模拟，批次内不得重复支出 |
| Plan | 动作类、范围、目标模板、源 UID 集合、具体名称、前提、占用变化、步骤 | 一次根派发。未提交动作在关联事实或租约变化时放弃 |
| Expected / Receipt | 父键、确定名或原 UID、请求种类、返回结果、下一次检查点 | 进程内。API 响应和 informer 两条通道按身份合并，换主不恢复无证据预期 |

Pod、PG 和 Service 的并集保留零 Pod 候选。完整实物核验后才认建立或退出。作为后续优化，可考虑在大量增量事件下仅重算受影响的 r 和祖先，但必须保留整个池的可用性、待退出和物理占用。模板、规模、策略、依赖、身份变化使对应池整体失效。怀疑增量丢失、缓存重建或切主时重置索引，按 MS UID 重新清点。没有足够证据就回到全量计算，不能依据过期增量删建。

同模板的两个实例有不同 ID。换实例才换 ID。一次相同请求重试始终复用同一确定名。身份、名称长度、rank、PG/Service 引用及孤儿核验详见[身份与恢复](lifecycle.md)。稳定版与目标版的等价比较使用规范化模板，污损的历史不能当作已知过渡版清理。

## 3. 统一入队和控制循环

```text
watch / 回执 / 到期
          │ 合并原 UID 和受影响范围
          ▼
Q0  选 Hash ─ 只读快照 ──► Q1 组 ──► Q2 同名 Role ──► Q3 实例
          ▲                    ◄── 逐层汇总损失、份数和候选 ──┘
          │
          └── 根选动作类 → 模拟预算 → 最后核验 → 受限执行
                  ▲                              │
                  └── 同一入口接收事实与回执 ◄─────┘
```

Q0 是唯一可调度的根队列。Q1…Q3 是按需分配的脏键集合和有序工作列表。仅根负责把当前轮次的授权交给执行器。多个 MS 可以并行。同一 MS 的计算和预算模拟串行，不用全局锁跨越 API I/O。设计允许无依赖的子请求并行，当前提交按顺序发送，不能占住 worker 直到 Pod Ready。Pod 上报、PG 删除、外部修改和原地更新回执都走这里。

### 3.1 输入如何进入同一轮

1. 由 owner UID 归并事件。更新事件对新旧父键都标脏。删除 tombstone 保留可验证的原身份，无法解码时只触发关联范围的重新清点。不能凭名称猜删除对象。根暂停写期间仍接收事件。
2. 入口短锁仅覆盖合并事实和交换缓冲区。worker 取走一批后，后到的事件进入下一批。完成时按 workqueue 的 dirty/processing 机制重新排队。对多个到期项只安排最早一次唤醒，到期重算最新 policy、grace 和 UID。
3. Q0 依据[模式字段](identity.md)完成分派后，Hash 直接使用已核验的 MS 和本批事实，读取必要对象。首先识别有证据的操作、终止、待确认请求和驱逐预约，再由底向上聚合版本和健康。没有证据的缺员只报补缺。失租、旧根、缓存和身份错误按[守卫顺序](state-machine.md)截断。
4. 在同一观察结果上生成所有合法候选，先定父组保留和退出集合。先去掉与已授权操作冲突的候选，再选动作。没有合法动作时记录首个可解释原因和可唤醒条件。等待 finalizer 的范围不阻止无冲突的其他操作。

### 观察有效期是怎样结束的

假设根在时刻 t0 读取 N=3 的 MS，在 t1 判定可退出一组，t2 用户扩到 N=5。对这条轨迹，评审应找到三个检查位置。

| 改量何时被看见 | 本轮如何处理 | 为什么 |
| --- | --- | --- |
| 第一笔标记前，owner 事件或实时 GET 已经看到变更 | 放弃尚未提交的旧批次，下一轮按 N=5 重新计算 | 尚无退出承诺。继续删会扩大新缺口 |
| 第一笔标记已经成功 | 保留原 UID 集的收尾责任，撤掉尚未提交的额外退出 | 已写的标记在重启后也可能生效，不能当作从未发生 |
| 请求已发出，响应丢失 | 本轮不把该额度转借给另一组，重读原 UID 的标记或请求结果 | 没有收到成功响应不足以证明服务端没有执行 |

事件通知负责尽快使旧计划失效。实时 GET 与成员清点用于缩小最后一次观察和写入之间的窗口。UID 及资源版本前提保护单个写入目标。这三层各自解决不同的问题，即使一起使用，也无法原子锁定一组 Kubernetes 对象。外部删除和旧主晚到的请求仍需在下一轮重新计入。

代码中，`dirty` 反映相关子对象变化，`ownerChanges` 还会取消同一批中未发出的剩余步骤。[最后核验](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L584-L657)与[实时清点](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L178-L232)展示了两者的不同作用。

### 3.2 一轮只做一类业务动作

| 首个可执行类别 | 范围 | 允许的副作用 |
| --- | --- | --- |
| Bind | 历史绑定、代表选择，设计上还包括稳定引用的提交 | 实现中分量晋升走提前发布路径。同步插件在已获准的非空批次中执行，绑定历史的批次除外 |
| Resume | 可证的已发操作、已标成员、必要清理 | 继续相同范围，结果未知时先核查，不能追加成员。独立续办须给可执行的调量让出轮次 |
| Scale | 新池、显式清空、净增或净减 | 增加实际不足的份数，或按新目标处理超量，父退出优先于子操作 |
| Repair | 必需 rank 缺失、已确认故障、辅助物缺失 | 仅在受损范围处理。标记过的原 UID、可安全退出的单元和实际故障分别判断 |
| Roll | 正向更新、主动回滚、过渡版和 surge 收尾 | 只从有盈余版换到有缺口版，或退掉不再需要的份数。不得为了恢复序号重建 |
| Wait / Full / Partition / Zero | 无可发动作或到达目标 | 等待对应事件、完成稳定引用或保持分区、零规模。允许投影状态和必要事件 |

末尾用实际观察投影 status，状态写和事件不构成第二类业务动作。一次滚动退出可以包含标记和多个删除请求，未确认退出前仍占物理空间。更完整的守卫、同类并列决胜及公平性见[内部 DFA](state-machine.md)。一次执行的失败仅影响相应范围，下一轮重新分类。连续调量可能延后发布，不靠绕过预算来保证进度。

### 3.3 授权和执行的接口

```text
Observe(M, dirty, indexedFacts, receipts) -> view, readsDue
Validate(view) -> trusted, checks                   # C4: P_eff=min(P,N); U=S=0 仅阻 Roll
Project(view) -> layouts, units, pools, obligations, deadlines   # Phase 1: 自底向上纯投影
ClassifyFates(view, pools, obligations, checks) -> fates         # Phase 2: EXITING / DISPENSABLE / RETAINED
Candidates(view, pools, obligations, fates, checks) -> actions, blockers
Choose(actions, lastClass) -> oneClass                           # Phase 3: 根 DFA 单类决策
Admit(oneClass, sortedCandidates, capacity) -> boundedPlan
Recheck(plan, liveObjects, currentInputs) -> authorizedPrefix
Execute(authorizedPrefix) -> receipts                            # 仅实际发出 >=1 写才更新 lastClass
Publish(observedView, checks, blockers, verifiedOutcomes) -> conditions, nextWakeup
```

- 这里“只读”指不会对 Kubernetes 产生业务写。Go 代码在观察时可以更新进程内回执、缓存、代次或唤醒时间。父组划分本身不改动池的额度。相同快照和相同进程输入应得到相同动作、候选和原因。[planBirth](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L376-L430) 构造候选时就分配或复用 ID。授权执行后才在 [birth](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L432-L443) 登记 pending，供后续匹配的重试沿用。被否决的候选不会因此占一份已提交容量。`Admit` 每取一份就更新本轮模拟，已占用的 UID 和预算不得再取。互斥范围包括整 g 对所有子项、整 r 对全部 rank、同一 UID 或同一资源名。
- **029 设计修订**（`1e8a1a24` 尚未实现）：`Project` 除终点份额外还给出[本轮份额](rollout.md#13-发布中的本轮份额)，`Candidates` 过滤仍在阻塞期内的[被拒创建](rollout.md#32-创建被明确拒绝)。
- `Recheck` 对破坏性动作合并实时核验。目标 generation、选主资格、UID、成员集合、依赖或余量变化时，放弃受影响的未发计划，重新观察。首标成功后的责任仅限[冻结范围](lifecycle.md)。任何网络批次都不是 Kubernetes 多对象事务。
- API 超时、429、409、缓存落后和 finalizer 均不得触发对同一份的再次独立授权。退避只决定重读时间。相同名称遇到不同 UID 时校验归属，新 UID 不继承旧授权。换主后的晚到写另按退化边界处理。400、403、422 是明确拒绝，只阻塞被拒的那一种创建（029，见[第 3.2 节](rollout.md#32-创建被明确拒绝)）。

### 3.4 把 027 的写入点移到根授权之后

以 `997189da1` 的 `pkg/model-serving-controller/controller/` 为对照。以下接口划分可分步实现，单次切换必须保证同一 UID 只有一条写路径。分派和 Index 无需理解 Hash 的预算。

| 027 的调用位置 | 观察和规划阶段 | 唯一可写阶段 |
| --- | --- | --- |
| `hash_reconcile.go` 的 `reconcileHash` 和 `hashRound.run` | 保留 UID、租约、写保护检查。按[校验矩阵](identity.md)记录非法字段。将 `desiredRevision` 拆成查找及建历史意图，读取实物、预约和引用后才算池 | 缺目标历史时由 Bind 创建，核实归属与内容后下轮使用。禁止直接返回校验错误而漏报完整快照 |
| `hash_snapshot.go`、`hash_pools.go` | 按每个 r 的实物、历史和原地承诺生成布局。按 g 汇总，先扣损失，再计算 D、可退数和正反向约束 | 无写权限。禁止用首个 Pod 选组历史，或用一个 `updating` 截断整轮 |
| `finishExits`、`recoverMembers`、`ensureExisting` | 分别上报可续步骤、故障、缺 rank 及辅助物差额。对每个有成员或应存在的 Role 单独核实专用 Service，另查共享 PG。兄弟未建齐也要查 | Resume 续原操作，Repair 补实缺。标记成功、读回、删除和确认消失是独立步骤 |
| `runModelServingSyncPlugins`、`representative`、历史回收 | 观察阶段只读。先区分启动所需资源和可延迟清理的资源 | 代表调整走 Bind。完成批前核验后，除 `bindRevision` 外的非空批次先[执行同步插件](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L612-L619)。建组必需资源随创建推进，尾部清理走 Resume |
| `advance`、`birth`、`execute` | 把调量、修复、换版和整组种子计划交给同一模拟器。先按 Phase 2 划分父组命运（`EXITING / DISPENSABLE / RETAINED`），再收子动作 | 唯一选中类别按前缀执行。插件只接收该计划中核准的对象与身份。仅实际发出写时更新 `lastClass`。传输失败也要回收回执 |
| `publish` | 拆开无协调独立 Role 晋升、整 MS 完成和运行中状态。休眠 Role 不阻断在服晋升（[约束 C6](constraints.md#c6--无法证明过去发生了什么时如何决策)），取消 `settled-quotas` 注解写 | 设计把稳定引用的变化归入 Bind。Go 在选批前优先发布已完成分量。整 MS 全量完成时可在同一次条件写中推进稳定引用。业务批次后仅发布仍可信的事实 |

### 3.5 哪些操作可以同批授权

下面讨论同一批中哪些动作互不冲突。设计为以后的并发执行留出空间。[当前执行循环](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L603-L657)按次序提交这些动作。

对候选记录读到的版本和范围、将写的资源名及 UID、所需预算与执行后占用。首先排除与未核销请求共用写目标、依赖其结果或改变其成员集合的候选。整组操作覆盖 g 的全部实例，实例操作覆盖本 r 全部 rank。**按[简化约束 C5](constraints.md#c5--原地更新期间冻结多大范围)，当单元 `u` 处于 `Patch(I)` 时只暂缓给打补丁的 Role 加成员**（029；`1e8a1a24` 冻结单元内部全部子 Role 扩缩），同一 MS 下的其他组照常自由扩缩。只读相同 PG 允许并行，改同一 PG 必须串行。不同实例仍须依次预扣共享预算、依赖容量、种子和父级健康。任何后续请求依赖前一个请求**成功**时，先返回观察，不能将二者并发发出。

例如 N=3、U=2、S=0，三组原本均 Ready。第一组进入整组 I 后，其打补丁的 Role 暂不扩容，但第二组仍可获得一次独立原地许可，第三组会触及下限。随后扩到 4 时，等待镜像的组占空间，第四组只在新配额有缺口且准入通过时创建。缩到 2 时只从可选盈余中退，不撤销另一组的承诺。同组 decode 有实例级 I 时，该实例内部不扩缩，同组未锁定的 prefill 仍可调量，前提是无需改变受锁资源且满足当前依赖。若共享信息不足以证明安全，只阻塞使用该信息的写。

### 3.6 有界执行与背压

首轮建议以每 MS 每批 16 个逻辑授权、64 次子写尝试为压测起点。**另设读预算**，建议每批最多 32 次主动 GET/LIST 请求（分页逐次计），每次网络调用有独立超时，包含客户端限速等待。优先从索引和批量 LIST 建候选，禁止对无 PG 的普通调度组逐个 GET。根写入 status 和必要的身份核验单独预留，统计时全部计入。额度用尽就保存进程内游标、交还 worker、再入队。受影响分片有变化就丢弃旧授权并复查，不能用半页数据推断缺失。过期分页游标重新列举。单个大对象允许分批观察和标记，首标后禁止扩张原集合。参数均待两类拓扑压测。

**读放大与唤醒。** 建立按 controller UID 取对象、按历史引用反查活跃消费者的索引。历史、Pod、PG、Service 和预约事件同时使旧新键失效。稳态优先复用同轮归属清单，历史回收只在有候选时额外查引用，回收前覆盖所有引用来源，不把带标签的局部清单当作全集。未同步、分页中断、疑似漏事件和换主走完整重建。对未接入 watch 的来源保留带抖动的兜底重查。等待 Ready 用事件，等待期限只排最早的一项，失败按范围退避。到过期点仍不能操作时登记新的解锁事件，不能用过去的时间反复立即唤醒。

### 一批请求是怎样被截断的

在同一服务里建立 17 个单 Pod 组，与在一个组里建立 65 个 rank，碰到的是两个不同上限。前者先用完逻辑授权，实测跨批为 16+1。后者只占一份组创建，但需要多次 Pod 请求，实测跨批为 64+1。若同时需要创建 PG 或受管 Service，可留给 Pod 的写入次数还会减少。批次上限也不能用来推断需要多少个 watch 事件。

假设 81 个成员都被 finalizer 持有。第一批发出的 DELETE 得到接受后，成员仍在物理清单中。下一批应当能继续处理尚未发出的原 UID，同时不再次删除已经终止中的成员。仅用“累计还有多少个回执”来限制下一批，会让最后 17 个成员无法取得第一次请求。只有原 UID 消失才释放对应物理容量。详见[实测请求量](verification.md#怎样读请求量)。

## 4. 数量算法的接口约束

1. 算一次最新配额。稳定历史为 A，目标为 B。模板独立时 `D[A]=P`、`D[B]=N−P`。同版归并，初建无基线全用目标。其他已知过渡版目标为零，仍可提供健康和依赖。三版并存时直接换到最终缺口，不恢复中间版本。发布未完成时，创建、补缺和健康退出改按[本轮份额](rollout.md#13-发布中的本轮份额)（029）。
2. 先用全部在场成员和当前进程可核实的请求计算物理占用、可用下限、总退出许可和健康退出许可。删除中的实例仍占物理空间。每次健康损失只扣一次，错误身份只保守计费。依据实际缺口执行先建、先退或原地更新。
3. SG 模式在根池执行同一规划器，子 Role 的数量按所在组的应用历史落实。Role 模式先确定父级组数，再按组逐个规划同名 Role 池。依赖拓扑和 maxSkew 是候选合法性条件。无合法路径时报告阻塞，不凭空借用另一层额度。
4. 所有在服（正规模）精确配比、必要成员 Ready、无过渡版及相关在途才能到达分区或全量终点。缩零不晋升。Hash 模式下滚动粒度创建后不可变（[约束 C1](constraints.md#c1--创建时确定替换的单位)），副本身份保持 Hash。

数值定义、反例、协调尾批和固定配额下界在[数量算法](rollout.md)。逐项输入、可观测事件及禁止动作由[字段契约](contract.md)和[复合契约](scenarios.md)约束。

## 5. 一次交错调谐

N=3，P=0，U=0，S=1。已有 3A 和 1 个正在创建的 B。当前唯一 B 的请求已在集群可见。随后 N 增至 4。下表按[本轮份额](rollout.md#13-发布中的本轮份额)（029）推演。`1e8a1a24` 在第二行会建第二个 B。

| 快照 / 输入 | 唯一动作 | 关键约束 |
| --- | --- | --- |
| 3A+1B 未 Ready，N=3 | Wait | 本轮为 3A、1B。物理占用 4，无余量退 A |
| 同样四个实例，N=4 | Roll 借第五个位置补 1A | B 一份都没就绪，本轮为 4A、1B。现有 B 占着第四份，缺的 A 走借用位置 |
| 新 A Ready，B 仍未 Ready | Wait | 4 份可用恰在下限，物理占用 5 |
| B 也 Ready | Roll 退一份 A | 本轮变为 3A、2B。退完剩 4 份可用，直到原 UID 消失才释放第五个位置 |
| 此时再扩到 N=6，原 A 仍在终止 | Scale 先补 1A | 本轮为 5A、2B。3A+1B+1T，活跃缺口是 2，但只有一个位置在 N 以内，A 优先 |
| 下一轮新 A 已在场，T 仍未消失 | Roll 可再补 1A | 物理已达 6，A 仍缺一份，S=1 允许使用第七个位置。如果 T 已消失则可以继续用 Scale |
| 退场确认，新增 A 都 Ready | Roll | 5A+1B 共 6 份有效实例，借用一个物理位置建 B。它就绪后再退一份 A。后续换版仍逐轮限额，不能为了补旧序号额外新建 |

[计划生成](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L348-L357)按物理占位区分 Scale 和 Roll，遇到动作类别变化就停止当前批。两个 A 不能在本例第一批 Scale 里同时发出。若 B 已经晋升为稳定版，剩余终止物来自纯缩容且没有其他换版需求，S 有效值为零。此时从 4 份扩到 6 时物理上限只有 6，先补 1B，等终止物消失后再补最后 1B。此取舍见[决策记录](decisions.md)。

## 6. 模块边界与交付

逻辑上将分派器、Index 和 Hash 组织为三个单向依赖的模块。当前代码仍在同一 controller 包，以下是拆分方向。若拆成独立模块，分派器注入两套 handler，两个业务模块之间禁止 import。只提取实际语义相同的无状态函数。撤下 Index 时应只需移除注册、旧模块、专属依赖和经过独立评审的 API 兼容逻辑，Hash 规划和状态无需改动。

先验证仅调整入口后的 Index 行为，再验证显式创建的 Hash 对象从零副本、初建到正常滚动和恢复的全周期。两套处理器可以分别注入测试替身。对每类根事件断言调用次数、目标 UID、错误返回与重排，另一处理器的调用与写入次数均须为零。详见[创建与兼容](identity.md)和[验收](verification.md)。

实施验收同时要求旧目标的行为差异有解释、没有双写入口、同一 key 不并发授权、真实副本路径可观测、相同场景的 API 写量和排队延时有基线对照。设计中的上限是可调的初值。是否真的减少了锁等待、冲突和调谐时长，按[简化评估](simplification.md)中的可证伪指标判断。
