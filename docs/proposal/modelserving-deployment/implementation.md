# 六 · 代码级 Reconcile 流程与关键函数设计

> **作者**：`@VanderChen` · **代码对照基线**：`feat/027-modelserving-deploy@997189da1`（仅作现有实现函数签名对照；本文件为开发蓝图，不代表当前分支已包含实现代码）

[总览](README.md) · [简化约束](constraints.md) · [详细设计](design.md) · [DFA](state-machine.md) · [预算](rollout.md) · [生命周期](lifecycle.md) · [验收](verification.md)

前五章给出了契约、约束（C1–C6）、数量算法与四张 DFA 转移表，但距离**直接无歧义编码**仍存在 6 处工程落差：`hashRound.run()` 的读写混杂拆分、`ValidateHashReconcile` 的 C4 分级校验、Epoch 化 `Unit` 投影与 `SealGuard`、`evaluatePatch` 8 规则在现有 `inplace.State` 上的落地、Phase 2 `classifyFates` 与多动作预算模拟、以及 C2 协调分量/C6 晋升/R-11 种子池在既有函数中的具体改法。本章结合 `997189da1` 的真实 Go 包与函数签名补齐完整开发蓝图。

---

## 1. 现有实现文件改造地图（对照 `997189da1`）

下表列出所有需要改动的包与文件，明确“保留 / 重构 / 新增 / 删除”边界，避免误动 Index 路径。

| 文件路径（相对 `pkg/model-serving-controller/`） | 现有核心符号（`997189da1`） | 028 改造动作 | 对应约束 / 缺陷 |
| --- | --- | --- | --- |
| `controller/model_serving_controller.go` | `syncModelServing`, `enqueueHashChild`, `deleteModelServing` | **微调**：Q0 维持按 `ReplicaIdentity.Effective()` 单次分派；在 `deleteModelServing` 清理 `hashStates`；为 Pod / Service / PodGroup 事件增补按 UID 标脏（`markHashDirty`） | R-10 / Q0 单入口 |
| `webhook/validator.go` | `validateModelServing`, `validateModelServingUpdate`, `validateRolloutBudget` | **增强**：UPDATE 拒绝 Hash 修改 `rolloutStrategy.type`（C1）；CREATE 拒绝必现死锁的 `RoleCoordination + 显式 gangPolicy`（C3） | C1, C3 / R-05, R-09 |
| `webhook/replica_identity.go` | `ValidateHashReconcile` | **重构签名**：由返回单一 `error` 改为返回分级结构 `HashValidation`（区分 `Fatal`、`RollBudgetErr` 与运行期钳位） | C4 / R-02 |
| `controller/hash_reconcile.go` | `reconcileHash`, `hashRound.run`, `advance`, `execute`, `publish` | **核心重构**：将 `run()` 拆为 7 段严格单飞流水线（观察→校验→投影→Phase 2 命运→Phase 3 根选类→模拟/核验/执行→状态发布与精准唤醒）；删除旧 `advance()`；`publish()` 按 C2/C6 重写晋升逻辑 | SM-1..SM-5 / C2, C4, C5, C6 / R-01..R-12 |
| `controller/hash_snapshot.go` | `hashState`, `hashRound`, `observe`, `evaluateReplica` | **重构**：`hashState` 增加 `retiringEpochs`、`lastClass`、`inFlight`、`nextWakeup`；`observe()` 稳态改读 Informer Lister（R-10）并按每实例历史投影（不依赖 LIST 首 Pod 序）；新增 `projectUnitState()` 输出 13 态 `Unit` | SM-2, SM-5 / R-01, R-09, R-10 |
| `controller/hash_pools.go` | `groupPool`, `rolePool`, `evaluateGroup`, `coordinate`, `coordinateDirection` | **重构**：`groupPool`/`rolePool` 实现运行期 `P_eff = min(P, N)`（C4）并接入 `I[B]` 计数；新增 `checkReverseClosureInHPrime()`（C2 有界 `H'` 反向依赖）；`coordinateDirection()` 消除同组 `addGroup` 覆盖与零缺口误报（R-05） | C2, C3, C4 / R-02, R-04, R-05 |
| `controller/hash_plan.go` | `hashPool`, `hashUnit`, `hashAction`, `next` | **重构**：拆分 `hashPool.next()` 单动作黑盒，新增 `classifyFates()`（Phase 2 `DirectRetirableSet`，覆盖 `U>0` 且 `S>0`）、`planScaleCandidates()`、`planRollCandidates()` 与 `admitBatch()` 模拟预扣 | SM-3 / C3, C6 / R-06, R-07 |
| `controller/hash_recovery.go` | `recoverMembers`, `resumeUnit`, `resumeImages`, `failed`, `patchImages` | **重写核心**：合并 `resumeUnit`/`resumeImages`/`failed` 为纯函数 `evaluatePatch()`（8 条确定规则 + Gate A/B 含 `None`/`-1` + scope 级 `earliestStartedAt`）；删除全局 `updating` 阻断，改为仅冻结处于 `Patch` 单元的内部子 Role 扩缩（C5） | SM-1 / C5 / R-03 |
| `controller/hash_write.go` | `retire`, `finishExits`, `verifyDisruption`, `cleanup`, `bootstrapAllowed`, `birth`, `ensureGroup`, `ensureMembers`, `representative` | **拆读写 + 修 R-11**：`finishExits`/`cleanup`/`representative`/`ensureExisting` 拆为只读“提案”与受控“执行”；`retire` 登记 epoch 退场范围；`birth()` 先计算实际各 Role 模板再统一调用 `bootstrapAllowedPools()`（R-11） | SM-2 / R-01, R-10, R-11 |
| `controller/role_rolling_update_coordinator.go` | `roleRolloutPolicy.addGroup`, `calculateRoleRolloutLimits` | **局部修复**：`addGroup` 按 `(groupName, direction)` 分别保存或合并非空 blocker，且仅在 `deficit != ""` 时记录 `DependencyNotReady` / `MaxSkewLimitReached`；保留 `CO-04` 净扩容豁免 | C2, C3 / R-04, R-05 |
| `inplace/state.go` | `State`, `StateOf`, `StartScoped`, `Complete` | **保持兼容**：零 CRD/Annotation 迁移；直接复用现有 `Revision`、`GroupUpdate`、`StartedAt`、`Patched`、`Expected`、`Done` 字段 | C5 / R-03 |
| `podgroupmanager/hash.go` & `plugins/hash_services.go` | `EnsureHashPodGroup`, `CleanupHashPodGroups`, `CleanupHashServices` | **补充只读检查**：新增 `InspectHashPodGroups` / `InspectHashServices` 供 Stage 1 `observe()` 通过 Lister 收集尾项与缺失差额，禁止在只读阶段产生写请求 | R-04, R-10 |
| `bootstrap/admitter.go` | `NewAdmitter`, `AdmitGroup`, `GroupObservation` | **新增方法**：增补 `AdmitPools(pools []PoolKey) bool`，对候选组的实际去重 `PoolKey` 集合做统一冷池准入（R-11） | R-11 |

---

## 2. 核心 Go 数据结构设计

为了避免进程内易失状态与 API 持久事实混淆，所有结构严格分为两类：**跨轮进程内状态（`hashState`）**与**单轮只读快照/中间产物（`hashRound`）**。重启或切主时 `hashState` 从零开始，仅从集群真实对象重建。

```go
// --- 1. 强类型枚举（对应 state-machine.md 的 3 张核心 DFA 表） ---

type hashRootClass uint8

const (
	rootNone hashRootClass = iota
	rootBind
	rootResume
	rootScale
	rootRepair
	rootRoll
	rootWait
	rootEmpty
	rootSplit
	rootFull
)

type hashUnitState uint8

const (
	unitScan hashUnitState = iota
	unitGuard
	unitDrain
	unitCleanup
	unitSealGuard
	unitMarked
	unitPatch
	unitReserve
	unitLost
	unitBuild
	unitUnready
	unitReady
	unitGone
)

type hashFate uint8

const (
	fateRetained    hashFate = iota // 保留组：允许子级补缺、扩缩、同版修复
	fateDispensable                 // 可直接安全选退的过剩旧组：屏蔽旧版子级 Scale-up 与非依赖必需 Repair
	fateExiting                     // 已进入 Drain / Cleanup / SealGuard：只续尾，绝不新建旧版成员
)

type patchRule uint8

const (
	patchNone patchRule = iota
	patchInspect
	patchFinish
	patchExitObsolete
	patchHoldObsolete
	patchFault
	patchPatchNext
	patchOverdue
	patchPending
)

// --- 2. 跨轮进程内易失状态（每 MS UID 一份，仅由其 Q0 worker 串行读写） ---

type hashState struct {
	members  map[types.UID]hashMember     // 上次成功观察的受控 Pod 集合（用于检测 witnessed external loss）
	losses   map[string]hashMember        // key: rid（witnessed loss 证据；非空且无剩余 Pod 时触发 Lost）
	failures map[types.UID]time.Time      // 首次观测到 Pod Failed / UnexpectedRestart 的时间（用于 RestartGracePeriod）
	sealed   map[types.UID]string         // 已获授权但尚未全部落盘的退场标记目标 UID -> marker 值
	anchors  map[string]string            // 仅在多 Role 组保留空壳等待补建时锚定 gid -> revision

	// [新增 · SM-2] Epoch 化退场追踪：key = logicalID ("g:<gid>" 或 "r:<gid>/<rid>")
	retiringEpochs map[string]*hashRetiringEpoch

	// [新增 · Write DFA] 未核销的进程内写回执（按操作唯一键去重，如 "create:<gid>/<rid>/<rank>"）
	inFlight map[string]*hashReceipt

	// [新增 · 公平性] 上一轮实际发出 >= 1 次有效写请求的根动作类（用于 Resume 让路 Scale）
	lastClass hashRootClass

	// [新增 · R-10] 精确唤醒：当前已预约的最近定时唤醒时刻，避免重复 AddAfter
	nextWakeup time.Time

	pending *hashBirth // 未见到首个 Pod 前复用同一确定名，防并发重复建壳
}

type hashRetiringEpoch struct {
	epoch           uint64              // 单调递增代数；Gone(k) 后若存在迟到未标 Pod 则分配 k+1 从 Scan 起步
	scope           string              // "group" 或 "role"
	markedUIDs      map[types.UID]bool  // 本 epoch 冻结的已标记原 UID 集合（S_marked）
	cleanupInFlight bool                // 本 epoch 是否仍有未核销的 PG / Service 清理请求
}

type hashReceipt struct {
	opKey      string        // 确定性操作键（如 "pod-create:<name>", "pod-mark:<uid>", "pod-del:<uid>", "pg-del:<name>"）
	rootClass  hashRootClass // 发起该请求的根动作类
	scopeID    string        // 关联的 gid 或 gid/rid
	state      writeState    // Sent / Accepted / Uncertain / RetryWait
	generation int64         // 发起时的 MS generation
	sentAt     time.Time
	retryAfter time.Time
}

// --- 3. C4 分级校验结果（由 webhook.ValidateHashReconcile 返回） ---

type HashValidation struct {
	Fatal         error             // 根不可信（非法 replicaIdentity、保留标签污染、非法 owner、负副本数等）-> 阻断所有写
	RollBudgetErr error             // 生效层 U=0 && S=0 -> 仅阻断 Roll，不阻 Bind / Resume / Scale / Repair / Publish
	RoleRollErrs  map[string]error  // Role 模式下按 Role 隔离的滚动预算错误（不连坐其他合法 Role）
	Warnings      []string          // 如 P > N 已被运行期钳位为 P_eff = min(P, N) 的说明
}

// --- 4. 单轮候选动作与 Patch 上下文 ---

type hashCandidate struct {
	class     hashRootClass // Bind / Resume / Scale / Repair / Roll
	kind      actionKind    // 如 ActCreateCR, ActSetRep, ActFinishMark, ActDeleteMarked, ActCleanupAux,
	                        // ActPatchInspect, ActPatchFinish, ActPatchNext, ActCreateGroup,
	                        // ActCreateReplica, ActRepairRank, ActStartInPlace, ActRetireUnit
	gid       string
	role      string
	rid       string
	revision  string        // 目标模板版本
	unit      *hashUnit     // 退出或原地更新的受影响单元
	patchRule patchRule     // 当来自 Patch 子机时记录命中规则
	writeKeys []string      // 本候选将触及的排他资源键（"g:<gid>", "r:<rid>", "pg:<name>", "uid:<uid>"）
	tieKey    string        // 确定性排序键（先不健康再版本/deletion-cost/logicalID）
}

type hashPatchContext struct {
	scopeID           string
	groupUpdate       bool          // true = SG 级原地更新，false = Role 实例级
	targetRev         string        // 已承诺的原地目标版本 B
	currentTargetRev  string        // MS 当前最新目标版本（可能已变为 C）
	bDesired          bool          // C[B] <= D[B]（B 是否仍在当前配额内被需要）
	inFlight          bool          // 本作用域是否有写回执未核销
	ready             bool          // 全原作用域成员均已跑新镜像且 Ready（含替代 Pod）
	clearOrParentExit bool          // N==0 或父组已被选退 / FATE_EXITING
	gateA             bool          // sum(R) >= N（退出本单元不跌破 N）
	gateB             bool          // (deadlineExpired || userSwitchedToRecreate) && independentExitBudget > 0
	faultDue          bool          // 存在 Failed / UnexpectedRestart 满宽限 或 单成员超时未 Ready
	unpatchedOrig     bool          // 仍有未打补丁的原作用域旧 Pod
	deadlineExpired   bool          // now >= earliestStartedAt + progressDeadline
	earliestStartedAt time.Time     // 原作用域所有在途标记中最早的 StartedAt（不随局部重建刷新）
	recoveryPolicy    api.RecoveryPolicy
}
```

---

## 3. 端到端 `reconcileHash` 主流程与关键函数调用链

相比 `997189da1` 中把观察、清理、代表更新、状态发布与业务规划穿插在一起的 `hashRound.run()`，028 改造后的 `reconcileHash` 严格遵循 **7 段单飞流水线**（对应 `state-machine.md` 的 `Q0 → Phase 1 → Phase 2 → Phase 3 → Execute → Publish`）：

```text
syncModelServing(ctx, key)                         [Q0 · model_serving_controller.go]
  └─ ReplicaIdentity == Hash ─► reconcileHash(ctx, cached)
       │
       ├─ Stage 0 · 根核验与分级校验（只读）
       │    ├─ Get live MS (比对 UID / DeletionTimestamp / hashProtection)
       │    └─ val := webhook.ValidateHashReconcile(ms)       // C4: 分离 Fatal / RollBudgetErr
       │         └─ val.Fatal != nil ─► publishDegradedStatus & return
       │
       ├─ Stage 1 · 只读快照与 Epoch 投影（Phase 1a · 零写）
       │    ├─ resolveRevisionsReadOnly()                     // 仅查现有 CR；缺目标 CR 记为 Bind 候选，不直接写！
       │    ├─ readReservations()                             // 读驱逐预约快照
       │    ├─ observe()                                      // 稳态读 Pod/Svc/PG Lister，构建 g/r 拓扑、归并 S_marked 与迟到 Pod
       │    └─ reconcileRetiringEpochs()                      // 结算 Gone(k)，若仍有迟到未标 Pod 则生成 epoch k+1
       │
       ├─ Stage 2 · 自底向上池评估、协调与 Patch 归约（Phase 1b · 零写）
       │    ├─ groupPool()                                    // 算 SG 池 N/P_eff/U/S（C4 钳位 P_eff=min(P,N)）
       │    ├─ for each g: evaluateGroup(g)
       │    │    ├─ for each role: rolePool(role, g)          // 算 Role 池 N/P_eff/U/S
       │    │    ├─ for each x: evaluateReplica(x)            // 算 x.complete/ready + projectUnitState(x)
       │    │    ├─ projectUnitState(g)                       // 按 13x12 守卫优先序输出 g.unitState
       │    │    └─ if roleMode && coord: coordinate(g)       // 正反向限额 + C2 有界 H' 反向依赖闭包
       │    ├─ for each unit in Patch: evaluatePatch(ctx)     // 8 条确定规则（含 C5 冻结本单元子扩缩）
       │    └─ inspectAuxiliaryAndMeta()                      // 只读核验 CR / Rep / SyncPlugins / PG / Svc 差额
       │
       ├─ Stage 3 · 自顶向下命运划分（Phase 2 · 纯函数）
       │    └─ fates := classifyFates()                       // DirectRetirableSet -> FATE_EXITING / FATE_DISPENSABLE / FATE_RETAINED
       │
       ├─ Stage 4 · 全量候选采集与根 DFA 单类决策（Phase 3a · 纯函数）
       │    ├─ cands, blockers := collectCandidates(fates, val)
       │    └─ chosenClass := chooseRootClass(cands, r.state.lastClass, val)
       │
       ├─ Stage 5 · 预算模拟、实时复核与有界执行（Phase 3b · 唯一可写阶段）
       │    ├─ plan := admitBatch(chosenClass, cands)         // 在池副本上逐候选模拟预扣预算 + 资源排他锁
       │    ├─ verified := recheckPlan(plan)                  // 破坏性写前执行 verifyDisruption / stillCurrent
       │    ├─ writes := executeBatch(verified)               // 受限并发执行，回收 hashReceipt
       │    └─ if writes > 0 { r.state.lastClass = chosenClass }
       │
       └─ Stage 6 · 状态投影与精准唤醒
            ├─ publish(blockers, val, writes)                 // C2 连通分量共同晋升 + C6 休眠 Role 不阻断 + 无 settled-quotas
            └─ scheduleNextWakeup()                           // 仅按最早到期时刻或未完成写单次 AddAfter（R-10）
```

### 主控入口 `hashRound.run()` 精确伪代码

```go
func (r *hashRound) run() error {
	// Stage 0: C4 分级校验（不再因 U=S=0 或 P>N 直接中断整轮！）
	val := webhook.ValidateHashReconcile(r.ms)
	if val.Fatal != nil {
		r.emitRoleStatusEvent(r.ms, corev1.EventTypeWarning, "InvalidHashSpec", val.Fatal.Error())
		return r.publishFatal(val.Fatal)
	}
	if val.RollBudgetErr != nil {
		r.emitRoleStatusEvent(r.ms, corev1.EventTypeWarning, "InvalidRolloutStrategy", val.RollBudgetErr.Error())
	}

	// Stage 1: 只读观察（不创建 ControllerRevision，不写任何对象）
	targetRev, needCreateCR, err := r.lookupTargetRevisionReadOnly()
	if err != nil {
		return err
	}
	r.target = targetRev
	r.workloads[r.target] = r.ms

	if err := r.groupPool(); err != nil {
		return err
	}
	if err := r.observeFromListers(); err != nil {
		return err
	}
	r.reconcileRetiringEpochs()

	// Stage 2: 自底向上投影 13 态 Unit、计算 Pool、协调闭包与 8 规则 Patch
	for _, g := range r.groups {
		if err := r.evaluateGroup(g); err != nil {
			return err
		}
		r.pool.add(&g.hashUnit)
	}
	auxDiffs, err := r.inspectAuxiliaryAndMeta(needCreateCR)
	if err != nil {
		return err
	}

	// Stage 3 (Phase 2): 自顶向下命运划分（纯函数，覆盖 U>0 && S>0）
	fates := r.classifyFates()

	// Stage 4 (Phase 3a): 按命运与约束采集候选，根 DFA 选出唯一动作类
	cands, blockers := r.collectCandidates(fates, auxDiffs, val)
	chosen := r.chooseRootClass(cands, r.state.lastClass, val)

	// Stage 5 (Phase 3b): 仅在有业务动作类时做模拟、复核与受限写入
	writes := 0
	if chosen.isActionClass() { // Bind / Resume / Scale / Repair / Roll
		plan := r.admitBatch(chosen, cands)
		verified, err := r.recheckPlan(plan)
		if err != nil {
			return err // 实时复核发现变化，交还 Q0 重跑观察，不更新 lastClass
		}
		writes, err = r.executeBatch(verified)
		if writes > 0 {
			r.state.lastClass = chosen // 仅实际发出 >= 1 次写才更新公平性记录
		}
		if err != nil {
			r.scheduleNextWakeup(true)
			return err
		}
	}

	// Stage 6: 仅基于已观察到的可信事实发布状态，并按最早截止期精准唤醒
	if err := r.publish(blockers, val, auxDiffs.pendingCleanup, writes); err != nil {
		return err
	}
	r.scheduleNextWakeup(writes > 0)
	return nil
}
```

---

## 4. 六大核心难点的精确函数实现

### 4.1 准入与 C1 / C3 / C4 校验拆分（`webhook/`）

1. **C1 · `validateRolloutStrategyTypeImmutable(oldMS, newMS)`**（接入 `webhook/validator.go:validateModelServingUpdate`）：
   - 当 `newMS.Spec.ReplicaIdentity.Effective() == ReplicaIdentityHash` 时，规范化 `effectiveRolloutType(ms)`（空值规范为 `ServingGroupRollingUpdate`）。
   - 若前后有效值不等，返回 `field.Forbidden(field.NewPath("spec", "rolloutStrategy", "type"), "rolloutStrategy.type is immutable for Hash ModelServing")`。
2. **C3 · `validateRoleCoordinationGangColdStart(ms)`**（接入 `webhook/validator.go:validateModelServing` CREATE 路径）：
   - 仅当 `ms.Spec.ReplicaIdentity == ReplicaIdentityHash`、`roleCoordination(ms) != nil` 且 `ms.Spec.Template.GangPolicy != nil` 时执行。
   - 用 DAG 拓扑求首阶段无上游阻塞即可启动的 Role 集合 `firstStageRoles`（即所有不需等待其他 Role Ready 即可首建的 Role）及其总成员数 `firstStageMembers`。
   - 若显式 `GangPolicy.MinRoleReplicas[r] > 0` 而 `r ∉ firstStageRoles`，或显式 `MinMember > firstStageMembers`（注意区分默认自动计算的门槛与用户显式字段），CREATE 直接返回 `field.Invalid(..., "explicit gangPolicy deadlocks cold start under roleCoordination")`。
3. **C4 · `ValidateHashReconcile(ms) HashValidation`**（重构 `webhook/replica_identity.go:51-66`）：
   - **Fatal 项**：`ReplicaIdentity != Hash`、`validateReplicaIdentity(ms)`（保留标签/注解、owner 限制）、`validatorReplicas(ms)`（负数）、`validateWorkerReplicas(ms)`、`validateGangPolicy(ms)`、`validateEvictionStrategy(ms)`、`validateRecoveryPolicyAndRolloutStrategy(ms)`、`validateRoleCoordination(ms)`。
   - **非 Fatal（运行期钳位）**：从 `ValidateHashReconcile` 移除 `validateIntegerReplicaLimit(partition, replicas)` 和 `validateIntegerReplicaLimit(maxUnavailable, replicas)` 的拒绝错误，改为在 `groupPool()` / `rolePool()` 运行期钳位 `p.partition = min(p.partition, p.n)`、`p.unavailable = min(p.unavailable, p.n)`，并在 `val.Warnings` 中记录。
   - **RollBudgetErr（仅阻 Roll）**：当生效池 `replicas > 0` 且向下/向上取整后 `u == 0 && s == 0` 时，SG 模式写入 `val.RollBudgetErr`，Role 模式写入 `val.RoleRollErrs[role.Name]`。**绝不放入 `val.Fatal`**，确保 `/scale` 把 `4 → 3`（`U=25%, S=0`）时仍可正常 `Scale / Repair / Publish` 并保持 `Available=True`。

---

### 4.2 Epoch 化 `Unit` 13 态投影与 `SealGuard` 交接（`hash_snapshot.go` + `hash_write.go`）

解决 `997189da1` 缺少 13 态投影、无 epoch 退场隔离（SM-2）、单 Pod `loss` 误入 `Cleanup`（SM-5）与单 Role 0-Pod SG 锚点死循环问题。

```go
// observeFromListers() 中关键修正点：
// 1. 读源：稳态从 podLister / svcLister / pgLister 按 ModelServingNameLabelKey 读取（0 API LIST，满足 R-10）。
// 2. 身份确定性：禁止用首个 Pod 的 revision 作为 g.revision（R-09）；
//    - SG 模式：所有非 leaving 实例版本一致时取该版本，否则记入 Unit=Guard（不依赖 LIST 顺序）。
//    - Role 模式：各实例各自维护 x.revision，g.revision 仅作初始布局参考，不覆盖子 Role 历史。
// 3. 区分本 epoch 已标成员与迟到未标 Pod：
//    若 logicalID 在 r.state.retiringEpochs 中处于活跃 epoch k，
//    仅将 p.UID ∈ ep.markedUIDs 或带有有效 deletion-target 的 Pod 归入 epoch k 的退场集；
//    同 logicalID 下若出现未标 Pod，则令 ep.lateUnmarked = true，epoch k 转入 unitSealGuard。

func (r *hashRound) projectUnitState(u *hashUnit, ctx unitSignalCtx) hashUnitState {
	// 严格遵循 state-machine.md 的 12 列左到右守卫优先序：
	// err > retire > partial > change > booked > loss > tail > absent > build > down > up > retry
	if ctx.identityErr {
		return unitGuard
	}
	if ctx.inRetiringEpoch {
		// 退场 epoch k 冻结在其 S_marked + cleanupInFlight 上，绝不复活到 Ready
		if ctx.lateUnmarked {
			return unitSealGuard // 等 S_marked 与在途清理归零后转 Gone(k)
		}
		if ctx.markedPodsLeft > 0 {
			return unitDrain
		}
		if ctx.hasAuxTail || ctx.cleanupInFlight {
			return unitCleanup
		}
		return unitGone // 触发 reconcileRetiringEpochs() 清理 epoch k 并为迟到 Pod 开 epoch k+1
	}
	if ctx.allActiveMarked {
		return unitDrain
	}
	if ctx.someMarkedSomeUnmarked {
		return unitMarked // 部分打标换主后只删 S_marked，不扩标未标兄弟（R-01）
	}
	if ctx.hasInPlaceState {
		return unitPatch // 优先于 booked / loss / tail（SM-1/SM-5）
	}
	if ctx.hasEvictionBooking {
		return unitReserve
	}
	if ctx.witnessedLoss {
		return unitLost // 单 Pod 外部失联先命 loss -> Lost，不误入 Cleanup（SM-5）
	}
	if ctx.podCount == 0 && ctx.hasAuxTail {
		// 单 Role 组 0-Pod 时若无 witnessedLoss 且无 pending birth，直接 Cleanup 干净退出，不留死锚点
		return unitCleanup
	}
	if ctx.podCount == 0 {
		return unitGone
	}
	if !ctx.allRanksPresent {
		return unitBuild
	}
	if !ctx.allPodsReady {
		return unitUnready
	}
	return unitReady
}

func (r *hashRound) reconcileRetiringEpochs() {
	for id, ep := range r.state.retiringEpochs {
		// 仅当 epoch k 的 S_marked 全部从集群消失 且 本 epoch 尾项清理全部核销时，epoch k 到达 Gone(k)
		if ep.remainingMarked == 0 && !ep.cleanupInFlight && !ep.hasAuxTailForEpoch {
			delete(r.state.retiringEpochs, id)
			// 若此时集群中仍有迟到未标 Pod，下一行 Stage 2 投影会将其以全新 epoch k+1 从 Scan 起步，
			// 既不复活旧退场机，也不永久卡在 SealGuard（SM-2）。
		}
	}
}
```

> **执行边界**：进入 `unitSealGuard` 后，`collectCandidates` 仅允许为 `ep.markedUIDs` 生成删除候选（`Resume`），**禁止**对同 `logicalID` 发起新的 PodGroup 删除，直至 `S_marked` 与在途清理归零完成交接。

---

### 4.3 `evaluatePatch()` 8 规则与 C5 单元内子扩缩冻结（`hash_recovery.go`）

直接复用 `inplace.State`（零 CRD/Annotation 破坏性变更），消除 `997189da1` 中 3 处分散判断与单 Pod 计时器缺陷（R-03 / SM-1）：

```go
// 1. 聚合整个原地更新作用域（SG 级 = 整组 g；Role 级 = 单实例 x）
func (r *hashRound) buildPatchContext(g *hashGroup, x *hashReplica, pool *hashPool) hashPatchContext {
	// 关键修复（R-03）：
	// - earliestStartedAt 取原作用域内所有在途标记的最早 StartedAt，
	//   即使某个 Role 被局部重建为无注解替代 Pod，作用域计时起点绝不刷新、绝不丢失！
	// - allScopePods 包含仍在场的原成员 + 局部重建出的无注解替代 Pod。
	// - bDesired = pool.counts[verOf(targetRev)] <= pool.quota(verOf(targetRev))
	//   （当用户已发新版本 C 时，B 的配额为 0，故 bDesired == false，I[B] 归入过时盈余 X）。
	// - gateA = pool.ready >= pool.n
	// - gateB = (deadlineExpired || !r.updatesInPlace(r.ms)) &&
	//           r.independentExitBudgetExcludingSelf(pool, selfUnit) > 0
	//   注意：gateA 与 gateB 对 RecoveryPolicy == None 和 宽限 == -1 同样生效，根治僵尸 GPU！
	...
}

// 2. 严格按 state-machine.md 的 8 条优先序归约（100% 确定性）
func (r *hashRound) evaluatePatch(ctx hashPatchContext) (patchRule, hashRootClass, *hashCandidate) {
	if ctx.inFlight {
		return patchInspect, rootResume, &hashCandidate{class: rootResume, kind: ActPatchInspect, ...}
	}
	if ctx.ready {
		return patchFinish, rootResume, &hashCandidate{class: rootResume, kind: ActPatchFinish, ...}
	}
	if ctx.clearOrParentExit || (!ctx.bDesired && (ctx.gateA || ctx.gateB)) {
		cls := rootRoll
		if ctx.clearOrParentExit {
			cls = rootScale
		}
		// 首标整作用域原 UID 转入 Drain（同时按 C5 适用于 None / -1）
		return patchExitObsolete, cls, &hashCandidate{class: cls, kind: ActRetireUnit, ...}
	}
	if !ctx.bDesired {
		// B 已过时但尚未满足退出门（如 U=0, S=1 等先建 C）：本单元让路（Wait），
		// 绝不落入下面的 fault / patch_next，让根机执行 Roll(CREATE C)！
		return patchHoldObsolete, rootWait, nil
	}
	// 以下仅在 B 仍被需要（bDesired == true）时生效：
	policyAllowsFault := ctx.recoveryPolicy == api.RoleRecreate || ctx.recoveryPolicy == api.ServingGroupRecreate
	if ctx.faultDue && policyAllowsFault {
		return patchFault, rootRepair, &hashCandidate{class: rootRepair, kind: ActRetireFaultScope, ...}
	}
	if ctx.unpatchedOrig {
		return patchPatchNext, rootResume, &hashCandidate{class: rootResume, kind: ActPatchNext, ...}
	}
	if ctx.deadlineExpired {
		// 记录 InPlaceRecoveryBlocked 诊断，不循环删除替代 Pod
		return patchOverdue, rootWait, nil
	}
	return patchPending, rootWait, nil
}
```

- **C5 并发与冻结落地**：删除 `hash_reconcile.go:194,252` 中的全局 `updating := slices.ContainsFunc(r.groups, ...)`！改为：
  - 若某 ServingGroup `g` 自身 `g.unitState == unitPatch`（SG 级原地更新），仅冻结 `g` 内部的全部子 Role 扩缩；同 MS 下的其他组 `g2, g3` 照常并发扩缩、修复与在 `U` 额度内并行原地更新。
  - 若 Role 模式下仅实例 `x` 的 `x.unitState == unitPatch`，仅冻结 `x` 自身（不改变该实例的 rank 布局），同组其他 Role 与同 MS 其他组照常扩缩。

---

### 4.4 Phase 2 `classifyFates()` 与 `admitBatch()`（`hash_plan.go`）

取代旧 `PreviewParents`（仅 `S == 0`）和旧 `hashPool.next()` 单动作黑盒，根治 SM-3（`U > 0 && S > 0` 白建旧 A）与 R-07：

```go
// Phase 2 · 纯只读命运划分（独立于 S > 0！）
func (r *hashRound) classifyFates() map[string]hashFate {
	fates := make(map[string]hashFate, len(r.groups))
	if r.pool.n == 0 {
		for _, g := range r.groups {
			fates[g.id] = fateExiting
		}
		return fates
	}

	// 计算当前父池主动退出额度（与 S 是否大于 0 无关）：
	// activeExitBudget = max(0, allReady + badSurplus - max(0, N - U))
	exitBudget := r.pool.activeExitBudget()

	// 按固定淘汰序（不健康优先 > 过渡版 X > 稳定版 A > deletion-cost > logicalID）扫描可退盈余父组
	sorted := r.pool.sortedSurplusCandidates()
	remainingExit := exitBudget
	excessByVer := r.pool.excessByVersion() // 每个版本超出 quota 的份数

	for _, g := range r.groups {
		if g.unitState == unitDrain || g.unitState == unitCleanup || g.unitState == unitSealGuard {
			fates[g.id] = fateExiting
			continue
		}
		fates[g.id] = fateRetained
	}
	for _, u := range sorted {
		g := r.groupByID(u.id)
		if fates[g.id] == fateExiting {
			continue
		}
		if remainingExit <= 0 || excessByVer[u.version] <= 0 {
			break
		}
		if !r.evictionAndDependencyAllowRetire(g) {
			continue
		}
		// 命中 DirectRetirableSet -> 判为 FATE_DISPENSABLE！
		fates[g.id] = fateDispensable
		remainingExit--
		excessByVer[u.version]--
	}
	return fates
}
```

- **命运如何约束子层候选采集（`collectCandidates`）**：
  - `fateExiting`：仅收集 `Resume` 续退/清理候选，严禁新建任何子 Pod 或补齐旧 Role。
  - `fateDispensable`：若该组处于 `unitMarked`（部分打标），允许 `Resume` 清理 `S_marked`，但**屏蔽一切旧版子级 `Scale-up` 与非依赖必需的旧版 `Repair`**；直接向根暴露父级 `Roll`（或超量 `Scale-down`）候选。于是当 `N=1, U=1, S=1` 且旧组 A 缺员时，A 获判 `fateDispensable`，不补旧 A，根机直接执行 `Roll(CREATE B)`。
  - `fateRetained`：保留组，正常采集子级 `Scale`、`Repair`、`Roll`（Role 模式）候选。

- **`chooseRootClass` 与 `admitBatch`（Phase 3）**：
  1. `chooseRootClass` 严格按 `state-machine.md` 根 DFA 优先序检查非空可执行候选：`Bind > Resume > Scale > Repair > Roll`；唯一的公平性例外：当 `lastClass == rootResume` 且存在不冲突的 `Scale` 候选时，`Resume` 主动让出一轮给 `Scale`（但 `Bind`、首标后同范围续删和故障修复不让路）。
  2. `admitBatch` 仅接收被选中的单一 `chosenClass` 候选，按确定性 `tieKey` 排序，在 `pool` 的深拷贝副本上逐条模拟：
     - 检查预算（`U`/`S`/冷池种子/依赖容量）与写目标排他锁（`writeKeys` 互不相交）；
     - 达到单批逻辑上限（默认 16 逻辑授权 / 64 子写）即停；
     - 模拟通过后才扣减副本预算并加入 `plan`。
  3. 仅当 `executeBatch` 实际发出 `>= 1` 次 API 写请求时更新 `r.state.lastClass = chosen`（避免空批次误翻转引发活锁）。

---

### 4.5 C2 协调分量共同晋升 + 有界 `H'` 反向依赖 + R-11 实际种子准入

1. **C2 · 有界历史集 `H'` 反向依赖闭包**（`hash_pools.go`）：
   - 构建 `hPrime := union(r.ms.Status.CurrentRevision, r.target, values(RoleCurrentRevisions), livePodRevisions)`，仅从 `hPrime` 中加载历史版本构建依赖图（绝不扫描已被 GC 淘汰的陈旧历史，也绝不跨两个历史版本拼接半条闭包）。
   - 对于 Role 协调图中任意存活的调用方实例（含部分原地 PATCH 正在切换中的源端 `F-A` 和目的端 `F-B` 双重义务），递归求其在 `hPrime` 某单一历史记录下的完整传递依赖闭包（覆盖 3 层链 `F → D → E`），只要该闭包内某下游版本在当前组内仅剩最后一个 Ready 副本，即对该下游版本打标 `retainOldReplica` 阻止退出。
2. **R-05 · 修复 `coordinateDirection` 覆盖与零缺口误报**（`hash_pools.go` + `role_rolling_update_coordinator.go`）：
   - `roleRolloutPolicy.addGroup` 改按 `(groupName, direction)` 分开存储限额，合并 blocker 时保留更高优先级阻塞而非后写覆盖。
   - 在 `calculateRoleRolloutLimits` 中，当某 Role 在当前方向 `deficit == 0`（如 `P=50%` 向上取整后 `target` 配额为 0）时，**不登记** `DependencyNotReady` 或 `MaxSkewLimitReached` 阻塞。
   - 保持 `CO-04`：`maxSkew` 仅限制换版替换（`p.active >= p.n`），新组冷启动与净扩容 `H = max(0, p.n - p.active)` 直接走净增配额，不受 `maxSkew` 拦截（C3）。
3. **C2 + C6 · 重构 `publish()` 晋升逻辑**（`hash_reconcile.go:324-364`）：
   - **删除**原第 327–342 行“检查 `roleReplicas(role) == 0` 休眠 Role 是否模板一致并阻断 `promote`”的逻辑（C6：在服全量收敛且 `r.pool.n > 0` 即正常推进 `CurrentRevision`；`r.pool.n == 0` 为 `ScaledToZero` 不晋升）。
   - **修改**原第 345–364 行 Role 独立晋升逻辑：
     - 先用 `RoleCoordination.Dependencies` 对所有在服（`replicas > 0`）Role 求无向连通分量 `components`；
     - 无协调依赖的独立 Role 自成单元素分量，可独立写入 `RoleCurrentRevisions[role] = r.target`；
     - 处于同一连通分量的 Role **必须全部满足** `exact && ready == n && counts[target] == n && auxVerified`（PG 与本 Role Service 均已校验通过）才**一起**写入 `RoleCurrentRevisions`（C2，彻底根治 R-04 提前晋升回滚死锁）。
4. **R-11 · 修复 `birth()` 实际种子池准入**（`hash_write.go:246-314` + `bootstrap/admitter.go`）：
   - 在 `birth()` 中，`g == nil` 创建新 ServingGroup 时，**先**构造虚拟 `g` 并调用 `evaluateGroup(g)` 推算出本组实际将创建的全部在服 Role 模板集合 `actualPools []bootstrap.PoolKey`（在分区 `P > 0` 下即精确反映旧版 A 还是新版 B，去重后按池核算），再调用 `r.bootstrapAllowedPools(actualPools)`。
   - 校验未通过时直接返回并等待源组 Ready 事件唤醒，**绝不提前创建 PodGroup 或首个 Pod**。

---

### 4.6 R-10 读预算与精准唤醒（`hash_snapshot.go` + `hash_reconcile.go`）

1. **稳态零 API LIST**：
   - `observeFromListers()` 全部使用 Informer Lister（`podLister`、`serviceLister`、`podGroupLister`、`controllerRevisionLister`），稳态单轮 API 读降为 1 次 `GET ModelServing`（用于最新 `UID/Generation/RV` 核验）+ 0 次 LIST。
   - 仅在 `recheckPlan()` 对破坏性写（首次退场打标、首次原地 PATCH、删除 Pod）执行实时 `verifyDisruption()` 时发起一次有界实时 LIST，并将读取计入单轮读预算（上限 32 次 GET/LIST，含分页）。
   - `cleanupHistory()` 仅在存在待淘汰历史候选时才按需查询活跃消费者，不再每次稳态 `publish()` 全命名空间扫描。
2. **精准唤醒替代 3 秒硬轮询**：
   - 删除 `hash_reconcile.go:391-393` 的 `if !exact { r.enqueueModelServingAfter(r.ms, 3*time.Second) }`。
   - 新增 `scheduleNextWakeup(wrote bool)`：
     - 若本轮发出写且仍有待办（`wrote == true`），依赖对应资源的 Watch 事件触发下一轮，仅设保守兜底（如失步重查），不以 100ms 固定风暴重排；
     - 收集本轮所有未来时间点：`failures` 宽限到期、`Patch` 的 `earliestStartedAt + progressDeadline`、`inFlight` 回执重试点，取**唯一最早的未来时刻 `earliest`**，调用单次 `AddAfter(key, earliest - now)`；
     - 若过去到期点已触发但当前因预算/门控无法动作，登记为事件驱动等待（直到 Ready/规格变化），严禁用 `<= 0` 的时长反复立即入队。

---

## 5. 推荐增量实施切片与验证映射

获得实施授权后，建议按以下 4 个可独立单测与评审的切片顺序落地（保持每步单测全绿且不破坏 Index 路径）：

| 切片 | 涉及文件 | 交付核心能力 | 对应离线 / 单测 / Kind 验收 |
| --- | --- | --- | --- |
| **Slice 1 · 准入与 C1/C3/C4** | `webhook/validator.go`, `webhook/replica_identity.go`, `controller/hash_pools.go` | C1 `rolloutStrategy.type` 不可变；C3 CREATE 显式 gang 死锁拦截；C4 `HashValidation` 分级 + `P_eff = min(P, N)` | Webhook 单测 + R-02 `/scale` 4→3、R-05 CREATE 拦截、R-09 UPDATE 拦截 |
| **Slice 2 · 3 阶段主干与 Epoch/Fates** | `controller/hash_reconcile.go`, `hash_snapshot.go`, `hash_plan.go`, `hash_write.go` | 7 段单飞流水线、13 态 `projectUnitState`、Epoch `SealGuard → Gone`、`classifyFates()`、`admitBatch()` 与 `lastClass` | `hash_plan_test.go` / `hash_reconcile_test.go` + R-01、R-07（含 `U>0` 且 `S>0`） |
| **Slice 3 · Patch 8 规则、C2 与 R-11** | `controller/hash_recovery.go`, `hash_pools.go`, `role_rolling_update_coordinator.go`, `bootstrap/admitter.go` | `evaluatePatch()` 8 规则 + Gate A/B（含 `None`/`-1`）+ C5 单元内冻结；C2 有界 `H'` 闭包与连通分量晋升；R-11 实际种子池准入 | R-03、R-04（含 3 层链与部分 PATCH）、R-05（`CO-04` 与零缺口）、R-11 |
| **Slice 4 · C6 状态发布与 R-10 优化** | `controller/hash_reconcile.go`, `podgroupmanager/hash.go`, `plugins/hash_services.go` | C6 休眠 Role 不阻断晋升 & 无 `settled-quotas`；Lister 稳态观察、只读辅助核验与精准唤醒；全量 R-01..R-13 实机 Kind 验收 | R-06、R-08、R-10（稳态读统计）、R-12、R-13 + Index 回归套件 |
