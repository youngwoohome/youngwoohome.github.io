---
title: RePLAN
project: replan
description: Measured improvements in batch completion and request latency from my MSc thesis on adaptive Best-of-N scheduling.
---

## Selected improvements

Results are relative to adaptive stopping alone.

- **Live generation.** Gave spare slots to requests still unresolved halfway through their budget. At 128 candidates per request on one RTX 3090, batch time fell **36.9% on AMC** and **26.4% on AIME** with the same answer accuracy.
- **Refill test.** In an AIME replay with identical candidates, refilling every unfinished request raised mean latency **15.8%**. Refilling only midpoint-unresolved requests cut it **25.2%**.
- **Staggered arrivals.** Across four replayed arrival patterns, p95 request latency fell **48.2% to 51.9%**. In each run, all **36 requests** finished within **600 seconds** of arrival.

<details>
  <summary>Original thesis tables and figure</summary>
  <figure class="thesis-table">
    <a href="/assets/replan-thesis-table-5-1.png" aria-label="Open thesis Table 5.1 at full resolution">
      <img src="/assets/replan-thesis-table-5-1.png" width="1569" height="945" loading="lazy" alt="Table 5.1. At candidate budgets of 32, 64, and 128, batch completion time fell by 12.9%, 20.3%, and 36.9% on AMC, and 2.6%, 9.1%, and 26.4% on AIME.">
    </a>
    <figcaption>Thesis Table 5.1, p. 33. Live generation relative to adaptive stopping alone. BCT is batch completion time and E2E is request latency.</figcaption>
  </figure>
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
</details>
