# 三 · 身份、资源生命周期与提交协议

[总览](README.md) · [兼容](migration.md) · [数量与预算](rollout.md) · [DFA](state-machine.md) · [验证](verification.md)

## 1. 能定位、能区分代际、能重试

| 键 | 组成 | 生命周期 |
| --- | --- | --- |
| M | namespace、MS name、MS UID | 同名重建是新 M，旧事件不能改变新 M |
| g | M、group-instance-id | 整组替换换 g。只换 Role、原地更新、调数、PG 误删修复保留 g |
| r | g、roleName、role-instance-id | 整 Role 实例替换换 r。单个成员补回保留 r |
| 成员 | r、rank、Pod UID | entry=0，worker=1…workerReplicas。rank 可复用，原 UID 的删除意图不可复用 |

模板 hash 只判等价，不能标识副本。新实例用 `base32(sha256(M.uid, kind, parent, role, committedSequence))` 的前 128 位作完整 ID，采用长度编码拼接、DNS 安全小写字母表。序列号由本次 tracker 条件写分配，同一批按规范排序依次取号，不回绕。相同输入决定相同计划，重试沿用原 ID。序列不表示位置，不参与保护区。兼容 [#2126 的两级身份思路](https://github.com/volcano-sh/kthena/pull/2126)，不假设该 PR 已合入。

- 新子对象保留 `modelserving.volcano.sh/{name,group-name,role,role-id,entry,revision,role-template-hash}` 中适用的键，增加同前缀的 `group-instance-id`、`role-instance-id` 和显式 `rank`。PG 写 MS、组名和 g。Role Service 写 g、r 和布局引用。新 Pod 的组名、role-id 使用包含非数字前缀的短串，例如 `m-gx7k2p`、`decode-rh4q9m`，Pod 形如 `m-gx7k2p-decode-rh4q9m-0`。实际短串初始取 12 位，例中省略。Pod 上的 Volcano TaskSpecKey 注解与 role-id 一致，保留[子组的 MatchLabelKeys](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L637-L663)。
- 命名函数统一服务于 Pod、PG、双 headless Service、hostname、ENTRY_ADDRESS 与清理。旧[名称校验](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/validator.go#L163-L189)按十进制宽度估算，不能直接追加长 ID。保持旧合法输入。新 group-name 与 PG 名超长时一起降为 `g-<完整组 ID>`，role-id 独立回退到 `r-<完整实例 ID>`。例如旧 55 字符 MS 名加单字母 Role 在三段单位数下恰好 63 个字符，不能再拼 12 位后缀。旧组内新增 Role 不能截断原组名。将超长新 Pod 名降为 `m-<完整路径的 128 位摘要>-<rank>`，为 discovery 名保留[现有短名回退](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/plugins/headless_service_plugin.go#L67-L106)。所有名称及标签独立验长。发起前检查同名对象、在途名及同组 role-id 唯一性。冲突且尚未有任何副作用时条件分配下一序列，有部分实体后冻结冲突范围，不重命名或接管异主。
- 旧对象优先认有效的现存实例 ID。没有时严格按旧生成规则核 MS owner UID、group-name、roleName、role-id、成员名和 rank，派生 `legacy(M.uid,group-name)` 和 `legacy(g,roleName,role-id)`，与新 ID 分域。只用于一次接管的旧存活路径。任何整体重建都不能重发旧路径。旧名字仍可按原格式补同一成员。旧格式曾复用名字，旧事件必须另验具体 UID，尤其是初次接管前的 tombstone。
- 插件运行后再次校验保留键。替换[按数字判断资源](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L2566-L2595)、从 role-id 反解角色、按[序号范围清孤儿](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/auxiliary_cleanup.go#L75-L144)等所有入口。分组、日志、binpack、历史、驱逐和状态使用同一解码器。缺失、重复 rank、混 owner、混实例、矛盾历史均不给健康信用，不能按模糊前缀删除。

## 2. 零 Pod 也能找到组

以 M 建立各类对象的 owner 索引。按 g 构造以下并集，再按 r 和 rank 归类。只信任身份与所有者均匹配的对象，冲突物另列。只有可信绑定和已知历史才能导出创建权。

```text
组候选 = Pods（含终止和 Failed） ∪ PG ∪ 受管 Service ∪ 在途操作和预约
角色候选 = 同组 Pods ∪ 该实例 Service ∪ Role 在途记录 ∪ 可验证的单实例绑定
```

[PG 仅用于 Volcano 且需安装 CRD](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/podgroupmanager/manager.go#L246-L349)。PG 与 Pod 都由 MS 直接拥有。Volcano [按 namespace 和组名注解建 JobID](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/scheduler/api/job_info.go#L183-L191)，[自动创建逻辑会跳过已有组名的 Pod](https://github.com/volcano-sh/volcano/blob/2006640ed881e632119eedb9d3fac82819402301/pkg/controllers/podgroup/pg_controller.go#L161-L179)。不能依靠 PG 的 phase 或末 Pod 消失推断组已退出。新 g 必须使用新 PG 名，UID 删除前提本身防不了调度串组。

**唯一 Pod 的例子。** M 要 1 组，g 有一个 decode entry，PG 为 p。给 PG 增加受管的组应用历史引用和单实例绑定 `(g,r,roleName,revision,entryName,observedPodUID)`。确有 PG 且只包含一个单 Pod 实例时，结清 Birth 或补回操作前必须写入并确认绑定。旧 PG 在兼容准备阶段补该元数据。其他组不写此绑定。改变结构或原地版本前先使旧绑定失效，并用在途记录覆盖间隙。保留组换唯一 Role 时，先把 g、应用历史和新建缺口保留在 tracker，才允许清旧绑定。多实例混版不把整张成员表搬到 PG。

| 从并集和实时复查得到的输入，依次判定 | 动作 |
| --- | --- |
| 原 M 删除、整 g 退出已提交，或缩量已不需要 g | 不补。未提交的缩量先走选择与提交。已提交者删完原 UID，再按 PG 自身 UID 清理 p |
| 正在创建，p 成功而 Pod 尚不可见 | 沿原预约和名称查证并续建，不能再分配 g 或重复扣预算 |
| 仅 r 退出已提交，g 仍需要 | 保留 p，清原 r 的 Service，按保留组的版本规则补新 r。此时零 Pod 不能把父组也判死 |
| 绑定和历史可信，唯一 Pod 确认意外消失，None | 用同 g、r、p、应用版和 rank 补一个新 Pod UID。重写单实例绑定 |
| 同一观察，RoleRecreate | p 和 g 留下，原 r 收尾，新 r 加入同一 PG，SG 模式沿用 g 的布局 |
| 同一观察，ServingGroupRecreate | 先提交整 g 退出，清理旧 p，再按目标缺口创建新 g 和新 PG。若有合法空间，独立新组可以先建，绝不复用旧 PG 名 |
| 仅剩旧 PG 且无绑定 | 先核对旧组名、owner、目标与历史。唯一可证的旧位置可用旧规则恢复。需要保留但历史不明时等待并报错。确认不再需要且无引用才按 UID 清孤儿 |
| PG 意外消失而 Pod 还在 | 核实同名关联 Pod 均为原 M、g 且无退出，再以原组名和已应用布局恢复 PG，新 PG UID 不继承旧删除意图 |
| 无 PG 或连所有辅助物也消失 | 有预约、幸存成员或绑定时原范围续办。确无证据可恢复身份时按实际版本缺口建新实例，不能承诺恢复不可知的旧名字 |

独占 Role Service 在最后一个原 Pod 消失后按 UID 删除。共享 PG 只有父级能收。删除前检查其他引用、Service selector、插件归属和对应群组。仅残留 Service 不能单独证明应该复活。CRD 不可用时区分从未启用、发现尚未同步和运行中 API 丢失。后两者阻断需要 PG 的写，恢复发现后重查，不能将读取失败当作空清单。

## 3. 跨重启需要保存的最少事实

[现有驱逐处理](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L230-L304)已按 MS 使用带 resourceVersion 的跟踪 ConfigMap。提议保留 `entries`，增加独立版本化数据项 `reconcile.v1`。MS 的受保护注解 `modelserving.volcano.sh/tracker-uid` 绑定具体对象。旧版会[按名称重置异主 tracker](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/webhook/eviction_handler.go#L764-L814)，必须先替换该路径，存量异主对象等待原 owner 的 GC，不能覆盖。

| 记录 | 写入时机和字段 | 释放条件 |
| --- | --- | --- |
| Header | 格式、M.uid、mode、sourceTarget、稳定与目标引用、最近派发类别、epoch、nextSequence | 受管期间保留。长期增长只随 Role 种类，不能按组数增长 |
| Birth | 首笔外部 CREATE 之前保存唯一 op、范围 g 或 r、历史、名字分配参数、父引用、策略快照摘要 | SG 预约在可从成员或关联子操作可靠恢复时交接。Role 在历史要求的每个 rank 都已观察存在后才结清，无须等待 Ready |
| Prepare | 破坏性操作准备前占用 op 序号，记范围、原因、generation、源和目的、所依赖的策略摘要 | 尚不准执行破坏性动作。提交时替换，取消时条件移除 |
| Drain / Patch | 原成员标记完成后一次条件提交，含 op、范围、初始成员数和摘要、损失投影、可选 G、原地开始时刻 | 原 UID 全部确认消失且专用资源收尾，或原地成功结清。仅等待中的 G 可独立保留 |
| Retain | 最后一个子实例将退出且父 g 必须保留时，和子退出同时记 g、父历史及保留理由，不依赖 PG 存在 | 已观察到新 r 足以恢复父身份，或父退出提交时才原子交接。独立于 G，不因 B 改为 C 消失。父级只计一个 W |
| Refill | 局部补建、已批准的 G 或单成员补回 | 原子兑换为对应创建，或有证据证明最新目标不再需要。不能随意丢弃未决请求 |
| 驱逐 `entries` | webhook 按原保护范围和 Pod UID 预约，和上述操作共享同一个资源版本 | 沿用驱逐过期与恢复检查，真实损失转为实物计费，不能把 TTL 用于已承诺退出 |

**为什么可以不持久化完整成员表。** 新协议要求所有新 r 先写 Birth，观察完整 rank 集合后才移除。可信 tracker、受保护的新身份、仍有同代成员、无未结 Birth 和主动退出，这些条件同时成立时，能证明该实例曾经建齐。即便从未 Ready，建齐后再丢 worker 也适用恢复策略。若最后一次创建成功后进程还没来得及确认完整就离线，保留 Birth，按初建补缺。完整性的证据边界是控制器确认的时刻。

旧成员没有这个证明。可用同一进程确认过的成员 UID、已验证的真实外部删除或单实例绑定作为正证据。不能用接管时的 Add 回放补历史。整 r 离线消失且无持久线索时，幸存的同组其他 Role 不能证明该 r 曾建立。此时按缺口补，不据此触发整 SG 重建。[#2148](https://github.com/volcano-sh/kthena/issues/2148)允许这种无证据退化。若业务要求所有离线损失都精确重建，必须增加永久的完整性记录并重新评估载体。

### 3.1 原范围的提交点

一个跨多个 Pod 的删除不能用逐个 patch 冒充原子提交。采用**先准备，后在单个对象上承诺**的次序。

1. 根调谐器按当前预算冻结 g 或 r。拒绝新子工作，核清已发创建和原地请求。存在已提交子退出时先续办它，父范围不得重新扣同一损失。申请 Prepare 后，逐个用 UID/RV 前提给目标 Pod 和将删除的独占 Service、PG 写内部 `prepared-for=(M.uid,op,scope,objectUID)`。只换 Role 时不能标记共享 PG。该标记不得触发 drain、剔流或删除。准备期间单元仍按实际健康计。
2. 按 owner 做一次合并实时清点。排序后的 `(kind,name,UID,identity)` 集合与冻结集合完全一致，逐个标记有效，且 generation、健康、调度、驱逐预约、容量和依赖仍允许，才把 Prepare **以一次 tracker CAS 改成 Drain 或 Patch**，同时占预算和必要的 G。冲突放弃旧决定。标记中途换主时，未提交的 Prepare 先条件取消，再清无效准备标记，重新选。无权删任何成员。
3. 只有已提交 op 的标记、原 UID、owner 和实例 ID 全匹配才准调用 drain、DELETE 或 patch。请求实际发送前再次查当前 epoch 和授权。换主后即使 `recoveryPolicy=None` 或 N 调大，继续原范围，不追加后来出现的对象。所有删除都带对象 UID precondition。若原 UID 已消失，不得把同名新 UID 当目标。原范围已有成员消失时摘要不能重构全集，续办以剩余的逐对象凭证为准，禁止重算新集合并扩张授权。
4. 原 Pod 先退出，后清专用 Service，再清整组 PG。原成员仍 Terminating 就保留 T。实时核实没有残留原 UID、未决写或冲突引用才清操作。原地操作逐成员确认后，先完成应用版记录，再结清并清准备标记。崩溃遗留的未关联标记只能清除，不能作为删除授权。

旧控制器已写且格式可验证的删除范围标记只授权带标记的原 UID，不能推导没有标记的兄弟。旧版没有任何标记的半组删除不具备新保证。新协议的提交点晚于准备标记，早于第一次删除。它改变了只依靠逐 Pod 删除标记的恢复边界，**需要单独批准**。

### 3.2 创建、失败、重试

- CREATE 必须先有 Birth 或 Refill。先确保历史和 PG，再以应用模板建必要的 Service、entry、worker。以整实例或整组预约一次，不能为每个 rank 重收额度。已知请求明确未生效且所有关联副作用均未发生才可取消，否则从同一 ID 续办或经预算整单元退掉。半创建被缩量或被新目标淘汰时冻结未发请求，核清在飞写。只建成 PG 或 Service、Pod 创建明确未生效且再无在飞写时，按 UID 准备并由 CAS 把原 Q 改为只清理辅助物的 Cleanup，释放 Q，不消耗健康许可，不必先建一个无用 Pod。若仅子实例撤销则保留父 PG。已有 Pod 的部分实例按 W 走合法退出，不能等一个永远不会建齐的 Birth。
- 2xx 只证明请求被接受。超时、网络中断和结果不明的错误保留原 op 和占用。用相同确定名称及请求身份重查。AlreadyExists 必须核对完整 owner、g、r、rank、应用版本和创建 op。名字相同且 UID 不同只能作为新观察。单次 404 不能否定尚在飞行的 CREATE，有缺口只能用同一 op、同一名幂等重试。结果不明且新目标已撤销时也要等原请求结算，必要时以原身份完成物化并按最新目标收尾，绝不能凭时间释放。
- **缺员时先判断这个单元是否还需要保留。** 对任何版本，只有按[根机预演](state-machine.md)已选中安全退出、无未满足的依赖且没有未决写的单元，才跳过未发起的局部补员。按原有调量或滚动规则退出。若必须继续服务，按原策略修复必要成员，沿用实际应用的历史。若目标为零的过渡版仍是调用者的最后一个必要依赖，可按策略局部补员。策略只允许整单元重建又不能安全退出时，报告依赖阻塞，保留现有成员，不新建整份过渡版。既有退出、未知 CREATE 和已提交 Patch 先按原操作核清。不得因目标为零跳过退出预算或把未决请求当作已取消。
- 只在原单位被确认受损时走恢复。外部真实删除不等 grace。None 仅补真实缺员。RoleRecreate 删该实例全部原成员。ServingGroupRecreate 删整 g。局部修复用已应用布局，完整滚动单元退出后按最新配额选版。按[现有顺序](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/controller/model_serving_controller.go#L430-L456)沿用 [UnexpectedRestart](https://github.com/volcano-sh/kthena/blob/a8e74f66063ed0e679f0800dc69d3023e9d26a83/pkg/model-serving-controller/inplace/state.go#L212-L245)。InPlace 中先识别 Failed 与意外重启，再判断更新完成。普通路径先认 Ready，再对 Failed 或意外重启启动宽限。Pending 时 init 重试、已成功退出的 init 遗留计数和原地换镜像的预期重启不能触发恢复。纯 NotReady 只扣健康。−1 或 None 不主动清失败 Pod，0 立即评估，正数从本进程首次连续观察计时，恢复 Ready 取消，换主重新计时。到期重新核 UID、健康、策略及原地状态，不在定时回调中删。
- 根队列比较 tracker RV、当前 epoch 和最新 M.uid、generation、相关成员 UID 与已收到的变更。失租停止发新请求，丢弃所有未提交计划。新 leader 以条件写更换 epoch，核清旧操作，已承诺者仍沿用原 op。读后发生的 Pod 故障、驱逐执行和已出网的旧请求不能被多对象 CAS 撤回。按原身份去重、发生外部损失后停发新破坏动作。该协议不提供跨对象快照隔离。

## 4. 驱逐、权限、丢失与容量

**共享损失。** 按同一份历史布局计算完整性。webhook 同步完成 admission 决定和驱逐预留，只写 `entries`。它不运行恢复或替换逻辑。根控制器独占 `reconcile.v1`，两者均保留对方内容并以同一 ConfigMap RV 提交。webhook 也要看已承诺的 Drain、Patch 和未完成损失，再按 `evictionStrategy` 的实际保护层计算能否批准。控制器把被预约的实例从 R 扣掉，再按滚动层检查 U，不把用户的驱逐门槛改成整个发布的额外 PDB。两笔作用于同一 SG 的 Role 损失在 SG 层只扣一次。409 必须读新 tracker 和实物重算。dry-run 不写入。未启用驱逐保护时不宣称能拦截外部删除。

**可信边界。** ConfigMap 在租户可写的命名空间。仅靠 ownerReference 或标签不构成授权。实施前要使集群准入保护 MS 绑定、tracker 的创建/替换/删除和保留数据项、子对象身份及操作标记。校验变更前后对象和请求身份，限制到相应管理器 ServiceAccount，允许常规状态更新、合法 Pod 删除、owner 删除后的 GC 及 namespace 清理。不能靠可由用户删掉的 objectSelector 标签绕过。模板、插件不得注入控制标记，历史中剔除内部字段。写保护未部署或不可信时禁止启用 Count。租户预占同名 CM 只能报冲突，不能重置。保护组件失效、权限不足及卸载顺序属于上线前必测项。

**丢失和损坏。** 已有绑定但 tracker 读不到、UID 变化、格式未知、序列倒退或身份冲突时，禁止将其初始化为新对象。发 `OperationStateLost`，保留在服资源，冻结受影响写和依赖该状态的驱逐，允许 MS 自身删除及 Kubernetes GC。恢复要核对原绑定、备份、实物和操作凭证。只有在排除未决写、人工确认真实身份并重新绑定后才可恢复。若同时失去所有记录，不能承诺无损自动修复。

**容量。** [ConfigMap 数据有 1 MiB 上限](https://kubernetes.io/docs/concepts/configuration/configmap/)。提议按编码后字节预检，总数据项含驱逐预留先以 768 KiB 为软上限，最后 128 KiB 留给既有操作收尾、恢复和驱逐。禁止新普通动作吃掉预留。按最大后继记录预留，不能到提交时才发现放不下。写入聚合限批，不在每次 Ready 变化时更新。达到压力线优先结算，停止开新批并报 `OperationCapacityExceeded`。不能用 TTL 清掉未完工作。大量不完整 Birth 可造成容量停顿，这是可测的设计风险。若常见规格下不可接受，重新选择持久化载体，见[测量和 SG CR 触发条件](verification.md)。
