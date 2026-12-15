---
title: Managing ModelServing replicas by revision count
authors:
- "@VanderChen"
reviewers:
- TBD
approvers:
- TBD
creation-date: 2026-12-15
---

# Managing ModelServing replicas by revision count

**Recommendation for discussion.** For interchangeable ServingGroups (SGs) and Role
instances, let the desired number of replicas of each revision determine when a rollout
finishes. Keep a stable ID for the life of each instance. This simplifies replacement
and scale-down at both levels. The clearest gain is keeping a warm instance that the
controller would otherwise delete at the end of a successful rollout.

The [issue draft](modelserving-replica-identity-issue-draft.md) asks which workloads
can accept this change. The ModelServing schema, defaults and admission rules stay
the same. Users would see changes to partition behavior, replica names across
replacements and the completion of a canary step.

## Why a fixed-size rollout does extra work

Change only the template from A to B. Keep `replicas=3`, `partition=0`,
`maxSurge=1` and `maxUnavailable=0`. Wait for each new instance to become Ready
before removing an old one.

| After each step | A | B | Total |
| --- | ---: | ---: | ---: |
| Start | 3 | 0 | 3 |
| First B becomes Ready | 3 | 1 | 4 |
| First A exits | 2 | 1 | 3 |
| Second B becomes Ready | 2 | 2 | 4 |
| Second A exits | 1 | 2 | 3 |
| Third B becomes Ready | 1 | 3 | 4 |
| Last A exits | 0 | 3 | 3 |

At this point all three B instances can serve traffic. The
[current ordinal rule](../../pkg/model-serving-controller/controller/surge_rollout.go#L37-L44)
restores the vacated ordinal and retires the marked surge instance.
[Tests for both rollout levels](../../pkg/model-serving-controller/controller/surge_rollout_test.go#L284-L370)
require this behavior.

Two earlier Kind runs on a development build (`40f81c0b`, Kubernetes v1.35.0)
show the cost. Each column gives the event number in its own Pod watch.
The SG run replaced three groups. The Role run replaced three frontend instances
in one group and left the backend instances alone.

| Event | SG rollout | Role rollout |
| --- | ---: | ---: |
| Last A disappears with three B instances Ready | 84 | 84 |
| Controller creates a fourth B to restore ordinal 0 | 86 | 85 |
| Fourth B becomes Ready | 94 | 92 |
| First B disappears | 102 | 100 |

Under the proposal, **both rollouts finish at event 84**. The first B counts
toward the three desired B instances from its creation. Removing the last A
brings the total back to three, as in a
[Deployment rollout](https://github.com/kubernetes/kubernetes/blob/v1.35.0/pkg/controller/deployment/util/deployment_util.go#L755-L778).
This saves one creation and one deletion per example. The runs used controlled
readiness, so they establish action counts only. Model loading time and GPU savings
remain unmeasured.

## What a partition protects

For `N` desired instances and resolved `partition=P`, the steady state during an
A to B rollout is **P of A and N−P of B**. A is the confirmed baseline. B is the
requested template. Apply the same calculation to whole SGs within a ModelServing
or to instances of one Role within one SG, according to the rollout strategy.
Keep entry and worker ranks, membership and scheduling boundaries intact.

| Change | Controller decision |
| --- | --- |
| Unready-first or binpack scale-down leaves A at IDs 0 and 3, with N=P=2 | Keep both. The [current partition](../../pkg/apis/workload/v1alpha1/model_serving_types.go#L360-L368) protects only ordinal 0. |
| Scale 2A + 2B down to three instances with P=2 | Retire one B. Rank eligible B instances by health and deletion cost. This can constrain binpacking. |
| Raise P from 1 to 2 with 1A + 3B | Replace one B with A under the same availability and dependency checks. This introduces reverse rollout. |
| C supersedes B before B completes | Keep P of A, target N−P of C and drain surplus B within budget. A late Ready event for B cannot promote B. |
| Scale 3 → 2 → 3 while one instance drains | A fresh ID removes name contention. With a strict cap of three, two active plus one terminating still fill the cap. Immediate creation would require accepting a peak of four. |

On first creation or when both templates are equivalent, use one revision.
Recalculate percentage partitions against the latest N, rounding up. Once B has
fully replaced A and become the baseline, raising P alone cannot resurrect A.

## One reconciliation loop for both levels

1. **Observe.** Group members by owner UID, SG ID, Role name, instance ID and rank.
   Check each instance against its applied template. A missing required worker
   costs availability just as an unready one does. Use that same check for
   rollouts, status and eviction decisions.
2. **Plan.** Decide which parent groups will exit before expanding their children.
   Count a pending creation and its partially created instance once. Stop counting
   a committed exit toward the desired mix, but retain its physical occupancy
   until the last member disappears.
3. **Act.** Create only for a revision deficit and within the physical limit.
   Retire only observed surplus. Compute availability across the entire scope,
   including protected replicas. A voluntary healthy exit must leave at least
   `N − maxUnavailable` available. Recheck budgets after each action.
4. **Resume.** Reuse the same identity after an uncertain create. Verify original
   UIDs before deletion. After a delete-first replacement, account for the
   resulting vacancy once. A partial member failure still follows the configured
   recovery policy. Counts alone cannot reconstruct a partially committed group
   deletion after a restart, as discussed in [#2148](https://github.com/volcano-sh/kthena/issues/2148).
5. **Finish.** When the exact mix is Ready and relevant operations have settled,
   clear `UpdateInProgress` for that step. Keep A as `currentRevision` until the
   entire rollout reaches B. A mixed SG can be available before it is fully updated.

## What changes for coordinated Roles

**Existing limit.** With Role sizes 2 and 10, `partition=10%` protects one of
each. The targets are 1 and 9 B instances. With `maxSkew=10%`, `maxSurge=0` and
`maxUnavailable=1`, the small Role can reach only 50% B. The
[ordinary start limit](../../pkg/model-serving-controller/controller/role_rolling_update_coordinator.go#L1025-L1059)
for the larger Role is therefore `ceil((0.5 + 0.1) × 10) = 6`. Admission accepted
the input and the existing replacement policy stopped at (1, 6) in targeted
checks on `a93d4235` and a separate development branch (`9803e4c9`).
Changing replica identity leaves this conflict in place.

**Regressions to avoid.** At N=10, 4A + 6B requires replacing old instances.
At 1A + 6B, three instances are missing. Preserve the
[ordinary expansion rule](../../pkg/model-serving-controller/controller/coordinated_expansion_regression_test.go#L41-L58)
and the [full-rollout rounding exception](../../pkg/model-serving-controller/controller/role_rolling_update_coordinator.go#L956-L996)
for dependency chains such as 8/4/10 at 7/3/9. Requiring a second start permit
after an approved deletion can delay the refill.

**New behavior.** A B instance created under surge consumes a start immediately
and contributes to progress when Ready. When P increases, measure incoming A
progress against the full Role size and retain B dependencies while B callers
remain. These choices can change when the next Role starts.

## What other serving controllers do

Three released implementations separate replica identity, revision counts and
resource availability in different ways.

### RoleBasedGroup v0.9.0 uses revision counts for stateless Role instances

The [RBG migration guide](https://github.com/sgl-project/rbg/blob/v0.9.0/doc/migration-v1alpha1-to-v1alpha2.md#L123-L127)
recommends the `Stateless` pattern for Deployment workloads that do not need
stable identities. [RoleInstanceSet defaults to Stateful](https://github.com/sgl-project/rbg/blob/v0.9.0/internal/controller/workloads/roleinstanceset_controller.go#L100-L111).
Its stateless controller [compares active old and new counts with P and N−P](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L110-L153)
and can [update back toward the current revision](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/update.go#L69-L91)
when the difference is negative.

Apply its [surge and scaling calculation](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/helper.go#L155-L207)
to the last step above. With one healthy A and three healthy B instances,
N=3, P=0 and no pending deletions, the B deficit is zero. The calculated
surge drops to zero, leaving one excess A. The [scale-down selection](https://github.com/sgl-project/rbg/blob/v0.9.0/pkg/reconciler/roleinstanceset/statelessmode/sync/scale.go#L344-L372)
therefore retires A and keeps the three B instances. This is a walkthrough
of the published code. The Kind traces above are from Kthena.

This is the closest precedent for our **Role** planner. RBG groups all
non-target revisions together in that calculation. Kthena still needs to
identify the protected baseline if C supersedes B. The outer
[RoleBasedGroupSet retains ordinal partitions and surge positions](https://github.com/sgl-project/rbg/blob/v0.9.0/api/workloads/v1alpha2/rolebasedgroupset_types.go#L81-L115).

### LeaderWorkerSet v1.1.0 puts interchangeable groups behind a Deployment

[KEP-898](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/keps/898-group-identity/README.md#L39-L55)
describes the cost of deleting a healthy high-numbered group while a lower
one has failed. [LWS PR #987](https://github.com/kubernetes-sigs/lws/pull/987)
introduced `spec.groupIdentity: Hash`. In [Hash mode](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L9-L37),
a Deployment manages leaders. Workers retain their per-group StatefulSet,
and a readiness gate makes the leader reflect the health of the whole group.
`Ordinal` remains the default. Hash mode [rejects a nonzero partition](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/pkg/webhooks/leaderworkerset_webhook.go#L627-L643).

[PR #1050](https://github.com/kubernetes-sigs/lws/pull/1050) addresses a separate
risk. A replacement leader can exist while its predecessor still holds GPUs.
The [default PostTermination policy](https://github.com/kubernetes-sigs/lws/blob/v1.1.0/site/content/en/docs/concepts/leaderworkerset/group-identity/_index.md#L42-L61)
holds back replacement scheduling while old groups drain. Hash mode also offers `Immediate`.
This distinction matters for the 3 → 2 → 3 case even with fresh IDs.

### NVIDIA Grove v0.2.2-beta1 allows gaps in group indices

[Grove PR #918](https://github.com/ai-dynamo/grove/pull/918) walks through
the same scale reversal. Of groups 0, 1 and 2, group 1 is unavailable. Scale-in
selects 1. If demand rebounds during cleanup, the controller allocates 3 and
retains 0 and 2. A PodCliqueSet [records the reserved indices](https://github.com/ai-dynamo/grove/blob/v0.2.2-beta1/operator/api/core/v1beta1/podcliqueset.go#L115-L136)
and [counts committed replicas separately](https://github.com/ai-dynamo/grove/blob/v0.2.2-beta1/operator/internal/controller/podcliqueset/components/podcliquesetreplica/scaling.go#L151-L180).
This lets it select a new ID without promising immediate GPU capacity.

Within a PodClique, [RollingRecreate checks template hashes and Ready counts](https://github.com/ai-dynamo/grove/blob/v0.2.2-beta1/operator/internal/controller/podclique/components/pod/rollingupdate.go#L61-L83).
It can finish while an old Pod is already terminating. Grove shows that even
a controller retaining numeric group IDs can drop the requirement that live
replicas occupy a contiguous range.

## Is the change worth it?

For interchangeable replicas, yes. RBG shows how to calculate a revision split,
LWS shows how to keep group readiness while replacing leaders, and Grove shows
why scale-down should be free to leave gaps. Kthena can apply these decisions
within its existing controller without adding a mode field or a Deployment per Role.

The planner can drop hole selection, sparse
ordinal boundaries, surge markers and ordinal restoration. The overall controller
gets a smaller reduction in complexity. It still owns multi-Pod recovery,
availability accounting and asynchronous writes. Stronger guarantees for
interrupted group deletion would require separate evidence of the original
members and a separate design decision.

Before migration, preserve the ordinal names expected by
[Kthena's existing LWS adapter](../../pkg/model-serving-controller/plugins/lws_labels_plugin.go#L57-L98)
and replace the [ordinal-based scale selector](../../pkg/model-serving-controller/controller/model_serving_controller.go#L2980-L2995)
with a way to select one representative entry per SG. Inventory consumers of
stable hostnames and fixed shards. An unchanged schema cannot make those
consumers compatible automatically.

**Validation boundary.** The proposed rules were explored in a finite model of
independent replacements and 12 coordinated scenarios. A controller implementing
them has yet to run on a cluster. Acceptance tests should follow individual UIDs,
minimum Ready counts and peak occupancy through both rollout levels, scaling,
partition reversal, interrupted writes and leader changes. In the healthy
three-replica example, require three B creations, three A deletions and zero B
deletions.
