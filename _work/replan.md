---
title: RePLAN
project: replan
description: Imperial College London MSc thesis on scheduling concurrent adaptive Best-of-N requests, with live generation and controlled replay benchmarks.
---

I designed, implemented, and evaluated RePLAN as my MSc individual project at Imperial College London, supervised by Prof. Hongxiang Fan.

Relative to adaptive stopping alone, giving every unfinished request more slots **increased mean request latency by 15.8%** in a controlled AIME replay. Giving slots only to requests still unresolved halfway through their candidate budget **reduced it by 25.2%**. Both policies ran on identical candidate traces.

## Which request should get the next slot?

Best-of-N reasoning generates several candidate answers for each request. Adaptive-Consistency can finish a request early if its sampled answers agree strongly enough. In a shared serving system, that early finish leaves room to start more candidates for other requests.

I profiled a mixed batch of 36 math problems with a budget of 128 candidates per request. **23 requests stopped by candidate 35, while the other 13 reached all 128.** Evenly dividing the extra slots among all unfinished requests can spend time generating candidates for requests that are about to finish. Waiting too long leaves fewer candidates to accelerate. I used that tension to design the scheduler. *Thesis §3.2–3.4.*

## Refill at the midpoint

I built an admission controller above stock vLLM. Each request starts with the same base allowance. Waiting requests receive that allowance in arrival order before RePLAN assigns extra slots to active requests. It divides the spare slots equally among requests still unresolved halfway through their candidate budget. The slots govern how many candidate generations the controller can submit under a shared limit. vLLM handles token scheduling and KV-cache allocation.

Parallel candidates can finish out of order. If candidate 3 finishes first, the controller buffers it until candidates 1 and 2 are available. The stopping rule then sees the original sampling order. With fixed candidate traces, the same rule reaches the same stopping point and selects the same answer. [Method and reference implementation](https://github.com/youngwoohome/replan/blob/main/docs/method.md)

## What the experiments showed

### Live model generation

On one 24 GB RTX 3090, I served Qwen2.5-7B-Instruct with up to 128 candidates per request. Against adaptive stopping alone, **batch completion time fell 36.9% on AMC and 26.4% on AIME**. Mean request latency fell 19.9% and 17.6%, respectively. These are averages across three paired runs, with the same answer accuracy in each paired configuration. The gains were smaller at 32 candidates and grew with the budget. *Thesis Table 5.1.*

<figure class="thesis-table">
  <a href="/assets/replan-thesis-table-5-1.png" aria-label="Open thesis Table 5.1 at full resolution">
    <img src="/assets/replan-thesis-table-5-1.png" width="1569" height="945" loading="lazy" alt="Table 5.1. At candidate budgets of 32, 64, and 128, batch completion time fell by 12.9%, 20.3%, and 36.9% on AMC, and 2.6%, 9.1%, and 26.4% on AIME.">
  </a>
  <figcaption>Thesis Table 5.1, p. 33. Live generation relative to adaptive stopping alone. BCT is batch completion time and E2E is request latency.</figcaption>
</figure>

### Testing which requests should get extra slots

I held candidate answers and output lengths fixed to isolate the effect of scheduling. Each replayed candidate still incurred its recorded decode work on the GPU, and the controller saw its answer only after completion. On the mixed workload, I tested quarter, half, and three-quarter cutoffs. The midpoint gave the lowest batch completion time and mean request latency among those cutoffs. Across 306 request observations over nine runs, every request in the slowest 10% of its run had reached the midpoint unresolved. *Thesis §5.2–5.3.*

<figure class="thesis-table">
  <a href="/assets/replan-thesis-table-5-2.png" aria-label="Open thesis Table 5.2 at full resolution">
    <img src="/assets/replan-thesis-table-5-2.png" width="1834" height="729" loading="lazy" alt="Table 5.2. On AIME, naive refill increased mean request latency by 15.8%, while RePLAN reduced it by 25.2% relative to adaptive stopping alone.">
  </a>
  <figcaption>Thesis Table 5.2, p. 34. Refill policies compared on identical candidate traces at N = 128.</figcaption>
</figure>

<figure>
  <a href="/assets/replan-thesis-figure-5-1.png" aria-label="Open thesis Figure 5.1 at full resolution">
    <img src="/assets/replan-thesis-figure-5-1.png" width="3707" height="2850" loading="lazy" alt="Four time series show KV-cache occupancy, waiting requests, generation throughput, and requests completed. RePLAN finishes the 36-request workload first.">
  </a>
  <figcaption>Thesis Figure 5.1, p. 36. Runtime traces for a mixed 36-request replay at N = 128. The lines show means across three runs and the shading shows the observed range.</figcaption>
</figure>

### Requests arriving over time

I replayed 36 mixed requests with staggered Poisson and burst arrivals. RePLAN reduced p95 request latency by **48.2% to 51.9%** across four finite arrival workloads. In every run, all 36 requests finished within 600 seconds of their own arrival. Without refill, 29 to 31 met that deadline on average, depending on the arrival pattern. The same policy also improved AIME replay results on Ministral-3-8B-Reasoning and Qwen3.5-9B without retuning. [Replay and arrival experiment results](https://github.com/youngwoohome/replan/blob/main/docs/results.md)

## Where the result applies

The evaluation focused on single-GPU serving, 7B to 9B models, math reasoning, and finite arrival traces. The gains depend on early-stopping requests freeing slots while other requests still have enough useful work left. Larger models, multiple GPUs, and sustained production traffic remain open tests. *Thesis §6.3.*
