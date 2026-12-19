# Superstore Sales & Profitability Dashboard

<img width="1692" alt="Power BI dashboard showing sales, profitability, discounts, and trends" src="https://github.com/user-attachments/assets/17a54a88-1ea8-40bd-a115-1e3218a8bf0b" />

## Project overview

I used the Superstore sample dataset to explore a question that comes up in retail: where are high sales actually translating into profit? The dashboard compares sales and profitability across categories, products, regions, discounts, and time.

**Tools:** Power BI, DAX, data modeling and visualization

## Results

| KPI | Value shown in the dashboard |
| --- | ---: |
| Total sales | $2.30M |
| Total profit | $286.4K |
| Profit margin | 12.5% |
| Total orders | 5,009 |
| Average order value | $458.61 |
| Average shipping time | 3.96 days |

- Phones and Chairs generate the highest sales, but their profitability differs.
- Higher discount bands are associated with lower margins in this sample; the 31%+ band has negative aggregate margins.
- Sales grew between 2014 and 2017 while profit growth lagged, which is a reason to investigate product mix, costs and discounts in more detail.

These are descriptive results from a sample dataset. They don't establish that discounting alone caused the observed differences.

## Open the dashboard

- Download [Project1-Superstore_BI_Dashboard.pbix](Project1-Superstore_BI_Dashboard.pbix) and open it in Power BI Desktop.
- The source data is [Sample - Superstore.csv](Data/Sample%20-%20Superstore.csv), roughly 10,000 order-line records covering 2014–2017.
- If refreshing requires the CSV path from the original machine, update the source in Power Query to point to the included local file, then refresh.

The dashboard includes KPI cards, sales and profit by sub-category, growth over time, discount-band comparisons, and filters for region, segment and year.

The exact upstream source and reuse terms for this sample dataset have not been verified in this repository.

## Next steps

Add year-over-year and cumulative measures, drill-through views, and cross-check the analysis in Python. I would also compare profitability within product categories and regions before drawing conclusions about discount policy.
