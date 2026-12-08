# Problems

Operator pain points, from docs and channels. Each one is a candidate
benchmark.

- Quota is defined over pods, but GPU time per pod isn't fixed, so equal
  quota isn't equal share. (docs/concepts/cluster_queue)
- Preemption discards the victim's KV cache; nothing schedules around
  that cost. (docs/concepts/preemption)
