# Nestlé Malaysia Sales Performance Dashboard

## Project Overview

This project analyzes the sales performance of **7 Nestlé Malaysia e-commerce shops** using Power BI.

The dashboard was designed to provide a shop-level view of sales performance and help identify differences in **revenue contribution, basket size, conversion efficiency, product availability (ATP), and YoY growth**.

The analysis focuses on three main questions:

- How concentrated is revenue across shops?
- What drives differences in Average Basket Size?
- Is low conversion associated with product availability or potentially other factors?

> **Data Privacy Note:** The public dataset in this repository is a **synthetic version** modeled after the structure and analytical patterns of a real-world e-commerce dataset. Values and identifiers have been modified for confidentiality.

---

## Dashboard

![Shop Performance Dashboard](images/Shop%20Ranking%20Sales%20Performance%20Dashboard.png)

The dashboard includes:

- Total Net Sales
- Total Net Orders
- Total Units Sold
- Average Basket Size
- YoY Growth
- Net Order Conversion Rate
- 30-Day ATP Rate
- Interactive Shop filtering
- Tooltip analysis for Average Selling Price and Items per Order

---

## Key Business Questions

### 1. How is revenue distributed across shops?

The analysis evaluates each shop's contribution to total Net Sales to identify potential revenue concentration risk.

### 2. Why do some shops have lower basket sizes?

Average Basket Size is broken down using **Average Selling Price (ASP)** and **Items per Order** to understand whether differences are associated with product price or order quantity.

### 3. Does high product availability lead to strong conversion?

30-Day ATP Rate is compared with Net Order Conversion Rate to identify shops where high product availability does not translate into purchases.

---

## Key Insights

### 1. Revenue Concentration

The top 2 shops contributed approximately **77.7% of total sales**, while the leading shop alone accounted for approximately **63%**.

A scenario analysis showed that a **10% sales decline in the leading shop would represent approximately RM1.88M in revenue exposure**, highlighting the importance of monitoring revenue concentration.

### 2. Basket Size Diagnosis

The highest-revenue shop generated an Average Basket Size of approximately **RM63**.

Further analysis showed:

- Average Selling Price: **RM23.04**
- Items per Order: **2.75**
- Average Basket Size: **RM63.29**

This breakdown helps explain the relatively low basket value and suggests opportunities to investigate **higher-value product mix, upselling, and bundle strategies**.

### 3. High Availability but Low Conversion

One shop maintained approximately **99% product availability (ATP)** while achieving only **0.11% Net Order Conversion Rate**.

This suggests that product availability is unlikely to be the primary constraint. Further investigation should focus on factors such as:

- Pricing competitiveness
- Traffic quality
- Product listing/content
- Promotions
- Product assortment

---

## Business Recommendations

Based on the analysis:

1. **Monitor revenue concentration** and reduce dependency on the leading shops by developing growth opportunities across smaller shops.
2. **Test upselling and bundle strategies** for shops with relatively low basket value to increase revenue per order.
3. **Investigate non-inventory conversion drivers** for shops with high ATP but weak conversion, particularly pricing, traffic quality, and listing performance.

---

## Power BI Features & DAX

The dashboard uses Power BI for data modeling, visualization, and interactive analysis.

### Average Basket Size

```DAX
Avg Basket Size =
DIVIDE(
    SUM('Shop Ranking'[Net Sales(RM)]),
    SUM('Shop Ranking'[Net Orders])
)
```

### Dynamic YoY Growth

Dynamic DAX measures were used to display YoY growth when an individual shop is selected while keeping the growth indicator hidden at the overall level.

Example logic:

```DAX
Sales Growth Display =
IF(
    HASONEVALUE('Shop Ranking'[Shop Name]),
    SELECTEDVALUE('Shop Ranking'[Net Sales(RM) Growth]),
    BLANK()
)
```

Similar measures were implemented for Orders, Units Sold, and Basket Size growth.

---

## Tools & Skills

- **Power BI** — Dashboard development and interactive visualization
- **DAX** — KPI calculations and dynamic YoY growth measures
- **Excel** — Source data preparation and validation
- **Business Analysis** — Revenue concentration, basket-size diagnosis, conversion and availability analysis
- **Data Visualization** — KPI cards, ranked bar charts, slicers, conditional highlighting, and tooltips

---

## Repository Structure

```text
nestle-malaysia-sales-performance-dashboard/
│
├── README.md
├── Shop_Ranking_SYNTHETIC.xlsx
│
├── images/
│   └── Shop Ranking Sales Performance Dashboard.pdf
│   
└── Shop Ranking Sales Performance Dashboard.pbix
```

---

## Dataset

The analysis is performed at the **shop level**, covering 7 e-commerce shops and metrics including:

- Net Sales
- Net Orders
- Net Units Sold
- Average Basket Size
- Average Selling Price
- Items per Order
- Net Order Conversion Rate
- ATP Rate
- YoY Growth

The dataset published in this repository is **synthetic and intended for portfolio demonstration only**.

---

## Author

**Châu Gia Bảo**  
