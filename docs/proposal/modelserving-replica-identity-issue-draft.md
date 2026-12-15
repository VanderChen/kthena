# [Discussion] Should ModelServing manage ServingGroup and Role replicas by revision count?

**What would you like to be added**:

Can a ModelServing rollout finish as soon as the last v1 instance exits and all
desired v2 instances are Ready, keeping the first v2 that started under `maxSurge`?

For interchangeable replicas, I propose counting whole ServingGroups within a
ModelServing, or instances of the same Role within one ServingGroup. Each
instance keeps its ID for its lifetime. Entry and worker ranks, membership and
scheduling boundaries stay intact.

During a v1 to v2 rollout, `partition=P` would keep **P instances of v1 and N−P
of v2** for N desired replicas. A lost v1 instance would be replaced with v1
if the group still needs it. This changes the
[current ordinal semantics](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/apis/workload/v1alpha1/model_serving_types.go#L360-L368)
while keeping the existing ModelServing fields, defaults and admission rules.

**Why is this needed**:

### A normal rolling update starts one extra copy of the model

Keep `replicas=3`, `partition=0`, `maxSurge=1` and `maxUnavailable=0` throughout.
Only the template changes. After the third v2 becomes Ready, we have one v1
and three v2 instances.

| Step | Current ordinal restoration | Proposed revision counts |
| --- | --- | --- |
| Last v1 exits | Three Ready v2 instances | Three Ready v2 instances |
| Next action | Start a fourth v2 at ordinal 0 | Finish |
| Final outcome | Delete the first warm v2 once the fourth is Ready | Keep all three original v2 UIDs |

Kthena [restores the vacated ordinal](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/surge_rollout.go#L37-L44)
at both rollout levels. For a multi-Pod instance this can repeat model loading
across several workers. With a [Deployment-style cap on the new revision](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/controller/deployment/util/deployment_util.go#L755-L778),
the first v2 counts toward the target from the start. The last v1 exit brings
the total back to three.

### Two scaling cases

- **Binpack or unready-first scale-down.** If only v1 groups 0 and 3 survive
  and `N=P=2`, keep both. In a separate example, shrinking two v1 and two v2
  instances to three with `P=2` means retiring one v2. Use health and deletion
  cost to choose which v2 to retire.
- **Scale 3 → 2 → 3 during a long drain.** A fresh ID avoids waiting for a
  name. With a strict physical cap of three, two active instances and one
  terminating instance still fill the cap. Starting immediately would require
  allowing four instances to overlap.

### Related work in serving controllers

- **RoleBasedGroup v0.9.0** has a [stateless RoleInstanceSet planner](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L110-L153)
  that compares old and new counts with P and N−P. Its
  [outer group set](https://github.com/sgl-project/rbg/blob/v0.9.0/api/workloads/v1alpha2/rolebasedgroupset_types.go#L81-L115) still uses ordinals.
- **LeaderWorkerSet v1.1.0** supports [Hash group identity](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L37).
  A Deployment manages leaders and a readiness gate reflects worker health.
  Ordinal remains the default, and [Hash rejects nonzero partition](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643).
- **NVIDIA Grove** documents [the same 3 → 2 → 3 case in PR #918](https://github.com/ai-dynamo/grove/pull/918).
  It removes unavailable replica 1 and allocates 3 while 1 drains. Its
  [v0.2.2-beta1 controller](https://github.com/ai-dynamo/grove/blob/v0.2.2-beta1/operator/internal/controller/podcliqueset/components/podcliquesetreplica/scaling.go#L151-L180) keeps numeric IDs
  but allows gaps.

### Questions for maintainers and users

1. Raising P from 1 to 2 with one v1 and three v2 instances would roll one v2
   back to v1. Is that the expected [partition behavior](https://github.com/volcano-sh/kthena/issues/1797#issuecomment-5790508736)?
2. Should a surge instance consume a coordinated start immediately and count
   toward `maxSkew` once Ready? How should dependency checks work in reverse?
3. Which workloads require stable ordinals across replacements, beyond known
   consumers such as [Kthena's current LWS adapter](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/plugins/lws_labels_plugin.go#L57-L98)
   and the [autoscaling selector](https://github.com/volcano-sh/kthena/issues/1903)?

The [design summary and rollout traces](https://github.com/VanderChen/kthena/blob/feat/024-modelserving-replica-identity/docs/proposal/modelserving-replica-identity.md)
separate existing `maxSkew` limits from potential regressions and explain which
[recovery questions](https://github.com/volcano-sh/kthena/issues/2148) still
require evidence about the original members.
