# Retail-Customer-Retention-Analytics-TESCO-Power-BI-
Customer retention analytics in Power BI: churn analysis, loyalty tiering, promo effectiveness and Customer Lifetime Value segmentation, with data-driven business recommendations.
# TESCO Customer Retention & Churn Analysis (Power BI)

End-to-end Power BI project analyzing 300 TESCO customers: churn, repeat purchase behavior, promotion impact and Customer Lifetime Value (CLV) segmentation using DAX, with actionable retention strategies.

## 📌 Business Problem
More than half of TESCO's customers are churning. This project identifies who is churning, which customers are most valuable, and whether promotions and loyalty programs actually help retention.

## 🛠️ Tools & Skills
- **Power BI Desktop**: dashboards, data modeling, relationships
- **DAX**: calculated columns, measures, CLV ranking and segmentation
- **Power Query**: data cleaning and transformation

## 🗂️ Dataset
| Table | Description |
|---|---|
| Customer_Demographics | Age, region, income group, membership date |
| Customer_Transactions | Transaction ID, date, amount, promotion applied |
| Store_Locations | Store type, region, opening year |
| Churn_Labelled_Customers | Churn status (Yes/No) |

Tables are connected using primary and foreign keys (Customer_ID, Transaction_ID, Store_ID).

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total Customers | 300 |
| Churned Customers | 155 |
| Churn Rate | 51.67% |
| Repeat Customers | 254 (84.67%) |
| Average CLV | $276.10 |
| % Transactions with Promotion | 51% |
| Avg Amount (With vs Without Promo) | $250.03 vs $248.64 |

## 📑 Dashboard Pages
1. **Data Cleaning & Modeling**: duplicate checks, data types, relationships
2. **Churn & Retention Overview**: churn by region, income group, store type
3. **Repeat Purchase Analysis**: purchase frequency, loyalty tiers
4. **Promotion & Loyalty Impact**: promo effectiveness, points earned vs redeemed
5. **Store Performance vs Retention**: store type, region, opening year
6. **Customer Lifetime Value**: CLV segments (High / Medium / Low)
7. **Executive Summary**: interactive dashboards with slicers

## 🖼️ Screenshots
![Churn Overview](screenshots/02_churn_overview.png)
![CLV Analysis](screenshots/06_clv.png)
![Executive Summary](screenshots/07_executive_summary.png)

## 🧮 Sample DAX
```dax
Churn Rate % =
DIVIDE([Churned Customers], [Total Customers], 0)

CLV =
DIVIDE(
    [Total Amount Spent],
    AVERAGE(Customer_Demographics[Membership Years]),
    0
)
```
All formulas: [docs/DAX_Formulas.pdf](docs/DAX_Formulas.pdf)

## 💡 Key Insights
- Churn rate is above 50% and fairly uniform across regions, so the problem is company-wide, not local.
- Repeat purchase is strongly linked with loyalty tier: higher tiers purchase more often.
- Promotions barely change average transaction value ($250.03 vs $248.64), so mass discounts have limited impact.
- CLV segmentation splits customers into High (25%), Medium (50%) and Low (25%).

## ✅ Recommendations
- Give exclusive offers to High-Tier customers to prevent churn.
- Create upgrade incentives to move Mid-Tier customers to High-Tier.
- Use personalized offers instead of mass promotions.
- Run re-engagement campaigns for Low-Tier customers.
- Launch region-specific retention campaigns.

## ▶️ How to Open
1. Download `powerbi/TESCO_Churn_Dashboard.pbix`
2. Open it in Power BI Desktop (free)

## 👩‍💻 Author
**Nisha Dongre**
[LinkedIn](https://linkedin.com/in/nisha-dongre-8b0a32255)
