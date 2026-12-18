# ModelServing Deploy 模式（`replicaIdentity: Hash`）实现与复合滚动场景检视报告

## 0. 文档信息

| 项 | 内容 |
|---|---|
| 检视对象 | ModelServing Deploy 模式实现（`spec.replicaIdentity: Hash`），涵盖 `pkg/model-serving-controller/`（`controller/hash_*.go`、`webhook/`、`podgroupmanager/hash.go`、`plugins/hash_services.go`、`utils/hash_identity.go`、`inplace/`）、CRD/Helm 及对应单测/E2E |
| 检视基线 | `feat/027-modelserving-deploy` @ `997189da1`（54 files changed, +5565/-91，parent `a8e74f660`） |
| 检视分支 | `review/modelserving-deploy-review` |
| 检视者 | `VanderChen` |
| 检视日期 | 2026-12-18 |
| 检视性质 | 只读代码与场景检视；本提交仅新增本文档，**不包含任何代码改动** |

### 0.1 检视范围与方法

1. **全量核心代码逐行阅读**：`hash_reconcile.go`、`hash_snapshot.go`、`hash_plan.go`、`hash_pools.go`、`hash_recovery.go`、`hash_write.go`，以及新增/改动的 `webhook/replica_identity.go`、`webhook/hash_metadata.go`、`webhook/eviction_handler.go`、`webhook/validator.go`、`podgroupmanager/hash.go`、`plugins/hash_services.go`、`utils/hash_identity.go`、用户文档与测试文件。
2. **共享子系统联动追踪**：核对了 Hash 路径调用的 `role_rolling_update_coordinator.go`、`inplace_update.go`、`inplace/state.go`、`utils/revision_data.go`、`utils/coordination_partition.go`、`podgroupmanager/manager.go`、`bootstrap/admitter.go`、`autoscaler/util/client.go`。
3. **复合滚动场景状态机推演**：围绕版本滚动、扩缩容、分区升降、连续发版 `A→B→C`/回退、原地更新（InPlace）、协同滚动（RoleCoordination）、Volcano Gang 调度、故障恢复/重启、驱逐保护、休眠 Role 与策略切换等组合场景逐一按代码路径推演验证。

### 0.2 严重度定义

| 级别 | 含义 |
|---|---|
| **P0** | 死锁、永久阻塞、已退场单元复活、严重违背核心不变量（如依赖约束被击穿），必须优先修复 |
| **P1** | 复合场景下的明显逻辑缺陷、错误拒绝运维操作、资源泄漏或严重性能退化，需在合入前/下阶段解决 |
| **P2** | 性能/API 放大、可观测性不足、部署/外围集成细节与测试覆盖缺口 |

---

## 1. 总体评价

### 1.1 架构亮点

1. **双模式边界清晰**：`spec.replicaIdentity` 设为创建期不可变字段（CRD CEL + Webhook 校验），LWS 与 ModelBooster 强制保持 `Index`；`syncModelServing` 在入口处分流，`enqueueHashChild` 完全旁路 Index 模式的内存 `datastore.Store`，消除了本地缓存漂移带来的“幽灵重排”。
2. **单快照单写收敛循环**：`hashRound` 每轮直接拉取 live API Pod 列表，严格校验身份标签/rank/删除标记，所有破坏性变更前均经 `verifyDisruption()` 复验 Generation、Pod ResourceVersion 与驱逐预留，并以 UID+RV 前置条件执行写入。
3. **同构三桶规划器**：`hashPool` 将顶层 ServingGroup 池与组内 Role 池抽象为同一模型（`hashTarget` / `hashStable` / `hashOther`），显式区分 `active` 与 `physical`（计入 terminating），支持 surge 就绪后直接转正以及调大 `partition` 时反向恢复 `stable` 版本。
4. **元数据与升级保护到位**：`allow-hash-creation` 灰度门控、Webhook 保护受管标签/注解/状态与 Revision 历史、以及升级期单写者引导文档考虑较周全。

### 1.2 核心结论与缺陷总览

基础滚动场景（单维度 partition 升降、surge 保留、简单 `A→B→C`、缩零、基础驱逐）逻辑自洽，但在**复合滚动场景**与**故障/重启边界**暴露出 **5 个 P0**、**4 个 P1** 和 **4 个 P2** 问题，集中在以下五条主线：

| 编号 | 严重度 | 摘要 | 关键位置 |
|---|---|---|---|
| **R-01** | **P0** | 多 Pod 单元（含 Worker 或多 Role 组）退场打标中途控制器重启/切主，导致已删成员在原 ID 下**复活** | `hash_write.go:62-118`, `hash_snapshot.go:222`, `hash_pools.go:193-201` |
| **R-02** | **P0** | `/scale`（HPA / `kubectl scale`）绕过 Webhook 后触发 `ValidateHashReconcile` 失败，**永久卡死整个控制器** | `hash_reconcile.go:76`, `webhook/replica_identity.go:51`, `webhook/validator.go:248-269` |
| **R-03** | **P0** | `InPlace` 原地更新把并发度打成 1、锁死非零扩缩容；坏镜像切版/回退卡死 30m（`None` 时永久死锁）；`RoleRecreate` 部分超时永久死锁 | `hash_reconcile.go:194-255`, `hash_recovery.go:67-155, 205-235`, `hash_plan.go:108-110` |
| **R-04** | **P0** | `RoleRollingUpdate` 单 Role 过早独立晋升（`roleCurrentRevisions`），叠加调大 `partition` 回滚与 `RoleCoordination` 时**击穿依赖不变量** | `hash_reconcile.go:344-363`, `hash_pools.go:66-85, 258-315` |
| **R-05** | **P0** | `RoleCoordination` 叠加 Volcano 显式 `minRoleReplicas` 冷启动**永久死锁**；协同滚动中 Role 扩容**击穿 `maxSkew`**；双向协调互相覆盖状态 | `hash_pools.go:258-315`, `hash_write.go:199-230`, `hash_plan.go:95-100` |
| **R-06** | **P1** | 滚动中或非零 `partition` 且存在 Pending 副本时，显式缩容被 `surge` 判定**卡死甚至反向扩容** | `hash_plan.go:175-182` |
| **R-07** | **P1** | `ServingGroupRollingUpdate` 中模板换版 (`A→B`) + 组内 Role 扩容（含休眠 Role `0→k`）叠加，导致**先给旧组冷启旧版 `A` 再整组销毁** | `hash_reconcile.go:228-250`, `hash_pools.go:66, 177-230` |
| **R-08** | **P1** | `EvictionHandler` 在 `available == minAvailable` 时误拒对**本身已不 Ready** 单元内 Pod 的驱逐，阻塞节点排空 | `webhook/eviction_handler.go:1258-1264` |
| **R-09** | **P1** | 在线切换 `rolloutStrategy.type` 导致 `g.revision` 非确定性漂移；将 `schedulerName` 切离 `volcano` 导致 PodGroup **永久泄漏** | `hash_snapshot.go:179`, `model_serving_controller.go:331`, `podgroupmanager/hash.go:108-109` |
| **R-10** | **P2** | 稳态每轮 live `Pods.List` + 单写步长 + 全量 `ensureExisting`/Service/PodGroup 清理与固定 3s 轮询带来的 API 压力 | `hash_reconcile.go:159, 392`, `hash_write.go:95` |
| **R-11** | **P2** | `bootstrapAllowed` 在 `RoleRollingUpdate` 扩缩/滚动 Role 时旁路，且读取 `r.workloads[g.revision]` 与最新 Role 布局不一致 | `hash_write.go:246-288` |
| **R-12** | **P2** | 休眠 Role（`replicas == 0`）阻断晋升时，Condition 仍上报 `Available=True (AllGroupsReady)` 与 `UpdateInProgress=False` | `hash_reconcile.go:366-380` |
| **R-13** | **P2** | ServiceAccount 身份硬编码，且 `autoscaler` 采集选择器与 `/scale` 代表标签口径不一致 | `webhook/hash_metadata.go`, `charts/.../validating-webhook.yaml`, `pkg/autoscaler/util/client.go` |

---

## 2. 复合滚动场景矩阵检视

下表汇总各类典型**复合滚动场景**在当前实现下的实际表现：

| 复合滚动场景 | 预期行为 | 实际表现 | 关联缺陷 |
|---|---|---|---|
| `A→B→C` 连续发版（`Recreate`，`S=1, U=0` / `S=0, U=1`，`B` 正常或 Pending） | 将 `B` 归入 `hashOther` 优先清理，收敛至 `C` | 基本正常（`credit` 计入 `unhealthy[hashOther]`，`compareHashVictims` 优先淘汰 `hashOther`） | — |
| 滚动中途回退模板至 `A`（未晋升前 `CurrentRevision=A`） | `r.target == CurrentRevision`，`B` 归入 `hashOther`，回退至 `A` | 正常 | — |
| 分区滚动后调大 `partition` 反向回滚（SG 模式，全 Ready） | 主动重建 `stable` 版本并按预算淘汰多余 `target` | 正常 | — |
| 滚动中 + 显式缩容至 0（`replicas: N→0`，含 `InPlace`） | 立即清退全部组，保留 `CurrentRevision` | 正常（`n == 0` 跳过 `evaluateGroup`，`g.updating` 为 `false`） | — |
| **滚动中 / 非零 `partition` + 副本 Pending + 显式缩容至 `k > 0`** | 按目标 `k` 立即缩减多余 Pending 副本 | **卡死，甚至反向再建 surge 副本** | **R-06** |
| **通过 `/scale`（HPA / `kubectl scale`）缩容 + 整数/百分比预算或 `partition`/`evictionStrategy`** | 平滑缩容或安全钳位预算 | **`ValidateHashReconcile` 报错，整个控制器停摆** | **R-02** |
| **`InPlace` + `maxUnavailable > 1` 并发原地更新** | 按预算并发更新多个组 / 多个 Role 实例 | **强行串行（并发度恒为 1）** | **R-03** |
| **`InPlace` 更新中 + 非零扩缩容 / 其他 Role 扩缩或滚动** | 非更新组与无关 Role 正常扩缩/滚动 | **全局被 `!updating` 与 `g.updating` 阻塞** | **R-03** |
| **`InPlace` 坏镜像 + 切新版本 `C` / 回退 `A` / 切换 `Recreate`** | 及时中止坏更新并转向新目标 | **阻塞至 30m 超时；`recoveryPolicy: None` 时永久死锁** | **R-03** |
| **`InPlace` 组更新 + `RoleRecreate`（或含 Worker）部分超时** | 超时后整单元恢复或接受新版本 | **已完成 Pod 与新重建 Pending Pod 互锁，永久死锁** | **R-03** |
| **多 Pod（含 Worker / 多 Role）退场打标中途控制器重启/切主** | 续删该组/实例剩余 Pod，完成退场 | **先删已标 Pod，随后原 ID 下重建缺失成员，退场单元复活** | **R-01** |
| **`RoleRollingUpdate` 多 Role 滚动 + 单 Role 先完成 + 调大 `partition` 回滚** | 未整体晋升前可协同回滚到 `A` | **先完成 Role 已被写入 `roleCurrentRevisions`，拒绝回滚** | **R-04** |
| **`RoleRollingUpdate` + `RoleCoordination` + 单 Role 先完成 + 调大 `partition` 回滚** | 遵守依赖顺序协同回滚 | **形成 `caller=A` 调用 `dependency=B`，击穿依赖不变量** | **R-04** |
| **`RoleCoordination` + Volcano 显式 `minRoleReplicas`（初始建组或扩新组）** | 正常冷启动/扩组 | **PodGroup 等 caller，控制器等 dependency，永久死锁** | **R-05** |
| **`RoleCoordination` 协同滚动中 + Role 副本扩容** | 扩容受 `maxSkew` 约束推进 | **`p.active < p.n` 绕过 `remainingDeletions`，击穿 `maxSkew`** | **R-05** |
| **`ServingGroupRollingUpdate` 中模板换版 (`A→B`) + Role 扩容（含休眠 Role `0→k`）** | 直接用新版本 `B` 替换旧组，不冷启旧版 `A` | **所有旧组失 Ready，先在旧组冷启旧版 `A` 后再整组销毁** | **R-07** |
| **多 Pod 单元部分 Unready + `available == minAvailable` 时节点排空驱逐** | 放行对已不 Ready 单元的驱逐 | **被 `available <= minimum` 前置拦截，阻塞节点排空** | **R-08** |
| **在线切换 `rolloutStrategy.type`（`RoleRollingUpdate` → `ServingGroupRollingUpdate`）** | 明确禁止或确定性处理混版组 | **`g.revision` 依赖 `Pods.List()` 首 Pod，非确定性漂移** | **R-09** |
| **滚动切换 `schedulerName`（`volcano` → `default-scheduler`）** | 回收历史 PodGroup | **`CleanupHashPodGroups` 提前返回，历史 PodGroup 永久泄漏** | **R-09** |

---

## 3. P0 级缺陷详述

### R-01：多 Pod 单元退场中途控制器重启导致已退场单元复活

* **代码位置**：
  * `pkg/model-serving-controller/controller/hash_write.go:62-118`（`retire`、`finishExits`）
  * `pkg/model-serving-controller/controller/hash_snapshot.go:222-224`（`observe` 恢复 `sealed`）
  * `pkg/model-serving-controller/controller/hash_pools.go:193-201`（`evaluateGroup` 计算 `g.leaving`）
* **问题机理**：
  1. `retire(g, u)` 为退场单元 `u.pods` 生成 `targets` 后，仅向**第 1 个 Pod**写入 `HashDeletionAnnotationKey` 便 `break`（`hash_write.go:79-85`），其余 Pod 仅保存在内存 `r.state.sealed` 中（`hash_write.go:90`）。
  2. 后续由 `finishExits()` 在多轮 reconcile 中每次补标 1 个 Pod（`hash_write.go:103-107` 补标后直接 `return true, nil`），直到全部补标完毕才批量 Delete。
  3. 若在**已标 Pod 0、尚未补标 Pod 1..K**的窗口内发生控制器重启或 leader 切换：
     * 新主 `observe()` 仅将带注解的 Pod 0 放入 `r.state.sealed`（`hash_snapshot.go:222`），Pod 1..K 未进 `sealed`；
     * `finishExits()` 认为 `sealed` 中所有成员均已打标，直接 Delete Pod 0；
     * Pod 0 消失后，存活的 Pod 1..K 既无 `DeletionTimestamp` 也不在 `sealed`，`isGroupExit` 为 `false`，导致 `g.leaving == false`、`x.leaving == false`、`x.complete == false`；
     * 下一轮 `advance()` 执行 `ensureExisting(g)`（`hash_reconcile.go:222`），**沿用原 `gid`/`rid` 重新创建缺失的 rank 0 / Role**，将被淘汰的旧单元复活。
* **修复建议**：
  * `observe()` 在校验通过的删除标记中，只要发现同 Group 内任意 Pod 带有合法 `group` 作用域的 `HashDeletionAnnotationKey`，即将该 Group 内全部存活 Pod 写入 `r.state.sealed`（`scope="group"`）；只要发现同 Role 实例内任意 Pod 带有合法 `role` 作用域标记，即将该实例全部存活 Pod 写入 `r.state.sealed`（`scope="role"`）。
  * 可选优化：`finishExits()` 补标阶段无需每标 1 个 Pod 就中断整轮重新全量 list，可在同一轮内按批次补标完当前退场单元的所有成员。

---

### R-02：`/scale` 绕过 Webhook 后触发 `ValidateHashReconcile` 硬阻塞控制器

* **代码位置**：
  * `pkg/model-serving-controller/controller/hash_reconcile.go:76-79`
  * `pkg/model-serving-controller/webhook/replica_identity.go:51-65`
  * `pkg/model-serving-controller/webhook/validator.go:248-269, 555-610`
* **触发路径**：
  1. 用户通过校验创建一个合法 Hash ModelServing：`replicas: 4`、`maxUnavailable: 25%`（解析为 `1`）、`maxSurge: 0`（或整数 `partition: 2`、`maxUnavailable: 2`、`evictionStrategy.minAvailable: 2`）。
  2. HPA 或运维通过 `kubectl scale --replicas=3`（或 `--replicas=1`）修改 `/scale` 子资源；`/scale` 不触发 ModelServing Validating Webhook，写入成功。
  3. 控制器进入 `reconcileHash` 后，第 76 行执行 `c.validateHash(ms)`（即 `webhook.ValidateHashReconcile`）：
     * 对 `replicas=3, maxUnavailable=25%, maxSurge=0`：`25%` 向下取整为 `0`，触发 `validator.go:269` 的 `maxUnavailable and maxSurge cannot both resolve to 0`；
     * 对 `replicas=1, partition=2` / `maxUnavailable=2`：触发 `validateIntegerReplicaLimit` 失败；
     * 对 `evictionStrategy.minAvailable > replicas`：触发 `validateEvictionStrategy` 失败。
  4. `reconcileHash` 直接返回 error，导致**缩容无法执行、宕机无法恢复、滚动与 Status 更新全部停摆**。
* **修复建议**：
  * 区分“不可变/结构性违规”（如非法 `replicaIdentity`、受管标签冲突）与“随 `replicas` 动态变化的预算越界”；
  * 对预算/分区参数在运行时执行安全钳位（例如 `partition = min(partition, n)`、`maxUnavailable = min(maxUnavailable, n)`，当 `unavailable == 0 && surge == 0` 且 `n > 0` 时按规则退化或仅阻止发起新滚动而不阻断缩容与故障恢复），同时通过 Event/Condition 暴露配置告警。

---

### R-03：`InPlace` 原地更新在并发、扩缩容、切版/回退与部分超时场景下的全局冻结与永久死锁

* **代码位置**：
  * `pkg/model-serving-controller/controller/hash_reconcile.go:194-255`
  * `pkg/model-serving-controller/controller/hash_recovery.go:67-155, 205-235`
  * `pkg/model-serving-controller/controller/hash_plan.go:108-110`
* **三个子问题**：
  1. **全局串行与阻塞扩缩容**：
     * `hash_reconcile.go:194` 计算全局布尔值 `updating := slices.ContainsFunc(r.groups, func(g *hashGroup) bool { return g.updating })`；
     * 第 195 行（SG 非零缩容）、第 231 行（SG 扩容）、第 252 行（SG 滚动）全部以 `!updating` 为门控；第 236 行（组内 Role 扩缩/滚动）以 `if g.leaving || g.updating { continue }` 跳过整个组。
     * 结果：任意 1 个 Role 实例处于原地更新时，`maxUnavailable > 1` 失效（全局最多 1 个单元原地更新）、所有组的非零扩缩容被冻结、同组内其他无关 Role 无法扩缩或滚动。
  2. **坏镜像中途发新版本 `C` / 回退 `A` / 切换 `Recreate` 长时间卡死或永久死锁**：
     * `resumeImages()`（`hash_recovery.go:205`）仅推进 Pod 上已记录的 `state.Revision`，从未检测 `state.Revision != r.target` 或回退到原版本（对比 Index 模式 `inplace_update.go:500-510` 具备 retarget/revert 处理）。
     * 若 `B` 为错误镜像（`ImagePullBackOff`），`failed()` 需等待默认 30 分钟的 `inPlaceDeadline`；在此期间整个 ModelServing 无法向已修复的 `C` 推进，也无法扩新组或缩多余组。
     * 若同时配置了 `recoveryPolicy: None`，`failed()`（`hash_recovery.go:125`）恒返回 `false`，且 `surplus()`（`hash_plan.go:109`）跳过 `u.updating && p.n > 0`，导致该单元**永远无法完成、永远无法超时、永远无法被淘汰**，除非缩容到 0 或手工删 Pod。
  3. **`ServingGroupRollingUpdate` + `RoleRecreate`（或含 Worker 的多 Pod 单元）+ `InPlace` 部分超时 → 永久死锁**：
     * 设组内含 Role A（镜像正常）和 Role B（镜像错误），触发组级原地更新（`GroupUpdate: true`）到 `B`。
     * Role A 率先完成重启并就绪（`podFinished == true`，但因等待 Role B 仍保留 `InProgress` 注解）。
     * Role B 超过 `inPlaceDeadline` 后触发 `failed()`，`RoleRecreate` 仅退场 Role B。
     * 下一轮 `resumeUnit`（`hash_recovery.go:88`）发现 Role B 缺失，按**同一坏版本 `state.Revision` (`B`)** 重建 Role B（新 Pod 无 `inplace.State`）。
     * 此时 Role B 卡在 `ImagePullBackOff`（既非 `IsPodFailed` 也无 `inplace.State`，`failed()` 恒为 `false`），而 Role A 因 `podFinished == true` 不再进入 `inPlaceDeadline` 分支（`hash_recovery.go:131`），`resumeImages` 死等 Role B Ready，`g.updating` 永远为 `true`，形成**不可自愈的永久死锁**。
     * 另外，`hash_recovery.go:72` 在遍历 `g.instances` 时遇到第 1 个 `x.updating` 便 `break`，若同组存在多个正在原地更新的实例，后续实例会被饿死。
* **修复建议**：
  * 将 `updating` 的门控收敛到**预算计数**而非全局布尔锁：按池内并发在途更新数受 `maxUnavailable` 约束，允许不冲突的组/无关 Role 正常扩缩与并发更新。
  * 在 `resumeUnit` / `resumeImages` 中支持 retarget/revert（当目标已变且当前更新未就绪或用户切为 `Recreate` 时允许退场重建），且超时判定应对整组/整单元的 `earliest StartedAt` 生效（涵盖重建出的新成员，而非仅检查单个未完成 `podFinished` 的 Pod）。
  * 去掉 `hash_recovery.go:72` 的提前 `break`；针对 `recoveryPolicy: None` 在切版/缩容时允许主动退场卡住的 `updating` 单元（或明确通过校验禁止 `None + InPlace`）。

---

### R-04：`RoleRollingUpdate` 单 Role 过早独立晋升破坏 `partition` 回滚与 `RoleCoordination` 依赖

* **代码位置**：
  * `pkg/model-serving-controller/controller/hash_reconcile.go:157-166, 344-363`
  * `pkg/model-serving-controller/controller/hash_pools.go:66-85, 258-315`
* **复现推演**：
  1. 配置 `RoleRollingUpdate` + `RoleCoordination`（`prefill` dependsOn `decode`），两者均在版本 `A`（`CurrentRevision = A`）。
  2. 提交 `A→B`（两 Role 模板均变更，`partition = 0`）。`decode` 体积更小，率先在全部组达到 `full`；此时 `prefill` 仍在 `1A + 3B`（或 `B` 故障）。
  3. `publish()`（`hash_reconcile.go:346-363`）检测到 `decode` 满足 `full && s.CurrentRevision != r.target`，**立即持久化 `status.roleCurrentRevisions["decode"] = B`**。
  4. 用户发现 `prefill` 异常，将 `prefill` 与 `decode` 的 `partition` 同时调大（例如调至 `100%`）试图回滚至 `A`：
     * `rolePool("decode")`（`hash_pools.go:69-82`）取 `p.stable = RoleCurrentRevisions["decode"] = B`，因 `p.stable == p.target == B`，`decode.partition` 被清零，**`decode` 停留在 `B` 拒绝回滚**；
     * 在 `coordinateDirection(g, hashStable)`（`hash_pools.go:278-281`）中，`decode` 因 `equivalent == true` 把 `dest` 设为 `hashTarget ("B")` 并上报 `targetReady`；`prefill` 检查依赖时误判 `decode` 已就绪 `A` 版本，将全部 `prefill` 回滚到 `A`，最终形成 **`prefill=A` 调用 `decode=B`**，彻底击穿依赖约束。
  5. **连带缺陷**：
     * 当 `g.complete == false`（因同组其他 Role 仍在滚动）时，`hash_reconcile.go:158` 跳过 `ensureExisting(g)`，但 `publish()` 仍完成了单 Role 晋升，绕过了 Service/PodGroup 完整性校验；
     * 未变更模板的 Role 因 `matches(old, target, role) == true` 也会被写入 `RoleCurrentRevisions[role] = r.target`，不必要地钉住中间 ControllerRevision。
* **修复建议**：
  * 对参与 `RoleCoordination` 的 Role 组，不应在协调组内存在未完成成员时单独晋升某个 Role 的 `RoleCurrentRevisions`（应以整个协调集合全部就绪为准）；
  * 若某 Role 的模板与 `CurrentRevision` 等价（未实际变更），不应写入 `RoleCurrentRevisions[role] = r.target`；
  * 单 Role 晋升前应对该 Role 对应的 Service/PodGroup 做完备性校验（不受整组 `g.complete` 限制）。

---

### R-05：`RoleCoordination` 与 Volcano Gang、Role 扩容及双向协调叠加的死锁与约束击穿

* **代码位置**：
  * `pkg/model-serving-controller/controller/hash_pools.go:258-315`（`coordinate`、`coordinateDirection`）
  * `pkg/model-serving-controller/controller/hash_write.go:199-230`（`ensureGroup`）
  * `pkg/model-serving-controller/controller/hash_plan.go:95-100`（`deficit`）
* **三个子问题**：
  1. **初始创建 / 新扩 ServingGroup + Volcano 显式 `minRoleReplicas` 永久死锁**：
     * `evaluateGroup` 在 `r.roleMode && roleCoordination(r.ms) != nil` 时无条件调用 `coordinate(g)`，即便处于初始建组（`p.stable == ""`）或新扩空组（`birth`）。
     * `calculateRoleRolloutLimits` 将调用方 Role（`targetNotStarted` 且依赖未 Ready）标记为 `allowTargetStart = false`（`deficit() == ""`）。
     * `ensureGroup`（`hash_write.go:223`）遇到用户显式设置了 `gangPolicy.minRoleReplicas[caller]` 时选择保留原值，于是 PodGroup `MinMember` 计入 caller Pod；Volcano 等 caller Pod 出现才调度 dependency，控制器等 dependency Ready 才创建 caller Pod，形成**永久死锁**。
  2. **协同滚动中叠加 Role 扩容击穿 `maxSkew`**：
     * `hash_plan.go:96` 定义：
       ```go
       allowed := func(limits *roleRolloutLimits) bool {
           return limits == nil || (limits.allowTargetStart && (p.active < p.n || limits.remainingDeletions > 0))
       }
       ```
     * 当 `prefill`（已启动 1 个 `B`，`allowTargetStart == true`）与 `decode` 处于协同滚动（如 `maxSkew: 25%`）并同时扩容 `replicas: 4→8` 时，由于 `p.active (4) < p.n (8)`，条件短路绕过 `remainingDeletions`，`prefill` 会一次性创建全部新增的 `B` 副本，使进度瞬间远超 `decode` 超过 `maxSkew`。
  3. **双向协调覆盖策略与 Blocker 误报**：
     * 当任意 Role `partition > 0` 时，`coordinate()` 连续调用 `coordinateDirection(g, hashTarget)` 和 `coordinateDirection(g, hashStable)`，每次均执行 `r.roles.addGroup(g.name, policy)`，后者覆盖前者的组级策略映射，而 `r.roles.blocker` 保留先到者（即便前向已无待更新任务）。
* **修复建议**：
  * 初次建组（无历史稳定版本）或新扩空组在没有版本差异时，明确是否应绕过滚动期 `coordinate` 门控；若要求按依赖顺序冷启，则应在 Webhook 显式禁止 `RoleCoordination` 与显式 `minRoleReplicas[caller] > 0` 组合，或在冷启期动态放宽 PodGroup 准入。
  * 在 `deficit()` 中，当 `limits != nil && versionChanged` 时，扩容新增副本也应受 `remainingDeletions`（或 `allowedStarted - versionStarted`）约束，不能无条件绕过 `maxSkew`。
  * 仅在确实存在对应方向缺口（`counts[hashTarget] < n - partition` 或 `counts[hashStable] < partition`）时才计算/上报该方向的协调策略与 blocker。

---

## 4. P1 级缺陷详述

### R-06：滚动中或非零 `partition` 下存在 Pending 副本时，显式缩容被 `surge` 卡死甚至反向扩容

* **代码位置**：`pkg/model-serving-controller/controller/hash_plan.go:175-182`
* **代码片段**：
  ```go
  surge := p.surge
  if !p.versionWork() && (p.partition == 0 || p.partition == p.n) {
      surge = 0
  }
  if credit <= 0 && p.n > 0 && p.active-p.n <= surge {
      victims = nil
  }
  ```
* **数值反例**：
  * **反例 A（无滚动，仅 `0 < partition < n`）**：`N=3→2, P=1, S=1, U=0`，状态 `a b b`（3 个 Pending，无 Ready）。`!p.versionWork()` 为 `true`，但 `partition == 1` 不满足 `partition == 0 || partition == n`，`surge` 仍为 `1`。计算得 `credit = (0 - 2) + min(2, 2 - 1) = -1 <= 0`，且 `active - n = 1 <= 1`，`victims` 被清空，**缩容死锁**。
  * **反例 B（滚动中显式缩容）**：`N=4→3, P=0, S=2, U=0`，状态 `a a b b`（4 个 Pending，无 Ready）。`versionWork() == true` 保持 `surge = 2`，`credit = (0 - 3) + min(2, 2 - 0) = -1 <= 0`，且 `active - n = 1 <= 2`，清空 `victims`；紧接着第 192 行 `physical - p.n (1) < surge (2)` 成立，**反而多建 1 个 `b`**，凑满 5 个 Pending Pod 后永久卡死。
* **根因与建议**：当 `p.active > p.n` 且存在**不健康（`!u.ready`）**的超额候选者时，缩容淘汰不健康副本不会降低 `p.ready`（不违背 `maxUnavailable`），不应因 `credit <= 0 && active - n <= surge` 清空不健康候选者；`surge` 保留只应针对为替换 Ready 旧副本而正在启动的 `target` 副本，而非保护超额 Pending 的旧版本或超配副本。

---

### R-07：`ServingGroupRollingUpdate` 中模板换版 (`A→B`) 与组内 Role 扩容叠加导致先冷启旧版 `A` 再整组销毁

* **代码位置**：`pkg/model-serving-controller/controller/hash_reconcile.go:228-250`、`pkg/model-serving-controller/controller/hash_pools.go:66, 177-230`、`pkg/model-serving-controller/utils/revision_data.go`（`ApplyRevision`）
* **问题机理**：
  1. 现有 3 个 Ready ServingGroup（版本 `A`，`decode.replicas = 2`），配置 `maxSurge: 1, maxUnavailable: 0`。
  2. 用户同时修改 `decode` 镜像 `A→B` 并扩容 `decode.replicas: 2→3`（或将休眠 Role 从 `0→1`）。
  3. `ApplyRevision` 将最新 `role.Replicas = 3` 叠加到历史版本 `A` 的 `layout` 上，导致 3 个旧组瞬间全部变为 `p.active (2) < p.n (3)` 且 `g.ready = false`（所有旧组同时丢失 Ready）。
  4. `advance()` 在 `scale == true` 阶段优先于顶层 SG 滚动执行，且 `rolePool` 在 SG 模式下以 `g.revision ("A")` 为目标——控制器遂为 3 个即将被整组淘汰的旧组**逐一冷启动旧版本 `A` 的新 Pod**，等待全部 Ready 后再整组销毁重建为 `B`。
* **修复建议**：在 `ServingGroupRollingUpdate` 模式下，对于即将被 SG 滚动替换（`g.version != hashTarget` 且未受 `partition` 保护）的旧组，不应先为其执行 Role 扩容（优先按 `r.pool` 执行 SG 级替换，由新版本 `B` 的组直接以新副本数创建）；或仅对受 `partition` 保留的旧组执行 Role 扩缩。

---

### R-08：`EvictionHandler` 在 `available == minAvailable` 时误拒对 Unready 单元的驱逐

* **代码位置**：`pkg/model-serving-controller/webhook/eviction_handler.go:1258-1264`
* **代码片段**：
  ```go
  if available <= minimum {
      return false, fmt.Sprintf("Eviction denied: ModelServing %s has %d ready %s units, minAvailable is %d.", ...), nil, nil
  }
  if !ready[unit] {
      return true, "", nil, nil
  }
  ```
* **问题机理**：当 `N=3, minAvailable=2`，`g0/g1` Ready（`available == 2`），而 `g2` 为多 Pod 单元且 `entry` Pod Ready、`worker` Pod Pending（`isPodReady(entry) == true`，但 `ready[g2] == false`）。节点排空驱逐 `g2` 的 `entry` Pod 时，因为 `available <= minimum` 判断在 `if !ready[unit]` 之前，驱逐被错误拒绝，阻塞正常节点维护。
* **修复建议**：将 `if !ready[unit] { return true, "", nil, nil }` 移到 `if available <= minimum` 之前（与 Kubernetes PDB 及 Index 模式语义保持一致）。

---

### R-09：在线切换 `rolloutStrategy.type` 与 `schedulerName` 的边界缺陷

* **策略类型切换**（`hash_snapshot.go:179-184`）：Webhook 允许将 `RoleRollingUpdate` 切换为 `ServingGroupRollingUpdate`。若切换时组内各 Role 处于不同版本，`groupFor(gid, rev)` 直接取 `listPods()` 返回的第 1 个 Pod 的 revision 作为 `g.revision`，导致 `g.revision` 随列表顺序非确定性漂移，进而影响 `evaluateGroup`、`ensureGroup`、`groupMatches`。建议要么在 Webhook 限制混版期间的策略切换，要么在 `evaluateGroup` 中显式处理混版组（例如将混版组确定性地标记为非目标/非稳定版本，不依赖首 Pod 版本）。
* **调度器切换**（`controller/model_serving_controller.go:331-342`、`podgroupmanager/hash.go:108-109`）：当 `spec.schedulerName` 从 `volcano` 切为 `default-scheduler` 时，`updateModelServing` 对 Hash 跳过旧清理，而 `CleanupHashPodGroups` 入口以 `if !m.shouldCreatePodGroup(ms) { return false, nil }` 直接退出，导致历史 Volcano PodGroup **永久泄漏**（即使缩零也不会回收）。建议 `CleanupHashPodGroups` 改为判断 `m.HasPodGroupCRD()`（当 `!shouldCreatePodGroup(ms)` 时视 `keepGroups` 为空并清理残留 PodGroup）。

---

## 5. P2 级代码实现、性能与外围集成关注点

### R-10：稳态 API 放大与单写收敛步长
* **稳态写入与全量 List 放大**：`hashRound.observe()` 每轮绕过 Informer 直接全量 live `Pods.List()`；在稳态下 `hash_reconcile.go:158-166` 仍对所有 `g.complete` 的组调用 `ensureExisting(g)`（触发 `ensureGroup` 与 `OnRoleSync`），且 `cleanup()` 每轮调用全量 `CleanupHashServices` 与 `CleanupHashPodGroups`。
* **单写放大**：多 Pod 退场时 `finishExits()` 每轮仅给 1 个 Pod 补标且跳过 `publish()`；扩 `N` 个组或退场 `M` 个 Pod 需要 `O(N + M)` 轮全量 list reconcile。
* **固定轮询**：`hash_reconcile.go:392` 在 `!exact` 时固定每 `3s` 轮询入队，未像 Index 模式那样针对 `inPlaceDeadline` 精准调度入队。

### R-11：`bootstrapAllowed` 与 `RoleRollingUpdate` 交互缺口
* `hash_write.go:246-298` 中 `bootstrapAllowed` 仅在 `birth(nil, ...)`（创建新 ServingGroup）时调用，在 `RoleRollingUpdate` 下调用 `birth(g, role, rev)` 扩容或滚动 Role 实例时不经过 bootstrap 限流；且 `bootstrapAllowed` 读取 `r.workloads[g.revision]` 在 `RoleRollingUpdate` 下无法反映组内各 Role 的最新布局。

### R-12：休眠 Role 阻断晋升时的可观测性盲区
* 当 `replicas == 0` 的休眠 Role 模板发生变化、`publish()` 按设计阻断整体晋升（`CurrentRevision != UpdateRevision`）时，`exact` 仍为 `true`，导致条件上报 `Available=True (Reason: AllGroupsReady)` 且 `UpdateInProgress=False`（`hash_reconcile.go:366-380`），运维侧无法通过 Condition 识别“存在尚未经运行态验证的休眠 Role 变更”。

### R-13：部署身份硬编码与 Autoscaler 口径差异
* `webhook/hash_metadata.go` 与 `charts/kthena/charts/workload/templates/kthena-controller-manager/component/validating-webhook.yaml` 硬编码控制器身份为 `system:serviceaccount:<ns>:kthena-controller-manager`，自定义 ServiceAccount 名称时需同步改造。
* `pkg/autoscaler/util/client.go` 仍按 `EntryLabelKey=true` 选择指标采集目标，而 Hash `/scale` 的 `status.selector` 使用 `ScaleRepresentativeLabelKey=true`（每组选 1 个代表 entry）；在多 Role 或单 Role 多副本场景下，两者口径不一致。

---

## 6. 测试覆盖缺口与修复优先级建议

### 6.1 建议补充的复合滚动测试用例

现有 `hash_plan_test.go`、`hash_reconcile_test.go` 与 `test/e2e/controller-manager/model_serving_hash_test.go` 尚未覆盖以下关键复合路径，建议优先补齐单测与 Kind 验证：

1. **退场中途重启恢复**：含 Worker（`workerReplicas >= 1`）或多 Role 组在 `retire()` 仅标完 Pod 0 后重建 `hashState`（模拟控制器重启），验证不会复活原 `gid`/`rid`。
2. **`/scale` 越界与归零**：通过 `/scale` 缩容使 `maxUnavailable: 25%, maxSurge: 0` 向下取整为 `0` 或使 `partition`/`minAvailable > replicas`，验证控制器不卡死且能正常完成缩容。
3. **`InPlace` 复合矩阵**：`maxUnavailable > 1` 并发原地更新；原地更新中执行非零扩缩容与其他 Role 滚动；坏镜像原地更新中途切版 `A→B→C` / 回退 `A` / 改 `Recreate`；`recoveryPolicy: None` 坏镜像退出路径；`ServingGroupRollingUpdate + RoleRecreate` 部分 Role 超时恢复。
4. **`RoleCoordination` 复合矩阵**：单 Role 先就绪后调大 `partition` 协同回滚；协同滚动中途扩容 Role 副本验证不击穿 `maxSkew`；Volcano 显式 `minRoleReplicas` 冷启动/扩组不死锁。
5. **Pending 副本缩容矩阵**：`0 < partition < n` 全 Pending 缩容；滚动中 `A→B` 全 Pending 缩容（`active - n <= surge`）。
6. **SG 滚动 + Role 扩容叠加**：`ServingGroupRollingUpdate` 中模板换版叠加 `role.Replicas` 增大（含 `0→1`），验证不冷启旧版 `A`。
7. **驱逐与在线切换**：`available == minAvailable` 时驱逐 Unready 单元内的 Ready Pod；`schedulerName` 从 `volcano` 切离后 PodGroup 清理；`RoleRollingUpdate` 混版状态切 `ServingGroupRollingUpdate`。

### 6.2 建议修复路线

1. **第一批（阻断类 P0）**：优先修复 **R-01**（重启复活）、**R-02**（`/scale` 卡死）、**R-03**（`InPlace` 并发/扩缩容冻结与死锁）、**R-04**（单 Role 提前晋升破坏协调回滚）、**R-05**（`RoleCoordination` + Volcano 死锁与 `maxSkew` 击穿）。
2. **第二批（复合逻辑与运维 P1）**：修复 **R-06**（Pending 缩容死锁）、**R-07**（SG 换版+Role 扩容冷启旧版）、**R-08**（驱逐 Unready 误拒）、**R-09**（策略/调度器切换与 PodGroup 泄漏）。
3. **第三批（性能与体验 P2）**：优化 **R-10 ~ R-13**（稳态 API 降噪、bootstrap 协同、休眠 Role 状态提示与 autoscaler 对齐）。
