# Kueue concepts — quota, flavors, preemption

Read: docs/concepts, 2026-12-09. Purpose: find the seam between
pod-level quota and request-level scheduling.

## Q1 — ResourceFlavor
A named hardware bucket. Labels and taints that decide which nodes a
queue may use — GPU model, zone, spot vs on-demand. It's a label set
with a name on it, not a machine. Exists so quota can be expressed
against a hardware class instead of raw nodes.

## Q2 — ClusterQueue vs LocalQueue
ClusterQueue holds the quota and the flavors. LocalQueue is the
namespace-scoped pointer into it so teams don't touch the cluster
object. Budget on one side, door on the other..

## Q3 — admission ordering
Workloads wait in the ClusterQueue and get admitted in order until
quota runs out. StrictFIFO or BestEffortFIFO. Nothing in the ordering
knows how much GPU time a workload will take — it's counted as a slot.

## Q4 — preemption
Evicts lower-priority workloads to free quota. Reclaim policies decide
whether the preemptor keeps the freed quota or it goes back to the
cohort. The victim loses its pod, and its work with it.

## Q5 — why separate from kube-scheduler
Kueue decides whether you may run; kube-scheduler decides where. Split
because admission is a budget question, not a placement one — a pod
that can't fit shouldn't be let in at all. Also keeps quota out of the
scheduler's hot path.

## Q6 — the crack
Kueue counts pods. vLLM counts tokens. Those don't line up and nothing
tries to make them.

Practical version: quota says four pods. One is a 70B model on eight
GPUs, another is a small classifier. Equal quota, wildly unequal
accelerator time, and Kueue can't know because it can't see inside the
pod.

Preemption is the worse half. It kills the pod and the KV cache with
it, so the tenant loses in-flight requests, not queued ones. Nothing
schedules around that cost.

Nobody owns the seam. The serving scheduler doesn't know about cohorts.
Kueue doesn't know about requests. No shared state, no component whose
job is to reconcile them.

## Open questions
1. Could quota be expressed in GPU-seconds rather than pods, and what
   would enforce it?
2. What's the actual p99 of a KV swap after preemption?
3. Does StrictFIFO vs BestEffortFIFO change inter-tenant variance, or
   only aggregate throughput?

## My setup
Read only, no cluster yet. kueue v0.x docs.
