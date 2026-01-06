# Slide 1 — Title
Marketing Campaigns: Insights & Actions
- Author: Danish Ismail
- Date: 2025-11-08 16:14

# Slide 2 — Objectives
- Understand who buys what, through which channel
- Quantify effects on campaign acceptance
- Turn findings into 4P actions

# Slide 3 — Data & Method
- Cleaning (labels, income impute by Education×Marital_Status)
- Features (Age, Children, Tenure, Spending, Purchases)
- Outliers tamed (P01/P99), log1p if skewed
- Stats: Spearman, Mann–Whitney (effect size r), partial correlation, bootstrap CI

# Slide 4 — Topline KPIs
- Top product by revenue: MntWines (678,518)
- Lowest product by revenue: MntFruits (58,595)
- Best age band (last campaign): 70–79 (25.0%)
- Top country (acceptance): ME (66.7%)

# Slide 5 — Product Mix
[Insert 'top_products_by_revenue.png' + 'lowest_products_by_revenue.png']
- Recommendation: bundle low with high; expand hero SKUs

# Slide 6 — Age & Campaign Response
[Insert 'age_vs_last_campaign_acceptance.png']
- Focus on the best-performing age band first

# Slide 7 — Geography
[Insert 'country_last_campaign_acceptance_top10.png']
- Double down on top-acceptance country; test lookalikes

# Slide 8 — Children & Spend
[Insert 'children_vs_total_expenditure.png']
- Tailor convenience-oriented offers for parents

# Slide 9 — Channels & Cannibalization
- Store vs Web | Total_Spending : r_partial=0.278, p=0.000 → positive/neutral
- If negative: stagger promos by week to reduce overlap

# Slide 10 — 90-Day Plan
- Weeks 1–2: A/B on top age band + top country
- Weeks 3–6: Staggered channel promos; monitor spillover
- Weeks 7–12: Scale winners; bundle strategy rollout

# Slide 11 — Risks & Mitigations
- Data bias → holdouts & CIs
- Cannibalization → staggered windows
- Ops constraints → inventory alignment

# Slide 12 — Thank You
Questions
