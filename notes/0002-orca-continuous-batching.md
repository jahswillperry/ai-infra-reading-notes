usenix osdi22 / yu et al — orca
osdi22 presentation page
8 dec 2026 
light off most of the morning so wrote this on the phone, hence the shape of it. data also nearly done, won't be re-downloading the pdf
what it does
granularity before: request level. engine takes a batch and runs it to completion, every request in it, finished or not. orca moves it to iteration level — scheduler gets control after every single iteration, i.e. after every token
why request level wastes: output lengths differ. one request done at 5 tokens, another needs 20. the finished one stays in the batch burning iterations it doesn't need, and its answer is held back on top of that. wasted work and worse latency together
selective batching = batch only the ops that survive mixed token positions. they batch linear, layernorm, add, gelu. attention is NOT batched across requests: split per request before it, merge the outputs after
attention can't be naively batched because it has to know which tokens belong to which request and only attend within one. lengths differ, already-processed counts differ, so the tensors have different shapes. concat the lot and attention crosses between requests, wrong
mid-iteration arrival: doesn't interrupt the iteration in flight. new request joins the pool and can be picked up after the current iteration, doesn't wait for the whole batch
preemption: nothing in the paper. no request preemption mechanism, so no swap and no recompute cost to report. it reserves KV space when the request is first scheduled, using max_tokens to size the reservation upfront, releases on finish. reservation ≠ usage, so a request can sit on reserved space it never touches
why it matters for scheduling
scheduler is FCFS across requests. no tenant fairness, no isolation, not claimed either
5 tenants on one gpu and one of them floods → it eats scheduling capacity and reservation space, everyone else queues. FCFS orders requests, it doesn't share. and the max_tokens reservation from above is the lever a tenant pulls to do it, since the reservation is taken before any tokens are generated
test
5 tenants, one gpu. one floods short requests, one sends fewer long ones, rest mixed. throughput, avg latency, p95/p99 per tenant, reservations held, wait time per tenant. does FCFS hold up or do you need a tenant-aware scheduler in front
not measured
latency and throughput only, synthetic traces, gpt models. nothing per-tenant, no p95/p99, no domination check, no fairness under different workloads, no cost per request or per token, no traffic spikes, no real traces
open
add tenant fairness without giving back the iteration-level gain
what happens when max_tokens over-reserves and the request never uses it
real traffic where sizes and arrival rates are unpredictable
look up
watch the talk instead of skimming the pdf, skimming cost me on §4 already. any fork with a scheduler hook. whether 0001's block table could back orca's reservation — same problem from the other end, don't lose the thread on that
