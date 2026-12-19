---
title: Hash 模式简化约束与真实业务场景说明
authors:
- "@VanderChen"
creation-date: 2026-12-16
---

# Hash 模式简化约束与真实业务场景说明

[总览](README.md) · [详细设计](design.md) · [创建与兼容](identity.md) · [数量与预算](rollout.md) · [生命周期](lifecycle.md) · [分层队列与 DFA](state-machine.md) · [对外状态](states.md) · [决策记录](decisions.md) · [验证](verification.md)

## 一、做了什么，达到什么效果

**核心做法。** 本章为 ModelServing 的 Hash 模式明确 **6 条显式设计约束（C1–C6）**，主动裁剪现实生产中几乎不会同时出现、却会成倍放大状态机复杂度的极端特性组合。

**达到的效果。** 通过把边界前移到准入校验或运行时显式规则，整个 Hash 控制器得以回归干净的**三阶段单飞流水线**和**五张确定性有限自动机（DFA）**：

- **零额外持久化账本**：彻底删除 `settled-quotas` 等附加在 ModelServing 主资源上的控制器写回注解，消除 GitOps 配置漂移和 `/scale` 下的 Webhook 422 活锁。
- **零跨层竞态与死锁**：消除 `Patch` 原地更新与组内子扩缩抢占、`None`/`-1` 策略下的过时版本 GPU 僵尸锁死、跨 Role 提前晋升导致的回滚死锁，以及 `maxSkew` 卡死新组冷启动的问题。
- **零非确定性分支（NFA）**：每个层级只做一件事——自底向上投影事实、自顶向下划分父组命运、根机每轮只选一个动作类别并有界提交。

### 6 条约束速览

| 编号 | 约束一句话总结 | 消除了什么复杂度或缺陷 | 实施落点 |
| --- | --- | --- | --- |
| **C1** | Hash 模式下 `rolloutStrategy.type` 创建后不可修改 | 消除线上 `SG ↔ Role` 切换产生的混组版本投影、跨模式基线推断和 `InPlace` 源布局缺失（R-09） | [创建与兼容](identity.md) · [数量与预算](rollout.md) · [生命周期](lifecycle.md) |
| **C2** | 同一 `RoleCoordination` 连通分量内的 Role 共同晋升稳定基线 | 消除下游先晋升后上游调高 `partition` 导致的永久回滚死锁，并收紧反查历史集合边界（R-04） | [数量与预算](rollout.md) |
| **C3** | 协调与显式 gang 的冷启动死锁在创建时拒绝；`maxSkew` 只限制换版替换，不限制净扩容 | 消除新组/扩容卡死在 `7/10` 容量（R-05），去掉离线单次整份丢失特例账本，守住 025 `CO-04` 语义 | [创建与兼容](identity.md) · [数量与预算](rollout.md) |
| **C4** | 纯扩缩/同版修复与滚动预算 `U/S` 解耦；运行期 `P` 钳位到 `min(P, N)` | 消除 5 档局部降级矩阵、`/scale` 缩容卡死及 `Available` 误判导致摘流（R-02） | [创建与兼容](identity.md) · [对外状态](states.md) |
| **C5** | 单个单元进行 `InPlace` 原地更新期间，冻结该单元内部的 Role 扩缩；过时 `I[B]` 满足安全门即可退出 | 消除 `Patch` 9 规则膨胀、补旧版阻塞建新版、以及 `None`/`-1` 永久僵尸 GPU 死锁（R-03、SM-1） | [生命周期](lifecycle.md) · [分层队列与 DFA](state-machine.md) |
| **C6** | 取消 `settled-quotas` 注解（全未就绪半灰度缩容保守等待）；休眠 Role（`replicas=0`）不阻塞在服 Role 晋升 | 消除 2 次额外 MS 本体 PATCH、GitOps 漂移、Webhook 422 活锁（SM-4），以及整组模式 `currentRevision` 为空导致回滚失效（R-12） | [数量与预算](rollout.md) · [对外状态](states.md) |

---

## 二、逐条约束与真实业务场景实例

下面逐条用大模型推理（LLM Serving）的实际生产场景，说明**为什么要设这条约束**、**不设会踩什么坑**，以及**日常运维怎么用最顺手**。

### C1 · Hash 模式下滚动粒度（`rolloutStrategy.type`）创建后不可切换

**约束边界。** 当 `spec.replicaIdentity: Hash` 时，`spec.rolloutStrategy.type`（整组滚动 `ServingGroupRollingUpdate` 或按角色滚动 `RoleRollingUpdate`）在创建时确定，后续 UPDATE 不可修改。这与 `replicaIdentity`、`schedulerName`、`gangPolicy`、`roleCoordination` 的不可变边界保持一致。Index 存量对象不受影响。

**真实业务场景。** 某团队上线一个 DeepSeek-R1 PD 分离推理服务（每组 2 个 `prefill` + 4 个 `decode`）。架构评审时就会先定好升级策略：如果 prefill 和 decode 镜像强耦合、需要整组一起灰度验证，就选 `ServingGroupRollingUpdate`；如果两者独立迭代、经常单独给 decode 升级推理引擎，就选 `RoleRollingUpdate`。实际线上几乎不会出现“今天下午 decode 刚灰度了一半，突然把同一个运行中的 ModelServing 从按角色滚动原地切换成整组滚动”的操作。

**不设约束会发生什么。** 一旦允许运行中切换粒度，如果某个组里的 `decode` 正处在 `1A + 1B` 混版状态，此时切到整组模式并把 `decode` 扩到 3 份：
1. 这个组既不是纯 A 也不是纯 B，系统必须引入复杂的跨模式混组布局投影和“按首个 Pod 还是按最新目标补第三份”的特例（R-09）；
2. 整组 `InPlace` 找不到统一的源版本基线，必须再补一套禁止条件；
3. 两种模式的稳定历史指针语义不同（整组只有一份 `currentRevision`，角色模式有多个 `A[r]`），在线切换还要处理指针语义折算。

**受约束后的标准运维做法。** 若业务架构演进确实要从整组滚动改为按角色滚动（或反向），创建一个新粒度的 Hash ModelServing，通过上层路由（如 Kthena Router / ModelBooster）平滑切流后下线旧对象。

---

### C2 · `RoleCoordination` 同一连通分量内的 Role 共同晋升稳定基线

**约束边界。** 配置了 `roleCoordination` 且通过依赖边连通的多个 Role（同一连通分量）共享一套稳定基线——只有该连通分量内所有正规模 Role 在所有保留组中都收敛到新版本 B 并验证通过后，才一起把稳定基线推进到 B。未参与协调、或处于独立无依赖分量的 Role，仍可按各自 Role 名独立晋升 `A[r]`。任何反向依赖检查涉及的历史搜索集合 `H'` 严格限定为 `{currentRevision, updateRevision} ∪ roleCurrentRevisions ∪ {存活对象/I/Q 实际引用的历史}`，不扫描无界的历史保留列表。

**真实业务场景。** 在 PD 分离集群中，`prefill`（上游调用方 F）依赖 `decode`（下游被调方 D）的 KV Cache 传输协议，因此配置了 `RoleCoordination: prefill → decode`。上线新版本 B 做 50% 灰度：由于 decode 副本少、权重加载快，decode 很快全量就绪成了 B；而 prefill 还在 50% A + 50% B 灰度观察中。

**不设约束会发生什么。** 如果放任 decode 率先独自把稳定基线晋升成 B：
1. 一小时后线上观测到新版 prefill B 延迟飙升，运维立刻把 `partition` 从 50% 调高到 100% 紧急回滚到 A；
2. 此时 prefill 需要老版本 A 的 decode 配合，但 decode 的稳定基线已经被提前改写成了 B，系统里已经没有 `D-A` 的配额，既不能自动把 decode 偷偷回退，也不能放行 `F-A` 启动，结果整个服务卡在半灰度里进退两难（R-04）；
3. 为了在三版并发时判断某个旧依赖能否删掉，控制器还得定义复杂且边界模糊的历史搜索空间 `H'`。

**受约束后的标准运维做法。**
- 有通信依赖关系的 `prefill` 和 `decode` 在全链路都验证通过后才一起晋升稳定版；灰度期间随时可以调高 `partition` 安全回滚整条调用链。
- 业务上真正互相独立的 Role（例如彼此无依赖的多专家池或独立模型 Role，未配置在同一协调分量中）依然各自独立晋升，不会被慢 Role 拖住。

---

### C3 · 协调与显式 gang 死锁前置到创建准入；`maxSkew` 只约束换版替换，不限制净扩容

**约束边界（两条）。**
1. **创建准入拦截冷启动闭环**：在 CREATE 准入阶段，校验不可变的 `roleCoordination` 依赖图与显式 `gangPolicy`（`minMember` / `minRoleReplicas`）。如果第一阶段不等待同 PodGroup 内尚未启动的下游 Ready 就根本凑不够显式 gang 门槛（必现冷启动死锁），直接拒绝创建；运行期仅保留 `GangDependencyBlocked` 作为存量或动态异常的兜底诊断。
2. **守住 `CO-04` 语义边界**：`maxSkew` 只约束**旧版换新版（A → B）的替换进度差**，不约束净容量增长 `H`（业务扩容、新 ServingGroup 冷启动、真实缺口补量）。取消 028 初稿中“把净增长也纳入 `maxSkew` 并为此新增单次整份丢失特例账本”的方案。

**真实业务场景。**
- **场景 A（错配 gang 门槛）**：运维给 PD 分离服务配了 `prefill → decode` 协调依赖（要求先有 `decode` Ready 再建 `prefill`），同时又手误在 Volcano `gangPolicy` 里显式写了 `minRoleReplicas: {prefill: 1, decode: 1}`。结果 Volcano 调度器等 `prefill` Pod 创建出来才放行整个 PodGroup，而控制器又在等 `decode` Ready 才创建 `prefill`——创建那一刻就已经注定永远起不来。
- **场景 B（灰度期突发流量扩容）**：线上一个 PD 服务每组有 `2 decode + 10 prefill`，正在灰度 `P=10%, maxSkew=10%`（小 Role decode 处于 1/2 Ready）。晚高峰突发流量，HPA 立即把服务扩出一个新的 ServingGroup（或把 prefill 从 6 扩到 10 补足缺口）。

**不设约束会发生什么。**
- 在场景 A 中，错误配置能成功提交到集群，创建出永远 Pending 的空 PodGroup，排障成本极高。
- 在场景 B 中，如果强行把 `maxSkew` 套到净扩容 `H` 上：按 `ceil((0.5 + 0.1) × 10) = 6` 计算，新扩出来的 ServingGroup 最多只能起 6 个或 7 个 prefill Pod，剩下 3 个算力空槽被偏差门永久卡死（R-05），高峰期紧急扩容完全失效；为了补这个漏洞，还得额外维护一套记录原 UID 的“同代整份丢失一次性豁免账本”，徒增状态复杂度。

**受约束后的标准运维做法。**
- 场景 A 在 `kubectl apply` 创建时立即收到明确报错，改用默认按阶段递增的 gang 门槛或调整显式最小值后再提交。
- 场景 B 中，新组冷启动和业务净扩容不受 `maxSkew` 卡死，先按依赖顺序把新算力拉齐抗住流量；而存量老版本 A 替换成新版本 B 的节奏依然严格受 `maxSkew` 保护。

---

### C4 · 纯扩缩/同版修复与滚动预算（U/S）解耦，运行期 `P` 钳位到 `min(P, N)`

**约束边界。**
1. **纯扩缩与滚动预算解耦**：当生效池没有换版需求（`A ≡ B`，或仅需把健康超量 `R > N` 缩回 `N`、或同版缺员补齐 `Repair`）时，不需要检查滚动预算 `U > 0 || S > 0`，正常执行 `Scale` / `Repair`，收敛后保持 `Available=True`（不影响 ModelBooster 等下游路由）。
2. **运行期 `P` 安全钳位**：MS 本体 UPDATE 仍校验显式 `P <= N`；当通过 `/scale` 子资源把 `N` 调小到小于 `P` 时，控制器运行期按 Kubernetes StatefulSet 惯例将有效分区钳位为 `P_eff = min(P, N)`，不因此锁死缩容或修复。
3. **非法 `U=0 && S=0` 仅阻断换版（`Roll`）**：当 `/scale` 把 `N` 调小导致百分比取整后 `U=0 && S=0`（例如 `U=25%, S=0`，`N` 从 4 缩到 3 时 `floor(25% × 3) = 0`），仅在真正需要执行换版滚动 `Roll` 时阻断并报告 `InvalidRolloutStrategy` / `InvalidHashSpec`，绝不阻塞日常扩缩容、同版补缺和 status 发布。

**真实业务场景。** 某推理服务配置 `replicas: 4`、`maxUnavailable: 25%`（4 副本时 `U=1`）、`maxSurge: 0`。夜间流量回落，HPA 通过 `/scale` 子资源把副本数从 4 缩到 3；或者上午配置了 `partition: 3` 停在灰度点，下午 HPA 临时把副本数从 4 降到 2。

**不设约束会发生什么。**
- 028 初稿为此设计了 5 档 `invalidByScope` 局部降级表，反而导致一个荒谬结果：用户明明只想把 4 个同版健康副本缩成 3 个，却因为“3 副本算出来的滚动预算 `U=0, S=0`”被禁止主动缩容，服务永远停在 4 个副本烧 GPU（R-02）；
- 更严重的是，如果一遇到 `U=0 && S=0` 就把主条件打成 `Progressing` 或报错，ModelBooster 读取到 `Available=False` 后可能误判服务不可用而摘除流量。

**受约束后的标准运维做法。**
- 夜间 HPA `4 → 3` 纯缩容秒级生效，服务全程 `Available=True`，不浪费卡；
- 当白天运维真的推了新模型镜像 B 触发换版时，控制器在 `Roll` 阶段明确提示 `U=0 && S=0` 无法滚动，运维将 `maxSurge` 改为 1 或调整 `maxUnavailable` 即可立即开始发布。

---

### C5 · 单个单元进行 `InPlace` 原地更新期间，冻结该单元内部的 Role 扩缩；过时 `I[B]` 满足安全门即可退场

**约束边界。**
1. **单单元内冻结子 Role 扩缩**：当某个具体单元 `u`（例如 ServingGroup `g1`）处于 `Unit=Patch`（正在执行 `InPlace` 原地换镜像）状态时，冻结**该单元 `u` 内部**的子 Role 扩缩容；**同一 ModelServing 下其他未在原地更新的组（如 `g2、g3`）照常自由扩缩**。待 `u` 退出 `Patch` 后，立即按最新 Role 副本数补齐或缩减。显式整组清零（`N=0`）或父组被判为 `FATE_EXITING / FATE_DISPENSABLE` 时仍可直接终止 `u`。
2. **过时 `I[B]` 安全退场门（适用于全部恢复策略，含 `None` 和 `-1`）**：当 `u` 正在原地更新到版本 B，但期间运维又发布了新版本 C（或回退到 A）使 B 变成多余版本（`C[B] > D[B]`）时：
   - 若满足退出安全门（**Gate A**：池内健康余量足够 `sum(R) >= N`；或 **Gate B**：`progressDeadlineSeconds` 已到期，或策略已切回 `Recreate`，且通过独立预算/依赖/`G` 核验），允许经 `exit_obsolete` 走 `Scale`/`Roll` 安全退出 `I[B]`（首标确认后才转 `T`）；该出口**对 `recoveryPolicy=None` 和 `restartGracePeriodSeconds=-1` 同样生效**，因为淘汰过时盈余版本属于发布/缩容收敛，而非故障强杀。
   - 若退出门尚未满足（例如 `U=0, S=1` 需先建 C 再退 B），`Patch` 返回 `hold_obsolete → Wait`，主动把根机让给 `Roll(CREATE C)`，绝不继续给已过时的坏 B 补员或打补丁。

**真实业务场景。** 集群有 3 个 ServingGroup（`g1、g2、g3`），每组 `1 prefill + 2 decode`。运维通过 `InPlace` 热升级 vLLM 镜像到版本 B（先升 `g1`）：
- **场景 A（热更期间扩缩 Role）**：`g1` 的 Pod 正在原地拉镜像重启（预计 2 分钟完成），同时运维把 `decode` 副本数从 2 扩到 3。
- **场景 B（热更镜像写错 tag 又紧接着发 C）**：`g1` 原地升级到坏镜像 B 后拉镜像失败（`ImagePullBackOff`），运维紧急修复镜像发布版本 C；服务此前为了防止误杀把 `recoveryPolicy` 设成了 `None`（或宽限 `-1`）。

**不设约束会发生什么。**
- 在场景 A 中，允许边在 `g1` 内做原地 PATCH 边增删 `g1` 里的 `decode` 实例，导致 `Patch` 膨胀出 `reduce`、`supply`、最后一个原地标记被删后怎么保期限等 9 条复杂规则，还会在组内跟子 `Scale` 互相踩脚；
- 在场景 B 中，旧表里 `fault` 和 `supply`（归 `Resume`）优先级高于 `supersede`（归 `Roll`），导致已经过时的坏 B 一直抢占根机做无意义的补救，卡死新版本 C 的创建（SM-1）；更糟的是，旧规禁止 `None`/`-1` 走超时退出，结果拉不起来的坏 B 变成永久僵尸，死死占着 8 张 GPU 卡直到人工手动删 Pod。

**受约束后的标准运维做法。**
- 场景 A 中，`g2、g3` 立刻扩到 3 个 `decode` 响应业务需求；`g1` 专心完成这 2 分钟的热更退出 `Patch` 后，下一轮立刻自动把第 3 个 `decode` 补齐。
- 场景 B 中，运维一发版本 C：`U=0, S=1` 时 `g1` 立刻 `hold_obsolete` 让路，根机先建起健康的 C，C Ready 后通过 Gate A 把坏 `g1` 安全退场；`U=1, S=0` 且超时后通过 Gate B 直接退场重建 C——哪怕策略是 `None`/`-1` 也能自动收敛，不再留僵尸 GPU。

---

### C6 · 取消 `settled-quotas` 持久注解；休眠 Role（`replicas=0`）不阻塞在服 Role 晋升

**约束边界（两条）。**
1. **未就绪半灰度缩容采取保守安全等待，不新增 MS 持久化注解**：彻底删除 028 初稿提出的 `modelserving.volcano.sh/settled-quotas` 注解机制。在极为罕见的“半灰度停点（`0 < P < N`）+ `U=0, S>0` + 场上所有副本全部未 Ready（例如 `abb`）”时缩小 `N`，由于仅凭当前实物无法区分“原本已经停在 `1A+2B` 后缩容”还是“从 `2B` 刚发起滚动建出 `A` 后全挂”，控制器采取**保守安全原则**：不额外扣除可用性底线，等待副本恢复 Ready，或由运维清零/拉满 `partition`（或将 `S` 设为 0）后立即放行缩容。
2. **休眠 Role（`replicas=0`）不阻塞在服 Role 的稳定基线晋升**：当一个 ModelServing 中所有**在服（`replicas > 0`）** Role 均已按最新模板 B 完整 Ready 并验证通过，正常推进 `currentRevision`（所有 Role 均为 0 时的 `ScaledToZero` 仍不晋升）。若存在 `replicas=0` 的休眠 Role，仅可在事件或状态消息中作说明性提示，不引入 `canPromote` 分裂和 `DormantRevisionPending` 特殊条件；未来该休眠 Role 从 `0 → k` 唤醒时，直接冷启动当前最新目标模板 B。

**真实业务场景。**
- **场景 A（半灰度全挂时缩容）**：服务在 `N=3, P=1, U=0, S=1` 灰度中遭遇底层网络故障，场上 1A+2B 全部变为 NotReady，此时有人顺手把 `N` 改成 2。在正常生产中，全服务不可用时优先恢复故障或回滚/清分区，而不是指望控制器在 `U=0` 下盲删不健康的副本。
- **场景 B（主备/按需 Role 并存）**：一个多模型或主备架构的 ModelServing 定义了线上主力 Role `decode (replicas=4)` 和一个平时缩零省卡、压测或专项任务才拉起的 Role `bench (replicas=0)`。线上给 `decode` 发布了新版本 B 并已全部稳定运行。

**不设约束会发生什么。**
- 若为了场景 A 强行加 `settled-quotas` 注解：每次正常发布都要多打 2 次 MS 本体 PATCH（先写回注解、下次变更前还要先作废再读回），不仅持续触发 ArgoCD / Flux 等 GitOps 工具的 diff 震荡，更会在 `/scale` 把规格暂时变成非法组合时被 MS ValidatingWebhook 以 422 拒绝，造成根机 `Bind` 死循环活锁（SM-4）！
- 若为了场景 B 坚持“只要有 0 副本休眠 Role 模板没实际跑过就不推进 `currentRevision`”：整组模式下首次创建带休眠 Role 的服务时，`currentRevision` 会永远保持为空字符串 `""`；下一次发版想做 `partition` 灰度或主动回滚时，因为找不到稳定基线而彻底失效（R-12）！

**受约束后的标准运维做法。**
- 场景 A 零额外持久字段、零 GitOps 漂移、零 Webhook 422 冲突；如确需在全挂状态下强缩半灰度副本，把 `partition` 设为 `0` 或 `N`（或设 `S=0`）即可立刻退掉盈余坏实例。
- 场景 B 中，主力 `decode` 全量稳定后 `currentRevision` 正常推进到 B，后续灰度分区与回滚完全正常工作；等哪天需要拉起 `bench`（`0 → 2`）时，直接用当前最新模板冷启动。

---

## 三、约束落地后的三阶段分层流水线全景

上述 6 条约束把原本需要跨层回溯和补丁特例的逻辑全部收口，使 `Q0 → Q1 → Q2 → Q3` 成为一条严格单向、纯确定的三阶段流水线：

```text
Q0 (namespace, name, MS UID)  ──► 无状态 3×4 分派（Stop / Hold / Index / Hash）
                                       │ (Hash)
  ┌────────────────────────────────────┴─────────────────────────────────────┐
  │ Phase 1 · 自底向上纯投影（只读，无写权限）                                   │
  │   Q3(r, epoch) ──► Unit DFA (13×12，含 8 规则 Patch 子归约)               │
  │   Q2(g, role)  ──► Role 池账本 {R, W, Q, I, T, Z, G}                      │
  │   Q1(g)        ──► SG 级 Unit DFA 与父池账本                               │
  │   Root         ──► 汇总不可变快照 V（含 C4 运行期 P_eff 与校验范围）         │
  ├──────────────────────────────────────────────────────────────────────────┤
  │ Phase 2 · 自顶向下命运划分（纯函数，取代旧 PreviewParents）                  │
  │   计算 DirectRetirableSet(parentPool)（不依赖 S==0，统一覆盖 U>0 && S>0）  │
  │   为每个父组 g 赋予互斥命运之一：                                            │
  │     • FATE_EXITING     (Drain/Cleanup/SealGuard) → 只收尾原承诺，零新子意图 │
  │     • FATE_DISPENSABLE (直接可退盈余)             → 屏蔽旧版子扩缩与非关键修补│
  │     • FATE_RETAINED    (保留组)                  → Patch 中按 C5 冻结子扩缩 │
  ├──────────────────────────────────────────────────────────────────────────┤
  │ Phase 3 · 根 DFA 单类决策与有界提交                                         │
  │   Root DFA (11×12) 选唯一动作类（Bind/Resume/Scale/Repair/Roll/Wait/终态） │
  │   Admit 预算模拟 → Recheck 实时复核 → Execute 有界并发（仅实际发出写才更新    │
  │   lastClass）→ Publish 纯 /status 投影 (Public 4×4) → 最早 AddAfter 唤醒    │
  └──────────────────────────────────────────────────────────────────────────┘
```

各张状态机的完整转移矩阵与守卫优先级见[分层队列与 DFA](state-machine.md)和[对外状态](states.md)。

---

## 四、受影响的契约与评审确认项

本页记录的 C1–C6 为面向 028 设计的目标简化约束，实施前需与[字段契约](contract.md)、[复合契约](scenarios.md)及[决策记录](decisions.md)末节一并确认：

- **准入新增**：Hash 模式新增 `rolloutStrategy.type` 不可变校验（C1）与 `roleCoordination + 显式 gang` 冷启动闭环校验（C3）。
- **语义对齐**：保持 025 `CO-04`（`maxSkew` 仅限换版替换，C3）；`REC-03` 沿用 027 单键编码 `modelserving.volcano.sh/deletion-target=<MS UID>/<Pod UID>/<role|group>`；协调分量内 Role 共同晋升（C2）；纯扩缩与滚动预算解耦、`/scale` 运行期 `P_eff = min(P, N)`（C4）；单单元 `Patch` 期间冻结该单元内部 Role 扩缩、过时 `I[B]` 满足 Gate A/B 即可退场（含 `None`/`-1`，C5）；取消 `settled-quotas` 注解且休眠 Role 不阻断在服 Role 晋升（C6）。
