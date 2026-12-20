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

**评审问题**　当一个服务可以通过标签找到任意就绪副本时，滚动发布还需要为了恢复原序号，替换已经预热好的新副本吗？

考虑一个只有三个入口 Pod 的推理服务。用户把镜像从 A 改成 B，允许多开一个 Pod，要求计划内更新期间至少保留三个就绪副本。第一份 B 就绪后，控制器依次替换三个 A。此时已经有三个 B 能提供服务。如果必须恢复序号 0、1、2，第一份 B 占的是临时的 3 号位，控制器还得创建 0 号 B，再删除 3 号 B。对需要下载权重、初始化设备、预热缓存的服务，这多出来的一次启动值得专门评审。

本提案让**新建的原生 ModelServing** 可以显式选择 `spec.replicaIdentity: Hash`。可互换的副本按版本和数量管理，合格的第一份 B 可以一直保留。依赖固定序号的服务继续使用默认的 `Index`。这项选择与滚动粒度是两个问题。即使选择了 Hash，用户仍需决定每次替换一整个服务组，还是只替换组内一种角色的实例。

> **本文的范围**　这是待社区评审的设计。行为对照从 [上游分叉点 a8e74f66](https://github.com/volcano-sh/kthena/tree/a8e74f66063ed0e679f0800dc69d3023e9d26a83) 开始。[027](https://github.com/VanderChen/kthena/commit/997189da10afac7ec5f708959fce26c904a4d7bf) 引入可选身份与按份数滚动，[028](https://github.com/VanderChen/kthena/commit/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96) 调整授权、恢复与兼容边界。评审独立 PR 时需要一起看两个提交。文中“应当”描述设计约束，“实测”只描述指定版本和条件下的观察。[原设计快照](https://github.com/VanderChen/kthena/blob/505f9a865627424f78a31e3b8eeebad9353c271d/docs/proposal/modelserving-deployment/README.md)保留了实施前的论证。

**首次阅读**　先看下方滚动轨迹，再读[六条约束](constraints.md)。进入代码时，从[旧组缺员案例](implementation.md#1-先从一个最小变更进入)沿调用顺序读，最后用[回滚实验](verification.md#一个可以在测试集群重复的回滚)核对。手头有 027 的评审意见时，可从[原检视报告](https://github.com/VanderChen/kthena/blob/d4e0f15493e26aed0550c7558b0eb918a935bae0/docs/proposal/modelserving-deploy-review.md)按 R 编号查[028 的判据](verification.md#6-028-检视项的设计验收)。若只审某个领域，文末有[按问题选章的索引](#怎样审这份提案)。

## 先看一个完整滚动

### 先确定在数什么

一个 ModelServing（MS）声明若干个 ServingGroup（SG）。每个组里有一个或多个命名 Role，例如负责处理输入的 `prefill` 与逐步生成输出的 `decode`。每个 Role 可以运行多份实例。一份实例含一个入口 Pod（entry，rank 0）以及零个或多个 worker Pod（rank 1 到 W）。本例先省略 worker。

```text
ModelServing  replicas = 3
├── 组 a ── decode ── 实例 r1 ── entry
├── 组 b ── decode ── 实例 r2 ── entry
└── 组 c ── decode ── 实例 r3 ── entry
```

改成“一个组、三个 decode 实例”后，仍有三个 Pod，却只有一个组。在第一种布局按组滚动时，一份是一个组。在第二种布局按 Role 滚动时，一份是组内一个 decode 实例。若每份实例又带两个 worker，第二种布局就有九个 Pod，仍然只滚动三份实例。评审预算、可用性和驱逐保护时，先写下这笔账的单位。

### 从一个完整滚动看差异

两种布局都取目标份数 `N=3`、分区 `P=0`、最多额外创建 `S=1`（`maxSurge`）、最多允许不可用 `U=0`（`maxUnavailable`）。使用重建式更新，无外部故障。字母 a、b、c 和 u、v、w 是便于跟踪的实例代号。实际 Hash 身份由控制器分配。

| 本轮已观察到的事实 | 实际占位 | 可用份数 | 控制器下一步与依据 |
| --- | ---: | ---: | --- |
| 三份 A 都已就绪 | 3 | 3 | 创建第一份 B，记作 u。第 4 个位置由 S 提供 |
| u 已创建但尚未就绪 | 4 | 3 | 等待。u 已占一份 B，不能再创建，也没有余量退出健康的 A |
| u 就绪 | 4 | 4 | 允许一份 A 退出，假设选中 c。退出后还剩三份可用 |
| c 带删除标记或正在终止 | 4 | 3 | 等待 c 的原 UID 消失。发出删除请求还没有腾出位置 |
| c 已消失 | 3 | 3 | 创建 v。v 就绪后按同一规则退出 b，再创建 w |
| w 就绪，最后一个 A 仍在 | 4 | 4 | 退出 a。它消失后只剩 u、v、w，三份 B 全部保留 |

这里有三个不同的时刻。创建的 B 开始占位置，Ready 后才提供可用余量，旧 A 确认消失后才空出位置。把三者合并，会在大模型启动缓慢或删除被 finalizer 拖住时超量创建，或过早减少健康容量。

**实测对照。** 在同一 Kind 集群（Kubernetes v1.35.0）用开发提交 `1e8a1a24`，仅把 `busybox:1.35` 改为 `busybox:1.36`。按 watch 事件累计不同的新版 Pod UID。两个布局分别测量，最终列表都只有三个新版 Pod。

| 滚动层级 | 身份 | 出现过的新版 UID | 其中 Ready 后又被删除 | 最低 Ready / 峰值 Pod 数 |
| --- | --- | ---: | ---: | ---: |
| 三个组 | Index | 4 | 1 | 3 / 4 |
| 三个组 | Hash | 3 | 0 | 3 / 4 |
| 一个组的三个实例 | Index | 4 | 1 | 3 / 4 |
| 一个组的三个实例 | Hash | 3 | 0 | 3 / 4 |

[滚动 E2E](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/test/e2e/controller-manager/model_serving_hash_test.go#L139-L265)还检查了第一份 B 的 UID 最终仍在。这个实验衡量 Pod 创建和保留，无法据此给出模型加载时间、GPU 成本或线上延迟的改善比例。配置变化、外部故障或恢复策略都可能带来额外启动。

## 评审时需要决定什么

### 一个字段选择副本身份

```yaml
# 新建原生 ModelServing 的 spec 片段。完整清单见下方链接
spec:
  replicaIdentity: Hash
  replicas: 3
  rolloutStrategy:
    type: ServingGroupRollingUpdate
    rollingUpdateConfiguration:
      partition: 0
      maxSurge: 1
      maxUnavailable: 0
```

可运行的[三组示例](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/examples/model-serving/hash-rollout.yaml)用 `partition: 1` 演示灰度。复现本页全量滚动要先改为 0。两种模式都由 MS 直接管理 Pod，没有新增 Deployment、ReplicaSet 或 ServingGroup 自定义资源。

| 用户依赖的行为 | Index | Hash |
| --- | --- | --- |
| 新建、升级与缩零 | 缺省和存量对象保持 Index | 仅新建时显式选择。同一 UID 缩零再拉起仍是 Hash |
| 组与实例身份 | 旧序号、命名和发现方式 | 两层各自使用不透明 ID。替换时可换名，实例内 rank 仍有序 |
| 灰度中提高 partition | 保护指定序号上已有的版本 | 计算稳定版应保留的份数，有缺口时会主动回滚 |
| 临时容量 | 按原序号与临时位规则收尾 | 只限制能同时占用多少位置，已就绪的合格实例可以保留 |
| 依赖组件 | LWS 适配、ModelBooster 等继续使用 Index | 按标签发现，`/scale` 每组选一个代表 entry，交接时可能短暂缺样本 |

**兼容代价。** 客户端如果持有固定 DNS、按序号分片或要求离线故障后整组必然重建，应先检查[身份与升级](identity.md)和[恢复边界](lifecycle.md)。Hash 的有效调度器和滚动粒度也在创建时确定。需要改变身份或粒度时，准备新对象并由上层切流。控制面升级不会替现有对象做这一迁移。

### 分区只给两个版本分配份数

设 A 是上一次完整成功并已写入稳定引用的版本，B 是当前目标。五份实例已有 2A+3B。此时把 P 从 2 调到 3，目标变为 3A+2B。只需要把一份 B 换回 A。如果已经有 3A+2B，完全相同的分区请求就无需替换。**应当比较新目标与实物的差额。**

如果 B 尚未晋升就发布 C，稳定版仍为 A，只有 A 和 C 有份额。现有 3A+1B+2C，目标 N=6、P=2，要保留 2A+2C，用两份 C 替换多出的 A 和 B。若改为 P=4，只需把 B 换为 A。过渡中的 B 可以继续服务，直至有条件退出。反过来，若 B 在 C 发布前已晋升，稳定版就变成 B。单改 P 无法找回更早的 A。

在 Role 粒度下，还要判断两个 Role 能否分开晋升。若 prefill 依赖 decode，两者必须共同具备晋升条件。独立 Role 可以先完成。检查[数量与预算](rollout.md)时，先问“本池的 A 来自哪条稳定引用”，再看分区数字。

### 重启后，有证据才扩大恢复范围

同一实例需要 entry、worker-1、worker-2。控制器重启后只看见前两个成员。worker-2 可能从未创建，也可能在停机期间被删除。输入相同，控制器按已应用的布局补一个 worker，保留另外两个 UID。若当前进程已确认外部删除，还可以按恢复策略重建实例或组。

更极端的情形是组里只有一个 Pod，它在控制器停机时消失，只剩 Volcano PodGroup（PG）。孤立的 PG 不足以证明原组仍在创建。核对引用并清理后，新组可能使用新 ID。即使 `recoveryPolicy: None` 也不能承诺保留已消失的实例身份。这是省去完整持久化操作日志的代价。[生命周期](lifecycle.md)列出哪些证据能够跨重启保留。

## 为什么要先观察再授权

假定只有一个组，N=1、P=0。发布 B 的同时把每组的 decode 从一份改为两份。旧组 A 看起来缺一份 decode。若直接让子层补齐，下一步又决定退出整个 A，就会多启动一份马上被删除的旧模型。若直接忽略所有旧组的扩容，滚动预算又可能要求某个 A 长期留在服务中。

Hash 对同一 MS 串行决定本轮的业务动作。一次调谐依次回答三个问题。

1. **什么事实可信？** 从 Pod 的 UID、版本、就绪和在途写开始，向上汇总实例与组。身份不明、已退出、尚未就绪各有不同的预算含义。
2. **旧组还要留吗？** 先算父组是否已经在退出、本轮具备安全退出资格、或必须保留。决定资格时不发请求，也不消耗实际额度。
3. **本轮能写什么？** 只为可继续工作的范围提出候选。根选择一个业务类别，在副本上试扣额度，核验后提交有界的一批请求。回执和新事件触发下一轮观察。

对于上例，U=1、S=1 时 A 可以退出，先建 B，跳过给 A 补旧实例。改为 U=0、S=1 时 A 需要保留，先补 A。只改变一个预算就改变了子层是否应该工作。[R-07 的逐步推导](state-machine.md#为什么同样缺员会有三种结果)与 [TestHashParentFates](https://github.com/VanderChen/kthena/blob/1e8a1a24bc91c7ef2f39859c1ee17b95f4f6cf96/pkg/model-serving-controller/controller/hash_pipeline_test.go#L154-L171)可以对读。

## 风险和明确放弃的保证

- **单写者的边界。** 同一 MS 的根授权串行。驱逐准入、旧主已发出的请求和外部删除仍然可能交错。UID 与资源版本检查只能保护具体对象。多个资源之间没有原子提交。
- **可用性与进度。** 预算约束控制器主动引入的损失。节点故障、配额不足、无法确认的请求或不兼容的调用链，均可能造成损失或长期等待。不能用超时推断旧请求没有发生。
- **升级和回退。** 开放 Hash 之前要先更新 CRD、准入、权限和所有写者。有 Hash 对象时，包括已缩零对象，不能直接回退到不了解 Hash 的控制器。Index 继续接受兼容性维护，本提案不排定移除时间。
- **控制面成本。** 保留新版降低了特定滚动轨迹的启动数，同时每个退场 Pod 都需要身份核验和标记。写请求总数、吞吐和尾延迟仍需分别测量。

### 评审本次实现时仍要核对的差异

| 设计意图 | 当前实现 | 对评审的影响 |
| --- | --- | --- |
| 同一根集中授权 | [Hash 和 Index 的边界](design.md#当前实现的边界) | 同一次根调用只进一条分支。Index 中清理 PG、按故障策略删除等旧回调仍可直接写入 |
| 决定同等候选谁先退出 | [ROL-08 的静态反例](contract.md#rol--两层策略与分区) | 对重试、调度和就绪条件相同的候选，Hash 先按过渡版 X、稳定版 A、目标版 B 排序，再比成本与 ID。没有单独的装箱评分。A 和 B 都有盈余时，A 可能比成本更低的 B 先退出 |
| 不让同名新对象继承旧预约 | [驱逐的实测边界](verification.md#存量模式与未验证的边界) | 涉及 Hash 时拒绝旧的异主预约。Index → Index 仍有旧跟踪对象重绑的兼容行为 |

上表区分了设计要求和目前能从代码或实验确认的行为。后文分别保留了原要求、适用条件与实测范围。

## 怎样审这份提案

[#2439](https://github.com/volcano-sh/kthena/issues/2439) 讨论组和实例的序号是否属于业务身份。[#2148](https://github.com/volcano-sh/kthena/issues/2148) 关注谁能消耗同一份容量、重启时如何恢复。下表按审阅问题组织其余章节。首轮建议沿前三行读一遍，再挑一个故障用例追到代码。

| 审阅问题 | 先读 | 用什么核对 |
| --- | --- | --- |
| 新工作负载为何选 Hash，旧对象如何升级 | [六条边界](constraints.md) · [创建与兼容](identity.md) | [字段契约](contract.md) 中的 MODE、ID、IDX |
| 谁可以删下一份，谁必须等待 | [控制循环](design.md) · [数量与预算](rollout.md) | [复合场景](scenarios.md) 中的双缺口与退出预算 |
| 组缺员或旧请求迟到时，授权会否扩大 | [生命周期](lifecycle.md) · [内部状态机](state-machine.md) | [实现与单测](implementation.md) 中的 R-01、R-03、R-07 |
| 操作者怎样判断进度，与路由有什么关系 | [对外状态](states.md) | [验证](verification.md) 中的 R-02、R-06、R-12、R-13 |
| 哪些复杂度仍然存在，其他做法是否更合适 | [决策和社区先例](decisions.md) · [简化评估](simplification.md) | [验证计划与实测边界](verification.md) 中的请求量、故障与规模场景 |

后文的 C1–C6 是六条行为约束，R-01 至 R-13 是对应输入与反证的验收编号，D01 至 D21 记录方案取舍。状态表和场景表可按编号查阅。相同输入若能导致两种相互矛盾的授权，或者仅凭旧名称就能删除新 UID，都是需要指出的设计问题。
