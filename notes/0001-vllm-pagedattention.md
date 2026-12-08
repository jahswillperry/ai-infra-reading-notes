# 0001 — vLLM / PagedAttention

- Paper: https://arxiv.org/abs/2309.06180
- Read: 2026-12-07
- Note: rushed, ~15 min before the 12:00. Started at §4.3 not §1, so the order is off.

## What it does

First read of the abstract, "memory waste in serving", thought they meant batching overhead. Not it. It's the KV cache.

KV cache is everything the model already attended over and has to stay resident. Standard serving allocates it as one contiguous run per sequence, sized for the worst case, so you pay for a 4k sequence even when it stops at 200, and the tail can't be handed back. Contiguous is the whole problem.

PagedAttention cuts the cache into fixed blocks. Blocks land anywhere in the pool. The block table does logical→physical so attention still resolves. Nothing has to sit beside anything.

You stop pre-reserving. That's the entire trick — no clever compute, just not holding memory you might never use. ~4% waste on their trace, but their trace.

The block table is per-sequence and refcounted, and blocks are shareable across sequences with a common prefix. That's what makes copy-on-write and preemption viable: drop the ref, blocks return to the pool, the sequence re-runs from its last full block later. Cheap preempt. Not free, a 4k re-run is real time.

Inverter beeped twice, unplugged the phone to save it.

## Why it matters for scheduling

^^ the thing I actually want to chase. Memory is the ceiling on concurrency and you can hit that ceiling with the GPU sitting idle. Paged alloc raises the ceiling. It does not decide who gets to sit under it.

## Test

10 tenants, one GPU. Tenants 1–3 short in, short out. 4–6 long prompt, 2k+. 7–8 short prompt, forced long generation. 9–10 long both ways.

Measure peak blocks per tenant, tok/s, p99, preempt count, and TTFT on the small tenants as the big ones ramp. Then let tenant 9 pin the pool and watch who goes first.

## Open

Never got to the quota side. TODO: how do you actually cap a tenant's blocks. Admission control? Per-tenant block budget? Does vLLM even expose it.

1. Fairness — does PagedAttention do any of it, or is it purely capacity with a scheduler bolted on top. Pretty sure the latter, the paper doesn't claim otherwise, so it's my problem not theirs.
2. Tail latency under frequent preemption.
3. ~~Does one tenant starve the rest~~ Yes, trivially. That's the whole motivation for 1.

## Look up

- Khali's note on the block quota patch. Does it exist or did I imagine it.
- Re-read §5 evals properly when data comes back.
- Someone down the corridor is running a gen and it's drowning out the fan.
