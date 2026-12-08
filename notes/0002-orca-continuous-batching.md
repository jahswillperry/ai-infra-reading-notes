# 0002 — Orca

- Paper: https://www.usenix.org/conference/osdi22/presentation/yu
- Read: 2026-12-08
- Note: light off most of the morning, written on the phone. Data nearly done, not re-downloading the PDF.

## What it does

Granularity before: request level. The engine takes a batch and runs it to completion, finished requests included. Orca moves it to iteration level — the scheduler gets control after every single iteration, i.e. after every token.

Why request level wastes: output lengths differ. One request is done at 5 tokens, another needs 20. The finished one stays in the batch burning iterations it doesn't need, and its answer is held back on top of that. Wasted work and worse latency together.

Selective batching means batching only the ops that survive mixed token positions. They batch linear, layernorm, add, gelu. Attention is **not** batched across requests: requests are split out before it and outputs merged after.

Attention can't be naively batched because it has to know which tokens belong to which request and only attend within one. Lengths differ, already-processed counts differ, so the tensors have different shapes. Concatenate the lot and attention crosses between requests — wrong.

Mid-iteration arrival: doesn't interrupt the iteration in flight. The new request joins the pool and can be picked up after the current iteration. It doesn't wait for the whole batch.

Preemption: nothing in the paper. No request preemption mechanism, so no swap and no recompute cost to report. It reserves KV space when the request is first scheduled, sizing the reservation from `max_tokens` upfront, and releases on finish. Reservation is not usage — a request can sit on reserved space it never touches.

## Why it matters for scheduling

The scheduler is FCFS across requests. No tenant fairness, no isolation, not claimed either.

Five tenants on one GPU and one of them floods: it eats scheduling capacity and reservation space, everyone else queues. FCFS orders requests, it doesn't share. The `max_tokens` reservation above is the lever a tenant pulls to do it, since the reservation is taken before any tokens are generated.

## Test

Five tenants, one GPU. One floods short requests, one sends fewer long ones, rest mixed. Measure throughput, average latency, p95/p99 per tenant, reservations held, wait time per tenant. Does FCFS hold up, or does it need a tenant-aware scheduler in front.

## Not measured

Latency and throughput only, synthetic traces, GPT models. Nothing per-tenant, no p95/p99, no domination check, no fairness under different workloads, no cost per request or per token, no traffic spikes, no real traces.

## Open

1. Add tenant fairness without giving back the iteration-level gain.
2. What happens when `max_tokens` over-reserves and the request never uses it.
3. Real traffic, where sizes and arrival rates are unpredictable.

## Look up

- Watch the talk instead of skimming the PDF. Skimming already cost me on §4.
- Any fork with a scheduler hook.
- Whether 0001's block table could back Orca's reservation — same problem from the other end, don't lose the thread.
