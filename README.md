# Restaurant Analytics & Profitability Dashboard | Power BI

### Author
Vijet Kharvi

## Project Highlights

- Analyzed **1,500+ restaurant transactions** and built a profitability-focused analytics solution.
- Performed **data cleaning and transformation in Power Query**, removing duplicate records and validating data quality.
- Developed **18 DAX measures** covering revenue, costs, margins, refunds, cancellations, delivery performance, and customer satisfaction.
- Built a **Calendar dimension** for time-intelligence analysis across 18 months.
- Designed **3 interactive dashboard pages** for Executive Overview, Profitability Investigation, and Menu & Operations Analysis.
- Identified channel-level profitability differences and menu-level profit drivers using contribution margin analysis.

---

## Business Problem

Restaurant management needed a centralized reporting solution to answer key business questions:

- Which ordering channels generate the highest profit?
- Which menu categories and items contribute most to profitability?
- How do discounts and refunds affect revenue?
- What drives contribution margin?
- How do customer ratings vary across channels?
- Which operational metrics influence business performance?

The objective was to convert raw transaction data into actionable business insights for decision-making.

---

## Dataset Overview

**Scope:** 1,500 Raw Records → 1,490 Clean Orders

### Coverage

- Cities: Bengaluru, Chennai, Hyderabad, Pune
- Ordering Channels: Dine-in, Direct, Swiggy, Zomato
- Timeline: January 2025 – June 2026

### Key Attributes

- Order Information
- Customer Information
- Menu Categories & Food Items
- Revenue & Cost Data
- Delivery Performance
- Customer Ratings

---

## Data Preparation

Data cleaning and transformation were performed using Power Query.

### Key Transformations

- Removed duplicate Order IDs
- Standardized data types
- Replaced invalid values
- Created custom business columns
- Validated financial metrics
- Built delivery-status and rating-status classifications
- Prepared data for KPI calculations

### Additional Modeling

- Custom Calendar Table
- Profit Bridge Table
- Star-Schema-Inspired Data Model

---

## KPI Framework

### Revenue Metrics

- Orders
- Total Order Value
- Total Discount
- Total Refund
- Net Revenue

### Cost Metrics

- Platform Commission
- Food Cost
- Packaging Cost
- Variable Cost

### Profitability Metrics

- Contribution Profit
- Contribution Margin

### Customer & Operations Metrics

- Average Order Value
- Average Delivery Time
- Average Rating
- Delivered Orders
- Refund Rate
- Cancellation Rate
- Discount Rate

---

## Dashboard Pages

### Executive Overview

<img width="1320" height="735" alt="Executive Overview Dashboard" src="https://github.com/user-attachments/assets/02abc68d-28a6-4faf-830c-cfed86393737" />


Provides a high-level view of restaurant performance.

Key KPIs:

- Total Orders: 1,490
- Net Revenue: ₹4.64 Lakhs
- Contribution Profit: ₹91K
- Contribution Margin: 19.62%

Key Visuals:

- Monthly Order Trends
- Revenue vs Variable Cost
- Profit Trends
- Channel Profitability

---

### Profitability Investigation

<img width="1317" height="733" alt="Profitability Investigation" src="https://github.com/user-attachments/assets/0171fd03-b329-486e-a9f3-879a95314c8c" />


Focused on identifying drivers of profit and margin.

Key Visuals:

- Profit Bridge Waterfall Analysis
- Contribution Margin by Channel
- Category Profitability Analysis
- Monthly Margin Trends

---

### Menu & Operations Analysis

<img width="1316" height="717" alt="Menu   Operation" src="https://github.com/user-attachments/assets/8f741a1f-d9b2-4d02-a6a4-7d82cb75b701" />


Focused on product performance and customer experience.

Key Visuals:

- Top Foods by Profit
- Top Foods by Orders
- Ratings by Channel
- Order Status Distribution
- Operations Performance Metrics

---

## Key Business Insights

### Channel Profitability

- Dine-in generated the highest contribution margin (46.69%).
- Direct orders delivered stronger profitability than aggregator platforms.
- Swiggy and Zomato drove volume but produced lower margins due to commissions and operating costs.

### Financial Performance

- Revenue growth did not always translate into profit growth.
- Discounts, refunds, and variable costs significantly impacted contribution profit.

### Menu Performance

- High-selling products were not always the most profitable.
- Premium menu items generated stronger contribution profit than some high-volume items.

### Customer Experience

- Dine-in achieved the highest customer ratings.
- Delivery channels experienced lower ratings and higher operational challenges.

---

## Business Recommendations

### Improve Channel Mix

Encourage Dine-in and Direct ordering channels to improve overall profitability.

### Optimize Discount Strategy

Use targeted promotions instead of broad discounting to protect margins.

### Promote High-Profit Menu Items

Increase visibility of menu items with strong contribution profit.

### Control Variable Costs

Monitor packaging costs, commissions, and food costs to improve margins.

### Enhance Customer Experience

Improve delivery efficiency and service quality to increase customer satisfaction.

---

## Tools & Technologies

- Power BI
- Power Query (M)
- DAX
- Excel

---

## Skills Demonstrated

- Data Cleaning & Transformation
- Data Modeling
- DAX Development
- Time Intelligence
- KPI Design
- Profitability Analysis
- Business Intelligence
- Dashboard Development
- Data Storytelling

---

## Project Outcome

Developed an end-to-end Power BI solution that transformed restaurant transaction data into a business intelligence platform capable of tracking profitability, operational efficiency, menu performance, customer satisfaction, and strategic growth opportunities.
