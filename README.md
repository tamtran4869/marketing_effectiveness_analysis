# Marketing Effectiveness Analysis

Marketing analytics projects that support decisions on budget, campaign measurement, retail sales and promotions.

## Projects

### [Marketing Mix Modeling](MMM_lightweightMMM.ipynb)
**Question:** How should we allocate the media budget across channels?

**What we do:** Model how spend on each channel relates to sales over time, then simulate a better budget split.

**Methods:** Bayesian marketing mix modelling (LightweightMMM), budget optimisation

### [Multi-Touch Attribution](MTA.ipynb)
**Question:** Which customer touchpoints deserve credit for a conversion?

**What we do:** Build customer journeys and compare how different rules and models share credit across channels.

**Methods:** Rule-based attribution, Shapley value, Markov chain

### [Comparing Causal Methods](Measuring%20Uplift%20-%20Which%20Causal%20Method%20Works%20Best%3F.ipynb)
**Question:** Which method measures a campaign's incremental sales most accurately?

**What we do:** Simulate established products, new products and irregular sales, then test each method against the known true uplift.

**Methods:** Matching, difference-in-differences, X-Learner, DR-Learner

### [In-Store Media Effectiveness](Measuring%20Uplift%20-%20Which%20In-Store%20Media%20Drives%20Sales%3F.ipynb)
**Question:** Which in-store media drives additional sales, and in which stores?

**What we do:** Compare media stores with similar stores without media, weigh extra revenue against cost, and identify store traits linked to stronger response.

**Methods:** Propensity score matching, regression

### [Retail Sales Growth Drivers](What%20Really%20Drove%20Retail%20Sales%20Growth%3F.ipynb)
**Question:** What drove the growth in retail sales?

**What we do:** Check when sales changed, separate transaction volume from basket size, and examine the role of promotions, holidays and other factors.

**Methods:** Trend analysis, regression, causal attribution (DoWhy)

### [BOGO Offer Targeting](Who%20Should%20Get%20the%20BOGO%20Offer%20to%20Maximize%20Incremental%20Profit%3F.ipynb)
**Question:** Who should receive a Buy-One-Get-One offer to maximise incremental profit?

**What we do:** Estimate how much the offer changes each customer's chance of buying, then compare targeting strategies by profit.

**Methods:** Uplift modelling (CausalForestDML), CRM targeting rules

---
*Work in progress: new analyses will be added.*
