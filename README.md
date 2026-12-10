# Growth Analytics Engine

An end-to-end marketing analytics project: funnel analysis, A/B testing, customer segmentation and ML-based campaign targeting.

**Status:** In progress

## Business Problem

A hypothetical online retailer is spending more on ads, email and social media but cannot tell where customers drop off, whether ads actually cause purchases, or who to target next. This project answers those questions with real public datasets.

Full details: [docs/business_brief.md](docs/business_brief.md)

## Questions Answered

1. Where do users drop off in the purchase funnel, and does it differ by channel or device?
2. Which customer segments drive the most revenue and profit?
3. Do ads increase conversions, and by how much?
4. Who responds best to ads?
5. What should the marketing team do next?

## Tools

- **SQL** (Google BigQuery): funnel and channel analysis
- **Python** (pandas, scikit-learn, LightGBM, statsmodels): cleaning, segmentation, A/B testing, uplift modeling
- **Tableau Public**: final dashboard
- **Git / GitHub**: version control

## Datasets

| Phase | Dataset |
|---|---|
| Funnel and channels | Google Analytics 4 sample e-commerce dataset (BigQuery public data) |
| A/B test and uplift | Criteo Uplift Modeling dataset |
| Segmentation | Superstore sales dataset |

## Project Structure

```
├── data/          # raw data (not uploaded to GitHub)
├── notebooks/     # Python analysis
├── sql/           # SQL queries
├── dashboard/     # dashboard files and screenshots
└── docs/          # business brief and insight memo
```

## Project Phases

- [x] Phase 0: Project setup and business brief
- [ ] Phase 1: Funnel and channel analysis (SQL)
- [ ] Phase 2: Customer segmentation (Python)
- [ ] Phase 3: A/B test analysis (Python)
- [ ] Phase 4: Uplift modeling (machine learning)
- [ ] Phase 5: Dashboard and recommendations

## Key Findings

Coming soon. This section will be updated as each phase is completed.

## Author

[Sakshi Gupta]
