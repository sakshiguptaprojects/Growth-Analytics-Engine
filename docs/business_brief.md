# Business Brief: Growth Analytics Engine

**Author:** Sakshi Gupta
**Status:** In progress

## 1. Context

This is a portfolio project based on a hypothetical mid-size online retailer. The company sells products online and promotes them through paid ads, email and social media. The marketing team wants to spend its budget more effectively.

The company is fictional. The analysis uses real public datasets (listed in Section 6) to practise the work a Marketing Analytics team does.

## 2. Business Problem

Marketing spend is increasing, but the team cannot answer four questions:

1. At which step of the purchase journey do we lose the most customers?
2. Do our ads actually cause purchases, or do they mostly reach people who would have bought anyway?
3. Which customer groups matter most for revenue and profit?
4. Who should we target in the next campaign to get the most extra sales for the money spent?

## 3. Stakeholders

| Stakeholder | What they need |
|---|---|
| Head of Marketing | Where to put the budget, and proof that ads work |
| Campaign Manager | Which channels and campaigns perform best |
| CRM / Retention Lead | Customer segments and a plan for each one |

## 4. Questions This Project Will Answer

| # | Business question | Method | Tool |
|---|---|---|---|
| 1 | Where do users drop off in the purchase funnel, and does it differ by channel or device? | Funnel analysis | SQL (BigQuery) |
| 2 | Which customer segments drive the most revenue and profit? | RFM and K-means segmentation | Python |
| 3 | Do ads increase conversions, and by how much? | A/B test analysis | Python |
| 4 | Who responds best to ads? | Uplift modeling | Python (machine learning) |
| 5 | What should each stakeholder do next? | Dashboard and insight memo | Tableau Public |

## 5. KPIs (Metric Definitions)

| KPI | Definition |
|---|---|
| Conversion rate | Users who converted / total users |
| Funnel drop-off | 1 - (users at a stage / users at the previous stage) |
| Absolute lift | Treatment conversion rate - control conversion rate |
| Relative lift | Absolute lift / control conversion rate |
| Incremental conversions | Absolute lift x number of treated users |
| Cost per incremental conversion | Campaign cost / incremental conversions |
| Segment revenue share | Segment revenue / total revenue |
| Profit margin | Profit / sales |

Note: "incremental conversions" are the extra conversions caused by the ads. This is different from total conversions, which also include people who would have bought anyway.

## 6. Data Sources

| Phase | Dataset | Use |
|---|---|---|
| Funnel and channels | Google Analytics 4 sample e-commerce data (BigQuery public dataset) | Funnel and channel analysis |
| A/B test and uplift | Criteo Uplift Modeling dataset | A/B test and ML targeting |
| Segmentation | Superstore sales data | RFM segments, discount and profit analysis |

## 7. Approach

1. Clean and validate the data
2. Funnel analysis in SQL
3. Customer segmentation in Python
4. A/B test analysis in Python
5. Uplift model to decide who to target
6. Dashboard and written recommendations

## 8. Assumptions and Limitations

- The company and any campaign budgets are illustrative, not real.
- The GA4 sample data is obfuscated, so some values are placeholders and some fields may be inconsistent.
- The three datasets come from different businesses, so each phase stands on its own. They are not one connected customer database.
- Cost figures used for cost-per-conversion will be clearly labelled as assumptions.

## 9. Success Criteria

Each stakeholder gets at least one clear, data-backed recommendation they can act on.
