# Designing the research and planning workflow

[Back to the case study](../README.md)

The product serves swing traders who review stocks after the market closes. The workflow starts with the market, narrows to a stock and ends with a plan the user can review later. I made the sequence explicit because a highly ranked stock can still be hard to enter at the current price.

## From a ranking to a reason

The Scanner answers which names to review. The stock page gives the user a compact reason to pay attention and a compact reason for caution. Opening either explanation identifies the individual signal, its reading and its parent category. The user can then find the exact reading within the category.

| Example display | Question it answers |
| --- | --- |
| Stock Health **7.8/10** | Where does the overall assessment sit on its scale? |
| Setup category **5/10** | How do the setup readings combine at the category level? |
| Individual setup signal **2/10** | Which specific reading prompted the caution? |

All scores in this example are fictional. Explicit labels do most of the explanatory work. The detail stays near the place where the user first saw the score.

## From a preset to a decision

A preset places an entry, a stop and a target on the chart. I put the price lines and the result distribution together so adjusting a line makes the trade-off visible in the same view. The headline can be as simple as **42 of 100 example orders filled**. A reader can open the detail for the comparison group, sample size and outcome counts.

The design went from separate controls and a dense table to a chart with draggable lines and a compact outcome view. The [fictional walkthrough](../README.md) shows the comparison in motion. The [worked example](scoring-and-evaluation.md#worked-backtest-example) shows how each of the 100 orders is counted.

## From a saved plan to follow-through

A saved simulation gives the user a place to return after the close. The status explains what has happened so far, including when the order is waiting for entry or the outcome needs more evidence. A separate public record retains published plans that never entered as well as those with outcomes.

I used three questions in the product review. Can someone find the reason for a score? Can they explain what changed after moving an entry? Can they return to a saved plan and see what happened? A single walkthrough exercises all three.

[Browse the live public record](https://threelinesstocks.com/picks/).
