
# Sales Performance & Profitability Analysis

## Project Overview

This project analyzes company sales performance, profitability, product categories, geographic markets, and shipping efficiency using Google Sheets.

The objective is to identify key business trends, evaluate financial performance, and provide data-driven business recommendations.

## Tools & Skills

- Google Sheets
- Data Cleaning
- Pivot Tables
- Financial KPI Analysis
- ABC & Pareto Analysis
- Correlation Analysis
- Data Visualization
- Business Analytics

## Dataset

- Period: 2010–2017
- Original records: 1,330
- Valid orders: 1,328
- Countries identified: 45
- Product categories: 12
- Sales channels: Online and Offline

## Data Cleaning

- Removed 2 invalid records.
- Standardized sales channel names.
- Classified 82 orders with unconfirmed countries as Unknown.
- Excluded unknown countries from geographic rankings while retaining their financial contribution to overall KPIs.

  
## Dashboard & Visualizations

### Sales Performance Overview

![Sales Dashboard](sales-dashboard.png)

### Product Performance Analysis

![Product Analysis](product-analysis.png)

### Geographic & Shipping Analysis

![Geographic Analysis](geographic-analysis.png)

### Monthly Revenue Trend

![Monthly Revenue](monthly-revenue.png)

### ABC Analysis

![ABC Analysis](abc-analysis.png)


## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | $1,702,129,408 |
| Cost of Goods Sold | $1,200,694,949 |
| Total Profit | $501,434,459 |
| Profit Margin | 29.46% |
| Average Shipping Time | 24.79 days |

## Key Findings

### Product Performance

- Office Supplies generated the highest revenue ($402.21M).
- Cosmetics generated the highest profit ($92.72M).
- Clothes achieved a profit margin of approximately 67.2%, compared with 13.6% for Meat.

### Geographic Performance

- Europe accounted for approximately 88.5% of total revenue.
- Czech Republic, Ukraine, and Bosnia and Herzegovina were the leading identified markets by revenue.
- Andorra, Ukraine, and Malta were the leading identified markets by profit.

### Sales Trends

- Revenue peaked in 2012 at $285.49M.
- Revenue declined by approximately 35.9% in 2013.
- Revenue recovered to $236.29M in 2014.

### Shipping Efficiency

The correlation between shipping time and order profit was 0.0603, indicating a very weak positive linear relationship.

### ABC Analysis

Product categories were independently classified by units sold, revenue, and profit using cumulative thresholds of 80% and 95%.

Five categories received an AAA classification in 2017:

- Cosmetics
- Office Supplies
- Household
- Meat
- Snacks

## Business Recommendations

- Prioritize inventory availability for AAA product categories.
- Investigate the low profit margin of Meat.
- Maintain sales volume in leading revenue markets.
- Investigate shipping delays in underperforming markets and product categories.
- Improve geographic data quality.
- Investigate the reasons behind the revenue decline in 2013.

## Limitations

- Data for 2017 is incomplete.
- 82 orders have unconfirmed geographic information.
- Correlation does not imply causation.
- Geographic shipping comparisons should account for differences in order volumes.

## Project Resources

- [Google Sheets Analysis](https://docs.google.com/spreadsheets/d/1XZnO09OHAS8I8uDonVj29rnffhmucwLhS_wON02Vi8g/edit)
- [Detailed Analytical Report (Ukrainian)](https://docs.google.com/document/d/1xJGQOnXSWPPxU_9wBvqkcdM0slKzx_aCzT-wxZVKC_c/edit)

## Author

**Dmytro Prostunkin**

Junior Data Analyst

- [LinkedIn](https://www.linkedin.com/in/dmytro-prostunkin/)
- [GitHub](https://github.com/prostunkin)

---

Educational project completed as part of the Data Analytics program at Mate Academy.
