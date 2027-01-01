# E-Commerce Business Analytics

## Project Overview
An analysis of e-commerce data covering data cleaning, KPIs, exploratory charts, revenue forecasting and a Power BI dashboard.

## Dataset Notice
This is a simulated educational dataset, generated with a fixed random seed. It is not a real company's transaction history. The raw file intentionally includes missing values, duplicate rows and quantity outliers to demonstrate cleaning. All monetary values are illustrative USD.

## Tools
Python, Power BI

## What's Included
- Data cleaning with engineered date and margin features
- KPI analysis
- Charts on revenue, profit, categories, regions, channels and customers
- Monthly revenue forecast with holdout evaluation
- Power BI dashboard and written report

## Key Figures
| Measure | Result |
|---|---|
| Total revenue | $734,375.92 |
| Total profit (modeled) | $277,327.71 |
| Profit margin | 37.8% |
| Orders | 6,500 |
| Average order value | $112.98 |
| Customers | 1,799 |
| Repeat-customer share | 88.2% |

## Key Findings
- Electronics was the top category: $312,746.98, about 43% of revenue, with the highest margin (39.7%)
- Sports had the lowest category revenue ($58,584.10)
- Beauty had the lowest profit margin (35.2%)
- West led the regions ($191,969.28) and East was lowest ($179,148.61), a fairly small gap
- Website was the largest sales channel ($310,368.60)
- November had the highest average transaction revenue
- Latest-year revenue was $200,420.24, up 8.5% on the year before

## Recommendations
- Keep Electronics well stocked and monitor its margin
- Review the Sports product range and test bundles
- Set discount limits by category and check margins before promotions
- Use repeat-purchase reminders and customer segments to support retention
- Plan inventory around monthly sales patterns

## Sample Charts
![Monthly revenue](01_monthly_revenue.png)

![Revenue by category](03_category_revenue.png)

![Sales forecast](16_sales_forecast.png)

## Project Files
| File | Description |
|---|---|
| `ecommerce_raw_data.csv` | Raw dataset |
| `ecommerce_cleaned_data.csv` | Cleaned dataset |
| `analysis.py` | Cleaning and KPI analysis |
| `forecast_model.py` | Revenue forecast model |
| `forecast_model_metrics.json` | Forecast evaluation results |
| `kpi_summary.json` | KPI summary |
| `insights_and_recommendations.txt` | Findings and recommendations |
| `ECommerce_Business_Analytics_Dashboard.pbix` | Power BI dashboard |
| `Project_Report.pdf` | Project report |
| `01`–`16` PNG files | Charts |

## E-commerce Power BI Dashboard Preview

### 1. Executive Summary
![Executive Summary](https://raw.githubusercontent.com/jawahirhanif-afk/ECommerce-Business-Analytics/main/Executive_Summary.png)

### 2. Sales and Product Analysis
![Sales and Product Analysis](https://raw.githubusercontent.com/jawahirhanif-afk/ECommerce-Business-Analytics/main/Sales_and_product_analysis.png)

### 3. Product & Customer Insights
![Product & Customer Insights](https://raw.githubusercontent.com/jawahirhanif-afk/ECommerce-Business-Analytics/main/Product_Customer_Insights.png)
