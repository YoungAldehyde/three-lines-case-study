# Architecture and operations

[Back to the case study](../README.md)

Three Lines produces a research publication for a completed market session and serves it through the web app. I separated replaceable research output from saved plans and member state so I could refresh the research and release application changes with independent verification.

## A safe publication boundary

```mermaid
flowchart TD
    A[Completed-close inputs] --> B[Build candidate snapshot]
    B --> C{Close and coverage checks pass?}
    C -->|Yes| D[Publish the checked snapshot]
    C -->|Hold| E[Continue serving the last verified close]
    D --> F[Research views and plan tracking]
    E --> F
    G[(Saved plans and member state)] --> F
```

| Boundary | Example check |
| --- | --- |
| Market inputs | Confirm the source session and expected universe before ranking. |
| Research output | Check distinct ranks, price agreement and the same close across Scanner and stock pages. |
| Serving | Verify that public and member views reference the expected publication and that member-only requests still enforce access. |
| Recovery | Exercise restoration of a retained snapshot in isolation and keep the saved-plan state separate. |

## Expanding coverage from 203 to 759 stocks

The coverage expansion brought the product from a technology focus to a wider U.S. universe. New stocks needed a sector assignment and a meaningful comparison ETF. Coverage was an admission decision as well as a collection problem.

Before publication, I rehearsed the build and checked **759 distinct ranks** against **759 closes** from the source session. I checked that the produced pages agreed with the ranking, confirmed the visible count on the site and kept the prior publication available for recovery. The outcome measured here is coverage and release correctness.

## Measuring a faster read path

The first browser request and a repeat request can have different costs. I measured a small, isolated origin workload and focused on repeated work for two public views. Reusing compatible research output required tracking which publication the request could use and preserving the existing access checks.

| Page | Before | After |
| --- | ---: | ---: |
| Landing | 127 ms | 15 ms |
| Free Scanner | 166 ms | 3 ms |

Each figure is the median of six repeat requests following a cold request in a controlled environment. The benchmark measured the response at the origin, before internet transit and browser rendering.

## Keeping score history available

The chart and ranking views use a smaller set of historical fields than research and recovery do. I separated the display history from the full research table and verified the projected rows, dates and latest displayed values against the source. The compact artifact was **approximately 97% smaller** in the verified pre-expansion comparison, covering the same **283,657 rows**. That figure describes the size of the display artifact for one publication.

The portfolio [product review](product-design.md) gives the user-facing decisions and the [evaluation example](scoring-and-evaluation.md) gives the evidence behind a Planner result.
