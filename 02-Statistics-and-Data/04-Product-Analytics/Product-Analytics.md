# Product Analytics

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#product-start)
- [02 · Follow one complete process](#product-worked-process)
- [03 · Product Analytics and Decision Making](#product-product-analytics-and-decision-making)
- [04 · Make a metric actionable](#practice-make-a-metric-actionable)
- [05 · KPI Trees Guardrails and Metric Definitions](#kpi-trees-guardrails-and-metric-definitions)
- [06 · Funnels Cohorts Retention and Churn](#funnels-cohorts-retention-and-churn)
- [07 · Segmentation and Metric Decomposition](#segmentation-and-metric-decomposition)
- [08 · Event Instrumentation and Measurement Bias](#event-instrumentation-and-measurement-bias)
- [09 · Dashboard Design and Executive Readouts](#dashboard-design-and-executive-readouts)
- [10 · Product Case Lab From SQL to Recommendation](#product-case-lab-from-sql-to-recommendation)
- [11 · Explain why the conversion dashboard changed](#practical-case)

<a id="product-start"></a>
## 01 · Start here

**Product analytics uses behavior and business data to understand how a product performs and what to improve.** A metric needs a clear population, time window and counting rule.

| Define first | Example | Failure if unclear |
|---|---|---|
| Unit | Unique users, sessions or orders | Repeated clicks counted as people |
| Numerator | Eligible users who purchase | Different purchase definitions across teams |
| Denominator | Eligible visitors in the same window | Conversion changes only because the base changed |
| Time window | Purchase within 7 days of first visit | Recent users have less time to convert |
| Eligibility | Real users exposed to the feature | Bots, staff and unexposed users mixed in |

A useful dashboard shows the main outcome, its drivers and guardrails. More clicks are not automatically better if errors, refunds or user effort also rise.


<a id="product-worked-process"></a>
## 02 · Follow one complete process

**Find where shoppers leave a purchase flow.** Use dummy counts from one consistently defined cohort.

![A shopping funnel narrows from one thousand visitors to one hundred purchases](../../images/curriculum/02-Statistics-and-Data/04-Product-Analytics/001-product-conversion-funnel.png)

| Stage | Users | Rate |
|---|---:|---|
| Visit | 1,000 | Starting cohort |
| Add to cart | 200 | 200/1,000 = 20% of visitors |
| Purchase | 100 | 100/200 = 50% of cart users; 100/1,000 = 10% overall |

The largest numerical drop is not automatically the best intervention. Investigate intent, device, price, technical errors and the likely effect/cost of a change.

![Retention cohorts are compared at equal time since joining](../../images/curriculum/02-Statistics-and-Data/04-Product-Analytics/002-product-cohort-retention.png)

**Retention:** of 100 users who joined in week 0, 60 return in week 1 → 60% week-1 retention. Define “return” before counting. A blank later week means not yet observed, not zero retention. Compare cohorts at the same age.

| A metric changes | Check in this order |
|---|---|
| Tracking | Missing events, duplicate events, schema/version changes |
| Population | New channels, devices, countries and eligibility |
| Composition | Segment shares can change an overall rate even when segment rates do not |
| Behavior | A real change, after checking the above |
| Causal claim | Needs a credible experiment or causal design; a dashboard trend alone is insufficient |

**A/B testing:** define the randomization unit, primary outcome, minimum useful effect, guardrails and analysis plan before the test. Check allocation/sample-ratio mismatch and exposure. Repeatedly stopping when an ordinary p-value first looks good changes its error rate; use a preplanned stopping or sequential method. Report effect size and uncertainty, not only significance.


<a id="product-product-analytics-and-decision-making"></a>
## 03 · Product Analytics and Decision Making




<a id="practice-make-a-metric-actionable"></a>
## 04 · Make a metric actionable

A dashboard is an instrument panel. The reading matters when someone can respond to it.


**Define** → **Diagnose** → **Act**

If 120 of 1,000 exposed users return in week one, retention is 12%. If next week includes a different acquisition mix, compare cohorts before attributing the change to a release.


| Situation | What to try |
| --- | --- |
| Overall rate shifts | Check segment mix and reporting freshness. |
| A funnel step deteriorates | Inspect exposure and event definitions first. |
| Need causal evidence | Use a controlled design where practical. |


<a id="kpi-trees-guardrails-and-metric-definitions"></a>
## 05 · KPI Trees Guardrails and Metric Definitions

![A KPI tree breaks a business outcome into measurable drivers. For an online store, revenue equals eligible visits × purchase conversion × revenue per purchase when all terms use the same period and counting rules. Define the entity, denominator, event, time window, and owner. Add latency or refund rate as guardrails so local improvements cannot mask important harm.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/003-kpi-trees-guardrails-and-metric-definitions.png)

A KPI tree breaks a business outcome into measurable drivers. For an online store, revenue equals eligible visits × purchase conversion × revenue per purchase when all terms use the same period and counting rules. Define the entity, denominator, event, time window, and owner. Add latency or refund rate as guardrails so local improvements cannot mask important harm.


<a id="funnels-cohorts-retention-and-churn"></a>
## 06 · Funnels Cohorts Retention and Churn

![A funnel tracks ordered steps for eligible users within a window. Cohorts group users by a common starting event and compare them at the same age. For example, compare the first-week retention of January signups with first-week retention of February signups. Define churn explicitly because failing to appear before a cutoff can still reflect incomplete observation.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/004-funnels-cohorts-retention-and-churn.png)

A funnel tracks ordered steps for eligible users within a window. Cohorts group users by a common starting event and compare them at the same age. For example, compare the first-week retention of January signups with first-week retention of February signups. Define churn explicitly because failing to appear before a cutoff can still reflect incomplete observation.


<a id="segmentation-and-metric-decomposition"></a>
## 07 · Segmentation and Metric Decomposition

![Separate changes in segment rates from changes in population mix. Overall conversion can decline even while every segment improves if traffic shifts toward low-converting segments. Recompute both periods with fixed baseline weights to isolate changes within segments.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/005-segmentation-and-metric-decomposition.png)

Separate changes in segment rates from changes in population mix. Overall conversion can decline even while every segment improves if traffic shifts toward low-converting segments. Recompute both periods with fixed baseline weights to isolate changes within segments.

**Worked process — A conversion change can come from traffic composition**

![A conversion change can come from traffic composition. Segment rates fixed at 16% and 8%; yesterday’s mix=.5/.5; today=.25/.75. Yesterday=.5×.16+.5×.08=.12. Today=.25×.16+.75×.08=.10. Aggregate conversion falls from 12% to 10% even though neither segment rate changes. Reweighting to yesterday’s mix returns 12%.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/010-segmentation-and-metric-decomposition-worked-calculation.png)

Segment rates fixed at 16% and 8%; yesterday’s mix=.5/.5; today=.25/.75.

Compute weighted segment rates using explicit counts or normalized shares. Hold the segment rates fixed while changing the mix to isolate composition.

Yesterday=.5×.16+.5×.08=.12. Today=.25×.16+.75×.08=.10.

Aggregate conversion falls from 12% to 10% even though neither segment rate changes. Reweighting to yesterday’s mix returns 12%.

**When this helps.** Compare within-segment changes, mix changes, and instrumentation before choosing an intervention.

**Check before applying.** This decomposition uses fixed rates for illustration. Actual data can contain simultaneous segment changes and uncertainty in all estimates.


<a id="event-instrumentation-and-measurement-bias"></a>
## 08 · Event Instrumentation and Measurement Bias

![An event needs an owner, time, entity ID, and stable meaning. Compare client and server counts and verify that release versions emit the same event. An apparent conversion increase can come from a broken page-view event reducing the denominator. Fix instrumentation before changing the product.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/006-event-instrumentation-and-measurement-bias.png)

An event needs an owner, time, entity ID, and stable meaning. Compare client and server counts and verify that release versions emit the same event. An apparent conversion increase can come from a broken page-view event reducing the denominator. Fix instrumentation before changing the product.


<a id="dashboard-design-and-executive-readouts"></a>
## 09 · Dashboard Design and Executive Readouts

![Lead with the decision, metric change, and relevant uncertainty. Show numerator and denominator next to the rate and include freshness, comparison period, and metric definitions. Use a simple line for time and bars for categories. Keep supporting segment details available without obscuring the decision.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/007-dashboard-design-and-executive-readouts.png)

Lead with the decision, metric change, and relevant uncertainty. Show numerator and denominator next to the rate and include freshness, comparison period, and metric definitions. Use a simple line for time and bars for categories. Keep supporting segment details available without obscuring the decision.


<a id="product-case-lab-from-sql-to-recommendation"></a>
## 10 · Product Case Lab From SQL to Recommendation

![The paid channel falls from 200 purchases per 2,000 visits to 180 per 2,000. Start with one eligible row per visit, attach at most one conversion flag within the attribution window, and compare comparable days. Break down device, release, and landing page. If mobile has the drop, check tracking and errors before running a test on that path.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/008-product-case-lab-from-sql-to-recommendation.png)

The paid channel falls from 200 purchases per 2,000 visits to 180 per 2,000. Start with one eligible row per visit, attach at most one conversion flag within the attribution window, and compare comparable days. Break down device, release, and landing page. If mobile has the drop, check tracking and errors before running a test on that path.


<a id="practical-case"></a>
## 11 · Explain why the conversion dashboard changed

![With segment conversion rates of 16% and 8%, a change from a 50:50 mix to a 25:75 mix lowers aggregate conversion from 12% to 10%.](../../images/curriculum/02-Data-Science/Product-Analytics-and-Decision-Making/009-practical-case.png)

The conversion rate falls from 12% to 10%. Begin with numerator, denominator, eligibility, and a fixed observation window. Check a cohort with enough time to convert. Newly added visitors can make a recent day look artificially weak.

Break the metric down by source and device using raw counts. If every segment holds steady but low-converting sources grew, the composition changed. Reweight current rates to yesterday's source mix to distinguish within-segment changes from traffic mix.

Check the instrumentation version against event loss. A session with a purchase and no recorded checkout is an instrumentation clue. Decide whether to roll back, investigate logs, or run an experiment based on which evidence changed.
