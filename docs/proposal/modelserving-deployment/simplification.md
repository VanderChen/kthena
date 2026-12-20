# 整体调谐是否变简单了

[总览](README.md) · [简化约束](constraints.md) · [对外状态](states.md) · [复合场景](scenarios.md) · [创建与兼容](identity.md) · [数量与预算](rollout.md) · [生命周期](lifecycle.md) · [分层队列与 DFA](state-machine.md) · [验证](verification.md)

**三份新版各只启动一次**是总览中可以复核的结果。这个结果不能独自回答“整体是否更简单”。把审阅范围从一次发布扩到运行中的控制器，再扩到维护两个版本的团队，会得到三个不同的答案。

- **一次 Hash 发布。** 三份 B 都已健康时，不用再问“临时位上的 B 要挪回几号”。还需要证明每一份属于正确的版本，退出是否会破坏下限。
- **一次控制循环。** 组与 Role 实例共用份额计算和退出规则。用[六条约束](constraints.md)减少可发生的组合。代价集中在原 UID、未决请求和父子动作的冲突判断。
- **一次升级。** Index 仍有调用者。移除 Hash 中的序号推理，不会自动删除 Index 中的同一段实现。长期成本包括两套测试、适配器、权限和回退路径。

评审时可以用下表区分已经能从代码结构验证的性质与仍需测量的代价。

| 衡量范围 | 设计上可以确认 | 仍要付出的成本 |
| --- | --- | --- |
| 所有对象 | 一份事实入口、一个可调度根键、同 UID 单飞、一次分派 | 旧回调移入队列有时序风险，需要双版本对照。两种处理器共享资源仍会互相影响延迟 |
| Index | 兼容逻辑可以独立冻结和移除，不需要理解 Hash 的版本和状态 | 仍保留两层序号、补洞和临时位。原算法内部的复杂度没有下降 |
| Hash | 两层共用一个份数算法，根统一授权。固定三副本例少启动一个新版 Pod | 分层预算、跨重启退化、标记保护、代表选择和协调仍有成本 |
| 发布与维护 | 同一 UID 始终进入相同分支，选择逻辑集中在一个入口 | Index 退出前须维护两套回归和漏洞修复。代码量、吞吐、锁等待和尾延迟要实测 |

## 1. 逐项对照之前的目标

下表评估 Hash 路径。入口、UID 隔离和部署检查覆盖两路。编号指历史设计与实验。判断对象是本提案相对于 [Kthena main 的 a8e74f660](https://github.com/volcano-sh/kthena/tree/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller) 所作的选择。“设计满足”表示能指出负责这项规则的唯一位置。“部分达成”表示仍有例外或主动放弃了原保证。“未证”需要实现和实测。

| 原问题及出处 | 本次能够简化的部分 | 判断与保留成本 |
| --- | --- | --- |
| [005 核心状态机](https://github.com/VanderChen/kthena/blob/549581a8c02ca51b8eafcafb4fff49cb26712745/docs/proposal/modelserving-rollout-final/07-core-state-machine.md) 要求能单独读懂 Recreate，隔离 InPlace | 两层共用实例分类和目标差额，原地更新只向预算提供一份已占用、未可用的目的版 | **部分达成**。镜像生效、历史、半次更新、超时和改回 Recreate 后的续办仍需专门规则。005 曾希望尽量保序，此偏好在 Hash 中明确让位于可互换性 |
| [007 的 J1–J8](https://github.com/VanderChen/kthena/blob/452abe1edee2e557c59b7d8558fdc48a3e62e520/docs/proposal/modelserving-state-machine-v3-v4/02-dfa-criteria-and-tradeoffs.md) 要求相同观察唯一决策，检验中断后的行为 | [入口分派表及三张内部状态表](state-machine.md)分别回答分支、动作类别、单元状态和单笔写结果，另有[对外投影](states.md)。候选有全序，未知回执有明确去向 | **有限控制在设计上满足，跨重启的强判据未满足**。007 的 J1/J2 要求仅凭持久快照和时间决定可发动作。本版还使用已见丢失、预约和让出记录。换主后相同实物可以产生不同动作 |
| [011 两级重建](https://github.com/VanderChen/kthena/blob/8ee0f980381e581d0edc55b1c80021dbf9316560/docs/proposal/modelserving-unit-state-discussion.zh-CN.md)、[012 一项事实一个来源](https://github.com/VanderChen/kthena/blob/39b1ccfcb826e5c5eb868d4facede15e0d2e5ad1/docs/proposal/modelserving-state-machine-optimization.zh-CN.md)与 [#2148](https://github.com/volcano-sh/kthena/issues/2148) 的持久化成本 | 保留 MS owner。没有新增 SG/Role 控制器、逐实例 status 表或批次日志。历史解码模板，存活对象证明成员，标记只授权原 UID | **部分达成**。省去子对象交接和成员表同步，增加一个 spec 字段、各 Role 稳定引用、逐 Pod 标记及可信写入保护。无法从零 Pod 证明原组应保留。只标一部分就换主时无法承诺整组续删 |
| [016 调谐重整](https://github.com/VanderChen/kthena/blob/72a07d3a383cd964279e0730eb669ac7e08b453c/docs/proposal/modelserving-rollout-management.zh-CN.md)和 [#2148 的分层队列建议](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7441230474)要求统一入口、改量优先、一轮一类 | Q0 按 MS UID 作最终决定。Q1–Q3 划分职责，归并回执并物化已授权操作。可执行的独立扩缩优先于新换版 | **Hash 决策权在设计上满足，Index 仍有[旧回调写入](design.md#当前实现的边界)，时效未证**。必须先核清影响许可的旧动作。单个慢请求仍可能占用同一 MS 的 worker。拒绝新增动作和等待回执也要有唤醒条件 |
| 018、019、020 追问谁承担退出损失、何时可以撤销和释放 | 同一投影区分有多少份、占多少物理空间、能服务多少份。首次标记明确失败则重算，未知先占用，确认退出仍占物理空间 | **单进程规则在设计上满足，跨进程部分达成**。外部驱逐和控制器授权之间没有原子提交，旧主已发送的请求也可能晚到 |
| [023 五个滚动案例](https://github.com/VanderChen/kthena/blob/25839f3be199fd2872b5f9b55a1a21a852494887/docs/proposal/modelserving-rollout-cases-2148.md)要求解释保护区故障、混合布局、扩组和灰度停点 | 所有不可用单元参与扣减。驱逐和滚动共享按历史验证成员的规则。新老组依相同配额建 Role。停点与全量晋升分开 | **部分达成**。先满足保留组的即时扩容，随后整组换版时，仍可能先建 A 再建 B。实施后要验证 webhook 与控制器对同一批实物的判断一致 |
| [024 副本身份](https://github.com/VanderChen/kthena/blob/1ae4c3950fac1fff0b3e2bb059deefbbf83fd1e1/docs/proposal/modelserving-replica-identity.md)和 [#2439](https://github.com/volcano-sh/kthena/issues/2439)要求两层去序号、保留已预热目标副本 | SG 和同组同名 Role 都按目标数减去已有及预约数。只退盈余版本，不需要指定谁是临时副本 | **Hash 设计满足，Index 保持原状**。存量扩组也继续使用序号。严格物理上限已满时，3 → 2 → 3 仍须等退出。先选版本再选成本可能失去全局最优装箱 |

这里有一个容易混淆的区别。一次启动中，若控制器确实观察到 worker 被外部删除，`RoleRecreate` 会重建实例。换主后只见同一组幸存 Pod，缺员也可能来自初次创建未完成，此时只补缺。两次输入因可用证据不同而有唯一动作。**确定性仍成立，跨进程可复现同一历史决定的保证已缩小。** 这项取舍减少了需要写入的事实，同时把潜在的成员不兼容风险留给缺员恢复场景。验收要包含应用层重新入组能力。

## 2. 从基线调用点检查能删掉什么

在 Kthena 根目录对两个提交运行同一条检索，可以直接检查依赖序号的调用面。

```sh
for revision in a8e74f660 1e8a1a24
do
  git grep -nF 'utils.GetParentNameAndOrdinal(' "$revision" -- 'pkg/model-serving-controller/**/*.go' ':!*_test.go'
done
```

两个提交的结果相同，各在 11 个非测试 Go 文件中得到 42 个匹配行。其中 controller 目录 34 行，datastore 4 行，插件 3 行，PG 管理器 1 行。它只衡量特定函数的引用面，包含兼容和辅助函数，不衡量运行频率，也漏掉直接拼接 0 号等依赖。继续检查 [Hash 分派入口](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/model_serving_controller.go#L754-L778)和[数量规划](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_plan.go)。一个有鉴别力的反例是，实例 ID 的字符串中恰好有数字时，滚动过程是否会把这个数字与 P 比较。这里应比较版本数量与配额。ID 可以决定并列候选的先后，不能决定分区保护资格。

| 处置 | 基线中需要走查的入口 | 目标边界 |
| --- | --- | --- |
| 从 Hash 移出 | [按序号保护及找空位](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L3057-L3121)、[协调 Role 的稀疏集合与边界换算](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/role_rolling_update_coordinator.go#L486-L596) | 去掉填洞、比较编号与 P、跳过空洞再决定谁能启动。保留百分比解析、依赖图和偏差门 |
| 从 Hash 移出 | [两层临时标记、收编和回收](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/surge_rollout.go#L73-L282)、[协调分支另补正式位再退临时位](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/coordinated_role_observation.go#L287-L370) | 仍然计算 S、版本盈余和物理上限。旧 surge 注解只由 Index 解释。Hash 不摘标、补回低位或专门退休 |
| 合并授权 | [主循环依次同步 SG、Role、滚动和状态](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L712-L799)、[SG 预算](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L1829-L1913)、[Role 预算](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2071-L2129) | 实物先分组，健康和在途只投影一次。扩缩、故障、协调、原地更新返回候选及影响。根逐笔模拟后发许可，status 不另选计划。两个层级共享算法，各池分别持有额度 |
| 消除队列外决定 | [MS 更新回调清 PG](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L321-L331)、[Pod 删除回调与时间戳推断](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L512-L576)、[宽限到期直接删 Pod 并触发组级处理](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2358-L2435) | 回调只交接事实，宽限到期入队，核对实例 ID 和 UID。时间用于宽限或超时，不推断同名替换。插件、[原地超时的直接删除](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/inplace_update.go#L728-L756)也必须进入授权路径 |
| 保留必要语义 | [成员已应用历史](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/revision_history.go#L213-L291)、[驱逐就绪检查](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L494-L518)、[原 UID 集合与带条件删除](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/pod_deletion_targets.go#L34-L95) | 各分支分别判断完整性，保留成员 rank、历史快照、原 UID、PG 与 Service 的独立清理条件。缓存可加速计算，不能在对象身份冲突时替代证据 |

**明确接受两套业务实现。** 保持入口与安全校验集中。故障恢复、动作许可和状态投影的差异留在各自分支。共用代码不得根据模式选择版本、解释预约或发送副作用。若 Index 退出后仍需改 Hash 的规划逻辑，说明边界还没有划清。

一个直接的代码评审方法是沿“修改分区规则”逆向追踪。Hash 的版本目标计算变更后，补建和选退消费新缺口，协调模块只过滤不可启动或不可退出者，[对外状态](states.md)从同一目标判定是否达到停点。若要在上述三处分别修改“哪些编号受保护”或“几份算完成”的判断，目标定义仍然重复。

## 3. 哪些成本会转移

**版本计算。** A → B → C 只给稳定版和最新目标分份数，消除了回放历次 partition 的需要。但每个 Role 可有不同的稳定版，过渡版可能仍是调用者的最后一个依赖。需要保留各自历史、验证模板等价、按切入方向重算偏差。以两个 Role 分别有 2 和 10 份、P 与偏差均为 10% 为例，小 Role 的目标版停在 1/2，另一方普通启动上限只有 6，目标却是 9。取消序号没有解除这个约束。[协调规则](rollout.md)仍要区分真实扩容和主动替换，并报告阻塞。

**API 写入。** 假设每个单元恰好一个 Pod，固定 3 份，P=0、S=1、U=0，无故障且无需补员。仅比较 Pod 创建、退出标记和删除，基线恢复序号需要 4 次创建、4 次删除。提案需要 3 次创建、3 次标记、3 次删除。这个局部算例中，新版 Pod 少启动一次，写请求可能从 8 次变 9 次。这里做的是操作计数推演，不能把 8 和 9 当作审计实测值。这里未计历史、代表标签、PG、Service、重试和 status。与已经做逐 Pod 标记的实验分支比较时，还要给对照组计入其标记开销。

**读取与排队。** 三个独立稳态事件各触发一次根 GET，详见[审计窗口](verification.md#怎样读请求量)。即便没有子资源 API 请求，进程仍要从缓存构造投影，检查实际成员和依赖。现在的实现不能据此声称单个 Ready 变化只处理一个实例。Hash 的滚动粒度不可在线更换，模板变化、身份冲突和接管仍会扩大检查范围。

**为什么一次写上限不等于延迟上限。** 一个组有 65 个 rank，首轮就可能用完 64 次受控子写。若一个请求卡在限速或等待响应，批中其余请求仍会等待。批次轮转可以改善下轮的机会，不能把本轮串行执行变成并发提交。要判断是否值得并行，至少要把排队、限速、API 往返与重新计算的时间分别记录。

**部署与运维。** 开放 Hash 创建前需完成字段校验、写保护、历史 watch 权限及写者兼容检查。之后每个根只分配自己一路的缓存和待办。分派器只读当前对象，不扫描子对象来猜测身份。Index 的序号和固定 DNS 依赖仍需维护。

## 4. 已有观测能说明什么

以下为历史分支和历史基线的数据。工作区报告按任务号及文件名标识。各行的版本、负载和统计窗口不同，不能相加或用来预测本提案的降幅。

| 证据与环境 | 已有观测 | 对本次验收的影响 |
| --- | --- | --- |
| 018《HA_REPORT.md》实验 A，Kind v1.35.0，双副本选主，`ffe9b81e` 与 `7ec69385` | 多 SG 和单大 SG 各 24 个未调度 Pod，各注入 200 次状态变化。两组业务非 Event 请求合计 1,800 → 403，成功 status 写均为 400 次 | 合并读取能显著影响此类热路径。不能推及真实滚动或模型加载 |
| 019《REVIEW.md》第四节，`1c349f95`，fake client 限速 | 300 个退出 SG，无实存 PG。第三轮目标 301，在第 300 个 PG GET 后才尝试创建。burst=10，50 和 5 QPS 分别用时 5.806、58.006 秒 | 单写者仍会被串行读拖住。重放时单列同 MS 的等待与跨 MS 的进展。这是模拟客户端的结果 |
| 019 的 Kind 反例及 020《RESULTS.md》，`1c349f95` → `40f81c0b` | 旧分支有首标被拒后误删、撤回缩容仍删、换版同时缩零残留。020 报告三例通过。598 个双过目录项的审计请求 85,976 → 82,587，历史 GET 30,571 → 31,645，status 冲突 142 → 170 | 入口收拢之后还要统一提交和释放点。该审计含 Event 和清理，未覆盖 PG。正式样本已排除插件和 Service 专项，不能证明全面兼容 |
| 023《SCENARIOS.zh-CN.md》S3.4、S4.3，`a93d4235`，Kind 条件复现 | prefill 缩量与换主后健康 decode 也换 UID。另一例整组删除中断后换主，只换了部分成员 | 两例分别能检出多删和少删。需在原 UID、已标范围和当前需求三个维度复查，最终 Ready 相同仍可能有错 |
| [024 摘录的两条 Kind 轨迹](https://github.com/VanderChen/kthena/blob/1ae4c3950fac1fff0b3e2bb059deefbbf83fd1e1/docs/proposal/modelserving-replica-identity.md#L47-L65)，`40f81c0b` | SG 和 Role 两例均在第 84 个事件已有三个 Ready 的 B 且 A 全退。随后各启动第四个 B，删除首个 B | 第 84 个事件具备按数量停止的条件。这是对旧轨迹的推演。新实现仍要实测能否在该条件下停止 |

### 用三种不同口径复核 028

| 指标 | 已有证据 | 仍缺少什么 |
| --- | --- | --- |
| 有多少个不同的新 Pod UID | [同一集群身份对照](README.md#从一个完整滚动看差异)中，SG 与 Role 两个粒度均为 Index 4、Hash 3 | 真实模型加载、权重缓存命中率与额外 GPU 占用时长 |
| 哪些替换可以省去 | [双缺口八次实测](verification.md#双缺口的八次实测)中，保留原 A、C，原地路径保留 B 的 UID，重建路径只替换三份 B | 不同模板、调度资源与依赖图下的有效进度 |
| 单写者是否能处理长尾 | [请求量与终止样本](verification.md#怎样读请求量)中，81 个长时间终止的 UID 均进入终止态，控制器不再重复发删除 | 多工作负载同时处于长尾时，其他 MS 的队列延迟与公平性 |

## 5. 实现后如何判定整体达成

建议在[验证章的 T1–T3 与故障序列](verification.md)上分别比较基线、Index 和 Hash。保持镜像以外的负载、插件、限流、并发、规模和故障注入点可比。先核对下列正确性条件，再比较成本。

1. **决策入口。** 给每个控制器业务写关联 MS UID、轮次、动作类别、原 UID 或确定名、许可和结果。检查两路回调及定时器直接业务写为 0，单轮调用的业务处理器最多 1 个。对 Hash 另查未获授权的子动作数为 0，同轮独立发起的动作类别最多 1。状态投影、审计事件和独立的驱逐准入单列。同一份归约输入重放并打乱等价事件顺序，要求计划、预算差额和阻塞解释一致。
2. **去序号效果。** 对上述 42 个引用和其他手工拼名入口逐项核查。Hash 规划器按序号保护、填洞、转正和回收的分支为 0。在测试输入里置换幸存实例的合法不透明 ID，保持版本、成本和健康相同，比较动作类别、目标版及份数，允许身份全序改变并列候选。固定三副本例要求两层均只新建 3 份 B，删除健康 B 为 0。连续发布按[动作下界的适用条件](rollout.md)逐轮验证。
3. **授权与恢复。** 重放 019 三例。另一组已不可用时，首标被拒的候选不得因重试再耗一份健康额度。2 → 1 被拒再到 3 时保留原两个 UID。换版缩零后原 UID 残留为 0。换主场景分别记录越权删除数、未标成员补建数、额外启动和最小可用数。迟到请求引起的超量另列，不能把它归为普通滚动的成功。
4. **时效与成本。** 重放无 PG 的 300 组反例，缓存已同步且无新证据时，因不存在的 PG 重复逐组 GET 应为 0。对其他拓扑分别记录改量被接受至首次有效 CREATE 的 P50/P95/P99，分解选主、排队、计算、限速和网络等待。按一次完成的发布及每份有效替换同时统计请求、写入字节、watch 字节、冲突与重试。若等待从锁转移到了队列，或减少 LIST 却增加了更多逐对象读写，只报告改善的维度。
5. **长期维护。** 分别列出共用、Index 专用和 Hash 专用的生产决策函数及依赖。修改 Hash 的分区规则不得变更 Index 的预期。模拟移除 Index 注册和模块，Hash 的状态机与用例应原样通过。按有效字段、UID 和真正依赖清点存量，不能通过 Pod 名推算。

据此可以分开作出发布判断。授权和数量规则通过，支持确认核心调谐简化。分支能独立移除、隔离通过回归、恢复退化得到应用侧验证，才能确认维护范围受控。性能收益按每种拓扑的实测结果单独给出。
