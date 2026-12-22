---
title: ModelServing 双模式调谐与无序副本管理
authors:
- "@VanderChen"
reviewers:
- TBD
approvers:
- TBD
creation-date: 2026-12-16
---

# ModelServing 双模式调谐与无序副本管理

**设计提案，待评审。** 基于 [Kthena main · a8e74f660](https://github.com/volcano-sh/kthena/tree/a8e74f66063ed0e679f0800dc69d3023e9d26a83)。下文约定的是目标行为。原有 API、控制器和测试尚未按本文变更。

## 摘要

**Hash 只能在新建 ModelServing 时显式选择。** 升级前未声明模式的对象以及新建时省略 `spec.replicaIdentity` 的对象都走 Index。对同一个 UID，升级控制器、换主、更新模板、调整 partition、扩缩或缩零再拉起都不会改变模式。

两套 reconcile 共用一个事件入口。每轮根据当前 MS 的不可变字段选定一条路径并直接返回。已创建的 Hash 对象后续一直由 Hash 处理。本期不设计存量迁移。

[详细设计](design.md) · [字段与语义契约](contract.md) · [复合行为契约](scenarios.md) · [ModelServing 状态图与转移表](states.md) · [简化评估](simplification.md) · [决策记录](decisions.md)

## 动机和目标

[#2439](https://github.com/volcano-sh/kthena/issues/2439) 讨论序号是否仍属于业务身份。例子是三个 A 借一个位置更新到 B。目标已经完整就绪后，按序号归位还可能多启动一次模型。[#2148](https://github.com/volcano-sh/kthena/issues/2148) 讨论不同入口如何共享预算，以及控制器重启后怎样识别损失。两者都要求同一份容量只有一个决策者。

1. 作为负载使用者，我可以独立安排控制面升级和模型发版。仅升级不增加业务 Pod 删建。已开始的 Index 发布按原规则走完。
2. 作为 Hash 发布负责人，可以按稳定版份数灰度、主动回滚、连续发版。因预算、依赖或协调偏差不能前进时，能从条件和事件判断原因。
3. 作为 Hash 运维人员，可以在发布中扩缩而无需等整轮结束。控制器重启后按可信证据恢复，能确认哪些 UID 将继续删除，哪些成员只会补齐。
4. 作为维护者，可以对相同输入重放下一步。Hash 的根授权点覆盖两层预算和所有主动写，确定性通过完整状态表和事件序列检查。

## 提案

### 一个字段选择副本身份

```yaml
# 新建原生 ModelServing 的 spec 片段。省略 replicaIdentity 时使用 Index
spec:
  replicaIdentity: Hash
  replicas: 1
```

| | Index，兼容默认值 | Hash，新建时显式选择 |
| --- | --- | --- |
| 适合谁 | 现有负载、依赖固定编号和 DNS 的客户端、现有 LWS 适配器 | 能接受副本替换时身份变化的新服务 |
| 两层身份 | SG 和 Role 实例按原序号规则管理 | 两层使用独立的不透明 ID，实例内 rank 保持有序 |
| partition | 保护序号小于 P 的位置，增大 P 保留这些位置已有的版本 | 保留稳定版 P 份，缺少时主动回滚 |
| surge | 已标记临时位按原流程归位、回收 | 只表示容量，合格的新实例一直保留 |
| 后续维护 | 兼容维护，计划弃用，仍可日常发版和恢复 | 承接新的调谐能力 |

字段在 ModelServing（MS）创建时确定，对该 UID 的所有 ServingGroup（SG）和 Role 同时生效。只在创建时决定，不由名称、创建时间或版本推断。`rolloutStrategy.type` 仍只选择整组或按 Role 的滚动粒度。参照 [LWS 的组身份](https://lws.sigs.k8s.io/docs/concepts/leaderworkerset/group-identity/)和[入口分派](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/controllers/leaderworkerset_controller.go#L172-L216)，[选型记录](decisions.md)说明两层身份和分区的区别。

### Hash 的滚动与恢复

MS 按版本管理 SG 份数，每个 SG 按版本管理同名 Role 的实例份数。整组滚动和 Role 滚动共用数量算法，每次只在生效层做模板替换。一个实例包含 entry 和它的所有 worker。Pod、Service 和 PodGroup（PG）仍归所属 MS 管理。

首版使用逻辑 SG 和分层内存队列，由 Hash 根统一决策并写状态。**不引入 ServingGroup CR，不给驱逐 ConfigMap 增加操作日志。** 以下算例均为 Hash 内部行为。

**如何从 Pod 名识别同组成员？** Hash 使用 `msName-servinggroupHash-roleHash-roleindex`。同组共享前两段，同一份 Role 的 entry 和 worker 仅末尾编号不同。Role和ServingGroup Name从labels中读取，Index 命名不变。详见 [Pod 命名规则](lifecycle.md#pod-naming)。

**辅助资源跟随什么对象？** 组内共享的 PodGroup 跟随逻辑 SG，两类 headless Service 跟随内存中每份 Role 的状态，不跟随某个 entry Pod 的 UID。本期不设计独立的 RoleInstance 资源。详见[生命周期](lifecycle.md#role-sync)和[状态扩展讨论](states.md#status-options)。

### 两个 Role 都完成灰度时，进度都应为 100%

prefill 有 2 份，decode 有 10 份，均保留 10% 稳定版，向上取整后各保留 1 份。两者分别需要更新 1 份和 9 份。Hash 的 `maxSkew` 比较的是这次发布完成了多少，即 `1/1` 和 `9/9`，而不是新版占全部副本的 `1/2` 和 `9/10`。正向按 `replicas - partition` 计算，反向补稳定版按 `partition` 计算。Index 保持原口径。详见[协调规则](rollout.md#同一-sg-内的协调)。

### 同样缺一个 worker，什么时候重建？

同一个实例需要 entry 和两个 worker。本轮正在创建时只看到 entry 和 worker-1，就继续创建 worker-2。若原先已经 Running，或重启、换主后无法确定之前的状态，完整清点并排除计划内操作后仍缺 worker-2，则按 `recoveryPolicy` 处理：`None` 只补缺，默认 `RoleRecreate` 重建这一份 Role，`ServingGroupRecreate` 重建整组。已有合法删除标记的原 Pod 优先续删，不能借此删除未标记的兄弟。

只剩 PodGroup 或整组身份完全消失时，可能无法保留原组身份。这个案例和两种历史的对照保留在[生命周期章](lifecycle.md)。后续出现更多独立需求时，再一起讨论是否将 SG 变成 CR。

### 分区只给两个版本分配份数

在 Hash 模式下，`partition` 是最后一次全量成功的稳定版要保留的份数 P，当前目标版占 N−P。**灰度中增大 P，稳定版有缺口就主动回滚。** 例如 2A+3B 把 P 从 2 调到 3，只需将一份 B 换为 A。B 已全量就绪且晋升后，单独增大 P 不会找回更早的 A。

**连续发布直接算终点。** A → B 还没完成就发 C，只有 A 和 C 有配额。假设已有 3A+1B+2C，P 从 3 减到 2，保留两份 A 和两份 C，只把 B 和一份 A 换成 C。如果 P 改为 4，只需把 B 换成 A，两个 C 都保留。B 仍能在过渡期提供服务。[数量章](rollout.md)给出动作下界、依赖约束和在途处理。

### 从一个完整滚动看差异

`N=3, partition=0, maxSurge=1, maxUnavailable=0`，已有三个旧版 A。`+` 表示发起创建，`−` 表示承诺退出。表中每个 B 都完整 Ready 后才退 A，A 确认消失才释放物理空间。

| 时刻 | 在场的 A | 在场的 B | 下一步 |
| --- | --- | --- | --- |
| 初始 | a、b、c | 无 | 观察已有的三个 Hash 组 |
| 发布 B，+u | a、b、c | u | u Ready 后 −c |
| c 退出，+v | a、b | u、v | v Ready 后 −b |
| b 退出，+w | a | u、v、w | w Ready 后 −a |
| a 退出 | 无 | u、v、w | 完成，三个 B 的 UID 全部保留 |

u 从第一轮就占一份 B。surge 只描述容量上限。旧实现有[恢复序号的专门路径](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/surge_rollout.go#L37-L44)，这里省去第四次冷启动及删除已预热 u 的操作。同一张表也适用于一个 SG 内更新三个 decode 实例，此时同组 prefill 和 PG 都不动。

### 评审导航

| 关心的问题 | 设计依据 |
| --- | --- |
| 从回调到 API 写入有哪些职责和时序 | [控制器详细设计](design.md) |
| 哪些字段、默认值、准入和运行行为会变 | [12 族字段契约](contract.md) |
| 旧 runner 中的场景换成无序语义后怎么断言 | [55 个原编号场景和 10 个双模式对照用例](scenarios.md) |
| 使用者看到哪些状态，为什么滚动中先执行扩容 | [Index 兼容与 Hash 三个主状态](states.md) |
| 如何声明模式，升级后两类对象如何独立运行 | [一 · 创建与兼容](identity.md) |
| 如何计算 P，何时可以多起、先删或原地改，A → B → C、反向滚动如何处理 | [二 · 数量、预算和依赖](rollout.md) |
| 唯一 Pod 丢了如何定位 PG，第一次创建和重启续删怎么区分 | [三 · 身份、生命周期与重启恢复](lifecycle.md) |
| 事件如何统一处理，谁能写，所有输入如何得到唯一下一步 | [四 · 分层队列与 DFA 转移表](state-machine.md) |
| 重构具体消除了什么，哪些复杂度仍在 | [简化评估](simplification.md) |
| 哪些方向已经选定，哪些默认行为仍需评审 | [决策与社区先例](decisions.md) |
| 如何验收两路共存与控制器升级 | [验证和交付](verification.md) |

## 设计要点

[#2439 的讨论](https://github.com/volcano-sh/kthena/issues/2439#issuecomment-7756188917)要求解释兼容性、单 Pod 丢失和受影响的字段。[#2148 的建议](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7441230474)要求分别回答并发、持久化、两种规模下的成本。两种模式共用事件入口和 UID 互斥。以下设计针对 Hash。

| 问题 | 决策 | 明确的边界 |
| --- | --- | --- |
| 什么可以互换 | 按 SG 或同组同名 Role 的模板等价类计数，整体重建分配新身份 | worker rank、历史布局、跨 Role 调用路径、LWS 组号仍有业务含义 |
| 谁可以做决定 | 按 MS UID 串行授权，子队列只存脏范围和已授权工作，按层回算预算 | 每轮只能选一个动作类别，改量先于主动换版。不同 MS 可并行 |
| 重启依据什么恢复 | MS 规格与版本引用、存活对象的身份、合法的原 UID 删除标记、原地更新注解及有效驱逐预约 | 不重放旧进程的内存批次。已确认缺员但历史状态未知时按恢复策略重新授权；读取不完整时等待 |

```text
MS / ControllerRevision / Pod / PG / Service / 驱逐预约 / 到期事件
  ↓  只提交事实
Q0  MS UID             读取 replicaIdentity，仅分派一次
  ├─ index.Reconcile    原序号调谐、恢复和状态
  └─ hash.Reconcile     归并快照、选择一类动作、统一分配额度
      ├─ Q1  SG g          判定保留或退出，汇总可用性
      │   ├─ Q2  prefill   计算版本配额、依赖和偏差
      │   │   └─ Q3  r     entry 与各 rank 只执行原授权
      │   └─ Q2  decode    同一规则，独立配额
      └─ Q1  SG h          …
      ↑  回执和新的观察都回到 Q0
```

上图的层级只表达调谐范围。Pod、PG、插件管理的 Service 和历史仍直接属于 MS。没有任何子队列能单独消费预算，也没有每个 SG 常驻的 goroutine。

## Hash 的行为变化与非目标

1. **分区按稳定版和目标版的实际缺口双向调整。** 只在生效的层级执行。P 不分配各个中间版的份数，不保证流量比例，也不能作为暂停开关。
2. **先选过量版本，再看健康和成本。** 保护份额里的故障也消耗可用性预算。额外启动的目标实例从一开始就计版数，就绪后参与协调进度。退出中的单元继续占物理容量。
3. **实例身份改变。** 不再承诺替换后同名。旧客户端继续使用原 Index 对象。`/scale` 改用每组一个代表 entry。
4. **接管后按策略兜底。** 只续办有实物证据的工作。历史未知的缺员按 `recoveryPolicy` 恢复，整组消失可能换新身份，旧进程迟到的创建可能造成暂时超量。驱逐关闭时不依赖驱逐跟踪对象。
5. **状态反映配比是否已达到。** 灰度停点可报告可用，同时保留两个历史引用。全量收敛才推进整 MS 稳定版本。缩零不构成全量成功。

**非目标。** 不引入真实 Deployment/ReplicaSet，不给每个版本创建一棵子资源树，不改变推理通信协议，不承诺在外部删 Pod、失去节点、配额耗尽或多对象并发变化时仍有固定服务下限。不修改已有受保护行为文档。实施前需单独评审其余行为变化和受保护的契约。

## 风险与缓解

| 风险 | 缓解和进入下一阶段的条件 |
| --- | --- |
| 初建途中换主，已创建的健康成员可能被额外重建 | 接受这一成本，避免需要集体重启的模型仅补单个成员。先核验实物、排除计划内操作，再记录兜底原因和恢复范围 |
| 旧客户端依赖固定名称，内置 LWS 或自动扩缩读取 0 号 | 先验证 Index 路径零额外删建和 selector 不变，再允许创建 Hash。Hash 的 HPA、路由和插件单独验收 |
| 多个写者或迟到请求跨过了最后一次检查 | 单活写者、UID/RV 约束、按实际损失停发和纠偏。保留竞争窗口测试和最差峰值，不能据此宣称多对象原子性 |
| 规格复杂、写放大和大组阻塞 | 单一分派入口，Hash 读写分别限批。压测大量小组和少数大组，比较实际 API 请求、锁等待与扩容延时 |
| 第一版同时保留有序和无序路径 | 两套逻辑各自演进，安全修复双路核查。Index 的弃用和删除单独评审 |

## 备选方案、验收与交付

保留纯有序算法最容易维持固定名称，但无法解决恢复序号造成的额外换版。按每个版本建立多层 ReplicaSet 会增加 owner 和交接成本。SG CR 可以自然承载组身份和生命周期，当前先保留恢复案例。把所有成员写入 MS.status 或恢复 ConfigMap 会增加写放大，同时需要保护跨资源状态的一致性。[选型记录](decisions.md)列出参考项目、代价及建议。

先核对存量 Index 在控制面升级后的行为，再验证从 CREATE 开始使用 Hash 的完整生命周期。覆盖准入、入口分派、四张 Hash 状态表、两路同集群运行、重启恢复和规模成本。详见[验收计划](verification.md)。

**评估结论。** Hash 设计实现了按份数选版、统一授权和一轮一类。整个控制器简化只部分达成。兼容路径、可信标记、跨进程竞争和大组性能都有剩余成本，尚未证明实现更短或更快。
