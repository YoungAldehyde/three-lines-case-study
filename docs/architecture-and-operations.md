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

The coverage expansion brought the product from a technology focus to a wider U.S. universe. I checked that each new stock had the reference data its research view needed.

Before publication, I rehearsed the build and checked **759 distinct ranks** against **759 closes** from the source session. I checked that the produced pages agreed with the ranking, confirmed the visible count on the site and kept the prior publication available for recovery. The outcome measured here is coverage and release correctness.

## Measuring a faster read path

I compared cold and repeat requests in an isolated test. Reusing compatible output reduced repeat-request latency. I checked that a change in publication or access rights still produced the appropriate view.

## Keeping score history available

I reduced the amount of data needed to display historical charts. Before release I checked that the dates and displayed values still matched the original history and that research and recovery remained available.

The portfolio [product review](product-design.md) gives the user-facing decisions and the [evaluation example](scoring-and-evaluation.md) gives the evidence behind a Planner result.
