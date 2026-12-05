# Retail Sales Data Analytics

An end-to-end exploratory analysis of 30,000 retail orders (January 2022 to December 2025) in Python and Pandas. It covers data validation, business KPIs, category, channel, regional and customer analysis, trends, returns and operations, and ends with data-backed business recommendations.

> **Note:** The dataset is synthetic and is used for analytical practice. The findings are not evidence about a real retail business.

## Key Findings

| Area | Finding |
|---|---|
| **Overall** | 27,186 delivered orders generated **₹10.75 crore** in net sales and **₹2.91 crore** in profit, a **27.07%** margin |
| **Categories** | Electronics brings in 40% of revenue at the lowest margin (19.87%) because its cost of goods is about 80% of sales. Discounts are the same in every category |
| **Returns** | Fashion's return rate (12.13%) is nearly double the overall rate (6.62%), yet Fashion is still the most profitable category after adjusting for returns |
| **Customers** | The top 25% of customers generate 56% of revenue. Their lower margin comes from an Electronics-heavy product mix |
| **Regions** | Each East-region city gets about half the orders of cities in other regions, with the same order value and margin |
| **Trends** | Annual revenue is flat, but month-to-month swings in 2025 were nearly double those of earlier years |
| **Data quality** | Cancelled orders carry ratings, shipping days and profit, and cost scales with the discounted price. Both are flagged and handled |

<p align="center">
  <img src="images/category_revenue_margin.png" width="100%" alt="Revenue and profit margin by category">
</p>

<p align="center">
  <img src="images/monthly_revenue_by_year.png" width="100%" alt="Monthly revenue by year">
</p>

<table>
  <tr>
    <td><img src="images/return_rate_by_category.png" alt="Return rate by category"></td>
    <td><img src="images/customer_segments.png" alt="Customer segment share of revenue"></td>
  </tr>
  <tr>
    <td><img src="images/revenue_by_city.png" alt="Revenue by city and region"></td>
    <td><img src="images/discount_cost_effect.png" alt="Cost of goods as a share of net and gross sales by discount level"></td>
  </tr>
</table>

## Business Recommendations

1. **Improve Electronics cost and pricing at category level.** Every Electronics product has a similar ~20% margin, so the lever is supplier cost and list price, starting with Monitors (45.5% of Electronics revenue).
2. **Reduce Fashion returns** through better sizing guides, fit notes and product information. All eight Fashion products have the eight highest return rates in the dataset.
3. **Retain high-value customers** and cross-sell higher-margin categories to them.
4. **Grow order volume in East-region cities** through acquisition and awareness rather than pricing.
5. **Investigate the 2025 sales volatility** to improve planning and inventory.
6. **Review online checkout and payment failures**, which carry slightly higher cancellation rates (lower priority).

## Notebook Contents

1. Setup and Data Loading
2. Data Cleaning and Validation (missing values, range checks, financial reconciliation, status consistency)
3. Business KPIs
4. Product and Category Analysis
5. Sales Channel and Payment Analysis
6. Regional and City Analysis
7. Customer Analysis and Segmentation (frequency, value segments, demographics)
8. Time Trend Analysis (yearly, month-to-month volatility, calendar-month pattern)
9. Discount Analysis
10. Returns, Cancellations and Operations
11. Key Findings
12. Business Recommendations
13. Assumptions and Limitations

## Dataset

`retail_sales_dataset_30000.csv`: 30,000 orders × 23 columns covering order details, customer age, gender, region and city, sales channel, payment method, category and product, unit price, quantity, gross sales, discount, net sales, cost of goods, profit, shipping days, return and order status, and customer rating.

## How to Run

```bash
git clone https://github.com/RanaDaksh2005/Retail-Sales-Analysis.git
cd Retail-Sales-Analysis
pip install -r requirements.txt
jupyter notebook Retail_Sales_Analysis.ipynb
```

The notebook reads the CSV from its own folder and runs on pandas 2.x and 3.x.

## Tools

Python · Pandas · NumPy · Matplotlib · Jupyter Notebook

## Limitations

- The data is synthetic and may not reflect real retail behaviour.
- Cost of goods scales with the discounted price, so the effect of discounts on profit cannot be measured.
- Recorded values for returned and cancelled orders are not reconciled against refunds.
- The analysis is descriptive: it shows patterns, not causes.

## Author

**Anshika Rana**, B.Tech CSE (Artificial Intelligence), Indira Gandhi Delhi Technical University for Women  
GitHub: [@AnshikaRana](https://github.com/AnshikaRana)
