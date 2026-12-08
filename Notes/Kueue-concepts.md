## Q6 — the crack
Kueue counts pods. vLLM counts tokens. Those don't line up and nothing
tries to make them.

Practical version: quota says four pods. One is a 70B model on eight
GPUs, another is a small classifier. Equal quota, wildly unequal
accelerator time, and Kueue can't know because it can't see inside the
pod.

Preemption is the worse half. It kills the pod and the KV cache with it,
so the tenant loses in-flight requests, not queued ones. Nothing
schedules around that cost.

Nobody owns the seam. The serving scheduler doesn't know about cohorts.
Kueue doesn't know about requests. No shared state, no component whose
job is to reconcile them.
