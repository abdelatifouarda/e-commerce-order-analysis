# E-Commerce Order Analysis | Power BI

**Turning E-Commerce Order Data into Business Insights**

An end-to-end Power BI portfolio project focused on analysing e-commerce order performance, understanding operational patterns, and translating data into actionable business recommendations.

---

## Project Overview

Understanding e-commerce performance requires more than tracking order values. Businesses also need visibility into order outcomes, payment methods, product categories, and operational patterns.

This project explores an e-commerce order dataset using Microsoft Power BI to provide a structured view of recorded order activity and identify areas that may require further attention.

The analysis combines data preparation, data modelling, DAX measures, and business-focused visualizations to transform raw order data into meaningful insights.

**The main goal is to demonstrate how data analysis can support better business understanding and more informed decision-making.**

## Business Objectives

The project aims to:

- Monitor overall order volume and recorded order value.
- Analyse the distribution of order statuses.
- Understand the payment-method breakdown.
- Evaluate product and category performance.
- Identify unusual transaction patterns.
- Highlight operational areas that deserve further investigation.
- Translate analytical findings into practical business recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and business reporting |
| Power Query | Data preparation and transformation |
| DAX | KPI development and analytical calculations |
| Data Modeling | Structuring the analytical data model |
| Data Visualization | Presenting business performance and patterns |
| Business Analysis | Interpreting findings and developing recommendations |

## Analytical Workflow

The project followed a structured data analysis process:

1. **Data Understanding** — reviewing the source data and its business context.
2. **Data Preparation** — preparing and transforming the data for analysis using Power Query.
3. **Data Modeling** — organizing the data into a structured fact-and-dimension model.
4. **DAX Development** — creating measures to evaluate order activity and performance.
5. **Dashboard Development** — designing focused Power BI report pages.
6. **Business Analysis** — interpreting results and translating findings into recommendations.

## Dashboard Preview

The Power BI report consists of two complementary pages.

### 1. Executive Overview

Provides a high-level view of overall e-commerce order activity.

Key areas include:

- Main performance indicators.
- Total orders and recorded booked value.
- Order status distribution.
- Payment-method breakdown.
- Product-category performance.

![Executive Overview Dashboard](images/executive_overview.png)

### 2. Order Operations

Provides a more detailed view of order-related information and operational patterns.

Key areas include:

- Order-level analysis.
- Order status monitoring.
- Product and category distribution.
- Operational records requiring further review.

![Order Operations Dashboard](images/order_operations.png)

## Key Performance Indicators

The analysis includes the following main indicators:

| KPI | Result |
|---|---:|
| Total Orders | 100 |
| Total Units Booked | 308 |
| Gross Booked Order Value | 179,208.61 |
| Average Order Value | 1,792.09 |
| Weighted Average Unit Price | 581.85 |
| Delivered Orders | 11 |
| Cancelled Orders | 15 |
| Returned Orders | 27 |
| Processing Orders | 25 |
| Shipped Orders | 22 |

*Note: The source dataset does not specify a currency. Gross Booked Order Value represents recorded order values and should not be interpreted as confirmed revenue, collected payments, or profit.*

## Key Business Insights

The analysis identified several patterns that deserve attention.

### 1. Order Status Distribution

Cancelled and Returned orders represent 42% of the total order volume and 42.0% of recorded booked value.

Processing and Shipped orders account for another 47% of orders.

**Business implication:** Monitoring order outcomes and understanding cancellation and return reasons should be a priority.

### 2. Ageing Processing Orders

18 of the 25 Processing orders are more than 90 days old, representing a combined booked value of 44,564.26.

**Business implication:** These records should be reviewed to verify their actual operational status and improve order-status monitoring.

### 3. Product Category Performance

Based on the product-level category mapping, Home represents the largest category by booked value, followed by Books and Clothing.

**Business implication:** Consistent product classification is essential for reliable category comparisons and business reporting.

### 4. Payment Method Distribution

Cash on Delivery represents the largest share of booked value at 39.7%, followed by Bank Transfer at 25.8%.

**Business implication:** The payment-method breakdown provides a useful overview of recorded payment activity, while confirmed payment outcomes would be needed for a deeper performance assessment.

### 5. Unusual Transaction Value

Order `ORD-72751` records a booked value of 20,000 for two BLENDER units and represents approximately 11.2% of total booked order value.

**Business implication:** Unusual transaction values should be verified before they influence product rankings and monthly comparisons.

## Business Recommendations

Based on the findings, the following actions are recommended:

| Area | Recommendation |
|---|---|
| Order Outcomes | Record cancellation and return reasons to identify recurring issues. |
| Order Monitoring | Review ageing Processing orders and maintain accurate status updates. |
| Product Categories | Standardize product classification across source records and reporting. |
| Price Validation | Investigate unusual transaction values before making adjustments. |
| Data Collection | Capture order timestamps, payment confirmation, and cancellation or return reasons. |

These recommendations provide practical starting points for improving operational visibility and supporting future business analysis.

## Data Considerations & Limitations

The findings should be interpreted within the scope of the available dataset.

- The dataset contains 100 orders, so the findings are descriptive and should not be generalized to a wider customer population.
- The currency is not specified.
- Recorded booked value does not confirm revenue, payment collection, or profitability.
- Cost and margin information is unavailable.
- Order statuses are available as recorded values, but status history is not available.
- Delivery timestamps and fulfilment durations cannot be evaluated.
- Cancellation and return reasons are not provided.
- Customer retention and lifetime value are outside the scope of this analysis.
- Date coverage is uneven, limiting reliable long-term and seasonal comparisons.
- Product-category analysis uses a product-level mapping to address inconsistencies in the original category labels.

The analysis therefore focuses on patterns that can reasonably be supported by the available information.

## Project Structure

```text
e-commerce-order-analysis/
│
├── Dashboard/
│   └── E-Commerce-Order-Analysis.pbix
│
├── Dataset/
│   └── dataset.csv
│
├── images/
│   ├── executive_overview.png
│   └── order_operations.png
│
├── Report/
│   └── E-Commerce_Order_Analysis_Business_Insights_Report.pdf
│
└── README.md
```

*The dataset file is included only where redistribution is permitted. If it is not included, refer to the original data source.*

## How to Explore the Project

1. Browse the dashboard screenshots in the `images` folder.
2. Open the PDF report in the `Report` folder to review the business insights and recommendations.
3. Open the `.pbix` file in Microsoft Power BI Desktop to explore the report and its underlying model.
4. If the dataset is included, review the `Dataset` folder for the source data.

**Requirements:** Microsoft Power BI Desktop is required to open and interact with the PBIX report.

## Project Report

The accompanying business report provides a more detailed explanation of the findings and recommendations.

[View the Business Insights & Recommendations Report](Report/E-Commerce_Order_Analysis_Business_Insights_Report.pdf)

## Author

**Abdelatif Ouarda**  
Aspiring Data Analyst | Power BI | SQL | Python

- **GitHub:** [github.com/abdelatifouarda](https://github.com/abdelatifouarda)
- **LinkedIn:** [linkedin.com/in/abdelatif-ouarda-790a2b36a](https://linkedin.com/in/abdelatif-ouarda-790a2b36a/)

---

*This project was developed independently as part of my Data Analytics portfolio to demonstrate practical skills in data preparation, data modelling, Power BI reporting, and business analysis.*
