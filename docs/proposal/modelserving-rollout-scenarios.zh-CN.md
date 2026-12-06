# 待讨论场景：ModelServing 复合滚动与跨控制器交互

这些历史场景供讨论 ModelServing 在连续发布、扩缩容、故障恢复和控制器接管时的行为。场景来自不同版本，文中注明了仅在模拟中观察到的现象、代码评审提出的风险，以及仍待确认的现场报告。

下文用 A、B、C 表示先后提交的业务模板。ServingGroup（SG）是一个服务组；一个 Role 实例包含一个 entry Pod 和它所需的全部 worker Pod。SG 模式按整组滚动，Role 模式在每个组内按每种 Role 独立滚动。低于 `partition` 的序号受灰度保护；`surge` 指滚动期间临时增加的实例。同名 Pod 的 UID 发生变化，表示原 Pod 已被删除并重新创建。

## 一、扩缩容和模板更新同时发生

**同一次请求扩容并换模板，刚创建的 Pod 又随旧组删除。** 3 个 SG 都在运行 A，`partition=1` 保护 0 号组。用户在一次请求中把每组的 decode 从 1 个扩到 2 个，并修改启动命令。1、2 号旧组各先创建一个使用旧命令的 decode，随后整组被替换。两个新 Pod 分别在创建约 10 秒和 0.4 秒后收到删除标记；存活较久的那个已经 Ready。最后 9 个 Pod 都 Ready，仅看终态看不出这两次额外删建。

**灰度保护组缺的第 3 个实例一直建不出来。** SG 模式下，受保护组继续运行 A。用户只把某个 Role 从 2 个实例扩到 3 个，镜像、命令和每实例的 worker 数都没变。控制器按 A 的历史副本数维持 2 个实例，却按最新期望的 3 个实例判断就绪。日志反复出现 `replica count mismatch (2/3)`，保护组一直无法 Ready。

**整组尚未轮到更新，新版 worker 已加入旧版实例。** 3 个 SG 都在运行 A，每个 Role 实例有 1 个 entry 和 1 个 worker。用户同时修改命令，并把每实例的 worker 从 1 增到 2。控制器先在多个旧组补出执行 B 命令的第二个 worker，原 entry 和第一个 worker 却仍执行 A 命令。即使当时只允许替换一个 SG，其他组的布局也已经变了。

**同一 SG 内，改 worker 数量触发三个 Role 实例一起被选中删除。** 一个 SG 内有 3 个同类 Role 实例，每个只有 entry，`maxUnavailable=1`、`maxSurge=0`，故障策略为 `RoleRecreate`。用户把 `workerReplicas` 从 0 改为 1。在旧 production 逻辑的受控复现中，3 个健康旧实例都被判断为“缺一个 worker”，正式滚动选出首个实例之前，3 个实例已分别收到删除请求。

**同一个受保护序号，在新组和旧组里建出不同的布局。** Role 模式下，decode 的历史模板有 1 个 worker，目标模板有 0 个，目标尚未全量完成。用户在同一次变更中把 SG 从 5 扩到 10、decode 从 0 扩到 1，并将 decode 的 `partition` 设为 1。十个组创建的都是受保护的 decode-0，前五组带 1 个 worker，后五组却只有 entry。

**缩容留下空号后，后续滚动漏掉高序号的旧组。** 显式缩容先删除了 1、2 号组，只留下运行 A 的 0、3 号。此时期望 2 组，`partition=2` 保护序号 0 和 1。用户提交 B 后，旧逻辑把现存列表中的前两个组都当成受保护组，结果 3 号虽然在保护范围之外，却一直原样保留。

**只要求缩掉一组，却又删了另外两组。** 用户把 5 个 SG 缩为 4 个。3 号已经收到 DELETE，但 finalizer 使它一直停在 Terminating。此时 1、2 号变为 NotReady、删除成本也更低，再次触发调谐。控制器又选中并删除了 1、2 号，而 3 号的删除仍在进行。一次只减 1 的请求，实际波及 3 个原组。

**普通滚动结束时数量正确，正式序号却少了 0 号。** 起初有连续的 0、1、2 号，期望数始终是 3；用户只换模板，允许多建 1 个临时实例。滚动时出现 3 号符合配置。异常发生在收尾之后：控制器报告滚动完成，剩下的却是 1、2、3 号，原本应补回的 0 号一直缺失。SG 和 Role 两种模式都出现过这一现象。

## 二、滚动未完成，又遇到故障或第二次发布

**保护组已经用掉唯一的不可用名额，健康组仍被删除。** 3 个 SG 运行 A，`maxUnavailable=1`、`maxSurge=0`。受保护的 0 号组就绪探针失败，只有 1、2 号组还完整 Ready。此时提交 B，控制器又删除一个健康旧组，完整 Ready 从 2 降到 1，低于配置允许的下限 2。

**坏版本还没就绪，再发一个版本，两个可用实例都消失。** 同一个 SG 有两个参与协调滚动的 Role，各 1 个 A 实例，均为 Ready。两者都设 `maxUnavailable=0`、`maxSurge=1`。发布 B 后，每个 Role 多出一个一直 NotReady 的 B，两个 A 仍在服务。这时直接提交 C，两个健康 A 先后被删除，两个坏 B 却还在。在 C 就绪前，Ready 实例数从 2 降到了 0。

**第二次发布后，未完成的中间版本被记为已完成版本。** A 已全量完成。发布 B 后，B 尚未 Ready，用户就提交 C 并把 `partition` 设为 1。随后先前创建的 B 才变为 Ready。此时状态把 `currentRevision` 从 A 推进到 B，`updateRevision` 仍指向 C。此过程中从未有过全量 B，但供后续灰度和恢复参考的完成版本已经变成 B。

**合法切换滚动模式，旧模式的临时实例让新模式无法收尾。** 例如先按 Role 滚动到 B，等实际创建了尚未就绪的临时 Role 实例，再切到 SG 滚动。新模式仍在等待旧 Role 滚动处理这批临时实例，旧模式此时已不再推进。即使之后目标配置稳定、业务 Pod 可以就绪，实例数和版本仍可能停在中间状态。反向从 SG 切到 Role 也有对应的旧临时组问题。

**三个协调 Role 各剩一个旧副本，发布无法结束。** prefill、decode、fff 分别有 8、4、10 个实例，配置链式依赖、`maxSkew=10%`、`partition=0`。升级同一轮模板后，三个 Role 分别有 7、3、9 个新版实例，每种都还差最后一个。decode 每替换 1 个实例，进度就变化 25 个百分点；各方相互等待，最后三个旧实例迟迟不动。

**第三个 Role 发布失败，随后扩出来的健康副本漏掉下一轮更新。** 一个 SG 内 prefill、decode、fff 最初各有 5 个实例，只有前两种参加协调。先把 fff 的镜像改成不存在的镜像；在这轮发布卡住时，把三种 Role 都扩到 10。等新增的 prefill、decode 全部 Ready 后，再单独发布它们的新模板。旧逻辑仍按上一轮的 5 个位置判断滚动范围，新增的 5 个副本留在旧版，日志出现 `DependencyNotReady`。

**已完成本轮允许的所有工作，状态仍显示发布中。** 一种情况是 Role 的 `partition=1`：0 号按配置保留 A，其余实例均已到 B 且完整 Ready，临时实例也已退出，`UpdateInProgress` 仍为真。另一种情况是 prefill 的期望数本来就是 0，用户只修改它的模板；没有 prefill Pod 需要替换，健康的 decode 也没改，发布状态却一直等不到完成。

## 三、缩零、重新扩容与故障恢复交错

**新增的是空组，原来四组的缩容也停住。** 初始有 4 个 SG，每组都有 prefill 和 decode 各 1 个。用户用同一次请求把组数从 4 增到 5，同时把两个 Role 都从 1 减到 0。新增的第 5 组没有 Pod，也就没有后续 Pod 就绪事件；前四组本应全部退出的成员却仍在运行。

**旧 Pod 还在退出时重新扩容，退出完成后整个服务仍是空的。** 有 6 个 SG，每组 a/b/c 的实例数为 1/1/0，每个实例有一个 worker。先把 a、b 都缩到 0；等到部分组已空、其余组仍有 Terminating Pod 时，再把 a/b/c 全设为 1。剩余旧 Pod 最终全部消失，但之后连续 90 秒仍是 0 个 Pod，期望应有 36 个；日志反复报 `roleName b not found in group abc-0`。

**等到旧 Pod 全部消失再扩容，前五组却先按过期布局启动。** 同样有 6 个 SG，prefill 和 decode 原先都没有 worker。等所有 Role 缩零、旧 Pod 已全部消失后，用户在一次请求中恢复 Role 数量，并要求 prefill、decode 各带 1 个 worker，`partition=0`。0–4 号组先创建只有 entry 的实例，5 号组和临时 6 号组直接带 worker。随后 0–4 号又被整组替换，业务为同一次扩容启动了两遍。

**只缩一个 Role，另一个健康 Role 也跟着重建。** 每个 SG 内 prefill 有 3 个实例，decode 有 1 个，故障恢复策略为 `ServingGroupRecreate`。用户只把 prefill 从 3 缩到 1，两个 Role 的模板和 worker 数均未改。缩容已经清掉旧 prefill 的实例记录，此时其 entry 或 worker 的删除通知才送达。控制器将迟到的通知当成新的组内故障，连保留的 prefill 和健康的 decode 也一起删除重建。

**一个 Role 的删除被卡住，同组另一个 Role 的真实故障无人处理。** prefill 从 1 缩到 0，entry 因 finalizer 停在 Terminating。此时同组 decode 的 entry 发生容器故障，按策略应恢复 decode 这个实例。只要 prefill 的删除没有结束，decode 的 entry 和 worker 就仍保持原 UID，故障实例只能等待另一个 Role 退出。

## 四、控制器升级、重启和主备接管

**只升级 controller，正在服务的 Pod 被当成旧版滚掉。** 旧 controller 已把业务模板 A 部署完成，用户未改镜像、命令或副本数，只升级 controller 二进制。新旧二进制依赖的 Kubernetes 类型定义不同，同一份业务模板算出了不同的 revision hash。接管者把这次差异识别为一次业务发布，健康 Pod 也进入替换范围。

**升级时缺少旧版本记录，升级后真正的发布又推不动。** 旧 controller 留下仍在运行的 A Pod，但对应的 `ControllerRevision` 已丢失。新 controller 接管后，用户真的修改模板，并要求 3 个组保留 1 个保护组。控制器持续等待缺失的 A 记录，连保护区外的组也不更新。另一个具体情形中，0 号组只剩 A 的 worker、entry 已丢，1 号组的 B 已完整 Ready；用户解除保护并提交 C 后，0 号组仍被判为就绪性未知，既补不齐也不替换。

**删除通知已经送到旧 controller，却在新 controller 接管时失去原来的恢复范围。** 一个 worker 实际被删，旧 controller 已收到并将事件放入队列，但还没处理就重启。针对这个时点的模拟中，`RoleRecreate` 本应替换该实例的 2 个 Pod，`ServingGroupRecreate` 本应替换组内的 4 个 Pod；接管后两种配置都只补回了缺失的 1 个。另一个模拟把中断点移晚：4 个原 Pod 已被选中，第 1 个写入删除标记，第 2 个写入失败后重启，新进程只认出了第 1 个。两种情况都发生在原删除范围完整记录之前。

**同名 Pod 已换成新版，迟到的旧删除通知又触发一次恢复。** 例如 sg-1 的 A 已退出，同名的 C 已建好、已 Ready，UID 也已改变。这时旧 A 的删除通知才送达。若控制器沿用旧通知中的组名和 Pod 名处理恢复，就会把正在服务的 C 当成旧 A 的成员再次删除。用户看到同一位置刚完成发布，随即又换了一次 UID。

**controller 重新启动时，保留下来的 Failed Pod 挡住新版本创建。** 旧 A Pod 已 Failed，因 `recoveryPolicy=None` 或无限宽限期而留在集群里。controller 停机期间用户把目标改为 B。新进程启动后没有把这个仍占着名字的 A 算作现存实例，反复尝试创建同名 B，持续发生名称冲突。结果是旧 A 一直存在，新 B 始终建不出来。

**主备换主时，旧 leader 已排定的延迟删除可能在 Pod 恢复后执行。** 旧 leader 观察到 Pod 故障，安排在宽限期结束时删除它。宽限期内主备换主，同一个 Pod 在新 leader 任内恢复 Ready，或者用户将策略改为 `None`。旧任务若仍用旧缓存发出 DELETE，Pod 的 UID 又恰好没变，已恢复的实例仍可能被删。这是社区分支代码评审发现的风险，尚未在实际换主中确认。

**续租失败后业务控制器已经退出，健康检查仍返回成功。** API Server 持续过载或 Lease 续租持续失败，当前 leader 上的 ModelServing controller 退出。外层 controller-manager Pod 仍为 Ready，`healthz` 仍返回 200。此时用户提交新的副本数或模板，API 可以保存变更，业务 Pod 却无人继续调整。

## 五、ModelServing 和其他组件看到的成员不同

**ModelServing 等 decode 就绪，Volcano 却在等尚未创建的 prefill。** 一个 SG 内 prefill、decode 各有 4 个实例，prefill 依赖 decode。用户同时把两者扩到 6 并换成模板 B，使用默认 gangPolicy。ModelServing 要等新版 decode 就绪才会创建新增 prefill；PodGroup 已经要求 6 个 prefill 到齐，Volcano 因而无法调度新增 decode。两边都在等待只能由另一边满足的条件，扩容和发布同时卡住。

**两个 webhook 副本分别放行一次驱逐，共同突破可用组数下限。** 3 个 SG 均完整 Ready，`minAvailable=2`。节点 drain 先后请求驱逐两个不同 SG 中的 Pod，请求分别落到两个 webhook 副本。第二个副本作决定时还没看到第一笔已放行的驱逐，两边都按“还剩 3 个完整组”放行。两个组各失去一个成员，只剩 1 个完整组。

**驱逐 webhook 按新版的 worker 数，错算旧版还能提供的容量。** 正在把每实例的 worker 从 1 减到 0，`partition=1` 下的旧组仍需要 entry 和 worker 才完整。这时旧组的 worker 被删，集群只剩另一个完整组。webhook 按新布局把仅剩 entry 的旧组也计为 Ready，在 `minAvailable=1` 时仍放行对最后一个完整组的驱逐。

**Pod 已经就绪，通信表却一直等一个不会出现的 worker。** 受保护的 Role 实例仍运行 A，布局为 entry 加 1 个 worker，目标 B 则要求 2 个 worker。A 的成员已全部 Ready，ranktable 插件却按 B 的布局等待第 2 个 worker，通信表一直显示 `Initializing`、`server_count=0`。同一插件还有另一种时序问题：旧实例及其通信表已清理，迟到的旧 Pod 删除回调又创建了一张同名空表。

**同一个 SG 内重用 Role 序号，旧实例的清理动作删掉新 Service。** 在 ServingGroup CR 重构分支，同一个 SG 下的 Role 实例缩掉又扩回时，可能重用原序号和服务名。插件模拟中，新实例的 entry 和 discovery Service 都已存在，旧实例的删除回调才到达，两个新 Service 都被删除。该现象只在插件层观察到，完整的缩容、换主、再扩容时序尚未在集群确认。

**实例已经缩掉，服务发现仍把它列为成员。** 一个 SG 内某个 Role 有 2 个实例，用户把它缩到 1。被选中退出的 Pod 已经从 API 消失，剩余 Pod 正常运行，但 pod-discovery 生成的 `groupinfo.config` 仍列着两个成员。读取这份配置的组件仍会看到已经不存在的 Pod。

**Pod 恢复 Ready 后，Autoscaler 仍持续跳过指标采集。** 目标 Pod 中的容器曾重启，之后已恢复 Running、Ready，但累计重启次数仍大于 0。Autoscaler 因这段历史把本轮工作负载的指标采集判为失败。Pod 继续健康运行，也不会把累计重启次数清零，后续扩缩容因而一直拿不到这批指标。

## 六、现场报告、触发原因尚未确认的两种现象

**最后一次放开 partition，已升级的 1 号实例又滚了一遍。** prefill、decode 参与协调，各有 5 个实例。用户提交新模板，先将两者的 partition 从 2 降至 1，等 1 号实例完成更新。随后只把 partition 从 1 降到 0，本次新放开的是 0 号；现场报告 prefill-1 也重新创建。历史调查在所测配置下未复现这次额外替换。

**同一 ModelServing 有多个 SG，升级 controller 后只重建了 0 号组。** 用户报告升级前 Pod 没有删除范围标记。接管后 SG-0 成员被替换，其余组保持原状。现场缺少升级前镜像、原对象快照和首次删除日志，尚不能确认为何会选中 0 号组。
