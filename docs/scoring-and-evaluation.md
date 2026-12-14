# Scoring and evaluation

[Back to the case study](../README.md)

Three Lines uses **Market Health** to summarize market conditions and **Stock Health** to help prioritize individual stocks. The research question for a preset is narrower. Given the information available when the order was planned, what happened to similar orders over the chosen window?

## Separate the questions

| Question | Evidence to show |
| --- | --- |
| Why is the stock receiving this score? | The category scores and individual readings at that close |
| How did similar orders behave? | The cohort, the time window, and counts for every outcome |
| Does a change improve subsequent results? | A frozen baseline and candidate evaluated on a later, previously unexamined period |

For the last question, I separate exploration from evaluation. A comparison should define the eligible universe, setup and outcome before inspecting the evaluation period. Data availability must reflect what the user could have known at plan time. A current-universe reconstruction can be useful for diagnosis and needs its own label. Similar-looking samples can overlap, so a result also needs its dates and denominator.

## Worked backtest example

The same **100 fictional orders** are evaluated at two entry levels. Keep the stop at **$94** and the target at **$112** in both runs. The two presets use the same entry window and exit observation window.

| Outcome | $100 entry | $97 entry |
| --- | ---: | ---: |
| No fill | 35 | 58 |
| Target first | 21 | 16 |
| Stop first | 4 | 3 |
| Time exit | 38 | 21 |
| Entry filled, exit unresolved | 2 | 2 |
| **All orders** | **100** | **100** |
| **Orders filled** | **65** | **42** |
| **Planned reward / risk** | **2.0×** | **5.0×** |

The move improves the planned reward-to-risk ratio and reduces fills by **23 orders** in this example. It also reduces the number of target-first outcomes from **21 to 16**. Planned reward/risk is a property of the entered prices. The outcome distribution describes the observations in the cohort. A small cohort warrants the count and a sample-size label before a reader interprets any percentage.

### A daily bar with two possible exits

Imagine an entry was already filled before a day whose high is **$113** and low is **$93**. Both exit prices fall inside the day's range. The range alone cannot establish which happened first. The example keeps the entry in the filled count and classifies the exit as unresolved. Picking whichever exit makes the plan look better would change the reported result without adding evidence.

*All prices and counts on this page are fictional and exist solely to illustrate the workflow.*

[Read the public framework guide](https://threelinesstocks.com/how-the-framework-is-checked/).
