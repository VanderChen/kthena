# 六 · 从一次调谐追到 Kubernetes 写请求

[总览](README.md) · [控制循环](design.md) · [行为约束](constraints.md) · [状态机](state-machine.md) · [验收](verification.md)

本章沿开发提交 [1e8a1a24](https://github.com/VanderChen/kthena/commit/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96) 展开。所有 Go 链接固定在该提交。可以把 [027 的入口](https://github.com/VanderChen/kthena/blob/997189da10afac7ec5f708959fce26c904a4d7bf/pkg/model-serving-controller/controller/hash_reconcile.go) 与 [028 的入口](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L73-L210) 并排打开。先看每个 `return` 之前已经取得哪些证据、可能发出了什么请求，再进入各个算法。

[实施前的函数草图](https://github.com/VanderChen/kthena/blob/505f9a865627424f78a31e3b8eeebad9353c271d/docs/proposal/modelserving-deployment/implementation.md)记录了拆分意图。本文保留原来的切片和难点编号，改用实际符号和调用顺序。`Q0–Q3` 表示四个处理范围，`Phase 1–3` 表示一次决策的先后顺序，`Slice 1–4` 表示代码评审的拆分方法。三组编号没有一一对应关系。

> **029 设计修订**　本章描述 `1e8a1a24` 的代码。下面四处与修订后的设计不一致，需要另行实现。
>
> - [quota](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L78-L87) 只给终点份额。发布中的创建、补缺和健康退出要改用[本轮份额](rollout.md#13-发布中的本轮份额)，晋升和停点仍用终点份额。
> - 被明确拒绝的创建现在按整轮错误返回。要改为[只阻塞被拒的那一种](rollout.md#32-创建被明确拒绝)。
> - 组级 Patch 现在冻结单元内全部子级扩缩。要收窄到[打补丁的 Role 不加成员](constraints.md#c5--原地更新期间冻结多大范围)。
> - `classifyFates` 要把本轮退不掉的旧组留在[保留组](state-machine.md)。

### 审完整功能，还是复查某一条缺陷

独立 PR 的代码线只有两个提交。[检视报告](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md)从 027 分出，描述当时的风险和修复建议。设计文档单独维护。用设计分支直接和开发分支做文件比较，会把提案文档的差异混入代码评审。

| 想确认什么 | 比较区间 | 从哪里下手 |
| --- | --- | --- |
| 上游合入后用户会看到哪些变化 | `a8e74f66..1e8a1a24`，共 70 个文件 | 先读 [API 字段](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/apis/workload/v1alpha1/model_serving_types.go)和[完整示例](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/examples/model-serving/hash-rollout.yaml)，再看缺省 Index 如何进入[旧路径](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L761-L778) |
| 027 为什么出现旧组消耗新容量的问题 | `a8e74f66..997189da1`，54 个文件 | [原始 R-07](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L232-L240)给出三组输入。循[旧的动作选择](https://github.com/VanderChen/kthena/blob/997189da10afac7ec5f708959fce26c904a4d7bf/pkg/model-serving-controller/controller/hash_reconcile.go#L228-L250)检查先执行扩容的影响 |
| 哪个判断改变了这条路径 | `997189da1..1e8a1a24`，40 个文件 | 下节把三组缩成一组，分别改变 U 和 S。回到[原三组输入](state-machine.md#对照最初的三组场景)检查哪些成本仍然存在 |

两个提交都改过部分相同的文件。下面三条命令依次列出完整改动、查看 028 的规划逻辑、打开对应测试。只要本地有三个提交，在哪个分支上都可以执行。

```bash
git diff --stat a8e74f66..1e8a1a24
git diff 997189da1..1e8a1a24 -- pkg/model-serving-controller/controller/hash_plan.go
git show 1e8a1a24:pkg/model-serving-controller/controller/hash_pipeline_test.go
```

## 1. 先从一个最小变更进入

假设集群里已有一个稳定的 Hash MS。一个组、一份 decode、无 worker。客户端在同一次 UPDATE 中把镜像 A 改成 B，又把组内 decode 的数量从一份调到两份。使用整组重建，U=1、S=1。先假定目标版本已绑定、无故障、无其他并发变更，后文再逐个打破这些前提。

**审阅目标是找出哪一行代码阻止了多建一份 A。** 只读创建 Pod 的函数很难回答这个问题。应该先从 [run](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L137-L210) 里的 `classifyFates` 找到判定，再到 [collectCandidates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L141-L158) 找它的使用者，最后确认 [next](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L274-L301) 仍然可以先建 B。

| 走到哪里 | 暂停时检查哪个值 | 本例预期 |
| --- | --- | --- |
| [groupPool](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pools.go#L29-L68) | `r.pool.n`、`partition`、`surge`、`unavailable` | 顶层 N=1、P=0、S=1、U=1。组内期望两份不改变组数 |
| [evaluateGroup](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pools.go#L195-L287) | 旧组实际历史与子池数量 | 旧组仍是 A，按新数量看不完整。不能拿最新模板把已有 A 重新解释成 B |
| [classifyFates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L303-L327) | `r.fates[g.id]` | A 为 `fateDispensable`，池的 `active` 仍为 1。判定尚未消耗额度 |
| [子候选入口](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L141-L158) | 是否经过 `fateRetained` 检查 | 跳过旧 A 内部的新增实例。已有退出承诺的续办另行判断 |
| [collectPool](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L315-L398) | 根池模拟得到的 `class`、`op`、`rev` | `rootRoll`、`createReplica`、B。允许使用第二个物理位置 |
| [executeBatch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L603-L657) | 是否通过最终核验，有无实际写入 | 计划仍有效才提交。新组尚未真实就绪，不能提前把它算成健康容量 |

再把 U 改成 0。若父组不能直接退出，子级需要先补 A 的第二份 decode。根应选择 Scale。把 S 改成 0 且 U 恢复为 1，父组又可以退出，但要先退后建。这三个输入在[状态机](state-machine.md#为什么同样缺员会有三种结果)中有手算过程。

### 实现从哪里拆开

| 在 027 里寻找的职责 | 028 去哪里读 | 评审时要确认的边界 |
| --- | --- | --- |
| 入口、校验、历史 | [分派](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L754-L778) · [根校验](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity.go#L48-L76) · [历史读取](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_observe.go#L54-L114) | 缺省或显式 Index 保留旧路径。未知非空值返回错误。缺历史不能直接按猜测的版本创建 Pod |
| 成员、故障与辅助资源 | [观察](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_snapshot.go#L266-L436) · [投影](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L212-L266) · [辅助物](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_observe.go#L213-L350) | 观察时找出缺口，补建和删除留到授权后 |
| 数量、下限与组内协调 | [池](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pools.go) · [数量](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go) · [依赖](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_dependencies.go) | 两个层次都能提候选，只有当前生效层能主动替换模板 |
| 退出、原地切换、恢复 | [代次](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_epoch.go) · [原地判定](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_recovery.go) · [写入](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go) | 每个破坏性操作必须追溯到原 UID 和当时的许可 |
| 选择、批次与不确定结果 | [候选与提交](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go) · [写回执](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go) | 先选一类，再允许多个互不冲突的动作。不能重复支出一份余量 |
| 主条件、版本引用、重排 | [发布](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L331-L465) · [唤醒](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L78-L105) | 成功提交 API 请求与实际目标已达成分别核实 |

## 2. 在调试器里看哪些数据

### 三种有效期

看一份数据时先问它能活多久。把进程内的历史误作持久证据，会在切主后扩大退出范围。把一次观察结果误当成长期缓存，又会漏掉新事件。

| 有效期 | 数据与位置 | 重新进入调谐时怎样使用 |
| --- | --- | --- |
| Kubernetes 对象仍在时 | MS 的 spec 和 status、受当前 UID 控制的历史、Pod 的身份标签和受保护注解、PG 与 Service、有效驱逐预约 | 可跨进程读取。每次要重新核对归属、版本与作用域。对象消失后其中的证据也会消失 |
| 同一进程、同一 MS UID | [hashState](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_snapshot.go#L92-L125) 的 `members`、`losses`、`failures`、`sealed`、`retiringEpochs`、`pending`、`grants`、`inFlight` 等 | 用来识别外部丢员、约束迟到写、避免重复发起。新主从空状态开始 |
| 当前一次调用 | [hashRound](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_snapshot.go#L159-L186) 的 `ms`、`target`、`groups`、`pool`、`fates`、`candidates`、`observed`、`reads/writes` | 在同一轮内比较、投影和模拟。下一轮从最新观察重新产生，旧候选不能直接重放 |

**例子。** 若删除通知先到，旧 Pod 随后又以同名新 UID 出现在缓存中，名字相同只能帮助定位。新 UID 不能继承旧删除标记。若切主后只剩一个没有成员的 PG，新主不能从 PG 反推出旧进程有一个尚未提交的创建请求。两种情况都需要回到可证明的事实。


### 同一个对象的四种描述

[hashUnit 与 hashPool](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L36-L90) 回答“现在有什么”，[候选与许可](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L68-L87) 回答“可以做什么”，[回执](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L45-L76) 记录“已经请求了什么”。在日志或调试器里不要把下面的状态混用。

| 数据 | 对应问题 | 一个容易误判的例子 |
| --- | --- | --- |
| `hashUnit` | 这一个组或实例属于哪一版、占不占位置、能不能提供健康容量 | 原地更新中的 B 占 B 的配额，尚未 Ready，也不能为另一份 B 提供普通退出额度 |
| `hashPool` | 同一层的实际数量、版本目标与可用下限分别是多少 | `len(units)` 算物理位置，`active` 排除离场，`ready` 再排除未就绪。3 个稳定组中有 1 个进入 Drain 后可以是 3、2、2 |
| `hashCandidate`、`hashGrant` | 本轮提出什么动作，先退后建时下轮还要重验什么 | 候选在批次里可能被否决。先退获确认后留下的许可只记 generation 与目标历史，缺口消失、代次变化或依赖不再满足时不能照旧创建 |
| `hashReceipt` | 这个 Pod 上的操作是否被接受、是否已被看到 | DELETE 返回成功后，带 finalizer 的 Pod 仍占位置。回执解决重复提交问题，物理容量靠下次观察释放 |

## 3. 从入口跟完一轮调谐

[reconcileHash](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L73-L124) 在 live GET 之前先安装 UID 对应的状态。若删除回调恰好在 GET 期间运行，它可以使这份状态失效。读完才安装会把刚被清掉的旧 UID 重新挂回去。随后检查归属、删除时间、身份模式、保护开关和并发所有者变化。通过后才创建 `hashRound`，装入本轮请求计数器，并通过 `defer` 统一安排唤醒。

### 主路径

```text
reconcileHash
└─ run
   ├─ Phase 1   inspectRevisions → project
   │            预约 → 顶层目标 → 成员与历史 → 组内各池 → 辅助资源 → Patch
   ├─ Phase 2   classifyFates → collectCandidates
   │            计算哪些父组要保留 → 为允许的父、子池分别模拟可行前缀
   └─ Phase 3   selectBatch → executeBatch → publish
                选一类并批内排冲突 → 重验后逐个执行 → 按已确认事实写状态
```

完整顺序见 [run](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L137-L210)。[project](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L212-L266) 先检查 PG 和 Service 是否匹配，再把组计入顶层池。若先累加后发现辅助资源不齐，就可能多算一个健康组，给后续退出放错行。Phase 2 可以算出多个互斥方案，不能向集群写入。Phase 3 可以发出多次 API 请求，写了一半时没有跨资源事务可供回滚。

### 哪些分支会提前结束

以下按代码顺序读。一次调用不一定走到最后一行。上一步失败时，不能拿半份结果执行下一步。

| 条件 | 本轮还能做什么 | 如何再次推进 |
| --- | --- | --- |
| 静态结构错误，`validation.Fatal` 非空 | [publishFatal](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L331-L346) 报告错误，停止子资源动作 | 修正配置后触发下一轮。不能把非法目标当成清空指令 |
| [inspectRevisions](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_observe.go#L54-L114) 发现目标历史尚未绑定 | 预约、Pod、辅助资源都能读取后，只允许 `rootBind / bindRevision` | 重新观察已绑定的版本名。不能在这轮顺便出生 |
| 读取或投影失败 | 返回错误，跳过依赖这份观察的授权与状态发布 | 队列限速重试。零条记录与 LIST 出错有不同语义 |
| [有结果不明的写](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L310-L358) | 验证原操作能否重试，或筛出其他组中不挪用这份许可的安全动作 | 等到回读确认，未决时可以看到 `PendingWrite`。不能把一次超时当作拒绝 |
| Role 模式某个独立分量已完成 | 正数个组且组数与目标相等时，若分量晋升改变稳定版本表，先重验再发布这份表 | 重新规划后续动作。否则兄弟分量的失败可能让已完成的基线丢失 |
| 计划过时或请求被拒 | 批前已发现 `dirty` 变化时以 `errHashWaiting` 让出并重排。实时重验失败或普通 API 错误返回队列退避。明确拒绝 Repair 的写入时可发布已观察到的缺口，同时返回错误 | 新事件、定时回读或限速重试驱动后续轮次。读取错误不能据此发布 |

**一次中断的推演。** 仍用开头的例子。若规划好了 B，用户此时把目标改为 C，批前重验失败就不执行 B。若 B 的首个请求已经送达，控制器无法撤销在途请求。下一轮必须把真实出现的 B 作为占位和历史引用，按 C 的目标重新计算。连续发布能否收敛，要从这两条路径分别检查。

## 4. 六个需要独立核对的决定

### 4.1 准入和运行时校验各负责什么

[创建与更新入口](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/validator.go#L116-L142) 直接决定用户看到的 API 行为。运行时的 [ValidateHashReconcile](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity.go#L51-L76) 还要处理已经存下来的对象。一个对象能通过创建校验，不代表缩容后按新 N 计算的预算一定可用。

| 输入 | 在哪一层处理 | 为什么 |
| --- | --- | --- |
| Hash UPDATE 改变有效的 `rolloutStrategy.type` | C1 在更新入口拒绝。省略和显式写入同一个默认值等价 | 跨层更换替换单位会改变在途标记、预算与分区的含义 |
| Hash CREATE，Volcano、显式 gang、协调图中最外层调用方的 `minRoleReplicas` 大于零 | C3 的[冷启动检查](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity.go#L139-L158)拒绝 | 首批可创建者满足不了这个要求。检查针对这个可证明的环，未穷尽所有资源和调度死锁 |
| 对生效层直接提交整数 P 或 U 大于正数 N | [checkRolloutBudget](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/validator.go#L259-L299) 在完整对象准入时报错 | 客户端可以同时调小预算和 N |
| 经 `/scale` 后，原先合法的 P=4 现在大于 N=3 | C4 将越界记入 `Warnings`。池按 3 执行，不回写 spec。发布时可见 `RolloutLimitClamped` | 缩容不应该被上一代的绝对值配置卡死 |
| N 从 4 变成 3，U=25%、S=0 | U 向下取整从 1 变成 0，S 向上取整仍为 0。按生效层进入 `RollBudgetErr` 或 `RoleRollErrs[name]` | 禁止依赖这份预算的新替换。数量收敛与已承诺动作仍各自判断 |
| 结构、范围或保护条件非法，无法安全执行 | `Fatal` | 例如带 `minAvailable=1` 的保护策略被缩到零后，不能借清空分支绕过校验 |

先对照[约束中的两条缩容轨迹](constraints.md)，再看运行时 `rollErr` 在 [next](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L274-L301) 的位置。把它提前到函数首行，会连本可进行的净扩容也挡住。

### 4.2 Unit 的代次和 SealGuard 怎样交接

[projectUnitState](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_epoch.go#L26-L109) 是纯函数。可把[状态机的 13 行表](state-machine.md)当成它的判定样本。生产路径的 [projectUnit](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_epoch.go#L131-L161) 每轮从观察和仍存活的退出记录重新投影，通常从 Scan 或已封口的 Drain 开始。13 种状态不需要逐个写入 etcd。

假设一个 Role 实例由 UID 为 `a`、`b` 的两个 Pod 组成。它们共用逻辑键 `r:g1/i7`。退出期间另一个同键 Pod `c` 迟到。评审时在下面四处停下。

1. **选定对象。** [retire](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L99-L145) 选择可标记的原始 UID，记录范围、父组与许可。第一个 [PATCH](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L40-L64) 带 UID 和 resourceVersion。仅仅进入候选列表还没有封口。
2. **承诺退出。** 首个标记被接受或回读确认后，[commitRetirement](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L66-L97) 和 [seal](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_epoch.go#L114-L129) 固定这一代的集合 `{a,b}`。`markedUIDs` 在这里表示这次承诺覆盖谁，不保证两个 PATCH 都已落盘。若首个响应超时，重试沿用原集合。
3. **隔离迟到成员。** `c` 不属于原集合，投影进入 SealGuard。[collectCandidates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L102-L143) 先为尚在的原成员补齐标记，核实后才允许[带前置条件删除](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L157-L176)。它无权标记 `c`。即使多个实例各自标记齐全，也不能拼成一份组级删除许可。
4. **交接。** [reconcileRetiringEpochs](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_epoch.go#L166-L177) 随着原 UID 消失缩小集合。集合为空且已提交的清理不再在途，就放掉旧记录。同键 `c` 从 Scan 开始，有效引用的 PG 不会被当成永不结束的旧尾巴。

**在第二步切主会怎样。** 原进程知道 `{a,b}`，新进程可能只看到 `a` 的标记。此时仅能续办已证明的范围，不能把 `b` 和 `c` 一并纳入。对照[生命周期里的在线与重启实验](lifecycle.md)，用 UID 集合核对这一差异。

### 4.3 读懂八条 Patch 规则的顺序

先看 [freezePatchLayout 和 projectPatches](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_recovery.go#L91-L138)，然后读 [projectPatch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_recovery.go#L140-L226) 如何构造输入，最后读仅二十行的 [evaluatePatch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_recovery.go#L70-L89)。纯判定函数只返回**首个满足条件**的结果。完整真值和根动作见[状态机](state-machine.md#原地更新遇到下一次发布)。

假设某组承诺将两个成员从 A 改成 B，只给第一个成员发出了补丁。此时用户把期望实例数从 2 改成 3，又把目标推进到 C。

- 组级 Patch 用已观察的实例和可证明的丢员记录冻结内部数量。补原承诺中的第二份和按新规模多建第三份是两个决定。Role 级 Patch 只占用自己的实例，其他实例另行规划。
- 期限取作用域已知起点和可见在途成员中最早的开始时间。不能每轮重新计时。切主后只能使用仍可重建的证据。
- `bDesired` 判断 B 当前占用是否仍在目标配额内。连续发布时 B 也可能成为必须保留的稳定份额。仅比较 B 和 C 的版本名会误删这一份。

| 优先级 | 应问的问题 | 为什么不能与下一条交换 |
| --- | --- | --- |
| 1 · inspect | 是否有未结清的退出或写请求 | 未确认的操作仍可能生效。成员退出在这里判断，写回执还由根的 `reconcileDoubts` 处理 |
| 2 · finish | 目标镜像、成员和就绪是否都已确认 | 期限刚过也允许正常收尾。先认定超时会多做一次重建 |
| 3 · exit_obsolete | 是否清零，或过时的 B 已有安全退路 | 过时版本不需要先恢复健康才可申请退出。父组接管的情形由父级命运过滤处理 |
| 4 · hold_obsolete | B 已盈余但还不能退吗 | 此时继续修 B 可能占住本该留给 C 的机会 |
| 5 · fault | B 仍需要，故障证据、期限与恢复策略是否都允许恢复 | 先确定恢复范围，避免给注定重建的原成员继续补丁 |
| 6 · patch_next | 是否还有原成员未改，或原布局里缺实例、缺 rank | 补足原承诺不受新规模驱动。普通 Pending 的替补没有可重复执行的原补丁 |
| 7 · overdue | 已到期但没有可执行的恢复步骤吗 | 公开阻塞对象与原因，防止替补不断被重建 |
| 8 · pending | 还在等镜像或 Ready 吗 | 没有可执行步骤就让出本轮。已有完整 rank 但缺少 Service 时仍允许[修复解析所需的 Service](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L219-L235) |

**两道退出门。** 若 N=1、U=0、S=1，唯一的 B 还在切镜像，先允许创建 C。只有 C 健康后才满足 Gate A 的 `ready >= N`。如果没有额外位置，期限已过或用户已切回 Recreate，还可以尝试 Gate B。[independentExit](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_recovery.go#L242-L261) 只在副本中把当前这一份更新中的 B 临时当作普通未就绪的 B，重新算版本盈余和退出额度。两份在途 B 不能互相借额度。两道门都不能跳过后面的依赖、保护与写前检查。

`None` 或禁用故障恢复的 `-1` 会影响第 5 条。它们不要求无限保留一个已有安全退路的过时版本。第 3 条与第 5 条分开是为了让这两项用户意图同时成立。

### 4.4 从父组命运到一批可执行动作

为什么 `classifyFates` 不能直接调用 `next`？回到第一节，S=1 使得下一步可以先建 B。如果用“下一步有没有删除 A”判断 A 是否值得补齐，会先给 A 扩容，再马上将它淘汰。这里要独立回答两个问题。

**问题一，若现在直接退出，哪些组在预算内？** [eligible 与 exitCapacity](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L140-L182) 先排除不可动的候选，再计算每版超过目标的份额和总的退出余量。[directVictims](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L193-L234) 排序后逐项扣减。健康实例还有单独的下限，不能把删除坏实例的额度用于删除健康实例。例如 N=3、U=1，两个 Ready 加一个过时的坏实例。健康下限为 2，坏实例可能退出，两个 Ready 都必须留下。

[classifyFates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L303-L327) 先把全清、离场和清理中的父组归为 Exiting，直接可退的其余父组归为 Dispensable，其他为 Retained。[collectCandidates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L102-L218) 用这个结果限制子级新增工作。命运是这一轮的推断，尚未发出标记。若新事件使判断失效，下一轮可以重新归类。

**问题二，下一步先做哪一个动作？** [collectPool](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L315-L398) 克隆池，循环调用 [next](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go#L274-L301)，用 [debit](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L284-L313) 在副本扣账。可原地更新时还得确认镜像差异可执行，否则按重建重算。同池只提交同类、同操作的连续前缀。模拟的创建不会成为这一批删除的健康依据。

把“前缀”理解成一个具体限制。池里计划依次创建 A 和 C，第二个动作基于第一个已经占位的假设。如果 A 过不了种子检查，就必须同时丢掉这个池后面的 C。另一个独立池仍可以获得授权。

| 代码位置 | 审阅要点 |
| --- | --- |
| [selectBatch 和 chooseRootClass](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L415-L474) | Bind、Resume、Scale、Repair、Roll 依次竞争。某类全部被否决时重选。上次实际写了 Resume、没有紧急续办且有不同组的独立 Scale 时，给扩缩一次机会 |
| [orderCandidates 和 admitBatch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L493-L583) | 保留池内顺序，禁止父子冲突和同单元重复授权。协调组中刚获准启动的调用方，不能在同批失去赖以启动的提供方。尾部清理单独成批 |
| [recheckPlan](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L584-L601) 和 [verifyDisruption](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L178-L232) | 批前核对根 UID、generation、队列注解等。涉及破坏性操作时再读成员及驱逐预约，对照 UID 和 resourceVersion。任何增删或不一致都可能推翻原预算 |
| [executeBatch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_batch.go#L603-L657) | 在同一调用中按序执行。首个动作尝试推进批次轮转序号，实际发生写请求才更新 `lastClass`。预算耗尽、上下文取消或新的脏事件可使计划提前结束。剩余项必须重新规划 |

### 4.5 谁可以先启动，谁必须一起晋升

假设组内 F 调 D，D 调 E，旁边还有一个独立的 P。先分别问三个问题。如果把“可以启动”“可以删旧版”“可以改变回滚基线”合成一个 Ready 判断，会同时遇到冷启动和升级顺序问题。

1. **现在允许谁启动？** 最外层 F 要等到可用的依赖路径。D 和 E 可以在冷启动时先出现。允许创建 D 并不能证明 F 已经可以使用这条路径。见[内部节点先启动的测试](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L658)。
2. **旧 E 可以退吗？** [checkReverseClosureInHPrime](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_dependencies.go#L91-L181) 从仍有引用的历史中选取证据。范围包括稳定、当前目标、上次发布的目标、各 Role 稳定指针、现存实例与未完成的原地变更、当代待建请求和许可。逐个检查仍有义务的调用方。若 E 与该调用方有关，模拟去掉它，再用 [pathReady](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_dependencies.go#L68-L90) 在**同一份可用历史**中证明剩余整条路径。不能从两个不同版本各挑一半路径。一个从未能使用旧 E 的新 D 也不应凭空锁住它。
3. **谁已经建立新基线？** [promoteComponents](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_dependencies.go#L185-L263) 跳过期望零份的 Role，沿活动节点之间的无向边划分连通分量。逐组检查目标配额全齐、Ready、PG 和该 Role 的 Service。F、D、E 要一起晋升，P 可以先推进。先发布 P 的完成结果，再允许未完成分量进入下一轮。[publish](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L347-L450) 内部也会判断全局终点。如果所有分量同时完成，同一次状态提交就可以推进 `currentRevision` 并清空 Role 稳定引用表，外部未必能看到中间的指针。

**新组还需要 Bootstrap 许可。** 版本配额决定要建什么，种子限制决定现在允许多少组同时冷启动。假设新组按分区仍要一份旧 A，同时也要新 B。B 已热、A 仍冷且只剩一个启动名额。两个候选都不能仅凭 B 已热而放行。

- [actualPools 与 seedAdmitter](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L290-L362) 按 Role 和实际模板哈希计算。原地更新已经承诺的目标占种子，仍可见的来源也要算。缺失待修的实例能占用名额，但不能充当已就绪种子。
- [planBirth](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_write.go#L376-L432) 产生候选的池集合。[AdmitPools](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/bootstrap/admitter.go#L173) 先检查所有相关池，再一起记账。若没有通过，连这个新组的 PG 也不应提前创建。

### 4.6 如何确认写入、发布状态和安排下一轮

以 Pod 的首次退出标记为例，沿 [endPodWrite](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L146-L169)、[observedReceipts](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L214-L275) 和 [reconcileDoubts](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L310-L358) 追踪。API 返回值、缓存观察和最终业务结果分别提供不同的证据。

| 第一次请求的结果 | 在下一轮可以相信什么 | 不能做什么 |
| --- | --- | --- |
| 成功 | 请求已被接受。等待预期效果，必要时主动回读 | 不得把被删除但仍可见的 UID 当成已释放的容量 |
| 明确拒绝，如第一次 PATCH 返回 409 | 本次没有取得许可，刷新事实后再判断 | 不得保留一份虚构的退出承诺 |
| 超时，稍后同一操作重试返回 409 | 只能证明重试失败。原请求可能已落盘 | 不得解除首次请求的约束，也不能把退出额度转给另一组 |

[confirmedGroup](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L362-L390) 决定有疑问的成员是否还能提供完整性和健康证据。[publish](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L347-L450) 计算计数、分区、主条件、协调条件和事件。[writeStatus](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L451-L465) 再排除过时观察和无变化更新。仅状态改变不会普遍唤醒根，因此稳定指针或观察代次推进时会安排复核。用[状态章的对照样本](states.md)验证输出时，先比 `observedGeneration` 再比计数。

**单轮上限与总请求量要分开检查。** [当前上限](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L36-L41) 是 16 个逻辑动作、64 次受控子资源写、32 次受控读。初次根 GET 计入读。一次动作可能需要很多 Pod 请求。[辅助删除](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_observe.go#L352-L376) 还要按对象 UID 核实许可。[历史清理](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_reconcile.go#L467-L472) 也须等待活跃引用释放。状态写入、事件以及多轮合计不能直接套用这些常数。

[scheduleNextWakeup](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L78-L105) 对截断批次立即重排，对有写入的轮次登记 5 秒的观察兜底，并与回执、故障、预约或更新期限取最早值。若更早的限速重试消费了队列项，下轮还要重算期限。空闲且无期限时无需周期性重排。对照[验收中的请求量样本](verification.md#怎样读请求量)，特别检查“还有未消失的对象”和“还有未确认的请求”的区别。

## 5. 按四个切片审阅改动

每个切片先看一条正向路径，再看一个反例。以下是评审分组，开发分支依次包含 027 的功能提交和 028 的完整修订。实现、单元测试、Helm 与 E2E 都包含在后者的差异中。跨切片的真实集群证据在[验收章](verification.md)。

| 切片 | 先看哪条路径 | 最值得尝试推翻的假设 | 关联验收 |
| --- | --- | --- | --- |
| **Slice 1** · 准入与 C1、C3、C4 | [粒度、冷启动和校验范围](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity_test.go#L339) | 完整 UPDATE 被拒，是否就能推断 [`/scale` 后必须停机](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L505)？ | R-02、R-05、R-09 |
| **Slice 2** · 三阶段、代次与父组 | [单元表与交接](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L50) · [命运与批次](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L154) | [同名新 UID](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L364) 是否继承旧标记？[不确定的首标](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L998) 能否让另一组退出？ | R-01、R-07 |
| **Slice 3** · Patch、C2、C5 与种子 | [八条规则](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L119) · [反向检查](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L217) · [目标池](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L711) | [两份在途更新](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L501) 能否互借额度？[独立 Role](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L439) 能否先保存基线？ | R-03、R-04、R-05、R-11 |
| **Slice 4** · C6、状态与请求量 | [主条件](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L1365) · [读预算](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L420) · [代表选择](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L612) | [切主时释放分区](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L753) 会丢掉哪些证据？[没有 watch 事件](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L438) 时靠什么再次观察？ | R-06、R-08、R-10、R-12、R-13 与 Index 回归 |

读完后再回到开头，把原例中的旧 A 换成有驱逐预约的组、有部分退出标记的组、一个已经在原地更新的组。对每个变体分别写下当前证据、可提交的动作、下一轮需要的确认。如果只能回答最后会剩几个 Pod，请再看[逐轮轨迹](state-machine.md)和[恢复边界](lifecycle.md)。
