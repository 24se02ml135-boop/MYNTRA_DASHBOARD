<div align="center">

# -- ! Myntra Sales Dashboard ! --
### *An Interactive Power BI Report for Orders, Revenue & Product Performance Analysis of an Online Fashion Retailer*

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Modeling-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Data Visualization](https://img.shields.io/badge/Data-Visualization-A62817?style=for-the-badge)](https://powerbi.microsoft.com/)

<br/>

> *"Numbers alone are noise — a good dashboard turns them into decisions."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🧬 Data Model](#-data-model)
- [📈 KPI Cards](#-kpi-cards)
- [🎛️ Interactive Filters](#️-interactive-filters)
- [🧩 Report Pages](#-report-pages)
- [📊 Sample Output](#-sample-output)
- [🖼️ Screenshots](#️-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [🏆 Advantages](#-advantages)
- [🔑 Key Insights](#-key-insights)
- [🚀 How to Use](#-how-to-use)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **Myntra Sales Dashboard** is an interactive **Power BI** report built on Myntra-style e-commerce data covering **180,000 orders** and **2,500 products** from **Jan 2023 to May 2025**. It brings orders, revenue, brand, category, city-tier, inventory and order-status data together, and lets the user slice the numbers by **Brand**, **Category** and **City Tier** with one click — no formulas or extra queries required.

The report contains **three pages**: a high-level **Sales Overview** with KPI cards and charts, a **Product Analysis** page for product, brand, size and order-status insights, and a **Measure Check** page that validates the month-over-month DAX measures.

This project is designed to:
- Demonstrate a practical **business intelligence workflow**: load → model → measure → visualize → interpret
- Summarize business health through **headline KPIs** (Total Orders, Total Revenue) with a **month-over-month comparison**
- Compare performance across **brands, categories, city tiers and sizes** using bar, column and donut charts
- Provide **interactive slicers** so that every visual updates together
- Offer a **Top 10 products** table and a **Measure Check** table for auditing and validation

---

## 🎯 Problem Statement

> **Objective:** Design and develop an interactive Power BI dashboard that analyzes Myntra sales data and answers key business questions — *How many orders are we getting? Which brands, categories and cities drive revenue? Where are orders being lost?*

The dashboard must show overall KPIs, break performance down by brand, category and city tier, allow filtering, and expose the underlying product-level and month-level numbers.

| 📂 Module | 📄 Type | 🔍 Description |
|-----------|---------|----------------|
| KPI Cards | Summary | Total Orders and Total Revenue with change vs previous month |
| Orders by City Tier | Donut Chart | Share of orders across Tier 1, Tier 2 and Tier 3 cities |
| Top 6 Categories | Column Chart | Six categories with the most orders |
| Top 6 Brands | Bar Chart | Six brands with the most orders |
| Product Distribution | Donut Chart | Share of the 2,500 products by category group |
| Size-Wise Inventory | Column Chart | Inventory units for XS, S, M, L and XL |
| Brand & City Tier Revenue | Bar / Column Chart | Revenue (₹ Cr) by brand and by city tier |
| Order Status | Donut Chart | Cancelled, Shipped, Returned and Delivered split |
| Top 10 Products | Table | Best products by revenue with brand, category and orders |
| Measure Check | Table | Month-wise orders, revenue and MoM growth % |
| Slicers | Filter | Brand, Category and City Tier filters |

The goal is to demonstrate **practical use of Power BI** — data modeling, DAX measures, visual design and interactivity — through one clean, easy-to-read report.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📊 **KPI Cards** | Total Orders (180,000) and Total Revenue (₹118.90 Cr) at a glance |
| 📉 **MoM Comparison** | Each KPI shows its change vs the previous month with a mini area trend line |
| 🏙️ **Orders by City Tier** | Donut chart showing the order split across Tier 1, 2 and 3 cities |
| 🗂️ **Top 6 Categories** | Column chart of the six best categories by orders |
| 🏷️ **Top 6 Brands** | Bar chart of the six best brands by orders |
| 📦 **Size-Wise Inventory** | Compares stock units across XS, S, M, L and XL |
| 💰 **Brand & Tier Revenue** | Revenue in ₹ Crore by brand and by city tier |
| 🔄 **Order Status Split** | Donut chart of Cancelled / Shipped / Returned / Delivered orders |
| 🏆 **Top 10 Products** | Table of the highest-revenue products with brand and category |
| 🎛️ **Brand, Category & City Tier Slicers** | Filter the whole Sales Overview page |
| 🧪 **Measure Check Page** | Month-wise table that validates the MoM growth measures |
| 🧭 **Page Navigation** | Sidebar buttons and a *Back to Page 1* button for easy movement |
| 🎨 **Consistent Theme** | Myntra-inspired navy & purple palette for a clean, professional look |
| 🖱️ **Cross-Filtering** | Clicking a bar or slicer value updates every related visual |

---

## 🏗️ Project Structure

```
📦 myntra-sales-dashboard/
│
├── 📄 Myntra_Dashboard.pbix          ← Power BI report file (data model + 3 report pages)
├── 🖼️ screenshots/
│   ├── Sales_Overview.png            ← Sales Overview page screenshot
│   ├── Product_Analysis.png          ← Product Analysis page screenshot
│   └── Measure_check.png             ← Measure Check page screenshot
│
└── 📄 README.md                      ← Project documentation
```

---

## 🔄 Project Workflow

```
Project Start
      │
      ▼
┌─────────────────────────────┐
│   Import Myntra Data        │  ← Load orders, products, city, date & inventory tables
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Clean & Model Data        │  ← Power Query: types, columns, relationships
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Create Measures           │  ← Orders, Revenue, Previous Month, MoM Growth %
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Design Visuals            │  ← KPI cards, charts, tables, slicers
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Add Interactivity         │  ← Brand, Category & City Tier slicers, navigation
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Validate Measures         │  ← Measure Check page: compare month-wise values
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Analyze & Interpret       │  ← Read insights from the final dashboard
└────────────┬────────────────┘
             │
             ▼
      Publish / Share Report ✅
```

---

## 🧬 Data Model

The report is built on **five tables** connected in a star-style model, with `myntra_orders_master` as the central fact table.

| Table | Role | Used In |
|-------|------|---------|
| `myntra_orders_master` | Fact table (orders, revenue, status) | KPI cards, all order & revenue visuals, measures |
| `myntra_product_catalog` | Product dimension (SKU, product, brand, category) | Brand & Category slicers, Top 10 table, Product Distribution |
| `DimCity` | City dimension (City Tier) | City Tier slicer, Orders by City Tier, City Tier Revenue |
| `DimDate` | Date dimension (Month_Year, Month_Start) | Trend lines, Measure Check table |
| `Inventory_By_Size` | Inventory per size | Size-Wise Inventory chart |

**Key Fields:**

| Field | Table | Used In |
|-------|-------|---------|
| `Brand_Name` | `myntra_product_catalog` | Brand slicer, Top 6 Brands, Brand Performance |
| `Category` | `myntra_product_catalog` | Category slicer, Top 6 Categories, Top 10 table |
| `Product_Name`, `SKU` | `myntra_product_catalog` | Top 10 Products table |
| `Order_Status` | `myntra_orders_master` | Order Status Distribution |
| `City_Tier` | `DimCity` | City Tier slicer, tier charts |
| `Month_Year`, `Month_Start` | `DimDate` | Trend lines, Measure Check |
| `Size`, `Inventory_Units` | `Inventory_By_Size` | Size-Wise Inventory |

**Key Measures:**

| Measure | Purpose |
|---------|---------|
| `Total Orders` | Count of orders |
| `Total Revenue` / `Revenue Cr` | Revenue in ₹ and in ₹ Crore |
| `Previous Month Orders` / `Previous Month Revenue` | Value of the previous month for comparison |
| `Orders MoM Growth %` / `Revenue MoM Growth %` | Month-over-month growth |
| `Orders Comparison Text` / `Orders Growth Value` / `Revenue Growth Value` | Text and values for the "vs previous month" labels |
| `Total Products` | Count of products for Product Distribution |
| `Data As Of` / `Data As Of Heading` | Dynamic "Data as of" date in the header |

**Key Concepts Used:**

| Concept | Detail |
|---------|--------|
| Star Schema | One fact table linked to date, city, product and inventory tables |
| Time Intelligence | Previous-month values and MoM growth % measures |
| Cross-Filtering | Slicers and charts filter each other automatically |
| Dynamic Labels | Measures that build "vs Mar-2025" text and the "Data as of" date |
| Multi-Page Report | Summary page + product analysis page + measure validation page |

---

## 📈 KPI Cards

> The top row of the Sales Overview page shows headline numbers that update with the slicers.

| KPI | Aggregation | Value on Dashboard | vs Previous Month |
|-----|-------------|--------------------|-------------------|
| 🛒 **Total Orders** | Count of orders | **180,000** | ▼ 4.8% |
| 💰 **Total Revenue** | Sum of revenue (₹ Crore) | **118.90 Cr** (₹1,188,952,967) | ▼ 3.2% |
| 📦 **Total Products** | Count of products | **2,500** | — |

---

## 🎛️ Interactive Filters

| Slicer | Field | Behavior |
|--------|-------|----------|
| 🏷️ **Brand** | `myntra_product_catalog[Brand_Name]` | List with *Select all* — choose one or more brands (Adidas, Campus, H&M, HRX, Levis, Nike…) |
| 🗂️ **Category** | `myntra_product_catalog[Category]` | List with *Select all* — choose one or more categories (Dresses, Face Wash, Handbags, Heels, Jeans, Kids Wear…) |
| 🏙️ **City Tier** | `DimCity[City_Tier]` | List — choose Tier 1, Tier 2 or Tier 3 |

Selecting a value in any slicer instantly refreshes the KPI cards and all charts on the Sales Overview page.

---

## 🧩 Report Pages

### 📄 Page 1 — Sales Overview

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Total Orders / Total Revenue | Card + Area Chart | `Total Orders`, `Revenue Cr`, `Month_Start` | Headline KPIs with vs-previous-month change and trend |
| **Orders by City Tier** | Donut Chart | `City_Tier` × `Total Orders` | Compare order share across city tiers |
| **Top 6 Categories by Orders** | Clustered Column | `Category` × `Total Orders` (Top 6) | Identify best-selling categories |
| **Top 6 Brands by Orders** | Clustered Bar | `Brand_Name` × `Total Orders` (Top 6) | Identify best-selling brands |
| Brand, Category, City Tier | Slicer | `Brand_Name`, `Category`, `City_Tier` | Filter the full page |

### 📄 Page 2 — Product Analysis

| Visual | Type | Fields | Purpose |
|--------|------|--------|---------|
| Total Products / Total Orders | Card | `Total Products`, `Total Orders` | Catalog and order size |
| **Product Distribution** | Donut Chart | `Product Distribution Category` × `Total Products` | Share of products by category group |
| **Size-Wise Inventory** | Clustered Column | `Size` × `Inventory_Units` | Check stock availability by size |
| **Brand Performance (Revenue)** | Clustered Bar | `Brand Performance Group` × `Revenue Cr` | Compare brand revenue in ₹ Crore |
| **City Tier Analysis (Revenue)** | Clustered Column | `City_Tier` × `Revenue Cr` | Compare revenue across city tiers |
| **Top 10 Products by Revenue** | Table | `Product_Name`, `Brand_Name`, `Category`, `Total Orders`, `Total Revenue` | Find the highest-revenue products |
| **Order Status Distribution** | Donut Chart | `Order_Status` × `Total Orders` | See delivery, shipping, return and cancellation share |

### 📄 Page 3 — Measure Check

A month-wise table used to validate the DAX measures, with these columns:

`Month_Year` · `Total Orders` · `Total Revenue` · `Previous Month Orders` · `Orders MoM Growth %` · `Previous Month Revenue` · `Revenue MoM Growth %`

The table ends with a **Total** row (180,000 orders and ₹1,188,952,967 revenue), so the user can verify the numbers behind the dashboard.

---

## 📊 Sample Output

**Sales Overview — Chart Values**

| Top 6 Categories | Orders | | Top 6 Brands | Orders | | Orders by City Tier | Share |
|---|---|---|---|---|---|---|---|
| Kids Wear | 23.9K | | Nike | 19.6K | | Tier 2 | 50.0% |
| School Shoes | 21.8K | | HRX | 18.9K | | Tier 1 | 37.5% |
| Face Wash | 15.9K | | H&M | 18.8K | | Tier 3 | 12.6% |
| Lipstick | 14.0K | | Zara | 18.3K | | | |
| Jeans | 13.2K | | US Polo | 17.9K | | | |
| Perfume | 13.1K | | Campus | 17.7K | | | |

**Product Analysis — Chart Values**

| Brand Revenue | ₹ Cr | | City Tier Revenue | ₹ Cr | | Size Inventory | Units |
|---|---|---|---|---|---|---|---|
| Others | 47.02 | | Tier 2 | 59.33 | | M | 497.4K |
| Nike | 13.32 | | Tier 1 | 44.64 | | L | 376.7K |
| Puma | 12.54 | | Tier 3 | 14.93 | | S | 372.1K |
| H&M | 12.13 | | | | | XS | 250.3K |
| Zara | 11.62 | | | | | XL | 248.9K |
| Adidas | 11.24 | | | | | | |
| Levi's | 11.02 | | | | | | |

**Order Status Distribution**

| Status | Share |
|--------|-------|
| Cancelled | 25.05% |
| Shipped | 25.00% |
| Returned | 24.97% |
| Delivered | 24.97% |

**Measure Check — Table Totals**

```
Total Orders    : 180,000
Total Revenue   : ₹ 1,188,952,967
```

**Sample Rows from Top 10 Products by Revenue**

| Product Name | Brand | Category | Orders | Revenue (₹) |
|--------------|-------|----------|--------|-------------|
| T-Shirts Product 149 | Adidas | T-Shirts | 80 | 1,101,703 |
| Jeans Product 385 | HRX | Jeans | 94 | 1,134,460 |
| School Shoes Product 25 | Nike | School Shoes | 93 | 1,167,699 |
| Heels Product 406 | Puma | Heels | 94 | 1,061,318 |
| Tops Product 102 | Roadster | Tops | 102 | 1,094,260 |
| Lipstick Product 52 | US Polo | Lipstick | 91 | 1,057,853 |

---

## 🖼️ Screenshots

**Page 1 — Sales Overview**

![Sales Overview](screenshots/Sales_Overview.png)

**Page 2 — Product Analysis**

![Product Analysis](screenshots/Product_Analysis.png)

**Page 3 — Measure Check**

![Measure Check](screenshots/Measure_check.png)

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| 📊 **Power BI Desktop** | Latest | Report building, visuals and publishing |
| 🔧 **Power Query** | Built-in | Data loading and cleaning |
| 🧮 **DAX** | Built-in | Measures, time intelligence and MoM growth |
| 📁 **Myntra Dataset** | CSV / Excel | Source orders, product, city and inventory data |
| 🎨 **Power BI Theme** | Custom | Navy & purple colour scheme |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Covers the complete Power BI workflow in a simple three-page report |
| 👀 **At-a-Glance Insights** | KPIs and charts answer the main business questions in seconds |
| 🎛️ **Interactive** | Brand, Category and City Tier slicers let users explore without any technical skill |
| 🔍 **Drill-Down Ready** | Top 10 Products table links the KPIs back to individual products |
| ✅ **Validated Measures** | The Measure Check page makes the DAX calculations easy to verify |
| 🔄 **Reusable Template** | Can be reused with any similarly shaped e-commerce dataset |
| 🎨 **Clean Design** | Consistent colours, titles and layout make the report easy to read |
| 🧬 **Star Schema Model** | Separate date, city, product and inventory tables keep the model fast and clear |

---

## 🔑 Key Insights

- **Tier 2** cities contribute the most — **50.0%** of orders and **₹59.33 Cr** of revenue — followed by Tier 1 (37.5%, ₹44.64 Cr) and Tier 3 (12.6%, ₹14.93 Cr).
- **Kids Wear (23.9K)** and **School Shoes (21.8K)** are the top two categories by orders, well ahead of Face Wash, Lipstick, Jeans and Perfume.
- Order volume is spread evenly across the top brands — **Nike (19.6K)**, **HRX (18.9K)**, **H&M (18.8K)**, **Zara (18.3K)**, **US Polo (17.9K)** and **Campus (17.7K)** — so no single brand dominates.
- In revenue, **Nike (₹13.32 Cr)** leads the named brands, followed by Puma (12.54), H&M (12.13) and Zara (11.62); the **"Others"** group together brings in **₹47.02 Cr**.
- Order status is split almost equally — **Cancelled 25.05%**, **Shipped 25.00%**, **Returned 24.97%** and **Delivered 24.97%** — so only about a quarter of orders are delivered, which is a clear area to investigate.
- **Size M** has the highest inventory (**497.4K units**), while **XL (248.9K)** and **XS (250.3K)** have the lowest stock.
- Monthly orders stay stable at around **6,000–6,700** and revenue at about **₹4.0–4.4 Cr**, with **February** showing a dip each year (e.g., −8.4% orders in Feb 2025).
- **March 2025** saw the strongest recovery, with orders up **12.3%** and revenue up **9.9%** over February.
- The last month (**May 2025**) contains only **225 orders**, because the data ends on 01-May-2025; this makes its MoM growth (−96.4%) look extreme and it should be read as a **partial month**, not a real decline.
- The dashboard's "vs Mar-2025" card compares the latest full month (April 2025) with March: orders ▼ 4.8% and revenue ▼ 3.2%.
- Overall, the project shows a complete workflow of **data loading → modeling → measure creation → visualization → business insight**, useful for practical business analysis.

---

## 🚀 How to Use

1. Download or clone this repository.
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Open `Myntra_Dashboard.pbix`.
4. Use the **Brand**, **Category** and **City Tier** slicers on the *Sales Overview* page to filter the data.
5. Use the sidebar buttons to switch to the *Product Analysis* page and explore products, brands, sizes and order status.
6. Open the *Measure Check* page to verify month-wise orders, revenue and MoM growth.
7. Click any bar in a chart to cross-filter the other visuals.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Aastha Chodvadiya

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/24se02ml135-boop/python-project)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chodvadiya-aastha-8b79a4418/)

> *"Every dashboard starts with a single question — answer it clearly, and the rest follows."*

**🎓 Role:** Junior Data Analyst | Power BI & Python Enthusiast \
**📍 Location:** India \
**🛠️ Skills:** Power BI · DAX · Power Query · Python · Pandas · Data Analysis · Data Visualization

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📊 [Power BI Official Documentation](https://learn.microsoft.com/en-us/power-bi/) — Report building, visuals and slicers
- 🧮 [DAX Guide](https://dax.guide/) — Measures and aggregation reference
- 🔧 [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/) — Data cleaning and transformation
- 🧠 [GeeksForGeeks — Power BI](https://www.geeksforgeeks.org/power-bi/) — Concept and practice reference
- 💬 [Microsoft Fabric Community](https://community.fabric.microsoft.com/) — Problem-solving support
- 📖 [Kaggle Datasets](https://www.kaggle.com/datasets) — Myntra e-commerce dataset reference

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: November 2026*

</div>
