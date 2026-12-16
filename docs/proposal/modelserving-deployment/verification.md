# 五 · 架构取舍、交付和验证

[总览](README.md) · [兼容](migration.md) · [预算](rollout.md) · [生命周期](lifecycle.md) · [DFA](state-machine.md)

## 1. 为什么先保留逻辑 SG

**删除动作需要跨重启的证据，但不要求每个副本有一个 Kubernetes 对象。** 有序接管、PG 可选、保留组更换唯一 Role、两层恢复和驱逐并发决定了最小数据。只接受一个方案作为首版写路径，不能在不同控制器版本间猜测当前用哪套事实。

| 选项 | 能解决什么 | 代价或不能解决的事 |
| --- | --- | --- |
| 仅靠实物和事件，缺员一律重建 | 没有额外持久写 | 初建半组也会被判为故障，删除中断可能补回。PG/Service 可选，leader 交接时事件不完整 |
| 只在各 Pod 标记删除 | 能认出已经标记的旧 UID | 重启时不能知道尚未标记的兄弟是否也应删完。保留该限制可以省掉跨对象提交，但不能承诺完整范围 |
| MS.status 逐实例表 | 单个有条件的状态写，可同时保存实例完整性、目标和删除范围 | 单个状态对象热写，规模随实例数增长，影响所有 watcher，旧二进制可能丢字段 |
| **逻辑 SG、分层内存队列、按 MS 的有界在途记录** | 保留 owner，两层共用同一协议，先提交整次范围，支持仅 PG 或无 PG，驱逐与授权有共享比较点 | 仍有一个热写对象，新增内部写保护、标记和恢复协议，不能识别所有无痕离线丢失。容量满会反压 |
| SG CR | 每组 UID、独立的队列和写入、支持离线 GC 与直接观测单组 | 仍需 Role 实例协议，跨组预算与驱逐仍需统一。为每个 SG 增对象，兼容期要识别两条 owner 链 |
| SGSet → SG → RoleSet → Role | 每一层能独立看 revision 和状态 | 最多四层期望/实际交接、额外写流量和 GC。混版、依赖及两层预算仍需跨对象协调 |

单独为了队列并发、创建随机 ID 或定位孤立 PG，无需 SG CR。**重新评估的触发条件**为必须在 MS 存活且控制器离线时由 GC 完成整组删除、需要可单独授权/操作的组 API、无痕离线丢失也必须精确识别、或下文的两类压力测试表明 tracker 的对象大小、冲突或调量延迟无法满足生产目标。尤其对一个巨大 SG，单独加 SG CR 仍然只有一个写热点。应比较同一语义下的两份实现。

**若选择 SG CR。** 沿用 MS 的唯一分配、全局预算和历史，SG controller 负责被授权组的 PG、Service、Role 实例与组状态。新 g 才建 CR，以 CR UID 作为新所有者，固定父 UID、组身份、调度身份和创建世代。更新数量和目标通过带 generation 的受控 spec，status 带 observedGeneration。不能假设“用户不会写这个 CR”，需 RBAC 和不可变校验。存量 g 仍由 MS 直接管理，按逻辑身份统一扣费。首次整组自然替换才改变 owner 链，不 patch 活 Pod 的 controllerRef。局部 Role 更新仍留在原父级，允许长期双读。清理时分别核对两条 owner 链与最终 Pod UID，绝不让两个控制器同时管理同一个 g。新 CR 落地前先部署双读 webhook、关联索引与兼容回退版本。

## 2. 可以借鉴的实现和差异

| 一手资料 | 借鉴 | 本设计需要补充 |
| --- | --- | --- |
| Kubernetes v1.37.4 [Deployment](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/deployment_controller.go#L617-L657)、[新版份额上限](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/util/deployment_util.go#L813-L836)、[ReplicaSet](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/replicaset/replica_set.go#L579-L719) | 缩放分流、目标版本不超过期望数、限批与 expectations | [终止时实际消耗可能高于 replicas+surge](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#terminating-pods)。这里主动把 T 计入上限，代价是可能等待终止。内存 expectations 不提供换主后的操作证明 |
| client-go v0.37.4 [workqueue](https://github.com/kubernetes/client-go/blob/v0.37.4/util/workqueue/queue.go#L224-L302) | 同键去重、处理期间变脏、Done 后再入队 | 不同子键没有互斥保证，最终授权回到 M |
| LWS v1.1.0 [Hash 身份](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L55)、[分区限制](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643)、[DisaggregatedSet](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/disaggregatedset/rollout-strategy/_index.md#L49-L76) | 组身份与 rank 分开，保留稳定版，按角色比较实际数量 | LWS Hash 不支持非零 P。这里还要支持反向计数和老对象切换 |
| RBG v0.9.0 [Stateless 分配与缩量](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/scale.go#L311-L370)、[计数](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L110-L153)、[反向更新](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L65-L119)、[外层](https://github.com/sgl-project/rbg/blob/v0.9.0/api/workloads/v1alpha2/rolebasedgroupset_types.go#L81-L91) | 无序实例、按版本筛选候选和调高 P 后主动回滚 | 本设计只给已确认的稳定版和当前目标版分配份数，单独处理过渡版。外层也需去序号 |
| [Grove #918](https://github.com/ai-dynamo/grove/pull/918)、[LWS #1319](https://github.com/kubernetes-sigs/lws/pull/1319)、[Volcano 2006640 的 PG 处理](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/controllers/podgroup/pg_controller_handler.go#L69-L135) | 空洞与退出分开、worker UID 证据、PG 清理的实际边界 | 不能依靠 leader 永远存活或其他控制器替 MS 回收 PG |

在这些资料中未找到同时覆盖两层无序、非零精确 P、原 owner 一滚迁移和两层重启续删的完整先例。

## 3. 容量与并发成本

设 M 有 G 个组、K 个 Role 名、I 个 Role 实例、P 个 Pod、V 个历史引用，B 为同时未完成的授权数，本节 P、B 仅指规模。冷接管按索引预计扫描 O(G+I+P+V)，另计依赖边和候选排序。稳态最小重算范围为脏实例、所属 Role 的候选和受影响依赖、组与 MS 的计数增量。全局预算、变更目标与接管仍可能触发全量扫描。最坏候选排序 O(I log I)，按每个候选重复 LIST 全 MS 不可接受。

tracker 近似为 `header(K)+Σactive(B)+evictions`。准备标记成本落在被操作的 Pod 和专用资源。若一次整组退掉 k 个 Pod、s 个 Service 和一个 PG，单独计算退出就约有一次 Prepare、一轮 k+s+1 个标记、一次 Commit、k+s+1 个删除及一次结清。创建另有 Birth 和结清，事务可以按批合并。**少一次模型启动不保证总 API 请求下降。**

下表是容量算例，假定基础项 4 KiB、每条操作编码后 512 B、每条稳定成员表行 64 B，暂不含驱逐、metadata 和 watch 复制。数字是估算输入，不能当测量。按 16 组或实例同时操作、每组两 Role 实例举例。

| 拓扑 | 逐实例表 | 在途记录 | 需要测的极端 |
| --- | --- | --- | --- |
| T1，1,000 组，每组两个实例，每实例两个 Pod | 4+125=129 KiB | 同时 16 个组和 32 个子预约约 28 KiB | 4,000 Pod 的冷接管、组批次进度、驱逐并发和长尾 PG 清理 |
| T2，4 组，每组 300+600 个实例，每实例一个 Pod | 4+225=229 KiB | 同时 16 个 Role 预约约 12 KiB | 单池调量、大组持续续办时无冲突首笔扩容延时、依赖重算及故障导致的长期在途 |
| T3，1 组、3,600 个单 Pod 实例 | 4+225=229 KiB | 正常 16 个预约约 12 KiB。若 3,600 份同时无法建齐，未限流时约 1,804 KiB | 提前反压、保留收尾空间、测恢复时间。SG CR 也要单独处理大组 |

批次上限只限单轮，**不限制积压**。按实际编码后的字节限制在途，先测最坏的长名、多个历史、故障重试和驱逐共存。对照同一模板和故障序列，比较基线、逻辑 SG、SG CR 原型。采集每类资源的 CREATE/PATCH/DELETE/LIST 和请求响应字节、watch 字节、409 次数、重试放大、tracker 峰值、常驻内存、排队 P50/P95/P99、更新中扩容请求到首个有效 CREATE 的延时、最小 Ready、峰值 Pod 和 GPU。记录限速、节点和调度策略。规模模拟先用 KWOK，真实 gang 和切换验收用 Kind。用户流量和真实 GPU 成本另测。

## 4. 验证与发布顺序

**设计期可验证部分。** 在基线运行现有定向 Go 测试，确认两层恢复序号、旧历史、分区、PG 和协调边界。离线从四张转移表读取矩阵，逐行验证符号唯一、全定义、闭包、结构可达、终态与关键轨迹。对单池 Recreate 从所有全健康 A/B/X 组合（总数 0…N+2）探索。N=1…4，P、U=0…N，S=0…2，过滤 U=S=0。每步最多授权一项，环境可让任一 Q 变 W、W 变 R、T 消失。需要检查以下性质。

- 创建不突破上限和版本目标，主动退完不低于该版应保留数，健康不低于 `min(动作前健康,N−U)`。
- 固定目标且所有环境动作能成功时，`(Σ abs(C−D), 2ΣQ+ΣW+T)` 按字典序严格下降。无后继只发生在目标全 Ready、无残留时。该结论仅覆盖模型的状态范围。

**动作下界单独验证。** 取 N=1…6，P=0…N，(U,S) 为 (0,1)、(1,0)、(1,1)。从总数 0…N+2 的全健康稳定版、目标版和过渡版组合开始，目标固定。每次创建或退出只消耗对应的一份剩余动作，环境回执不改变它，收敛时两项余量均为零。因此这些路径的 Recreate 创建数、退出数分别等于[动作下界](rollout.md)中的 N−K、m−K。九个具体算例从变更后的快照开始，包括 P 增减、切回 B 以及 P=0、P=N。

DFA 轨迹使用给定的输入符号。离线检查未覆盖真实对象到守卫的全部归约、目标改变时 Q 和 G 的续办、实际并发、API 权限、控制器实现、协调图的普遍活性和集群性能。

**实施后必须覆盖的场景。** 每项比较事件序列和原 UID，不能只断言最后 Ready。

| 组 | 注入点 | 通过标准 |
| --- | --- | --- |
| U1–U3 兼容 | 旧版穷举稀疏编号、P 停点、全量进行中，升级无模板变更。再分别整组、局部、原地发布 | 升级无额外删建。首次新发布切换一次。1、2、3 已全 B 只差补 0 时也不做修号动作。未改组件及 DNS 保留，退回双读版本不改 UID |
| U4–U6 身份 | 同名新 MS、迟到旧 Delete、名称冲突、63 字符和保留键冲突 | 旧动作只影响原 UID，无异主接管，无控制器生成的非法名称 |
| P1–P4 数量 | 3A、U=0、S=1，N=P=2 只剩 0、3，P 上下调、百分比调量、缺 A、A→B→C、回退、缩零再扩 | 两层均只启动所需 B，稳定版补足，C 不误用 B，空态不晋升 |
| P5–P7 主动回滚 | 两层各测 N=5，P 从 2 增至 3。分别从 2A+3B、3A+2B、4A+1B 开始。再测 P=N、B 全量晋升后调高 P | 从以上三种初态分别反向换一份、不换、正向换一份。覆盖先建后退、先退后建和原地更新。P=N 只在灰度期间回到 A，晋升后不复活 A |
| P8–P10 连续发布 | N=6，A → B 未完成又发 C，按[第 1.2 节](rollout.md)切换 P 和目标。在 leader 切换、A 或 B 缺员、B 的旧请求未决、依赖尚需 B 时重复 | 对照原 UID 和每步历史。无干扰时只换下界要求的份数。过渡版不占 P，不新发整份 B。未决请求按原身份核清，最后一份必要依赖不能提前退。切回 B 时复用尚在场且可保留的 B |
| P11–P13 竞争 | 两版均缺时分别走原地、先退预留和先建。任一盈余版缺员。decode 先全量，prefill 灰度时再发 C。协调期间设依赖 Role 的 P=N | 同一合法动作优先稳定版。只跳过本轮选退者的局部补员。decode 以已晋升的 B 为稳定版，prefill 仍用 A。被准入拒绝的修改零动作 |
| B1–B4 预算 | 保护范围故障、两组争 1 额度、3→2→3、目标 B 不 Ready 再发 C | 每一步检查 R、W、Q、I、T、G、物理峰值和依赖。失败缩量不可偷交，Terminating 不提前释放 |
| G1–G5 生命周期 | Volcano 单 Pod 消失、PG-only、Service-only、旧 PG 同名新 UID、无 PG 的默认调度器 | 分三种策略核对 g、r、PG UID、rank、DNS、补建历史及清理。外部 PG 丢失只修同组。新 SG 不复用旧 PG 名。只建成 PG 就缩零时能直接清理 |
| F1–F6 换主 | 每次准备标记、CAS 前后、首个 DELETE、PG 创建后、entry 后、部分原地 patch 后杀 leader，改变策略 | 提交前不续删，提交后只续原 UID。半组初建可补，已证实丢失按策略，无痕缺员不扩大。同一创建只计一次。无 PG、无 Service 换唯一 r 期间再发 C，保持父 g。原地更新中补员用已提交目的版 |
| F7–F10 API | 409、超时后晚成功、丢 watch、finalizer、故障 grace 内恢复、tracker 被拒或丢失 | 未知占用不释放，按 M 合并复查，其他组不饿死。未授权写入被拒，记录丢失不重置。Pending init 重试、成功 init 遗留次数、预期镜像重启不触发故障恢复 |
| C1–C5 协调 | 2/10 固定与扩容两例、8/4/10 尾批、反向配比、DAG 保留、灰度中扩组、角色间独立晋升 | 阻塞原因可解释，不突破许可。不重复扣 G。未改等价 Role 不因整 MS hash 改变被滚动 |
| I1–I5 集成 | 混 worker 布局、显式 gang、bootstrap、drain、双 Service、LWS、PD、/scale 代表交接、内置 autoscaler、驱逐并发 | PG 调度不冒充 Ready。每组最多一个代表，保留内置采样合同。同一损失不重复计费。缩零无残留 |

**分批交付。** 先评审行为差异和持久化边界，再做双读、只读影子计划和基线差异报告。第二步接入统一队列、历史及 PG/Service 清点，确保兼容模式不改变旧发布。第三步以写保护、tracker 升级、故障注入和双读回退为前提，让新建 MS 启用 Count。第四步灰度接管存量并核对容量指标。最后根据真实存量和适配器依赖决定能否退休旧规划器，保留旧身份解码直至确认没有外部依赖。

实施阶段在项目内执行定向单测、并发测试、`make generate`、`make gen-check`、`make lint`、`make test`。旧契约与新预期分别列出，经批准后再改断言与生成文档。Kind 用旧镜像建立基线，再按节点架构构建任务镜像、加载、部署并核对运行 Pod imageID。至少覆盖启用 Volcano 的 gang 场景和无 PG 场景，记录 manifest、日志、UID、revision、授权与每步 Ready，试验后清理。完整 E2E 按项目约定另行授权。
