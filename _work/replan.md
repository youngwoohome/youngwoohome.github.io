---
title: RePLAN
project: replan
description: Imperial MSc thesis on reallocating released parallelism for large-N adaptive Best-of-N serving.
---

*Reallocating Released Parallelism for Large-N Adaptive Best-of-N Serving*

## Why early stopping leaves capacity idle

Best-of-N inference generates several candidate answers for each request. Adaptive stopping ends sampling once enough candidates support an answer. When many requests are served together, an early finish frees capacity that can help requests still reasoning. The question is which requests should receive it.

## What I designed

RePLAN reallocates freed generation slots to requests that remain unresolved after examining at least half their sampling budget. All active requests keep their base allocation. RePLAN controls which candidate branches can start, and an unmodified vLLM engine handles token scheduling and GPU execution.

Candidates can finish out of order, so the stopping rule reads them in their original sampling order. With fixed candidate traces, this preserves which candidates the rule sees and which answer it selects. [Method and implementation details](https://github.com/youngwoohome/replan/blob/main/docs/method.md)

## What the experiments showed

I compared RePLAN with adaptive stopping without refill and with a policy that shares freed capacity across every unresolved request. On a single GPU with Qwen2.5-7B-Instruct and up to 128 candidates per request, the following gains are relative to adaptive stopping without refill and averaged across three runs with fixed candidate traces.

- On **AMC**, batch completion time fell 52.1%, and mean end-to-end request latency fell 38.2%.
- On **AIME**, batch completion time fell 30.7%, and mean end-to-end request latency fell 25.2%.
- The three policies produced the same answer accuracy within each dataset comparison.

I also evaluated continuous arrivals. Across four Poisson and bursty arrival conditions, p95 request latency fell 48.2–51.9% compared with adaptive stopping without refill. [Full results and experiment conditions](https://github.com/youngwoohome/replan/blob/main/docs/results.md)
