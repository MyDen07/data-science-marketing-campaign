# Marketing Campaigns — Project

**Author:** Danish Ismail  
**Generated:** 2025-11-08 16:14

## What this project does
End-to-end EDA and statistical testing on marketing campaigns to inform the 4Ps (Product, Price, Place, Promotion), with reproducible steps and clear business actions.

## How to run
1. Open `notebooks/marketing_campaign_analysis.ipynb`.
2. Run cells in order (Steps 1–8).
3. Run Step 9 to generate the final HTML report and slide outline.

## Folder structure
data/
  raw/        - original CSV + data dictionary
  processed/  - step-wise outputs (intake, clean, features, tamed, ready)
figures/
  correlation/         - heatmaps
  distributions/       - histograms & boxplots (before/after)
  analysis_step8/      - required visuals
notebooks/
  marketing_campaign_analysis.ipynb
reports/
  Marketing_Campaigns_Report.html
  Marketing_Campaigns_Slides_Content.md
tables/
  *.csv  - summaries, hypothesis tests, correlation, outlier summary

## Reproducibility
- Python, Pandas, Numpy versions printed in your Env Check cell
- Random seeds set where relevant
- Outlier and imputation summaries stored in `/tables`

## Notes
- Convert the HTML report to PDF by opening it and printing to PDF.
- Slides: copy from `Marketing_Campaigns_Slides_Content.md` into PowerPoint and add figures from `/figures/analysis_step8/`.
