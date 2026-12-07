**0001**

arxiv 2309.06180 — 7 dec

rushed, ~15min before the 12:00. started at §4.3 not §1, so order's off

**what it does**

first read of the abstract: "memory waste in serving" - thought they meant batching overhead. not it. it's the kv cache

kv cache = everything the model already attended over, has to stay resident. standard serving allocates it as one contiguous run per sequence, sized for the worst case, so you pay for a 4k seq even when it stops at 200 and you can't hand the tail back. contiguous is the whole problem

pagedattn cuts the cache into fixed blocks. blocks land anywhere in the pool. block table does logical→physical so attention still resolves. nothing has to sit beside anything

you stop pre-reserving. that's the entire trick. no clever compute, just not holding memory you might never use. ~4% waste on their trace but their trace

block table is per-seq and refcounted, blocks shareable across seqs with a common prefix. that's what makes copy-on-write and preemption viable - drop the ref, blocks return to the pool, seq re-runs from the last full block later. cheap preempt. not free, a 4k re-run is real time

inverter beeped twice, unplugged the phone to save it

**why it matters for scheduling**

^^ the thing I actually want to chase. mem is the ceiling on concurrency and you can hit that ceiling with the gpu sitting idle. paged alloc raises the ceiling. it does not decide who gets to sit under it

**test**

10 tenants, 1 gpu. 1-3 short/short, 4-6 long prompt 2k+, 7-8 short prompt force long gen, 9-10 long both. peak blocks per tenant, tok/s, p99, preempt count, ttft on the small ones as the big ones ramp. then let 9 pin the pool and watch who goes first

**open**

never got to the quota side. TODO: how do you actually cap a tenant's blocks. admission control? per-tenant block budget? does vllm even expose

1. fairness - does pagedattn do any of it or is it purely capacity with a scheduler bolted on top. pretty sure the latter, paper doesn't claim otherwise, so it's my problem not theirs
2. tail latency under frequent preemption
3. ~~does one tenant starve the rest~~ yes, trivially. that's the whole motivation for 1

**look up**

khali's note on the block quota patch, does it exist or did i imagine it. re-read §5 evals properly when data comes back. also someone down the corridor is running a gen and it's drowning out the fan
