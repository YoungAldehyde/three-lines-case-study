# Three Lines Stocks

**A product case study about making a trade plan testable**

I designed, built, and operate [Three Lines](https://threelinesstocks.com/), a U.S. stock research and trade-planning product for swing traders. It helps someone move from **What should I look at tonight?** to a plan with an entry, a stop, and a target they can review before committing capital.

**Scope** · Product design, data science, full-stack development, and ongoing operations
**Scale** · Expanded the published scanner from **203 to 759 U.S. stocks**

[Product decisions](docs/product-design.md) · [Scoring and evaluation](docs/scoring-and-evaluation.md) · [Architecture and operations](docs/architecture-and-operations.md)

![Illustrated Planner walkthrough using fictional data. A lower entry reduces modeled fills from 65 to 42 out of 100 examples. The plan is saved for simulated tracking.](assets/planner-example.gif)

*Portfolio walkthrough. All prices, scores, and outcomes in the illustration are fictional.*

## The product decisions

| What the user needs | How I designed for it |
| --- | --- |
| Understand why a stock is ranked highly | The overview shows a Stock Health score. A separate explanation names the individual reading and links to its category. An illustrative setup category can be **5/10** while one reading within it is **2/10**. |
| See the trade-off before committing capital | A preset gives the user a starting entry, stop, and target. Moving the three lines changes the plan's risk and reward and shows how the historical comparison changes. The user can see how often similar orders went unfilled. |
| Understand what a backtest actually counted | Start with every eligible order. Show orders that never filled, then distinguish targets reached first, stops reached first, time exits, and cases where the daily bar cannot establish the order of events. Keep the sample size visible. |
| Follow through after the plan is saved | Simulated tracking gives the plan a status the user can revisit after the close. The public record also includes published plans that never entered. |

## How the system fits together

```mermaid
flowchart LR
    A[Completed US market close] --> B[Validate market inputs]
    B --> C[Calculate scores and ranks]
    C --> D[Versioned research snapshot]
    D --> E[Scanner and Planner]
    D --> F[Plan outcome tracking]
    G[(Saved plans and member state)] --> F
    F --> H[Progress and outcomes]
```

The refresh worker prepares and checks each research snapshot before the web app serves it. The product keeps member state separate from replaceable research snapshots. A site release and a new market-data publication can be verified and rolled back independently.

### Operating the expansion

I expanded coverage beyond the original technology focus and checked reference data for each new stock. The release checks confirmed **759 distinct ranks** and matched each published close to its source session. I verified the published output on the site and kept the previous snapshot available for rollback.

The release gave me a concrete definition of done for a bigger scanner. A larger ticker count had to come with a coherent close, ranks, and pages that all agreed.

I also reduced repeated work on public pages and checked that the faster path still respected membership permissions. [Read how I tested the change](docs/architecture-and-operations.md#measuring-a-faster-read-path).

## One design decision

A better reward-to-risk ratio can make an order look more attractive even when it rarely fills. I put the number of unfilled orders next to the editable plan. That lets the user judge both consequences of moving the entry in the same view.

## A worked Planner example

Take a fictional long setup with an entry of **$100**, stop of **$94**, and target of **$112**. The planned reward is **2.0×** the planned risk. Lowering the entry to **$97** while holding the other levels fixed increases the ratio to **5.0×**. In the illustration, only **42 of 100** example orders fill at the lower entry, compared with **65 of 100** at the original entry. That is the decision the interface makes visible.

[See the full example and how ambiguous daily bars are handled](docs/scoring-and-evaluation.md#worked-backtest-example).

---

## About this repository

This is a public walkthrough of a live product. The implementation and research data are private. The illustrated orders describe a design decision and carry no performance claim.

## 한국어 요약

미국 주식 리서치 제품을 직접 설계하고 개발해 운영하고 있습니다. 진입가를 조정하면 예상 손익비와 주문 체결 가능성 사이에 어떤 차이가 생기는지 가상의 사례로 보여줍니다. 종목을 확대할 때 화면별 기준일과 순위가 일치하는지도 검증했습니다. 이 저장소에는 공개용 사례와 설명만 포함했습니다.

© Three Lines Stocks. All rights reserved.
