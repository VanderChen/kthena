# 四 · 分层队列与确定性有限自动机

[总览](README.md) · [简化约束](constraints.md) · [代码级实现](implementation.md) · [兼容](identity.md) · [预算](rollout.md) · [生命周期](lifecycle.md) · [验证](verification.md)

## 1. 统一入口，分层排队

[现状](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L369-L616)在 Pod 回调里改变状态、触发删除，[宽限 goroutine 到期也能发 DELETE](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2358-L2440)。目标只有一个逻辑写入口。watch 告诉控制器去哪里重新观察，Hash 的选择不依赖等价通知的到达顺序。Index 入口保留原路径需要的事件先后、观测时刻及成员 UID。

| 层次 | 键与收到的事实 | 允许做什么 |
| --- | --- | --- |
| 事实入口 | MS spec、删除和影响调度的注解，ControllerRevision，Pod 的 UID、rank、Ready、重启、终态、删除，PG、Service、驱逐预约、租约、计时器、API 回执 | 解析 owner，合并脏范围，保留旧 UID、终止及丢失证据，唤醒根。无业务写入 |
| Q0 全局 ready 队列 | `(namespace,name,msUID)` | 同键单飞。重新 GET 校验 UID。只分派一个处理器。只有该处理器能向本 UID 写业务资源和 status。不同 M 并行 |
| Q1 每个 M 的 SG 队列 | `(M,g)`，或代表数量变化的池键 | 汇聚组成员、PG、父级保留/退出状态和整体可用性，登记可行动作。子项变更向上标脏 |
| Q2 每个 g 的 Role 队列 | `(M,g,roleName)` | 计算该池的版数、健康、依赖、偏差和显式调量，联动依赖的反向边 |
| Q3 实例工作集 | `(M,g,roleName,r)`，附 rank 位图、原 UID、op | 物化一份已授权操作的有序步骤。回执只带原身份回入口。不能换候选、批准新删除或自行扩展范围 |

**两路只共用事实入口和 Q0 的调度。** Index 分派后独立消费原事件、执行序号逻辑和写状态，细节见[旧回调改造](design.md)。以下分层调度规则只对 Hash 生效。Q1–Q3 是按需创建、可丢弃的内存队列及工作集。只唤醒 Q0，根 worker 每次下钻一小批。没有独立抢额度的 SG controller。每次 `hash.Reconcile` 按严格单向的三阶段执行：**Phase 1 自底向上纯投影（`Q3 → Q2 → Q1 → Root`）**、**Phase 2 自顶向下命运划分（`Root → Q1 → Q2 → Q3`）**、**Phase 3 根 DFA 单类决策与有界提交**。影响多个 SG 的预算从整个池汇总，绝不能仅从脏队列求和。

- 入口锁只保护事实交接。取批时交换活动缓冲区，复制不可变索引版本。新事实进入下一批并设置 dirty。按 UID 保存删除证据，不能用最后一个 Add 抹去前一个 UID 的消失。若未解析 owner，先按 namespace/name 重新查 owner，禁止把历史事件转发成新 UID 的删除权。
- 同一 MS 同时最多一轮。跨组候选按动作优先级、依赖、健康与成本等[确定顺序](rollout.md)选。对同等候选的分片按有序 g、roleName、r、rank 轮转，游标取本进程的批次序号对候选分片数取模，换主从零起步，不能按 map 或事件到达次序。破坏性目标并列时以预算章的完整身份全序为准。不同根用工作队列自然让出。每轮初值建议最多 16 个逻辑授权、64 次子对象写尝试，任一到限即交还，参数待压测。整组标记超过限额可分轮，跨进程只认存活的合法标记。
- 同类独立物化步骤可以有界并发。只有根 worker 能登记内存预约并决定互不冲突的并发集合，网络请求不持入口锁。父级退出排斥子创建、补缺和原地动作。同组两个 Role 可以同时换的前提是逐笔重算后仍通过所有约束。回执集合按 op、kind、name、UID 排序归并。已经提交的部分不因同批其余失败回滚。
- 冷启动、换主、新 UID 或索引不可信时，等待各启用 informer 同步，按 owner 全量重建三层索引，先识别仍可证明的操作再授权。稳态只重算脏实例、受影响池、依赖闭包和父级汇总。新 spec、全局条件和历史变化使相关缓存失效。换主后，Q0 重读 MS。选中 Hash 时根和单元机分别从 Observe、Scan 开始。只从有效标记和存活实物恢复工作。进程内的批次、宽限定时、创建预期、待补许可不重放。
- 同 M 的主动破坏批次用一次合并实时清点做最后核对，不能每个候选 LIST 整个 MS。无额度不做候选 live LIST。首标或首次写入前再看输入序号、M.uid、generation、当前租约、有效驱逐预约、目标 UID/RV 及预算。若收到影响本批的新事实，放弃尚未提交部分。N 从 3 变 5 时，正在执行的旧退出只收尾，取消尚未批准的下一次换版，下一轮先补净增量。
- Done 时有新事实或本轮被截断则重新 Add。等待 grace、原地截止、未决写、漏 watch 时登记该 M 最早到期的 AddAfter。故障按作用域有界指数退避，建议 100 ms 到 30 s，正常状态变更可提前唤醒。不因单个卡住的 finalizer 挡住无关组。到期按 M 合并实时复核，时间只触发读，不能证明消失。无任务不成功轮询。

## 2. 无状态分派与 Hash 的确定性状态机

Q0 只用第 2.1 节的分派表。选中 Hash 后，控制器使用根、单元、写请求三张内部转移表和[主状态投影表](states.md)。这四张表把数据计算和有限控制分开。UID、版本、数量、时间和集合是输入归约器的数据，不把无限个 UID 枚举成状态。对每个 MS、每个实例、每次写请求分别给出 `(Q,Σ,δ,q0,F)`。下表中 Q 为所有行名，Σ 为全体输入列名。每行的首项是状态，每列是一个有限输入符号，单元格为**唯一后继**。输出动作按 `λ(q,s)` 固定，见各表后的说明。F 是此次观察或操作达到目标的接受集合，只有明确标出的终态吸收后续输入。动态实例数意味着控制器是由同一组有限自动机驱动的调谐系统，不能把整个 Kubernetes 集群描述成一个固定大小的 DFA。

每次只从一份规范化快照产生一个符号。若原始谓词为 `g1,…,gn`，最后一项恒真，则 `symbol=i` 当且仅当 `gi ∧ ¬g1 ∧ … ∧ ¬g(i−1)`。所有守卫互斥且并集为全集。观测不足有显式输入，不做无输入跳转。任意时间比较先归约成是否到期，时钟采样和外部回执属于输入。所有表中的错误转移均禁止破坏性写。执行模块不能随机二选一。

### 2.1 Q0 只按本轮观察分派

[创建和更新校验](identity.md)保证同一 MS UID 的有效模式不可变。Q0 无需额外的绑定状态、代际标志或模式转换。下表的行是当前读取得到的互斥结果，列是当前 MS 的 `spec.replicaIdentity`。单元格给出本次唯一输出。没有可用对象时无需读取字段。

| 观察 | 缺省 | Index | Hash | 无效 |
| --- | --- | --- | --- | --- |
| 结束 | Stop | Stop | Stop | Stop |
| 无法确认 | Hold | Hold | Hold | Hold |
| 可处理 | Index | Index | Hash | Hold |

按以下顺序归约。匹配上一项后不再判定下一项。

1. **结束。** 失租，或权威读取确认原 UID 已不存在、已被同名新 UID 替代或已进入删除期。Stop 只取消本任期原 UID 的未发工作，两个分支均不调用。
2. **无法确认。** 缓存未同步、读取失败、缺少整个 spec、父级归属冲突，或同一 UID 的可信事实矛盾。Hold 不写业务资源，记诊断、保留事实并重读。读取失败不等于删除。
3. **可处理。** 缺省和显式 Index 只调用 `index.Reconcile`，Hash 只调用 `hash.Reconcile`。未知值和空串走 Hold。子资源布局、版本等局部异常由所选分支隔离。Hash 可解析但违反动态约束时仍须观察，具体写权限由[校验矩阵](identity.md)裁定。收到新事实导致写前核验失败时，放弃未发出的步骤，交回 Q0。

例如升级后第一次 LIST 看到没有模式字段的 MS，即使它刚提交新模板也只选 Index。同一次 LIST 看到已持久化的 Hash 对象，即使没有任何 Pod 也只选 Hash。两者都不依赖收到创建事件。另一条路径不接管失败请求。若准入被绕过且无冲突证据，单凭当前 spec 无法还原历史模式。

### 2.2 Hash 根调谐 DFA

`q0=Observe`。`F={Full,Partition,Zero,Stop}`。Stop 表示原 UID 不再由本进程写入。为使表可逐格检查，相同转移的工作状态也完整列出。

| Root | end | fence | meta | resume | size | repair | roll | empty | split | full | wait | next |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Observe | Stop | Wait | Bind | Resume | Scale | Repair | Roll | Zero | Partition | Full | Wait | Observe |
| Bind | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Resume | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Scale | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Repair | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Roll | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Wait | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Full | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Partition | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Zero | Stop | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Wait | Observe |
| Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop | Stop |

**输入按以下顺序产生。** `end` 在任意时点优先，随后是 `fence`。除 Observe 外，其余状态在批次回执、冲突、让出、到期或有效唤醒时只接受 `next` 回到 Observe。没有事件就保持原状态，不产生新请求。工作态收到非法符号进入 Wait、报告协议错误并安排一次重读。一次 Observe 只向一个工作态发出一次有界批次。

| 顺序 | 输入 | 守卫 | 本次转移的唯一输出 |
| --- | --- | --- | --- |
| 1 | end | M.uid 已变、M 删除或失租 | 停发，撤销本进程未发送工作，释放队列。MS 删除走 Kubernetes GC，新 owner 单独建机。读失败不算删除 |
| 2 | fence | 缓存未同步、全局身份或操作状态不可信 | 零业务写，等待同步或报告原因并重查。有局部冲突只锁关联范围 |
| 3 | meta | 轻量无阻塞的必要元数据差额：缺目标 ControllerRevision、失效 `/scale` 代表重选、前置同步插件，或无协调依赖的独立 Role `A[r]` 晋升 | 只执行明确列举的元数据项，每项带独立谓词；不因无关 `T` finalizer 阻塞，不写 `settled-quotas` 等 MS 业务账本注解（见[约束 C6](constraints.md)） |
| 4 | resume | 严格限于不可逆或在途 API 写的收尾：合法 Pod 删除标记（`S_marked`）续删、已核实 `tail` 清理、`Patch.finish` 结清、B 仍需时的剩余原 UID 补丁（`Patch.patch_next`）、有效 `G` 兑现或 `Doubt` 到期复核 | 只续办原范围或核销已提交结果。单纯等待不占本类；`Patch` 故障走 `repair`，过时 `I[B]` 淘汰走 `size`/`roll`。连续续办遵守下述让出规则 |
| 5 | size | 有可执行的显式调量、净增、缩零、纯超量缩容、过时 `I[B]` 清零/缩容，或新组初建 | 仅在 `FATE_RETAINED` 保留组上生成子扩缩（`Patch` 中按[约束 C5](constraints.md)冻结该单元内部子 Role 扩缩），先补缺再减净多余，禁止同轮启动新的主动换版；纯扩缩与滚动预算 `U/S` 解耦（[约束 C4](constraints.md)） |
| 6 | repair | 有仍需修复的已证实损坏、缺 rank、故障宽限到期、`Patch.fault` 策略允许恢复或辅助物缺失。按 Phase 2 命运划分屏蔽 `FATE_DISPENSABLE` 组的非依赖关键补员 | 只做合法故障范围的恢复。故障在分类之前就扣健康，不能被上面的 size 掩盖；不依赖滚动预算 `U/S` |
| 7 | roll | 生效层滚动预算合法（`U > 0` 或 `S > 0`），且有合法换版、主动回滚、过时 `I[B]` 淘汰退出或滚动多余量收尾 | 用数量章顺序选原地改、先建或先退中的唯一动作，整批同类。未满足的扩容量所依赖的健康容量不得主动删除；`U=0` 且 `S=0` 时仅阻断本类并报告 `InvalidRolloutStrategy` / `InvalidHashSpec` |
| 8 | empty | 校验通过，显式清空且无在途或残留 | 维持基线，报告 ScaledToZero |
| 9 | split | 校验通过，精确配比已达且仍有独立稳定版份额，必要容量 Ready，无过渡版和相关未结操作 | 维持稳定版和当前目标版，报告 PartitionReached |
| 10 | full | 所有正规模（在服）目标全部完成且非分区，校验通过 | 按[终点投影](states.md)发布并同步推进稳定引用（休眠 Role `replicas=0` 不阻断在服晋升，见[约束 C6](constraints.md)）。写冲突重观测 |
| 11 | wait | 其余所有输入 | 选择首个阻塞原因，报告范围和唤醒条件，没有超时依据不循环重排 |

**防止大组长期挡住扩容。** 先处理会改变候选授权或预算的必要续办。若剩下的都是独立范围的续办，同时有安全可执行的 `size`，则**仅当上一轮确实实际派发了至少 1 笔 `Resume` 写请求时**，本轮把 `resume` 谓词置假，让给 `size`（`lastClass` 只在真实发出 `>= 1` 笔网络写后更新，避免空批次导致误让出或活锁）。下一轮仍按表从头判断。`lastClass` 只保存在内存。换主先核对可见的未完工作，首轮不因上一任的类别让出。新的破坏性换版不能靠此规则插队。

#### Phase 2 · 自顶向下命运划分（取代旧父级预演）

在 Phase 1 完成自底向上投影、得到所有父组与子池的只读账本后，根 worker 先执行纯函数 `DirectRetirableSet(parentPool)`，**不依赖 `S==0` 或先建顺序**，直接判定哪些盈余父组在当前快照下已具备安全退出条件：

1. **直接可退判定 `DirectRetirableSet(parentPool)`。** 任一非退出父组 `g` 落入 `DirectRetirableSet`，当且仅当同时满足：① 所属版本有盈余（`可退[v] > 0`）；② 父池 `主动退出额 > 0`（若 `g` 为健康 `R` 还须 `健康余量 > 0`）；③ 反向依赖闭包与驱逐保护检查通过；④ 若退出 `g` 后活跃组数将低于 `N`，则下一份待补目标的启动依赖与协调许可已就绪。按决胜全序依次模拟扣减，最多取本轮父池可用退出额对应的前缀。
2. **三互斥命运分区。** 对每个父组 `g` 赋予且仅赋予以下三种命运之一，逐层下传至 `Q2`、`Q3`：
   - **`FATE_EXITING`**：`Unit` 处于 `Drain / Cleanup / SealGuard`。只允许原承诺收尾（`S_marked` 续删、已发清理核销，走 `Resume`），**屏蔽一切新子意图**。
   - **`FATE_DISPENSABLE`**：`g ∈ DirectRetirableSet`。该父组已具备直接淘汰资格，**屏蔽该组内旧版子 `Scale-up` 和非依赖关键的局部 `Repair`**（若本轮另有 `Roll(CREATE B)` 因 `S > 0` 先建，也不会在等待期间白白给即将淘汰的旧组扩容或重建旧 A，从而在 `U > 0 && S > 0` 全部组合下统一解决 R-01 部分标记与 R-07 缺员淘汰问题）。
   - **`FATE_RETAINED`**：其余必须继续保留的父组。若 `g` 处于 `Unit=Patch(I)`，按[简化约束 C5](constraints.md)冻结 `g` 内部的子 Role 扩缩；否则正常生成子层 `Scale`/`Repair`/`Roll` 候选。
3. **无副作用、无预支。** 命运划分是纯只读函数，不写入 API、不消耗预算、不预记 `G`。若本轮执行其他类别、核验冲突或中途目标变化，下一轮从最新快照重新划分。

以 `N=1` 的旧组 A 为例，模板发 B 并要求组内多一个实例。新布局下 A 缺员，`R=0, E=1`：
- 当 `U=1, S=0`（`L=0`）时，A 落入 `DirectRetirableSet` 获判 `FATE_DISPENSABLE`，子级不新建旧 A，根机直接 `Roll` 退 A 并留 `G(B)`；
- 当 `U=1, S=1`（`L=0`）时，A 同样获判 `FATE_DISPENSABLE`，子级不新建旧 A，根机借 `S=1` 直接 `Roll(CREATE B)`，彻底消除旧 `PreviewParents` 在 `U > 0 && S > 0` 时漏判导致的白建旧 A 问题；
- 当 `U=0, S=1`（`L=1`）时，主动退出额为 0，A 获判 `FATE_RETAINED`，保留组先按 `Scale` 补齐，随后并行等新旧版就绪。

初建仍有本进程创建预期时由 resume 续办。已有 r 缺 rank 且无对应在途，进入 repair。只有已确认的 loss 可以按恢复策略扩大范围。无损失证据的 build 只允许按历史补 rank。整份 r 或 g 消失又无保留依据时，按实际净缺口进入 size。保留组的局部补员不得重复计为新份。只剩孤立 PG 或 Service 的恢复案例中，tail 的清理走 resume，对应的补量在清理核销前不满足 size。独立范围仍可推进。所有工作态只允许从 Observe 进入时触发动作，Wait 自环不重复写。每轮末尾统一投影 status，允许与同一类工作同轮写。不能预测未观察到的 API 结果。若有已承诺的操作等待外部事件，可继续同一 M 无冲突的其他工作。持续的显式调量可能推迟发布，输出等待原因和队龄，不能为了公平绕开预算。

### 2.3 Hash 的 SG 和 Role 实例共用的生命周期 DFA

每个逻辑 ID 按代际 `(MS UID, logicalID, epoch)` 在本进程实例化一个单元投影。`q0=Scan`，`F={Ready,Gone}` 表示该单元已可用或该 epoch 已彻底退场。是否达到 MS 版本目标仍由根判断。表中每一列都来自当前完整观察，`err`、`retry` 不覆盖已知承诺。初次接管允许直接看见进行中的任意合法状态。

| Unit | err | retire | partial | change | booked | loss | tail | absent | build | down | up | retry |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Scan | Guard | Drain | Marked | Patch | Reserve | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Reserve | Guard | Drain | Marked | Guard | Reserve | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Build | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Unready | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Ready | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Lost | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Patch | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Marked | Guard | Drain | Marked | Patch | Guard | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Drain | SealGuard | Drain | SealGuard | SealGuard | SealGuard | SealGuard | Cleanup | Gone | SealGuard | SealGuard | SealGuard | SealGuard |
| Cleanup | SealGuard | SealGuard | SealGuard | SealGuard | SealGuard | SealGuard | Cleanup | Gone | SealGuard | SealGuard | SealGuard | SealGuard |
| SealGuard | SealGuard | Drain | SealGuard | SealGuard | SealGuard | SealGuard | Cleanup | Gone | SealGuard | SealGuard | SealGuard | SealGuard |
| Guard | Guard | Drain | Marked | Patch | Reserve | Lost | Cleanup | Gone | Build | Unready | Ready | Guard |
| Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone | Gone |

按列从左到右严格归约：`err(1) > retire(2) > partial(3) > change(4) > booked(5) > loss(6) > tail(7) > absent(8) > build(9) > down(10) > up(11) > retry(12)`，最后 `retry` 兜底。将 `change / booked / loss` 置于 `tail / absent` 之前，确保唯一 Pod 外部真实丢失时命中 `loss → Lost`（而不是误进 `Cleanup`）、已建 PG 但首 Pod 尚未可见的本进程预约命中 `booked → Reserve`、原地更新中的瞬时零成员仍由 `Patch` 归约。**单元机只分类，不直接发请求。** 先按职责范围归约证据。子 r 有损失时，只有确实导致必要角色容量不足才把缺员传给父级。超额副本损坏只上报该实例，不能将仍有完整必要容量的父组降为 W。进入各状态的固定输出是下面的计数和上报。所有真实创建、恢复、修补和删除由根机选中后走写请求机。

| 输入 | 判据与输出 |
| --- | --- |
| err | 必需历史、UID、标记、父子关系或原地注解互相矛盾，或读不完整。Guard 锁住范围，保留原物理占用和已知损失，不能通过错误恢复撤销承诺 |
| retire | 本进程首标成功并冻结整个单元，或所有剩余 Pod 均有同范围合法标记，原 UID 尚未清空。计 T，只上报原范围续办。父 g 退出屏蔽子操作。晚到的 Ready 不改变该符号 |
| partial | 本进程没有整单元承诺，仍有同一范围已标和未标的成员。计一份 W，锁住该单元并上报已标记原 UID。由 Resume 续删这些 UID，禁止追加未标成员。标记消失后重观测，缺员本身不产生 loss |
| change | 合法可验证的原地操作仍未结算，计 I（矛盾证据已由前面的 `err` 拦截进 `Guard`；`Reserve` 尚无实体不接受 `change`）。部分应用、截止、过时淘汰或应恢复由下述 Patch 表归约。转为退出需先有对应首标提交 |
| booked | 本进程已预约新单元，尚未观察到第一个 Pod，计 Q。已进入 `Build / Unready / Ready / Lost / Patch / Marked` 的单元不回退到 `Reserve`（收到 `booked` 走 `Guard`） |
| loss | 排除已有补回请求、主动删除和正常缩量，检查原 UID 外部真实删除（含唯一 Pod 外部消失）、有建立证据的丢员、策略允许且到期的失败。计 W，上报恢复。已开始的局部补回优先按其操作证据归入 build，不重复启动恢复 |
| tail | 非上述状态，已确认原成员消失、无引用、无已知在飞请求，只剩应清的辅助物（PG / 专用 Service）。单 Role 组或全部 Role 缩零导致零 Pod 且无同进程换员保留依据时同样走 `tail/absent → Cleanup/Gone` 后按最新 `D` 重建，消除与换主后的行为分叉。Cleanup 上报按 UID 清理，不能按 PG 复活原单元 |
| absent | 对普通态：证实原身份无成员、无保留义务、无未决创建和残留，终止该 ID 机；对已进入 `Drain / Cleanup / SealGuard` 的退场机 `(id, epoch)`：表示该 epoch 冻结的 `S_marked` 与本 epoch 在飞清理写已全部结清，终止旧 epoch 机（见下段代际交接规则） |
| build | 仍有保留依据，初建、补建、扩容尚未齐，或无离线丢失证据的可确认缺口。计 W，按历史上报补齐。额外副本尚未齐但必要集合已可用，不满足此行 |
| down | 数量已齐但尚不可服务，或已有驱逐损失。计 W，普通未就绪只等待，不能触发删除 |
| up | 应用历史可证、必要成员齐、所需 Pod 全 Ready、无影响服务的未决写，计 R。额外坏实例只影响它自己和必要的收尾 |
| retry | 无法分类，保守进入 Guard，等待重读或处置 |

**`SealGuard` 代际交接规则（零复活且保证有限终止）。** 同一父组下的 Role 标记只归到对应 r，不得在 g 上拼成整组退出。Marked 在标记 UID 全部消失后重新按其余实物判定，不把计划内删除转为 loss。Guard 只有在完成实时重建且证据无冲突后才接收正常符号。已经进入 `Drain` 或 `Cleanup` 的退场机 `(id, k)` 冻结其负责范围——**仅包含 `S_marked`（已承诺删除的原 UID）与本 epoch 已发出的清理写**。若此时出现此前未纳入的迟到未标记 Pod（如 `partial` 或 `up`），`(id, k)` 转入 `SealGuard`：① 立即停止发起新的 PG / 专用 Service 删除；② 迟到未标记 Pod 立即按 UID 去重计入物理占用（绝不计入 `R`）；③ `(id, k)` 仅继续结清自己冻结的 `S_marked` 与已发在飞写；④ 一旦 `S_marked` 与在飞清理写全部核销完成，`(id, k)` 接收 `absent → Gone` 永久终结（`Drain / Cleanup / SealGuard` 永无到 `Ready` 的路径），父键随即在下一轮以 `(id, k+1)` 从 `Scan` 启动新机接管幸存未标记 Pod（仍需则补 PG，超额则正常选退），新机绝不继承旧 epoch 的删除授权。

#### Patch 状态怎样向根机报告（受[约束 C5](constraints.md)简化）

`change` 先于 `loss`，因此 Patch 自己也要检查过时淘汰、故障与期限。按[约束 C5](constraints.md)，**当单元 `u` 处于 `Patch` 时，冻结 `u` 内部的子 Role 扩缩**（同 MS 其他组照常扩缩），因此删除旧稿的 `reduce` 与组内子 `supply`；同时将过时版本的退出与让路置于 `fault / patch_next` 之前，彻底消除优先级反转与 `None / -1` 僵尸 GPU 死锁。下表按从上到下首个命中归约，每行对应唯一的输出与根类别：

| Patch 输入 | 本轮判据 | 输出 | 核销与根类别映射 |
| --- | --- | --- | --- |
| inspect | 有未核清的写请求（`Sent / Doubt`）或已标子成员正在退出 | Check | 有可执行原范围续删或到期复核时走 `Resume`；未到点只 `Wait` |
| finish | 全部所需成员布局、目标镜像生效、健康和 Ready 均核实，无异常 | Finish | 走 `Resume` 分批结清原地注解，读回后按实物重投影 |
| exit_obsolete | 无在飞写，且满足其一：① 显式清零（`N=0`）或父组命运为 `FATE_EXITING / FATE_DISPENSABLE`；② `B` 在当前配比已盈余（`C[B] > D[B]`）且满足下述安全退出门（Gate A 或 Gate B，对 `None` 与 `-1` 同样生效） | Exit | 显式清零或纯缩量走 `Scale`，换版淘汰走 `Roll`；仅在首标确认后由 `I` 转 `T`（`Drain`） |
| hold_obsolete | 无在飞写，`B` 已盈余（`C[B] > D[B]`）但退出门尚未满足（如 `U=0, S=1` 需先建 `C`） | Hold | 零动作，本单元 `Wait` 并主动让出根机去执行 `Roll(CREATE C)`；绝不为过时坏 `B` 继续补员或打补丁 |
| fault | `B` 仍为当前目标所需（`C[B] <= D[B]`），且存在真实丢员、策略允许且到期的原成员故障，有可执行恢复步骤 | Recover | 走 `Repair`（不再冒充 `Resume`），仅按策略恢复受损范围；`RoleRecreate` 不连带健康兄弟 |
| patch_next | `B` 仍为当前目标所需（`C[B] <= D[B]`），且存在仍需补丁的可验证原 UID（或受损原成员待按承诺版 `B` 补齐缺失 rank） | Continue | 走 `Resume`，仅对可验证的原 UID 发补丁或补缺失 rank，不扩大到新子扩缩 |
| overdue | `B` 仍为当前目标所需（`C[B] <= D[B]`），期限已到且无可执行恢复（如替代 B 仍 Pending，或策略为 `None / -1`） | Block | 走 `Wait`，报期限、阻塞成员与 `InPlaceRecoveryBlocked` 事件，不循环重建替代 UID |
| pending | 其余情况 | Wait | 走 `Wait`，等容器切换、Ready 或最早有效期限，不抢占根的 `resume` |

**过时 `I[B]` 的两道安全退出门（Gate A / Gate B）。** 当 `B` 已被新目标 `C` 或回退淘汰（`C[B] > D[B]`）且无在飞写时，只要满足任一道安全门即可经 `exit_obsolete` 申请退出（不再限定恢复策略，**`None` 和 `-1` 同样适用**，因为淘汰过时盈余版本属于发布/缩容收敛，而非故障强杀）：
- **Gate A（健康余量充足）**：池内健康实例数 `sum(R) >= N`（例如 `U=0, S=1` 下新创建的 `C` 已 Ready），通过反向依赖、驱逐与 UID/RV 检查后直接退出过时 `I[B]`。
- **Gate B（期限到期或已切回 Recreate）**：`progressDeadlineSeconds` 已到期或 `updateMethod` 已切回 `Recreate`、局部原成员恢复已结算，在私有模拟副本上将这份 `I[B]` 暂视作 `W[B]` 后，通过独立预算（`U/S`）、反向依赖、驱逐与下一份 `G`（若退出后低于 `N`）的完整核验；增加的坏版退出额仅限本单元使用，不得转借他人。新退出首标成功才由 `I` 转 `T`，标记回执不明锁住复核。

这里的 `Check、Finish、Exit、Hold、Recover、Continue、Block、Wait` 是纯归约符号，均不新增根状态。`finish` 可以在到期后生效。普通 Pending 替代成员缺少原补丁，不能据旧期限命中 `fault`。更新期间另见外部真实丢失且 `B` 仍需时，由 `fault` 走 `Repair` 处理并重新检查完整性。

### 2.4 单次写请求 DFA

本进程内每个请求用 `(M.uid,本轮编号,step,objectUID或确定名)` 区分，`q0=New`，`F={Applied,Rejected}`，分别是效果证实与证实未发生。一次重试属于同一个逻辑意图。首标明确失败允许放弃候选，已标记 UID 的 DELETE 失败仍需核实续办。

| Write | submit | ack | unclear | yes | no | pending | retry | clash |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| New | Sent | Check | Doubt | Applied | Rejected | Check | Check | Check |
| Sent | Check | Accepted | Doubt | Applied | Rejected | Sent | Check | Check |
| Accepted | Check | Accepted | Doubt | Applied | Check | Accepted | Check | Check |
| Doubt | Check | Accepted | Doubt | Applied | Rejected | Doubt | Sent | Check |
| Check | Check | Check | Doubt | Applied | Rejected | Check | Check | Check |
| Applied | Applied | Applied | Applied | Applied | Applied | Applied | Applied | Applied |
| Rejected | Rejected | Rejected | Rejected | Rejected | Rejected | Rejected | Rejected | Rejected |

身份矛盾先归 `clash`，其次是可证明结果的 `yes/no`，再依次判断有权首次 `submit`、已接受 `ack`、首次超时或刚恢复的未决证据 `unclear`、到期复核后确认仍有权限对同一意图幂等重试 `retry`，其余 `pending`。只有 New+submit 和 Doubt+retry 可以发这一步请求。Accepted 继续观察，Doubt 锁住对应占用并到期复核，Check 强制重新取证。请求机是进程内的。换主后只对可见证据所要求的动作创建新请求机，不从缺口重放旧进程的请求。`unclear` 只在新证据到达时产生一次，持续未决而未到期为 pending，复核到期、身份和授权有效且可幂等时为 retry。示例为本进程复核 CREATE 超时 的 `New → Doubt → Sent → Accepted → Applied`，依次输入 unclear、retry、ack、yes。冲突证据未排除时保持 Check。

`yes` 对标记和版本引用更新要读回目标 UID 上对应的字段，CREATE 要核完整身份，DELETE 要确认原 UID 不再存在，原地 PATCH 以读回该 UID 上的目的镜像 spec 和受保护的操作记录为写入生效。实际容器切换和 Ready 由单元机另验，不能把 Pending 当成写请求一直未核清。DELETE 202 进 Accepted。`no` 需要明确无副作用且没有更早未决写。409 先核对赢家，不能把已成功的重试冲突当作整个 op 失败。Rejected 只终结这次请求，已提交范围的子步骤仍要重新排队。无法确认的超时不会进入 Rejected。

## 3. 一轮执行和组合轨迹

`onFact` 和根队列公用。Q0 原子取走本批输入后执行[入口分派](design.md)。Index 在自己的分支返回。下面只展开 Hash，`facts` 为本轮输入，处理期间到达的新事实留在下一批。

```text
onFact(evt):
    merge(ownerUID, affectedScopes, originalUIDs, dueTimes)
    addOnce(Q0, ownerKey)

hash.Reconcile(ms, facts):
    view, due = observeAndJoin(ms, facts, indexedObjects, receipts)
    if globalFence(view): return holdAndRecheckWithoutPublishing()
    checks = validateSpec(view)                     # C4: P_eff = min(P,N); U=S=0 仅阻 Roll
    units = foldByOriginalScope(view, due)          # Phase 1: Q3→Q2→Q1→Root 自底向上纯投影
    pools = projectAllPools(units, reservations, evictions)
    fates = classifyFates(view, pools, checks)      # Phase 2: EXITING / DISPENSABLE / RETAINED
    actions, blockers = collect(view, pools, fates, checks)
    symbol = reduceRoot(view, executable(actions), lastClass)
    plan = simulatePrefix(symbol, actions, fates, copy(pools))
    if plan:
        prefix = recheckOrDiscard(plan, currentUID, lease, inputs)
        registerExpectations(prefix)
        sent = executeOneClass(prefix)              # 未发撤回，未知留账
        if len(sent) > 0: lastClass = symbol        # 仅实际发出写请求才更新公平让出位
        joinReceipts(sent)
    if currentAndComplete(view) and noChangedInputs(view):
        publishObservedOnly(view, checks, blockers, symbol)
    else:
        markForFreshObservation(ms.uid)
    return earliestWakeup(ms.uid, dirty, due, receipts, blockers)
```

**回执与状态分离。** `registerExpectations` 只登记核准前缀。截断、超时或部分失败逐请求走第 2.4 节的写请求机。若业务写可能改变计数、引用或终点且尚未重观测，禁止用旧快照发布完成。状态冲突只触发新观察，不能重放原业务批次。根本轮不发业务写时也可报告已证实的受阻原因。针对同一 UID，所有工作态都经 next 返回 Observe。

| 竞争输入 | 归约和唯一行为 |
| --- | --- |
| 同一批次看见已承诺的旧组、迟到的 Ready 和新的扩容 | Unit=Drain。能续办且不满足连续 Resume 让出条件时先 Resume。只等 finalizer 或命中让出条件时，有独立空间则 Scale，绝不复活旧 g |
| 扩容和故障同时到达，受保护 A 已不可用 | 先扣 A 的健康，存在独立扩容就 Scale，下一轮 Repair。没有可用净增时优先 Repair。不会用旧 Ready 额度先滚另一个健康实例 |
| 子 Role 缩零和父级整组退出 | 父范围先选，不再为该组单独选子缩量。已提交的子退出仍按原 UID 结清 |
| 两个组争最后一份 U | 依全序挑一个，模拟后健康余量归零，第二个不获授权。watch 倒序不改变结果 |
| 停在 2A+3B，调高 P 到 3，无其他工作 | `Partition → next → Observe`。能反向替换则 `roll → Roll`，没有合法动作则 `wait → Wait`。3A+2B 全部 Ready 且无残留后才由 Observe 经 split 回到 Partition |
| A → B 未完成，目标改 C 且 P 同时下降 | 若必须先结算旧请求，按原范围续办。可切换时经 meta 记录新目标。再观察时只用最新配比。不重放旧 P，不晋升迟到的 B。正向和反向共用 roll，由缺口和候选全序选出一个批次 |
| 首标前看到 P 调高 | 放弃旧计划，零 DELETE。首标已成功则本进程完成原范围，再按新 P 重算 |
| 只标记 entry，worker 未标，随即换主 | 新机 Scan 经 partial 进入 Marked，根 Resume 只续删原 entry。原 UID 消失、r 仍需保留且缺员时经 build 进入 Build，根 Repair 只补 entry |
| 只看见两个未标记的成员，缺最后一个 worker | 无证据时 Scan 经 build 进入 Build，按历史补一个。确认当前进程见过该 worker 并因外部删除而缺员时，输入 loss，进入 Lost |
| 唯一 Role 先退、无 PG 和 Service，此时发 C 并换主 | 没有存活成员或其他依据时按最新配额补新 g 和各 Role，不继承旧 G(B) 或旧身份。例如 P=0 时补 C，N=P=1 且 A 仍为独立基线时补 A |
| 换主后仅有无引用的旧 PG | 核明后 Scan 经 tail 进入 Cleanup。先清旧 PG，再按当前净缺口决定是否创建新 g |
| 仅 PG 和新建预约，重复 Add 到达 | Unit=Reserve，一个 Q，根 Resume 同一创建，不再申请第二份 |
| 旧对象被同名新 UID 替换后收到旧 Delete | 原机 Gone 或 Guard，新对象独立核验。旧授权永远不能套用新 UID |

同一份输入包含实物、可信标记、进程内预约、已见证的丢失、有限时钟比较结果、分配器返回值和当轮策略。归约、候选全序、预算模拟和副作用批次均固定。环境选择哪个请求先完成、某次 watch 是否丢失，是下一轮输入变化。它们不能表现成同一状态、同一输入下的两条无条件出边。

### 3.1 逐轮对照单元、根和主条件

每行取一次观察。列中的单元输入来自该行关注的一个 g 或 r，根动作和公开状态来自整个 MS。表内从 Scan、Observe 开始查表，主条件仅列可信快照，未列的其他范围假定无阻塞动作。Patch 列只在 change 时使用，表示第 2.3 节的细分输入。执行结果必须等下一轮核实。

| 观察切片 | 单元输入 | Patch | 根输入 | 公开输入 | 应得单元 | 应得根 | 应得主条件 | 本轮解释 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 · 换主后只标了 entry | partial | — | resume | pending | Marked | Resume | Progressing | 同版缩量中只续删原 entry，worker 未获授权 |
| R-02 · `/scale` 4→3 且 U=S=0 纯缩容 | up | — | size | pending | Ready | Scale | Progressing | 纯缩容与滚动预算解耦（C4），直接缩回 N=3；无换版不误阻 Scale |
| R-02 · U=S=0 遇换版被阻 | up | — | wait | update | Ready | Wait | UpdateInProgress | 仅阻断 Roll 并报 InvalidRolloutStrategy / InvalidHashSpec，不误伤纯扩缩与状态发布 |
| R-03 · 补丁已写入，镜像等待 | change | pending | wait | update | Patch | Wait | UpdateInProgress | 整组占 B 一份，冻结该组内子 Role 扩缩（C5），等容器或期限 |
| R-03 · 另一组仍可扩容 | change | pending | size | update | Patch | Scale | UpdateInProgress | 仅冻结 Patch 单元本身，同 MS 其余组正常扩容 |
| R-03 · B 仍需，原成员到期可恢复 | change | fault | repair | update | Patch | Repair | UpdateInProgress | `fault` 映射至真实 `Repair`（不冒充 Resume），仅按策略恢复受损实例 |
| R-03 · 替代 B 未就绪且仍需 B | change | overdue | wait | update | Patch | Wait | UpdateInProgress | 仍需 B，报 InPlaceRecoveryBlocked，不沿用原期限反复删替代 UID |
| R-03 · 已发 C，U=0、S=1 需先建 C | change | hold_obsolete | roll | update | Patch | Roll | UpdateInProgress | 过时 B 主动让出根机，由 Roll 先建 C，绝不为坏 B 继续补员或打补丁 |
| R-03 · 已发 C 且满足退出门（含 None/−1） | change | exit_obsolete | roll | update | Patch | Roll | UpdateInProgress | 满足 Gate A（R>=N）或 Gate B（到期/切 Recreate + 独立预算），首标成功才转 T |
| R-04 · 缺少调用方所需历史的依赖 | down | — | wait | update | Unready | Wait | UpdateInProgress | 协调分量共同晋升（C2）；缺兼容依赖闭包时拒绝不兼容启动，不挖空 |
| R-06 · 半灰度全未就绪且 U=0、S>0 缩容 | down | — | wait | update | Unready | Wait | UpdateInProgress | 取消 settled-quotas（C6），保守等待 Ready 或清分区/S=0，零额外 MS PATCH |
| R-07 · 父可退（含 U=1、S=1） | build | — | roll | update | Build | Roll | UpdateInProgress | Phase 2 判父组 `FATE_DISPENSABLE`，屏蔽旧版子扩缩，直接 Roll |
| R-07 · 父仍需保留（U=0、S=1） | build | — | size | update | Build | Scale | UpdateInProgress | 主动退出额为 0，父组 `FATE_RETAINED`，先补齐再并行等就绪 |
| R-11 · 第一组尚在冷启动 | down | — | wait | pending | Unready | Wait | Progressing | 同一冷池种子已满，第二组连前置资源都不能写 |
| R-12 · 含休眠 Role 的在服目标全就绪 | up | — | full | ready | Ready | Full | Available | 在服（replicas>0）全量收敛即推进 currentRevision（C6），休眠 Role 唤醒时直建最新 B |
