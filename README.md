# E-Commerce Sales Dashboard (Power BI)

Ek interactive Power BI dashboard jo US e-commerce sales data (2015–2018) ko visualize karta hai. Is dashboard se sales trends, customer segments, product categories aur regional performance analyze ki ja sakti hai.

---

## Dashboard Preview

![Dashboard Preview](e-commerce%20dashboard/Screenshot%202025-11-14%20113555%201.jpg)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Dataset Details](#dataset-details)
- [Dashboard Features](#dashboard-features)
- [How to Open](#how-to-open)
- [Key Insights](#key-insights)

---

## Project Overview

Yeh project ek business intelligence dashboard hai jo superstore ke sales data par based hai. Isme orders, customers, products aur regions ka detailed analysis Power BI ke through present kiya gaya hai.

**Time Period:** 2015 – 2018  
**Country:** United States  
**Tool:** Microsoft Power BI  

---

## Project Structure

```
e-commerce-dashboard/
│
└── e-commerce dashboard/
    ├── e_commerce.pbix                      # Power BI Dashboard file
    ├── train.csv                            # Raw sales dataset
    └── Screenshot 2025-11-14 113555 1.jpg  # Dashboard preview image
```

---

## Dataset Details

**File:** `train.csv`  
**Total Columns:** 18

| Column | Description |
|--------|-------------|
| Row ID | Unique row identifier |
| Order ID | Order ka unique ID |
| Order Date | Order place hone ki date |
| Ship Date | Shipping date |
| Ship Mode | Shipping type (First Class, Second Class, Standard Class) |
| Customer ID | Customer ka unique ID |
| Customer Name | Customer ka naam |
| Segment | Customer segment (Consumer, Corporate, Home Office) |
| Country | Desh (United States) |
| City | Shehar |
| State | State |
| Postal Code | ZIP code |
| Region | Region (West, East, Central, South) |
| Product ID | Product ka unique ID |
| Category | Product category (Furniture, Office Supplies, Technology) |
| Sub-Category | Product sub-category (Chairs, Phones, Binders, etc.) |
| Product Name | Product ka poora naam |
| Sales | Sale amount (USD) |

### Product Categories

| Category | Sub-Categories |
|----------|---------------|
| Furniture | Bookcases, Chairs, Furnishings, Tables |
| Office Supplies | Appliances, Art, Binders, Envelopes, Labels, Paper, Storage |
| Technology | Accessories, Machines, Phones, Copiers |

### Customer Segments

- **Consumer** — Individual customers
- **Corporate** — Business clients
- **Home Office** — Work-from-home professionals

### Regions Covered

- **West** — California, Washington, Utah, etc.
- **East** — New York, Pennsylvania, Delaware, etc.
- **Central** — Texas, Illinois, Minnesota, etc.
- **South** — Florida, Kentucky, North Carolina, etc.

---

## Dashboard Features

Power BI dashboard (`e_commerce.pbix`) mein yeh visuals hain:

- **KPI Cards** — Total Sales, Total Orders, Average Order Value, Total Customers
- **Sales Trend Chart** — Year-wise aur month-wise sales performance (2015–2018)
- **Category Breakdown** — Furniture vs Office Supplies vs Technology ka comparison
- **Regional Map** — State aur region level par sales distribution
- **Segment Analysis** — Consumer, Corporate, Home Office ka contribution
- **Top Products** — Best selling products by revenue
- **Shipping Mode Analysis** — Kitne orders kis shipping mode se gaye
- **Filters/Slicers** — Year, Region, Category, Segment ke hisaab se data filter karo

---

## How to Open

### Requirements

- **Microsoft Power BI Desktop** (free download):  
  https://powerbi.microsoft.com/desktop/

### Steps

1. Is repo ko clone karo:
   ```bash
   git clone https://github.com/riteshpatial/e-commerce-dashboard
   ```

2. `e-commerce dashboard/` folder mein jao

3. `e_commerce.pbix` file ko Power BI Desktop mein open karo

4. Dashboard load hoga — slicers use karke filter karo

> **Note:** Agar data nahi dikh raha toh "Refresh" button dabao aur `train.csv` ka path check karo.

---

## Key Insights (Sample Data se)

- **Technology** category mein sabse zyada high-value orders hain (Phones, Accessories)
- **Furniture** mein single order value sabse high hai (e.g., Bookcases — $3000+)
- **Standard Class** shipping sabse zyada use ki jaati hai
- **West region** (California) mein orders ki density sabse zyada hai
- **Corporate** segment mein bulk orders aate hain

---

## Author

- GitHub: [riteshpatial](https://github.com/riteshpatial)
