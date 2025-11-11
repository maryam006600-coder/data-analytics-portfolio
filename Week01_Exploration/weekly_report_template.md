# Weekly Report — Week 1

## Goal of the Week
- Build professional identity as a beginner data analyst.
- Ingest and explore the Superstore dataset.
- Observe structure and data quality before any modeling.

## Deliverables
- 01_superstore_raw_explore.pbix
- week1_observations.txt
- weekly_report_template.md

## Observations
- The dataset contains 21 columns and 9,994 rows.
- Four key columns (Profit, Sales, Discount, Quantity) show notable outliers or anomalies.
- About 34% of rows contain at least one issue.
- Profit: 1,871 negative values and 1,881 outliers — a potential sign of true losses.
- Sales: 1,167 outliers, wide range from 0.44 to 22,638 USD.
- Discount: ~48% zeros (normal), but 856 unusually high discount values (0.7–0.8).
- Quantity: up to 14 items per order; 170 cases flagged as outliers.
- Overall, 10,808 anomalies detected (~5% of all cells).
- Recommendation: analyze negative profits and extreme discounts before cleaning.

## Challenges / Notes
- Understanding the difference between valid negative profit and data error was tricky.  
- Handling outliers in Profit and Sales will require thoughtful analysis rather than blind removal.  
- Learned how to interpret a data profiling report and identify which issues are "critical" vs. "normal business variance."

## Next Steps
- Clean the dataset: address negative profits, handle outliers, and validate zero discounts.  
- Separate fact and dimension tables in Power BI.  
- Prepare for Week 2: structured model building and measure creation.
