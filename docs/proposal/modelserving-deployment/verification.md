# 五 · 架构取舍、交付和验证

[总览](README.md) · [简化约束](constraints.md) · [兼容](identity.md) · [预算](rollout.md) · [生命周期](lifecycle.md) · [DFA](state-machine.md)

## 怎样复核一条承诺

建议先选一条用户可以观察到的承诺。例如下方 Hash 重建式滚动已有 1A+2B，A 仍是稳定版。此时把分区从 1 调到 2，应当新建一份 A。先写出改变前后需要的份额，再核对每一步允许的动作，最后用 Pod UID 和条件确认。只看最终有三个 Pod，无法区分正确回滚、一次整组重建，甚至控制器根本没动。

本章的证据分三层。每层能回答的问题不同。

| 证据 | 适合检查 | 不能单独证明 |
| --- | --- | --- |
| 设计表格与有限枚举 | 固定输入能否找到唯一分支，配额和安全下限是否自洽 | 真实对象是否被正确归类，API Server 是否接受写入 |
| [Go 判定测试](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go)和[请求故障注入](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go) | 指定时刻发生超时、冲突、丢 watch、切主或依赖变更时，是否重复写入、借用额度、漏掉唤醒 | 调度器、准入、kubelet 和网络一起工作时的结果 |
| [项目 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go) 与专项 Kind 实验 | 真实 API、调度、Ready、UID、历史与状态的事件顺序 | 所有故障时序、大规模吞吐或 GPU 上的业务延迟 |

### 一个可以在测试集群重复的回滚

使用[开发版本中的三组示例](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/examples/model-serving/hash-rollout.yaml)和[用户指南](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/docs/kthena/docs/user-guide/model-deployment.md#L40-L72)。集群需安装对应 CRD、控制器和 Webhook，并允许新建 Hash。将当前上下文切换到独立测试命名空间，从开发版本仓库根目录执行。示例镜像使用 nginx，和[总览](README.md)中做身份对照的 BusyBox 实验分开。

先确认 API 返回 Hash。若字段缺失，请先核对 CRD 和准入版本。初建时没有历史稳定版，P=1 不能阻止第一版建满三份。

```bash
kubectl create --dry-run=server -f examples/model-serving/hash-rollout.yaml -o jsonpath='{.spec.replicaIdentity}'
kubectl create -f examples/model-serving/hash-rollout.yaml
kubectl wait --for=condition=Available modelserving/hash-rollout --timeout=2m
kubectl get modelserving hash-rollout -o yaml
```

在另一个终端开始观察，保留初始列表。一次就绪后又被删除的临时 Pod 只有在事件轨迹中才看得到。若 watch 中断，需要标记证据缺口，不能用末次列表证明中间没有误建。

```bash
kubectl get pods -l modelserving.volcano.sh/name=hash-rollout --watch \
  -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid,IMAGE:.spec.containers[0].image,READY:.status.containerStatuses[0].ready,DELETING:.metadata.deletionTimestamp'
```

在原终端依次执行两次变更。先等更新计数，再看条件和版本。只等 `Available=True` 可能读到上一代已经成立的条件。

```bash
kubectl patch modelserving hash-rollout --type=json \
  -p='[{"op":"replace","path":"/spec/template/roles/0/entryTemplate/spec/containers/0/image","value":"nginx:alpine"}]'
kubectl wait --for=jsonpath='{.status.updatedReplicas}'=2 modelserving/hash-rollout --timeout=2m
kubectl wait --for=condition=Available modelserving/hash-rollout --timeout=2m
kubectl get modelserving hash-rollout -o yaml

kubectl patch modelserving hash-rollout --type=merge \
  -p='{"spec":{"rolloutStrategy":{"rollingUpdateConfiguration":{"partition":2}}}}'
kubectl wait --for=jsonpath='{.status.updatedReplicas}'=1 modelserving/hash-rollout --timeout=2m
kubectl wait --for=condition=Available modelserving/hash-rollout --timeout=2m
kubectl get modelserving hash-rollout -o yaml
```

| 检查点 | 稳定引用 / 目标引用 | 预期实物 | 能推翻设计的观察 |
| --- | --- | --- | --- |
| 初建完成 | A / A | 3A | P=1 被当作无法满足的旧版需求，初建停在两份 |
| 发布 B，P=1 | A / B | 1A+2B，`PartitionReached` | B 被提前晋升为稳定版，或原有 A 全被替换 |
| P 增至 2 | A / B | 2A+1B，`PartitionReached` | 只改状态不恢复 A，或把原有的 A 也删掉 |

每次以 `metadata.generation == status.observedGeneration` 且当前主条件对应这一代为准。无外部干扰时，第二次变更应新增一个 A UID，退掉一个 B UID。停止 watch 后执行 `kubectl delete modelserving hash-rollout` 清理。想继续验证晋升边界，可在清理前按用户指南将 P 清零，等版本指针相等后再把 P 调高，此时已不能借分区回到 A。

## 1. 本次选择及保留案例

**首版使用逻辑 SG，重启按实物收敛。** 不引入 ServingGroup CR、私有成员表或批次日志，驱逐跟踪对象保持原用途。版本和模式是业务事实，保存在 MS 和已有历史中。恢复动作的作用范围由幸存证据决定。以下用例单独保留，后续评审可沿用相同输入对比。

| 证据边界 | 本版接受的结果 | 更强的保证需要什么 |
| --- | --- | --- |
| 初建缺最后一个 worker 与建齐后离线丢失呈现相同快照 | 都只补缺，无法保证第二条路径一定整组重建 | 独立于缺失成员、能证明该代实例曾建齐的事实 |
| 唯一 Pod 消失只剩 PG，或最后一个 r 换员时父组无实物 | 无引用的辅助物可清理。存在缺口时用新身份补，可能多一次冷启动或换 DNS | 独立于子资源的组身份和这一代的保留依据 |
| 标记部分成员后换主 | 只续删标记覆盖的原 UID | 能证明完整范围和提交时点的额外证据 |

这些是同一类恢复问题的不同表现。SG CR 可以自然表达组身份、生命周期和 Pod/PG 的归属，仍需明确组内哪些 Role 曾建齐。**保留案例，暂不启动 CR 化。** 日后出现其他独立场景，再一起评估收益、兼容和 API 成本。届时仍需保证已有 MS 直接管理的存量对象平滑接管，不强制改写活 Pod 的 owner，不让两个写者同时接管同一组。

## 2. 可以借鉴的实现和差异

| 一手资料 | 借鉴 | 本设计需要补充 |
| --- | --- | --- |
| Kubernetes v1.37.4 [Deployment](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/deployment_controller.go#L617-L657)、[新版份额上限](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/deployment/util/deployment_util.go#L813-L836)、[ReplicaSet](https://github.com/kubernetes/kubernetes/blob/v1.37.4/pkg/controller/replicaset/replica_set.go#L579-L719) | 缩放分流、目标版本不超过期望数、限批与 expectations | [终止时实际消耗可能高于 replicas+surge](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#terminating-pods)。这里主动把 T 计入上限，代价是可能等待终止。内存 expectations 不提供换主后的操作证明 |
| client-go v0.37.4 [workqueue](https://github.com/kubernetes/client-go/blob/v0.37.4/util/workqueue/queue.go#L224-L302) | 同键去重、处理期间变脏、Done 后再入队 | 不同子键没有互斥保证，最终授权回到 M |
| LWS v1.1.0 [Hash 身份](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L55)、[分区限制](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643)、[DisaggregatedSet](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/disaggregatedset/rollout-strategy/_index.md#L49-L76) | 组身份与 rank 分开，默认沿用序号。一个入口对不同身份分派，见[代码对照](decisions.md) | LWS Hash 不支持非零 P。这里的 Hash 支持双向调整份数，LWS 适配器仍用 Index |
| RBG v0.9.0 [Stateless 分配与缩量](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/scale.go#L311-L370)、[计数](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L110-L153)、[反向更新](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L65-L119)、[外层](https://github.com/sgl-project/rbg/blob/v0.9.0/api/workloads/v1alpha2/rolebasedgroupset_types.go#L81-L91) | 无序实例、按版本筛选候选和调高 P 后主动回滚 | 本设计只给已确认的稳定版和当前目标版分配份数，单独处理过渡版。外层也需去序号 |
| [Grove #918](https://github.com/ai-dynamo/grove/pull/918)、[LWS #1319](https://github.com/kubernetes-sigs/lws/pull/1319)、[Volcano 2006640 的 PG 处理](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/controllers/podgroup/pg_controller_handler.go#L69-L135) | 空洞与退出分开、worker UID 证据、PG 清理的实际边界 | 不能依靠 leader 永远存活或其他控制器替 MS 回收 PG |

在这些资料中未找到同时覆盖两层无序、非零精确 P、直接管理 Pod 与 PG 和按原 UID 的重启续删的完整先例。

## 3. 容量与并发成本

### 怎样读请求量

R-10 关心两件事。已经稳定的对象是否仍然不断读取子对象？当一次工作超过批次上限时，剩余部分是否还会推进？两者要分开测。大量等待终止的 Pod 也不等于仍有同样多的未决请求。

在 Kubernetes v1.35.0 的 Kind 上，用两组、每组三个 entry、无 PG 和插件的同一个 Hash MS，按测试命名空间和控制器身份过滤 API 审计记录。每次请求只计算 `ResponseComplete` 一次，写尝试包括失败响应。以下各行是独立观测窗口，初建、补建和缩零均跨多轮。这里没有统计集群级 informer 初始同步或其他命名空间流量。

| 窗口 | 请求总数 | 根 GET | LIST 次数和返回对象总数 | 写尝试 |
| --- | ---: | ---: | --- | ---: |
| 初建 | 38 | 22 | 历史 2 次共 1 个，Pod 1 次共 2 个 | 13，含 1 次冲突 |
| 连续三个独立事件 | 3 | 3 | 0 | 0 |
| 空闲 9 秒 | 0 | 0 | 0 | 0 |
| 控制器重启 | 1 | 1 | 0 | 0 |
| 丢失一份后补建 | 14 | 10 | 0 | 4，含一次 Pod 创建 |
| 缩零清理 | 58 | 38 | Pod 5 次共 30 个 | 15，含 6 次标记与 6 次删除 |

027 的基线检查在相同拓扑中记录过一轮 7 读、0 写。这里能确认的改进是，三个独立稳态事件各只读了一次根，没有重复 LIST 或写状态。不能由此换算整个控制器的吞吐提升。尤其要区分访问 API Server 的请求数和进程内扫描对象的工作量。当前实现仍会从缓存构造一轮完整的投影。

另用三个边界检查[批次上限](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_receipts.go#L36-L41)。

- 17 个单 Pod 组分成 16+1，检查逻辑授权数。一个组内 65 个成员分成 64+1，检查子资源写数。两者分别触发不同的限制。
- 为 81 个 Pod 保留 finalizer。修正前有 17 个没有进入终止态，7 秒内发出 179 次 Pod LIST。修正后全数进入终止态。最初 7 秒内记录到 117 次 GET、1 次 LIST，期间容器退出仍产生事件。
- 待容器进入终态，再观察 7 秒，只见 1 次 GET、1 次 LIST、0 次写。保留原 UID 的物理占位仍然必要。移除 finalizer，成员消失后才允许报 `ScaledToZero`。可结合[已接受删除的测试](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L1406)复核。

### 尚未由上述样本回答的规模问题

以下为 Hash 的成本假设。设 M 有 G 个组、K 个 Role 名、I 个 Role 实例、P 个 Pod、V 个历史引用，B 为同时未完成的授权数，本节 P、B 仅指规模。冷接管按索引预计扫描 O(G+I+P+V)，另计依赖边和候选排序。未来可以研究增量重算，仅更新变化实例、受影响依赖、组与 MS 的计数。需要单独验证全局预算、目标变更与接管是否仍可局部计算。最坏候选排序 O(I log I)，按每个候选重复 LIST 全 MS 不可接受。

每次重启重建索引，创建预期、许可和批次的额外内存随实际在途数量 B 增长。每个 MS 的长期版本元数据至多随 K 增长，无逐实例进度写入。若整组退出涉及 k 个 Pod、s 个专用 Service 和一个 PG，通常需要 k 次 Pod 标记和最多 k+s+1 次删除，不包含重试、核验与插件操作。没有按批写的恢复 ConfigMap。减少持久写的代价是冷启动重扫、部分标记恢复和极端情况下的额外创建。

| 拓扑 | 正常清点规模 | 需要测的极端 |
| --- | --- | --- |
| T1，1,000 组，每组两个实例，每实例两个 Pod | 4,000 Pod、2,000 实例 | 冷接管、组批次、驱逐并发和长尾 PG 清理 |
| T2，4 组，每组 300+600 个实例，每实例一个 Pod | 3,600 Pod、3,600 实例 | 单池调量、大组持续续办时无冲突首笔扩容延时、依赖重算 |
| T3，1 组、3,600 个单 Pod 实例 | 3,600 Pod、3,600 实例 | 整组标记跨批次、首标和末标之间换主、观察积压和内存峰值 |

**混合部署成本另测。** 在 T1–T3 上分别运行基线、升级后的 Index、独立 Hash、两路共存。控制相同总 Pod 规模，分别测单个大对象占满执行线程、两路轮换、同命名空间和交叉命名空间的限速。记录业务路径、缓存、退避及 API 请求，量化共享入口和独立数据结构的成本。确认每个 UID 只分配所选分支的数据，只有一份原始 watch 流。

批次上限只限单轮。对仍待确认的请求保留身份和授权，优先消化回执和续办，不用 TTL 释放结果不明的请求。不能拿已接受但因 finalizer 滞留的对象总数去扣本轮所有新请求的额度。对照同一模板和故障序列比较基线与逻辑 SG。采集各资源 CREATE/PATCH/DELETE/LIST 次数、watch 字节、409 次数、内存、重试、排队 P50/P95/P99、扩容请求到首个有效 CREATE 的延时、最小 Ready、重启后额外启动次数、峰值 Pod 和 GPU。记录限速、节点和调度策略。规模模拟先用 KWOK，真实 gang 和双版本控制面验收用 Kind。用户流量和真实 GPU 成本另测。

## 4. 验证与发布顺序

**设计期可验证部分。** 在基线运行现有定向 Go 测试，确认两层恢复序号、旧历史、分区、PG 和协调边界。离线读取 Hash 的对外状态表和三张内部转移表，逐行验证符号唯一、全定义、闭包、结构可达、终态与关键轨迹。对单池 Recreate 从所有全健康 A/B/X 组合（总数 0…N+2）探索。N=1…4，P、U=0…N，S=0…2，过滤 U=S=0。每步最多授权一项，环境可让任一 Q 变 W、W 变 R、T 消失。需要检查以下性质。

- 创建不突破上限和版本目标，主动退完不低于该版应保留数，健康不低于 `min(动作前健康,N−U)`。
- 固定目标且所有环境动作能成功时，`(Σ abs(C−D), 2ΣQ+ΣW+T)` 按字典序严格下降。无后继只发生在目标全 Ready、无残留时。该结论仅覆盖模型的状态范围。[本轮份额](rollout.md#13-发布中的本轮份额)（029）在有缺口时会先多建 A 再换掉，按终点份额计算的第一项会暂时变大，实现时这条递减性质要重新证明。

**创建与分派分别验证。** 对照[准入矩阵](identity.md)枚举缺字段、显式值、旧客户端 PUT、PATCH 和非法值，检查同一 UID 的有效模式不可改变。独立核对[入口分派表](state-machine.md)中的每格及前置条件优先级。无写资格时两个处理器均不得执行，合格对象只执行匹配分支。对 N=0 的新建 Hash 与缩零的已有 Hash 分别验证首次扩容配比。离线检查不执行 API Server 的裁剪、默认化、CEL 和 webhook，实施时用真实 CRD 和旧客户端逐项重放。

**动作下界单独验证。** 取 N=1…6，P=0…N，(U,S) 为 (0,1)、(1,0)、(1,1)。从总数 0…N+2 的全健康稳定版、目标版和过渡版组合开始，目标固定。每次创建或退出只消耗对应的一份剩余动作，环境回执不改变它，收敛时两项余量均为零。因此这些路径的 Recreate 创建数、退出数分别等于[动作下界](rollout.md)中的 N−K、m−K。九个具体算例从变更后的快照开始，包括 P 增减、切回 B 以及 P=0、P=N。总数少于 N 且发布未完成的初态在 029 下会先补 A，建退数可以高于这个下界，单独核对。

**恢复边界单独验证。** 将单一删除范围内 1…5 个成员分别设为缺失、未标记、已标记、同名新 UID。检查部分标记和整范围退出互斥、未标记的兄弟不获续删授权、同名新 UID 不继承旧授权。对照初建、离线缺员、当前进程已证实外部丢失、只剩 PG 和无任何身份时的分支。

DFA 轨迹使用给定的输入符号。离线检查未覆盖真实对象到守卫的全部归约、目标改变时 Q 和 G 的续办、实际并发、API 权限、控制器实现、协调图的普遍活性和集群性能。

**验收矩阵的读法。** 以下是判定标准，实际运行范围和边界见第 7 节。下表的 C1–C5 是早期的协调测试编号，和[六条设计约束](constraints.md)各自编号。每项比较事件序列和原 UID，不能只断言最后 Ready。U、DM、I 覆盖双模式，其他算法用例针对 Hash。Index 还须独立运行旧契约。

| 组 | 注入点 | 通过标准 |
| --- | --- | --- |
| U1–U3 兼容 | 从实际旧版本建稳定组、P 停点、带 surge 及原地进行中的 MS，升级后整组、局部、原地发版并重启 | Index 对照同镜像未升级的动作。稳定组额外删建和批量改标为零。需要归位时照旧归位。旧 selector、DNS、恢复和缩零后重建行为保持。无身份转换 |
| U4–U6 身份 | 同名新 MS、迟到旧 Delete、名称冲突、63 字符和保留键冲突 | 旧动作只影响原 UID，无异主接管，无控制器生成的非法名称 |
| P1–P4 数量 | 3A、U=0、S=1，N=P=2 只剩两个不同 ID，P 上下调、百分比调量、缺 A、A→B→C、回退、缩零再扩 | 两层均只启动所需 B，稳定版补足，C 不误用 B，空态不晋升 |
| P5–P7 主动回滚 | 两层各测 N=5，P 从 2 增至 3。分别从 2A+3B、3A+2B、4A+1B 开始。再测 P=N、B 全量晋升后调高 P | 从以上三种初态分别反向换一份、不换、正向换一份。覆盖先建后退、先退后建和原地更新。P=N 只在灰度期间回到 A，晋升后不复活 A |
| P8–P10 连续发布 | N=6，A → B 未完成又发 C，按[第 1.2 节](rollout.md)切换 P 和目标。在 leader 切换、A 或 B 缺员、B 的旧请求未决、依赖尚需 B 时重复 | 对照原 UID 和每步历史。无干扰时只换下界要求的份数。过渡版不占 P，不新发整份 B。本进程未决请求按原身份核清，重启只认存活证据，最后一份必要依赖不能提前退。切回 B 时复用尚在场且可保留的 B |
| P11–P13 竞争 | 两版均缺时分别走原地、先退预留和先建。任一盈余版缺员。无协调依赖的 decode 先全量，prefill 灰度时再发 C。协调期间设依赖 Role 的 P=N | 同一合法动作优先稳定版。只跳过本轮选退者的局部补员。decode 以已晋升的 B 为稳定版，prefill 仍用 A。被准入拒绝的修改零动作 |
| B1–B4 预算 | 保护范围故障、两组争 1 额度、3→2→3、目标 B 不 Ready 再发 C | 每一步检查 R、W、Q、I、T、G、物理峰值和依赖。失败缩量不可偷交，Terminating 不提前释放 |
| G1–G5 生命周期 | Volcano 单 Pod 消失、PG-only、Service-only、旧 PG 同名新 UID、无 PG 的默认调度器 | 分三种策略核对 g、r、PG UID、rank、DNS、补建历史及清理。外部 PG 丢失只修同组。新 SG 不复用旧 PG 名。只建成 PG 就缩零时能直接清理 |
| F1–F3 退化 | 相同实物，分别来自初建中断、建齐后离线丢员和在线确认外部删除 | 前两种均只补 rank、保留兄弟 UID。第三种按当前策略恢复。控制器重启后宽限重新计时，初始 Add 不作历史证据 |
| F4–F6 标记 | 首标被拒、回执丢失、部分标记、标齐后和首个 DELETE 后换主。再改策略和 P | 明确拒绝则重算。未知先占用。部分标记重启只续删带标记原 UID，不删兄弟或共享 PG。同进程冻结原集合并标齐再删。全标后不吸纳同名新 UID |
| F7–F9 零 Pod | 创建 PG 后、换唯一 r 时、无 PG 或 Service 时分别有无换主。再缩零或发 C | 本进程按已知意图保留父身份。换主丢失依据时复核引用、清孤儿，按新份额补新身份。已有足额组或 N=0 不多建。API 不可读不当成空 |
| F10–F13 API | 409、迟到 CREATE、丢 watch、finalizer、原地改一半、驱逐并发、停用驱逐 | 单进程未决占用不释放。跨进程额外副本可测且按预算收敛。可证的原地操作沿目的版修复。停用驱逐且无驱逐 CM 仍可运行。无新增操作日志。Pending init 重试、成功 init 遗留次数、预期镜像重启不触发故障恢复 |
| F14–F16 接管 | 升级前伪造同名标记、清孤立 PG 期间迟到 Pod、旧主标记或原地 PATCH 晚到 | 旧字段不产生删除权。旧清理机器不能复活，新实体重建投影，UID 去重。迟到写占入预算后停止继续消耗，核对偏差和最小 Ready |
| C1–C5 协调 | 2/10 固定与扩容两例、8/4/10 尾批、反向配比、DAG 保留、灰度中扩组、角色间独立晋升 | 阻塞原因可解释，不突破许可。本进程不重复扣 G，换主不继承旧许可。未改等价 Role 不因整 MS hash 改变被滚动 |
| I1–I5 集成 | 混 worker 布局、显式 gang、bootstrap、drain、双 Service、Index LWS、PD、Hash 的 /scale 代表变更、内置 autoscaler、驱逐并发 | PG 调度不冒充 Ready。Index 沿用原选择器，Hash 每组最多一个代表，保留内置采样合同。同一损失不重复计费。缩零无残留 |
| DM-01…05 准入与分派 | [双模式对照](scenarios.md)覆盖准入各操作、旧客户端、父控制器、两层升降 P 和临时副本 | 旧 CRD 裁剪字段时客户端报告失败。核对实际存储和版本往返，按身份分派。升级前无字段的对象多次发版仍是 Index，显式 Hash 才可按份数回滚 |
| DM-06…08 隔离 | 交错 watch、启动清点、宽限、重试、驱逐、PG 和 Service 清理、状态及历史 GC，插入选主和同名新 UID | 同 UID 每次根调谐至多选择一路。Hash 的控制器业务写无队列外旁路。Index 保留旧回调，单独核查。旧模式的预约、排队和重试不消耗另一对象的业务额度。适配器冲突和错误枚举禁止调谐 |
| DM-09…10 创建边界 | 显式 Hash 零副本创建，与全量成功后缩零的 Hash、已有 Index 并存。暂停后续 Hash 创建、换主、改模板再扩容 | 首次 LIST 和创建子对象均按当前 MS 字段分派，不重新决定模式。无稳定历史者全部用当前模板，有稳定历史者服从 P，Index 仍补正式位。已有 Hash 的恢复和子资源写不受新增限制 |

**交付顺序。** 验证 API 兼容性和旧客户端，再验证统一入口上的 Index 行为对等，随后验收新建 Hash 的初建、扩缩、滚动、恢复与两路共存。对每个根记录实际调用的处理器、写入的 UID 及结果。Hash 在根授权外发起业务写、跨分支补偿或升级导致的额外重建均为阻断项。Index 的旧回调在[实现边界](design.md)中单独列出。控制器兼容要求见[创建与兼容](identity.md)。

实施阶段在项目内执行定向单测、并发测试、`make generate`、`make gen-check`、`make lint`、`make test`。旧契约与新预期分别列出，经批准后再改断言与生成文档。Kind 用旧镜像建立基线，再按节点架构构建任务镜像、加载、部署并核对运行 Pod imageID。至少覆盖启用 Volcano 的 gang 场景和无 PG 场景，记录 manifest、日志、UID、revision、授权与每步 Ready，试验后清理。完整 E2E 按项目约定另行授权。

## 5. 共存期的维护边界

Index 保持原有行为并接收必要的安全和正确性修复，新增调谐能力优先在 Hash 验证。以有效模式汇总对象数、错误、重试和队龄，缺字段与显式 Index 合并统计。UID 和业务名只放日志或事件，避免高基数指标。Index 的弃用时间和删除条件不在本期评审范围。

## 6. 028 检视项的设计验收

以下是修订后的**预期**。标有 029 的内容是其后的设计修订，`1e8a1a24` 尚未实现。每行的“027 检视”链接回到[原报告](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md)的对应段落。报告描述初版的风险，修复建议需要接受 C1–C6 与预算检查。例如 R-07 在 U=0 时仍可能补旧 A，详见[原始三组的推演](state-machine.md#对照最初的三组场景)。[第 7 节](#7-这次实现实际验证了什么)按同一编号给出观察和测试入口。

027 的旧构建实验仅证明输入可达。检查时固定 MS UID、generation、实物、未决写和时间，分别记录根符号、实际发出的 UID、预算前后值、条件与下一次唤醒。每个用例再打乱 LIST 顺序、重复同一事件、模拟 409 或切主，区分有证据与失证两种输入。

| 编号 | 固定输入与触发点 | 应观察的行为与反证 |
| --- | --- | --- |
| R-01 | 只标 entry 后换主，worker 存活；另验退场期迟到未标记 Pod　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L91-L107) | `Scan → Marked → Build`。仅删已标原 UID；父组获判 `FATE_RETAINED` 时补相同 r 的新 entry，获判 `FATE_DISPENSABLE`（含 `U>0 && S>0`）时不补，不扩大旧标记。退场期迟到 Pod 经 epoch `SealGuard → Gone` 交接给新 epoch `Scan`，绝不复活旧机 |
| R-02 | 先比较主资源 UPDATE 与 `/scale`，U=25%、S=0，4→3。再用另一对象先启动 A→B，B 未就绪时通过 `/scale` 降到 3　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L111-L127) | 健康同版经子资源缩容时保持 Available。已在换版的对象报 `InvalidRolloutStrategy`，只限制新替换。若先缩到 3，再提交未改预算的换版 UPDATE，准入拒绝。另验整数 P 越界的运行时钳位、`minAvailable=1` 时清零报 `InvalidHashSpec`、读失败跳过发布 |
| R-03 | SG 两个 Role 原地切 B，局部补出的 B 始终 Pending，再发 C；另测 `None / -1` 与同组 Role 扩缩　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L131-L156) | I 计 B 一份，处于 `Patch` 的单元只暂缓给打补丁的 Role 加成员（C5，029；`1e8a1a24` 冻结单元内全部子 Role 扩缩）。缩容和其他 Role 照常，同 MS 其余组照常扩缩。B 仍需时原成员故障经 `Patch.fault → Repair` 处理，替代 B Pending 超期报 `InPlaceRecoveryBlocked` 不循环删除。发 C 后 B 归 X：`U=0、S=1` 时经 `hold_obsolete` 让给 `Roll(CREATE C)`；满足 Gate A（`R>=N`）或 Gate B（到期/切 Recreate + 独立预算，**含 `None / -1`**）经 `exit_obsolete` 首标转 T |
| R-04 | 协调链路 `F → D`（及三层 `F → D → E`）灰度与 `A → B → C`；另测独立无协调 Role 与 PG 校验失败　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L160-L178) | 按约束 C2：同一 `RoleCoordination` 连通分量共同晋升稳定基线，消除 D 先晋升导致的回滚死锁；无依赖独立 Role 仍可独立晋升 `A[r]`。三版并发及部分原地 PATCH 换主后，反向依赖闭包仅在有界历史集 `H'` 内查证，跨历史拼接半条闭包不通过，未切换的 entry 仍保留 `D-A`。缺共享 PG 或本 Role Service 不晋升 |
| R-05 | 显式 `gangPolicy` 与 `roleCoordination` 冷启动闭环；另测 `N=(2,10), P=10%, maxSkew=10%` 固定换版与新组扩容　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L182-L206) | 按约束 C3：CREATE 准入直接拒绝必现冷启动死锁的 `RoleCoordination + 显式 gang` 组合（运行期保留 `GangDependencyBlocked` 兜底）；守住 `CO-04`：`maxSkew` 仅限制换版替换（固定规模停在 6），**新组冷启动与净扩容 `H` 正常补齐至 `10/10`**，版本按[本轮份额](rollout.md#13-发布中的本轮份额)划分为 4A+6B（029；`1e8a1a24` 建成 1A+9B），无需单次整份丢失特例账本。零缺口不报假阻塞 |
| R-06 | N=2、P=1、U=0、S=1，半灰度 `abb` 全未就绪。对照健康超量、从等待中改变 P 和合法地取消额外容量　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L212-L228) | 不写 `settled-quotas`。`abb` 保守等待。R>N 时可按余量退出。已观察同池的缩容等待后调 P 至端点，或合法改为 S=0、U=1，再核对可退资格。调 P 放行时 `abb` 退一份 b 再补到 `aab`，原 a 的 UID 保留；`aBb` 调 P 到 0 时一份也不退（029；`1e8a1a24` 两种现场都退 a）。首次仅见 P=0 不能推断曾缩容。`aabb`、N=3、P=0、S=2、U=0 可建第五份，不能建第六份。第五份是 A（`aaabb`，029；`1e8a1a24` 建 B） |
| R-07 | `N=1`，A 组缺一实例，当前想换 B，覆盖 `(U=1,S=0)`、`(U=1,S=1)`、`(U=0,S=1)`　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L232-L240) | Phase 2 命运划分：`(U=1,S=0)` 与 `(U=1,S=1)` 下父组均获判 `FATE_DISPENSABLE`，屏蔽子级新建旧 A，直接 `Roll`（前者先退留 G，后者先建 B）；`(U=0,S=1)` 下父组 `FATE_RETAINED`，先补齐再并行等就绪。首标前变代重算。以上以 B 能创建为前提；B 创建被拒且先退已停等情况下父组判 `FATE_RETAINED`，照常补员（029） |
| R-08 | 3 组下限 2，受损组内分别驱逐 Ready entry 与未就绪 worker　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L244-L257) | 无预约时前者拒绝，后者允许。另测同一有效预约、预约过期、同名换 UID |
| R-09 | Hash MS 在 UPDATE 中尝试切换 `rolloutStrategy.type`（`SG ↔ Role`）或更改有效调度器　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L261-L264) | 按约束 C1：准入直接拒绝 Hash 模式下修改 `rolloutStrategy.type`，不再产生在线跨模式混组；有效调度器同样不可变，孤立 PG 有引用不删，同组异常历史冲突走 `Guard` 且不依赖 LIST 顺序 |
| R-10 | 两组各三 entry，无 PG 和插件，重复相同快照后再注入事件　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L270-L273) | 对照 027 单轮 7 读 0 写。分别统计稳态、重建、回收路径 LIST 次数与对象数。核验批量截断、限流、漏 watch、最早期限、仅实际发出写才更新 `lastClass`、空闲无固定轮询及无状态重复写 |
| R-11 | `P=1`，A 冷池额度一，B 已有源，第一组 A 尚未 Ready　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L275-L276) | 只允许第一组，不提前建第二个 PG。另验无 PG 且 A+B 均无源时首个 Pod 前统一准入、任一冷池满、调用者延迟、同模板去重、换主、第一组 Ready 后放行 |
| R-12 | 一个 Role 休眠，首次发布或只改休眠模板。分别在有无新发布时唤醒　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L278-L279) | 在服部分全量应用目标版、已完整就绪且没有相关未决操作时可以报 `Available / AllGroupsReady` 并推进稳定引用。全零报 `ScaledToZero` 且不晋升。若 B 已晋升且没有后续发布，唤醒就建 B。若已发 C，先核对稳定引用、最新目标和分区 |
| R-13 | 标准账号与自定义账号，多个 entry 和用户过滤　[027 检视](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md?plain=1#L281-L283) | 保护写者按命名空间与账号核对。`/scale` 按 UID 每组一个代表，内置采集按用户条件筛选，分别核对样本，不互相套用 |

**复查顺序。** 先以文档表格核对转移和局部算例，再在获批实现上运行同一输入的规划器及假客户端测试，最后在 Kind 复放受影响的真实场景。重点保留“新建对象数量为零”“未发出额外 UID 请求”等负向证据。用 watch 和请求轨迹证明没有短暂误建，仅看最终 Pod 列表不足以验收。

## 7. 这次实现实际验证了什么

开发提交 [1e8a1a24](https://github.com/VanderChen/kthena/commit/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96) 对应的代码已通过构建、生成一致性、单测、ModelServing 竞态检查、Go 和 Helm lint。项目 controller-manager E2E 在 Kubernetes v1.37.0 上 56 项通过、无跳过，其中 51 项以 `TestModelServing` 开头。另用 Kubernetes v1.35.0 的真实 Kind 集群做了 34 组专项，并用推送后的干净提交单独重做了[三份滚动对照](README.md)和[唯一 Pod 的恢复对照](lifecycle.md)。专项中的 Volcano 场景使用 [2006640](https://github.com/volcano-sh/volcano/commit/2006640ed881e632119eedb9d3fac82819402301)。

下面给每个验收编号配一条可检查的观察和一个可直接打开的测试。测试链接用于核对其中一项关键判断。某一行的全部交错往往需要多个场景和受控注入才能覆盖。

| 检视项 | 在集群上观察到什么 | 建议接着检查 |
| --- | --- | --- |
| **R-01** · 退出交接 | 旧标记只续删原 entry，不能连带未标记的 worker。保留父组时按同一实例补缺。父组可退时不补，后续组级新授权可让该 worker 退出 | [交接过程](state-machine.md#迟到的-pod-属于哪一次退出)、[同名新 UID](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L364)与[迟到调用方](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L277) |
| **R-02** · C4 | 4→3 同版缩容完成。另一对象先发 B、后缩容，双零预算使后续换版报 `InvalidRolloutStrategy`，保护下限非法时另报 `InvalidHashSpec` | [缩容到双零预算](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L505)和[读失败不得写入](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L71) |
| **R-03** · C5 | 需要的替补 B 持续 Pending 时报告具体 Pod，未循环替换。改为 C 后在有健康余量或独立额度时退出过时 B | [规则顺序](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L119)和[独立额度](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L501) |
| **R-04** · C2 | F 仍 Pending 时，有依赖的 D 没有先晋升，无依赖的 D 已记新基线。三层链 A→B→C 换主后，B 依 F、D、E 的顺序退出。退出顺序本身不能证明晋升原子性 | [反向路径](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L217)和[兄弟失败之前提交基线](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L569) |
| **R-05** · C3 | 显式冷启动死锁被拒。2/10 的固定规模对照中大池只切入 6 份 B，新组和净扩容则可达到 1A+9B（029 后的预期改为 4A+6B） | [冷启动校验](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity_test.go#L370)和[内部节点](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L658) |
| **R-06** · C6 | 全未就绪的 `abb` 保守等待。先观察到等待，再改 P 到端点，或同时改为 S=0、U=1，均能继续缩容。`aabb` 可出现第五份，未出现第六份。没有写入 `settled-quotas`（029 后要求第五份是 A，放行时退 b 而不是 a） | [释放分区时切主](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L753) |
| **R-07** · 父组命运 | 缺员旧组在 U/S=1/0、1/1 时均未补旧 A，0/1 时先补 A | [三个预算的判定](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L154)和[提交前配置变更](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L188) |
| **R-08** · 驱逐 | 三组下限为二，无预约时，同一受损组内 Ready entry 的驱逐预演被拒，未就绪 worker 的预演获准。两种 dry-run 都未持久化预约 | [实时预算](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/eviction_hash_test.go#L89)和[锁内重验归属](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/eviction_hash_test.go#L194) |
| **R-09** · C1 | Hash 拒绝切换有效滚动粒度及有效调度器。异常历史未被当成当前模板，有引用的 PG 保留 | [滚动粒度](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/replica_identity_test.go#L339)和[调度器](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/webhook/scheduler_test.go#L36) |
| **R-10** · 请求成本 | 稳态三个独立事件共三次根 GET。两种批次截断后都能继续，详细窗口见第 3 节 | [漏 watch](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L438)和[最早唤醒](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L809) |
| **R-11** · 种子 | A 冷、B 有源时第二个组未提前建 PG。无 PG 时同样在第一个 Pod 前核对多个池 | [原地目的池](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L711)和[待修实例占用](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L785) |
| **R-12** · C6 | 仅改休眠 Role 模板可晋升整版，唤醒时使用新的稳定模板。全零仍不晋升 | [休眠与唤醒](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L558)和[分区中唤醒](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L1097) |
| **R-13** · 代表与采样 | 正确账号可写，其他账号及其他命名空间的同名账号被拒。代表先撤后授，内置采集仍可按用户条件选样 | [三种采样范围](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L612)和[代表交接](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L737) |

### 双缺口的八次实测

P11 要区分两种看似相同的实现。二者最终都能达到 2A+4C，但如果第一次补的是 C，稳定版 A 仍有缺口，说明可同时推进两个方向时没有按约定优先保住稳定份额。

用三个不同镜像，先达到 1A+5B。在测试集群内用临时准入策略暂缓三份 B 退出，发布 C，得到可重复的 1A+3B+2C。将 P 调到 2 后恢复正常推进。按 Pod watch 中的 UID 逐次重建在场集合和镜像。每行各跑一次整组和一次 Role，两个粒度结果一致。

| 路径 | 首个动作 | 随后切入的版本顺序 | 被替换的原 UID 数 | 最低就绪数 | 物理峰值 |
| --- | --- | --- | ---: | ---: | ---: |
| 原地 | 镜像 PATCH | A、C、C | 0 | 5 | 6 |
| 先退 | 写退出标记 | A、C、C | 3 | 5 | 6 |
| 先建 | 创建新成员 | A、C、C | 3 | 6 | 7 |
| 同时将 N 增至 7 | 创建新成员 | A、C、C、C | 3 | 6 | 7 |

原来的 A 和两份 C 在八次实验中都保留了 UID。前三行的最终目标为 2A+4C，末行为 2A+5C。原地路径中，三份 B 在原 UID 上完成镜像变更。先退路径中可直接观察第一份补建为 A，Pod watch 看不到进程内许可 G。[另一条首标超时测试](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_execution_test.go#L668-L720)分别检查许可尚未建立、回读后恢复以及补建后清除，不能直接证明八次实测中每一笔内部扣减。

此处就绪数统计单容器 Ready、未进入终止、没有退场标记且没有未完成原地标记的 Pod。已完成的原地标记不扣减健康数。这个计数适用于本实验的一份一个 Pod 布局，不能直接套用于多 worker 的组或业务请求成功率。

### 代表选择与指标采样

R-13 的专项对 Index、Hash 分别建立一个组，每组有两份 decode entry、一份 prefill entry 和一个 prefill worker。给内置采集配置只选 prefill，检查四个 Pod 上的请求记录。两种身份下，单组采样窗口中 prefill entry 各收到两次请求，同组其他三个 Pod 都为零。

随后通过指标让每个 MS 按 1→3→1 扩缩。达到三组时共有 12 个 Pod，其中 9 个 entry，`/scale` 的 selector 选中 3 个代表。这个阶段核对的是选择器和规模变化，没有逐个统计 12 个 Pod 的请求。另一个[两组 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L612)与[选择器推演](identity.md)使用另一种拓扑，应分开核对。

### 存量模式与未验证的边界

- **升级与回归。** 以 027 建立稳定、灰度、带临时位、原地更新中的对象，升级后检查原 UID、选择器和续办。两种身份与两种粒度分别覆盖创建、1→3→1→0、再拉起、连续发布和回退。另有恢复策略、Volcano、协调、插件、引导、驱逐与指标选择检查。
- **Index 有两个可观察的修正。** 仅丢 Ready 时不再高报可用组数，Pod UID 不变。驱逐预演与 Hash 一样不再落地预约。24 项 Index 对照一致不能外推为每一条旧路径都没有变化。
- **仍需留意的旧边界。** 同名重建只要任一侧为 Hash，旧驱逐预约不会改绑。Index → Index 仍保留旧实现对非 controller 预约的重绑行为，旧 ConfigMap 后续回收可能带走新预约。[生命周期](lifecycle.md)单列了这个例外。账号检查覆盖标准部署和其他身份的拒绝，没有把 Chart 与控制器改用自定义账号部署。
- **证据范围。** 项目 E2E 和专项使用小型容器，验证控制面。没有逐项执行外部 rollout-runner 整个历史目录，没有在真实 GPU、生产模型或 T1–T3 规模下压测。写回执丢失、漏 watch 和精确队列竞争使用 Go 注入验证。

## 8. 029 设计修订：复现、推演和待验收场景

第 7 节描述 `1e8a1a24` 通过了哪些检查。之后的白盒检视在同一实现上又确认了八个现象。七个出自状态机设计，一个是单点边界条件（有退出资格、本轮却退不掉的组得不到修复）。对应规则见[本轮份额](rollout.md#13-发布中的本轮份额)、[创建被明确拒绝](rollout.md#32-创建被明确拒绝)、[C5](constraints.md#c5--原地更新期间冻结多大范围)和[命运划分](state-machine.md)。这些规则只改了设计，尚未实现。

### 在现有实现上复现到的现象

单节点 Kind，Kubernetes v1.35.0，默认调度器，未装 Volcano，控制器镜像由 `1e8a1a24` 构建。协调扩容、原地更新期间扩缩和上述边界问题没有在集群上复现，只用 Go 探针在 `1e8a1a24` 上确认（假客户端）。探针和输出随任务记录保存，没有提交到本仓库。

| 做法 | 观察到什么 |
| --- | --- |
| 发布一个起不来的新版后扩 3→5 | 新增两份都是新版，可用数停在 2 |
| 接着缩 5→3 | 没有任何动作 |
| 接着删掉剩余老版 | 全部重建成新版，可用数 0。回退模板后恢复为 3 |
| 协调发布中 decode 新版起不来，删掉老 prefill | prefill 持续为 0 |
| 配额 4，一次提交 prefill 2→1、decode 2→3 | 60 秒无变化，反复报 `HashReconcileFailed`。分两次先缩后扩则成功 |
| 配额 3，U=1、S=1，发布一个正常的新版 | 60 秒没有推进。改为 S=0 后完成 |

### 份额规则的穷举推演

对单个版本池做有限状态穷举：N≤5，15 组 U/S/P，最多 3 个随机事件。脚本随任务记录保存，没有提交到本仓库。表中“15 组里几组”指有多少组 U/S/P 能走到这种停滞。

| 场景 | 只按终点份额 | 029 规则 |
| --- | --- | --- |
| 健康发布，无事件 | | 步骤与左列相同 |
| 控制器动作跌破下限或超出 N+S | 没有 | 没有 |
| 新版起不来或部分起来，叠加丢失、扩缩、换主、再发布、抖动 | 可用数可降到 0，缩容可卡住 | 未发现违例 |
| 新版健康，同上事件 | 未发现违例 | 未发现违例 |
| 新版实例就绪后永久损坏（不含故障重建） | 最差比下限少 5 | 最差少 3 |
| 新版部分起来且老版永久损坏，缩容卡住 | 15 组里 14 组 | 15 组里 9 组 |
| 稳定版本身是坏的、用发布修复、新版也起不来，缩容卡住 | 15 组里 12 组 | 15 组里 4 组 |
| 同上但新版健康，不收敛 | 15 组里 6 组 | 15 组里 6 组 |
| 配额等于 N，新版健康 | 未建模 | 只有 U=0 不收敛 |

没有建模：发布中途改分区、实例部分创建及清理、不确定写入、定时器时长、原地更新、故障重建、依赖、协调、多池、哪些组被修复。命运划分、原地更新冻结范围，以及被拒后半成品清理和重试节奏，没有推演证据。

### 实现 029 时要补的验收

逐项核对 UID 和事件顺序，不能只看最终数量。“单测”指规划器与假客户端测试，能注入确定的故障和时序。标“Kind”的行还要在真实集群上复放。

| 固定输入 | 应看到 | 层级 |
| --- | --- | --- |
| N=4、U=1、P=0，3A+1B!，丢一份 A | 补 A，不建第二份 B | 单测、Kind |
| 同上但新版正常就绪，2A+2B 时扩到 6（U=0、S=1） | 新增两份是 A，之后再换成 B | 单测、Kind |
| N 从 5 缩到 3，2A+3B!，U=1 | 退两份 B!，A 不动 | 单测、Kind |
| N=4，4A!，发 B 修复 | 逐份换成 B | 单测 |
| N=4、P=0，2A+2B 全就绪，丢一份 B | U=0 时补 A，U=1 时补 B | 单测 |
| 健康发布，无扩缩和丢失 | 动作序列与 `1e8a1a24` 逐步一致 | 单测、Kind |
| 新版反复在就绪和未就绪间切换 | 控制器动作不让可用数低于下限 | 单测 |
| 配额等于 N，U=1、S=1 | 借用位置被拒后先退后建，发布完成 | 单测、Kind |
| 准入 webhook 拒绝新模板（400），S=1，随后放开 | 老版补回后不再反复下线，缩容照常；放开后自行继续 | 单测、Kind |
| 同上但 S=0 | 补回后停住，放开后不自行继续；改目标、分区、副本数或 U/S 后再试 | 单测 |
| 上一行停住期间切主 | 最多再试一次先退后建 | 单测 |
| A 的创建也被拒 | B 不占 A 的本轮份额，缩容照常 | 单测 |
| 队列关闭，新老两版都被拒 | 不新建，删除和缩容照常，status 写明原因 | 单测 |
| 创建返回 409、429、5xx 或超时 | 不按明确拒绝处理，走写请求状态机 | 单测 |
| 多节点实例建到一半被拒 | 清掉半成品后才用 A 补 | 单测、Kind |
| 给已有实例补 rank 被拒，随后切主 | 幸存成员保留 | 单测 |
| 发布到一半改发 C | 只按 A、C 分配，新版就绪前 A 不让位 | 单测 |
| N=4、P=2、U=0、S=1，停在 2A+2B，B 反复抖动，之后 P 改到 0 | B 恢复后回到 2A+2B（退掉一份多出的健康 A，不一定是借来的那份），改 P 后能走完 | 单测 |
| 卡在 `abb`（N=2、P=1、U=0、S=1）后 P 改到 0 | 退一份 b，补 a，停在 `aab`，原 a 的 UID 保留 | 单测、Kind |
| 同上的 `aBb` 现场 | 放行不退任何实例 | 单测 |
| 上两行在放行前切主 | 有紧邻上一代的等待证据时结果相同，没有则保持等待 | 单测 |
| 健康的 `AABB`（U=0、S=1），P 从 2 提到 4 | 保留 S，先建 A 再退 B，回到 4A | 单测 |
| 协调发布中下游新版起不来，删老版下游实例或扩下游 Role | 用 A 补足，不停在 0 | 单测、Kind |
| F 调 D，`maxSkew=10%`，F 有一份起不来的借位 B，F 从 3 扩到 4 | A 借位建出，F 回到四份就绪；调高 P 的健康回滚仍受偏差上限限制 | 单测、Kind |
| 协调发布中放行或回滚时借来的 A | 依赖检查照常，缺依赖时不建 | 单测 |
| 原地更新到坏镜像时缩容、扩没打补丁的 Role、扩打补丁的 Role | 前两项照常，第三项等补丁结束 | 单测、Kind |
| 上一行缩掉了打过补丁的成员，随后切主 | 补丁按剩余成员收尾，不重建被缩掉的成员 | 单测 |
| 换版当前执行不了（U=S=0，或 B 被拒且先退已停），旧组缺员 | 旧组照常补员 | 单测 |
| 发布中升级控制器或切主 | 首轮不因新规则删除健康实例 | 单测、Kind |
| Index 模式全部回归用例 | 行为不变 | 单测 |
