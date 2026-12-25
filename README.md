# 🛒 Retail Sales Analysis Dashboard – 2025

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Data_Modeling-Star_Schema-8B1A1A?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Retail_Analytics-B93A3A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge)

An interactive **Power BI** dashboard that analyzes retail performance for 2025 — sales, profit, orders and customers — across product categories, customer regions and store types, with year-over-year (YoY) comparison. The report is built on a **star-schema data model** (one fact table and four dimension tables).

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Objectives](#-business-objectives)
- [Tools & Technologies](#-tools--technologies)
- [Dashboard Preview](#-dashboard-preview)
- [Dashboard Features](#-dashboard-features)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Data Model Description](#-data-model-description)
- [Business Insights](#-business-insights)
- [Skills Demonstrated](#-skills-demonstrated)
- [Repository Structure](#-repository-structure)
- [How to Access the Project](#-how-to-access-the-project)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📌 Project Overview

This project presents a one-page executive overview of retail sales performance in Egypt (the dashboard subtitle indicates **EGP**). Users can filter the report by **year** (2023, 2024, 2025), **product category** and **customer region** to explore how sales and profit change across segments of the business.

The dashboard compares current-year sales with the previous year (**Sales LY**) and reports **YoY %** growth by region, helping stakeholders quickly see where the business is growing and where revenue is concentrated.

| Item | Details |
|------|---------|
| **Project type** | Business Intelligence / Data Visualization |
| **Domain** | Retail Sales Analytics |
| **Report view shown** | Year 2025 (slicer also offers 2023 and 2024) |
| **Tool** | Microsoft Power BI |
| **Dataset source** | *Not provided* |

---

## 🎯 Business Objectives

- Monitor overall retail performance through headline KPIs (sales, profit, margin, orders, average order value, customers).
- Track the **monthly sales trend** and compare it with the previous year.
- Identify which **product categories** drive the most revenue.
- Compare **customer regions** by sales, profit, profit margin and YoY growth.
- Understand the **sales mix by store type** (Online, Hypermarket, Street, Mall).
- Provide an interactive, filterable view so users can explore the data themselves.

---

## 🛠 Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Data modeling, measures, report design and visualization |
| **Star Schema Modeling** | Fact table connected to four dimension tables |
| **GitHub** | Version control and portfolio hosting |

> The source data, any data-preparation steps and the measure formulas are not shown in the screenshots, so they are not documented here.

---

## 🖼 Dashboard Preview

<img width="701" height="339" alt="لقطة شاشة 2026-12-07 223231" src="https://github.com/user-attachments/assets/36e76950-3619-46af-ae7a-2a2706444959" />


---

## ✨ Dashboard Features

### Slicers & Filters
| Slicer | Options |
|--------|---------|
| **Year** | 2023, 2024, 2025 |
| **Category** | Electronics, Fashion, Furniture, Grocery, Home Appliances (+ Select all) |
| **Customer Region** | Alexandria & Coast, Canal, Delta, Greater Cairo, Upper Egypt (+ Select all) |
| **Reset button** | Button on the left panel to reset the selections |

### Visualizations
| Visual | Description |
|--------|-------------|
| **KPI cards (6)** | Total sales, Total profit, Profit %, Orders, Avg Order Value, Customer |
| **Line chart** – *Total sales and Sales LY by date hierarchy* | Monthly sales (Jan–Dec) compared with the previous year's sales (dotted line) |
| **Bar chart** – *Total sales by Category* | Revenue ranking of the five product categories |
| **Matrix** – *by CustomerRegion* | Total sales, Profit, profit % and YoY % per region, with a Total row and expandable rows |
| **Donut chart** – *Total sales by StoreType* | Share of sales by Online, Hypermarket, Street and Mall |

---

## 📊 Key Performance Indicators (KPIs)

Values shown for the **2025** view with no category or region filter:

| KPI | Value |
|-----|-------|
| **Total Sales** | 4,545M |
| **Total Profit** | 1.08bn |
| **Profit %** | 24% |
| **Orders** | 385K |
| **Average Order Value** | 11.80K |
| **Customers** | 20K |
| **Overall YoY Growth** | 15.99% |

### Sales by Category (2025)
| Category | Total Sales |
|----------|-------------|
| Electronics | 2,327M |
| Home Appliances | 951M |
| Fashion | 709M |
| Furniture | 516M |
| Grocery | 41M |

### Performance by Customer Region (2025)
| Region | Total Sales | Profit | Profit % | YoY % |
|--------|-------------|--------|----------|-------|
| Alexandria & Coast | 860M | 206M | 24% | 16.42% |
| Canal | 369M | 87M | 24% | 17.15% |
| Delta | 1,040M | 248M | 24% | 16.59% |
| Greater Cairo | 1,554M | 370M | 24% | 14.97% |
| Upper Egypt | 721M | 173M | 24% | 16.23% |
| **Total** | **4,545M** | **1,084M** | **24%** | **15.99%** |

### Sales Share by Store Type (2025)
| Store Type | Share of Sales |
|------------|----------------|
| Online | 30.75% |
| Hypermarket | 28.47% |
| Street | 20.42% |
| Mall | 20.36% |

---

## 🧩 Data Model Description

The model follows a **star schema**: one central **fact table** connected to four **dimension tables** through one-to-many (1:*) relationships.

<img width="415" height="315" alt="لقطة شاشة 2026-12-07 221537" src="https://github.com/user-attachments/assets/76517ac1-3db8-4f39-ad71-c4edeeb153c0" />


### Tables

| Table | Type | Columns (as visible in the model view) |
|-------|------|----------------------------------------|
| **fact table** | Fact | CustomerID, Discount, OrderDate, OrderID, PaymentMethod, ProductID, Profit, Quantity, SalesAmount, ShipDate, ShipMode, StoreID, TotalCost, UnitPrice |
| **Dim customer** | Dimension | AgeGroup, CustomerCity, CustomerGovernorate, CustomerID, CustomerName, CustomerRegion, Gender, Segment |
| **Dim store** | Dimension | OrderID, StoreCity, StoreGovernorate, StoreID, StoreName, StoreRegion, StoreType |
| **Dim Product** | Dimension | Brand, Category, ListPrice, ProductID, ProductName, Subcategory, UnitCost |
| **Dim Date** | Dimension | Date, DayName, DayNumber, DayOfWeek, DaysInMonth, MonthEnd, MonthName, MonthNameShort, MonthNumber, MonthStart, Quarter, QuarterName *(list may continue beyond what is visible)* |

### Relationships

| From (One) | To (Many) | Notes |
|------------|-----------|-------|
| Dim customer | fact table | One-to-many |
| Dim store | fact table | One-to-many, cross-filter direction shown as both |
| Dim Product | fact table | One-to-many |
| Dim Date | fact table | Two one-to-many relationships: one active and one inactive (dotted line) |

> The exact columns used in each relationship are not visible in the screenshot.

---

## 💡 Business Insights

The observations below are read or calculated directly from the values displayed on the 2025 dashboard. The reasons behind these patterns are **not provided** in the project data.

- **Electronics is the largest category**, contributing 2,327M of 4,545M total sales (≈ 51%), while **Grocery is the smallest** at 41M (≈ 1%).
- **Greater Cairo is the largest region** by sales (1,554M, ≈ 34% of total), followed by Delta (1,040M) and Alexandria & Coast (860M).
- **Profit margin is 24% in every region**, so profit differences between regions follow sales volume.
- **All regions grew year over year**, with YoY between 14.97% (Greater Cairo) and 17.15% (Canal); overall growth is 15.99%.
- **Monthly sales rise sharply at the end of the year**: from 373M in October to 538M in November and 562M in December, versus roughly 310M–364M in January–September. The previous-year line shows a smaller increase over the same period.
- **Online is the largest store type** at 30.75% of sales, though the four store types are fairly balanced (20%–31%).

---

## 🎓 Skills Demonstrated

- Dashboard design and layout for an executive overview
- KPI selection and presentation
- Interactive reporting with slicers and a reset control
- Star-schema data modeling (fact and dimension tables, one-to-many relationships)
- Date-dimension modeling, including active and inactive relationships
- Year-over-year comparison (Sales LY and YoY %)
- Multi-dimensional analysis by category, region and store type
- Data storytelling for business stakeholders

---

## 📁 Repository Structure

```
retail-sales-analysis-power-bi-dashboard/
├── README.md
├── Dashboard/
│   └── Retail_Sales_Analysis_Dashboard.pbix
└── Screenshots/
    ├── dashboard.png
    └── data_model.png
```

---

## 🚀 How to Access the Project

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/mahmoudzine20-cpu/retail-sales-analysis-power-bi-dashboard.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Open `Dashboard/Retail_Sales_Analysis_Dashboard.pbix`.
4. Use the **Year**, **Category** and **Customer Region** slicers to explore the report, and the reset button to clear selections.

Static previews are available in the `Screenshots/` folder.

---

## 🔮 Future Improvements

- Add a **customer analysis page** using fields already in the model (Segment, AgeGroup, Gender).
- Add a **product analysis page** (Brand, Subcategory, ListPrice vs. UnitCost).
- Add **operational views** using PaymentMethod and ShipMode.
- Add **drill-through pages** and **tooltips** for region and category details.
- Add a **target vs. actual** KPI comparison.
- Use a single, consistent **currency label** across all visuals.
- Publish the report to **Power BI Service** with a shareable link.
- Document the data source, measure formulas and a data dictionary.

---

## 👤 Author

**[mahmoud zain]** – Aspiring Data Analyst
🔗 [LinkedIn](https://www.linkedin.com/in/mahmoud-zine-2003b638b/) · 💻 [GitHub](https://github.com/mahmoudzine20-cpu)

⭐ If you found this project useful, feel free to star the repository.
