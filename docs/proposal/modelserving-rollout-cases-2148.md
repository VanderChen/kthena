### Five rollout decisions we can test with the controller running

Following the [discussion about scaling and rollout priority](https://github.com/volcano-sh/kthena/issues/2148#issuecomment-7441230474), here are five cases that came up with the controller running continuously. They can serve as acceptance tests for any of the proposed designs.

I checked these on [Kthena main at a93d4235](https://github.com/volcano-sh/kthena/commit/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed) in single-node Kind clusters running Kubernetes v1.35.0. I used BusyBox Pods and compared Pod UIDs, readiness and controller status. SG means ServingGroup. A and B are successive templates.

| Case | Observed behavior | Decision for the design |
| --- | --- | --- |
| 1. Rollout budget | Ready SGs fell from 2 to 1 with `maxUnavailable=1` out of 3. | Does a protected SG count towards the availability floor? |
| 2. Eviction during a layout change | Removing an unready worker raised the webhook's Ready count from 1 to 2. | What makes a group complete when two layouts coexist? |
| 3. Partition on scale-out | Protected `decode-0` had different worker counts in two SGs. | Which revision supplies a protected ordinal on first creation? |
| 4. Scaling and updating in one request | Two newly created A Pods were deleted and replaced at B. | When should a group due for replacement expand? |
| 5. Canary progress | All eligible Role instances were updated and Ready, yet `UpdateInProgress=True`. | How can automation tell that the requested canary step is complete? |

#### 1. A protected group is already unavailable

Start with 3 SGs, one entry each, `partition=1`, `maxUnavailable=1`, `maxSurge=0`. Keep SG 0 unready from startup. Wait for `availableReplicas=2`, then submit B with a failing readiness probe. The controller replaced healthy SG 2. Only SG 1 remained Ready.

[An existing test](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/model_serving_controller_test.go#L8767-L8810) explicitly expects protected unavailability to be ignored under different budget settings. If the floor is meant to cover all three groups, there was no capacity left to delete a healthy group.

#### 2. The last complete group can be evicted

Enable the opt-in eviction webhook with SG `minAvailable=1`. Use 2 SGs, `recoveryPolicy: None` and `partition=1`. Roll from one worker per entry to zero. SG 0 still needs its A worker. SG 1 is complete with just its B entry. Use a namespace quota of two Pods to prevent immediate refill.

* When SG 0's worker was present but unready, eviction of SG 1's entry was denied. The webhook logged `readyGroups=1`.
* After deleting that worker, the same eviction succeeded (HTTP 201). The webhook logged `readyGroups=2`. Only SG 0's entry remained in the next snapshot.

[The webhook checks the Pods present](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/webhook/eviction_handler.go#L490-L514). Can it use the same applied-revision membership check as [the rollout controller](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/revision_history.go#L274-L291)?

#### 3. The same protected Role starts with two layouts

Use Role rolling without coordination. Start with one SG, a running prefill instance and zero decode instances. A specifies one worker per decode instance. In one update, set SGs to 2, decode replicas to 1, workers to 0 and decode partition to 1.

The [existing group](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/model_serving_controller.go#L1409-L1432) created `decode-0` with an entry and worker at A. The [new group](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/model_serving_controller.go#L1070-L1096) created it with just an entry at B. Both ordinals were 0. Should creation order affect which template a protected instance gets?

#### 4. Scale-out creates two short-lived Pods

Start with 3 SGs, one prefill and one decode each, SG partition 1, unavailable budget 1 and no surge. Increase decode replicas to 2 and change its command in the same request. The Pod watch showed `decode-1` created at A in SGs 1 and 2, deleted, then recreated at B with new UIDs. All 9 Pods were Ready in the final snapshot.

[Scaling runs before replacement](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/model_serving_controller.go#L773-L781). Should an SG already selected for replacement defer the extra start, while a protected SG still expands immediately?

#### 5. A completed canary step still looks active

Use one SG with three decode instances and Role partition 1. After updating to B, the instances were A/B/B, all Ready, with no surge. Two snapshots eight seconds apart showed `availableReplicas=1`, `Available=False` and `UpdateInProgress=True`. Lowering only the partition to 0 produced B/B/B and cleared the update flag.

Could [status](https://github.com/volcano-sh/kthena/blob/a93d4235aa77bd4e5c7fe8f7a4d39363b3d410ed/pkg/model-serving-controller/controller/model_serving_controller.go#L2814-L2821) expose that every currently eligible position is updated, while keeping full rollout completion separate?

I'd settle the first two decisions together. A protected or incomplete group can affect how much capacity is safe to remove even when that group isn't itself a candidate for replacement.
