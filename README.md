# Nestlé Malaysia E-commerce Sales Performance Dashboard

## Project Overview

This project analyzes the e-commerce sales performance of **Nestlé Malaysia** using Power BI across multiple business dimensions.

The dashboard currently includes:

- **Shop Performance**
- **Brand Performance**

The project focuses on understanding differences in **revenue contribution, YoY growth, basket size, conversion efficiency, product availability, and brand portfolio positioning**.

> **Data Privacy Note:**  
> The public datasets in this repository are **synthetic versions** modeled after the structure and analytical patterns of real-world e-commerce data. Values and identifiers have been modified for confidentiality.

---

## Dashboard Overview

### 1. Shop Performance Dashboard

![Shop Performance Dashboard](images/Shop%20Ranking%20Sales%20Performance%20Dashboard.png)

The Shop Performance dashboard provides a shop-level view of performance across Nestlé Malaysia e-commerce shops.

It includes:

- Total Net Sales
- Total Net Orders
- Total Units Sold
- Average Basket Size
- YoY Growth
- Net Order Conversion Rate
- 30-Day ATP Rate
- Interactive shop filtering
- Tooltip analysis for Average Selling Price and Items per Order

### 2. Brand Performance Dashboard

![Brand Performance Dashboard](images/brand_ranking_dashboard.png)

The Brand Performance dashboard evaluates the performance of Nestlé brands using:

- Total Net Sales
- Total Net Orders
- Active Brands
- Growing Brands
- Net Sales by Brand
- YoY Net Sales Growth by Brand
- Brand Performance Matrix
- Interactive brand filtering
- Sales Contribution % tooltip

The Brand Performance Matrix combines **Net Sales** and **YoY Sales Growth** to classify brands into:

- **Leaders** — High Sales, Positive Growth
- **Emerging** — Lower Sales, Positive Growth
- **Watch** — Lower Sales, Negative Growth
- **At Risk** — High Sales, Negative Growth

---

## Key Business Questions

### Shop Performance

1. How is revenue distributed across shops?
2. What drives differences in Average Basket Size?
3. Does high product availability translate into strong conversion?

### Brand Performance

1. Which brands are the main revenue contributors?
2. Which important brands are declining and may require attention?
3. Which brands are positioned as Leaders, Emerging, Watch, or At Risk?

---

## Key Insights

### Shop Performance

#### 1. Revenue Concentration

The top 2 shops contributed approximately **77.7% of total sales**, while the leading shop alone accounted for approximately **63%**.

A scenario analysis showed that a **10% sales decline in the leading shop would represent approximately RM1.88M in revenue exposure**, highlighting the importance of monitoring revenue concentration.

#### 2. Basket Size Diagnosis

The highest-revenue shop generated an Average Basket Size of approximately **RM63**.

Further analysis showed:

- Average Selling Price: **RM23.04**
- Items per Order: **2.75**
- Average Basket Size: **RM63.29**

This breakdown suggests opportunities to investigate:

- Higher-value product mix
- Upselling
- Cross-selling
- Bundle strategies

#### 3. High Availability but Low Conversion

One shop maintained approximately **99% product availability (ATP)** while achieving only **0.11% Net Order Conversion Rate**.

This suggests that product availability is unlikely to be the primary constraint.

Further investigation should focus on:

- Pricing competitiveness
- Traffic quality
- Product listing/content
- Promotions
- Product assortment

---

### Brand Performance

#### 1. Revenue Concentration by Brand

Nestlé, Nescafé, and Milo are the largest revenue contributors in the portfolio, with a significant gap between these brands and the remaining portfolio.

The Net Sales by Brand chart also includes **Sales Contribution %** in the tooltip to show each brand's share of total portfolio revenue.

#### 2. Core Brand Risk

Nescafé remains one of the largest revenue contributors but recorded approximately **-22.5% YoY Net Sales Growth**, making it an important brand to monitor.

Maggi also recorded negative YoY growth, while Purina remained broadly flat.

#### 3. Brand Portfolio Positioning

The Brand Performance Matrix highlights different portfolio positions:

- **Nestlé and Milo** combine high sales with positive growth and are positioned as **Leaders**.
- **Nescafé** combines high sales with negative growth and is positioned as **At Risk**.
- **Friskies and Kit Kat** show strong YoY growth from smaller sales bases and are positioned as **Emerging** brands.
- **Maggi** falls into the **Watch** segment due to lower sales and negative growth.

---

## Business Recommendations

### Shop-Level Recommendations

1. **Monitor revenue concentration** and reduce excessive dependency on the leading shops by developing growth opportunities across smaller shops.
2. **Test upselling, cross-selling, and bundle strategies** for shops with relatively low basket value.
3. **Investigate non-inventory conversion drivers** for shops with high ATP but weak conversion, particularly pricing, traffic quality, listing quality, promotions, and assortment.

### Brand-Level Recommendations

1. **Investigate the drivers behind Nescafé's negative YoY sales growth**, given its importance to the portfolio.
2. **Continue supporting strong-performing brands such as Nestlé and Milo**, which combine scale with positive growth.
3. **Monitor and evaluate smaller fast-growing brands such as Friskies and Kit Kat** for potential scaling opportunities.
4. **Review Watch-segment brands such as Maggi** before increasing commercial investment.

---

## Tools & Skills

- **Power BI** — Dashboard development and interactive visualization
- **DAX** — KPI calculations and analytical measures
- **Excel** — Source data preparation and validation
- **Business Analysis** — Revenue concentration, basket-size diagnosis, growth analysis, conversion analysis, and brand portfolio positioning
- **Data Visualization** — KPI cards, ranked bar charts, scatter plots, slicers, conditional formatting, tooltips, and performance matrices

---

## Author

**Châu Gia Bảo**  
