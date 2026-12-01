# 🛒 Superstore Sales Dashboard
### 📊 Interactive Business Intelligence & Data Analytics Project

video link:- https://drive.google.com/file/d/1nrO4V1lYofgUhmq03WN6zPKsrHr-Egek/view?usp=drivesdkss

<p align="center">
  <b>Power BI Dashboard Project</b><br>
  Sales • Profit • Quantity • Discount • Category • Region
</p>

---

## 👨‍🎓 Project & Student Details

| Detail | Information |
|---|---|
| **Project Title** | Superstore Sales Dashboard |
| **Created By** | **Vishvas Solanki** |
| **Guided By** | **Girsh Sir Gondiya** |
| **Academic Programme** | B.Com – First Year (FY) |
| **Project Type** | Data Analytics & Business Intelligence |
| **Main Tool** | Microsoft Power BI |
| **Project File** | `superstore sales dashbord.pbix` |

---

## 📌 About the Project

The **Superstore Sales Dashboard** is an interactive Power BI report designed to present key business information in a clear and visual format. It helps users explore sales performance, profit, quantity, discount, product categories, sub-categories and regional performance.

The dashboard brings important business indicators together so that users can quickly understand performance and explore the report using interactive filters.

### 🎯 Project Objectives

- 📈 Analyse overall sales performance.
- 💰 Understand total profit generated.
- 📦 Review the quantity of products sold.
- 🏷️ Understand the average discount.
- 🛍️ Compare sales across product categories.
- 🌍 Compare profit across regions.
- 🔎 Use slicers to explore selected categories and regions.
- 📊 Present business information in an easy-to-understand dashboard.

---

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard creation and visualization |
| Power Query Editor | Data preparation and transformation workflow |
| Power BI Data Model | Organising data for report visuals |
| DAX / Visual Aggregations | Summarising values in report visuals |
| Markdown | Project documentation |

---

## 🗂️ Dataset Overview

The report uses one model table:

**Table Name:** `Sample - Superstore (2)`

The following fields are directly visible in the dashboard's visual definitions and page filter.

| Sr. No. | Dataset Field | Data Role in Dashboard | Usage |
|---:|---|---|---|
| 1 | `Category` | Categorical | Category slicer and sales-by-category chart |
| 2 | `Sub Category` | Categorical | Sub-category field in the table visual |
| 3 | `Region` | Categorical | Region slicer and profit-by-region chart |
| 4 | `Sales` | Numeric | Total Sales KPI and category-wise sales |
| 5 | `Profit` | Numeric | Total Profit KPI and region-wise profit |
| 6 | `Quantity` | Numeric | Total Quantity KPI |
| 7 | `Discount` | Numeric | Average Discount KPI |
| 8 | `Ship Mode` | Categorical | Page-level filter; set to Standard Class |

> **Dataset transparency:** The PBIX report metadata confirms the table name and the fields listed above. It does not expose a complete source-file schema or a readable Power Query (M) transformation script in the inspected report package. Therefore, this README documents the fields and filter confirmed by the dashboard; it does not claim that these are every column in the original source dataset.

---

## 🔄 Data Transformation & Preparation

Data preparation is an important stage in a Power BI project. The report package confirms the following report-level setup:

| Sr. No. | Transformation / Setup | Confirmed Details |
|---:|---|---|
| 1 | Model table | `Sample - Superstore (2)` |
| 2 | Category field | Used for category analysis and slicer |
| 3 | Sub-category field | Used in table visual |
| 4 | Region field | Used for regional analysis and slicer |
| 5 | Numeric fields | Sales, Profit, Quantity and Discount |
| 6 | Page-level filter | `Ship Mode` is filtered to `Standard Class` |
| 7 | Sales aggregation | Sum of Sales |
| 8 | Profit aggregation | Sum of Profit |
| 9 | Quantity aggregation | Sum of Quantity |
| 10 | Discount aggregation | Average of Discount |

### 🧹 Transformation Notes

- The dashboard uses the `Sample - Superstore (2)` model table.
- `Sales`, `Profit` and `Quantity` are summarised using **Sum** in their KPI visuals.
- `Discount` is summarised using **Average** in its KPI visual.
- The report page has a `Ship Mode = Standard Class` filter applied.
- Category and Region are used as interactive slicers.
- The exact Power Query steps (such as removed columns, changed data types, replaced values, removed duplicates, null handling or calculated columns) are **not verifiable from the inspected PBIX metadata**. They are intentionally not presented as completed transformations.

---

## 📊 Dashboard Features & Visualizations

| Dashboard Component | Field(s) | Analysis / Function |
|---|---|---|
| 💵 Sales KPI Card | `Sales` | Displays Sum of Sales |
| 💰 Profit KPI Card | `Profit` | Displays Sum of Profit |
| 📦 Quantity KPI Card | `Quantity` | Displays Sum of Quantity |
| 🏷️ Discount KPI Card | `Discount` | Displays Average of Discount |
| 📊 Sales by Category | `Category`, `Sales` | Compares sales across categories |
| 🌎 Profit by Region | `Region`, `Profit` | Compares profit across regions |
| 📋 Sub-Category Table | `Sub Category` | Displays sub-category information |
| 🎛️ Region Slicer | `Region` | Filters report data by region |
| 🎛️ Category Slicer | `Category` | Filters report data by category |

### 🔍 Report Filter

The report page has this filter applied:

| Filter Field | Selected Value |
|---|---|
| Ship Mode | Standard Class |

**Important:** The dashboard's page-level filter is set to Standard Class. Interpret the displayed results with this filter in mind.

---

## 📈 Key Business Questions

This dashboard can help explore questions such as:

1. What is the total sales value?
2. What is the total profit?
3. How many units have been sold?
4. What is the average discount?
5. Which product category contributes more sales?
6. How does profit vary across regions?
7. How do the visuals change when a different Region or Category is selected?

---

## 🧭 How to Use the Dashboard

1. Open `superstore sales dashbord.pbix` in **Microsoft Power BI Desktop**.
2. Allow the report to load.
3. Review the four KPI cards: Sales, Profit, Quantity and Discount.
4. Use the **Region** slicer to explore regional results.
5. Use the **Category** slicer to explore category-wise results.
6. Review the Sales by Category and Profit by Region charts.
7. Check the Sub-Category table.
8. Keep in mind that the page-level Ship Mode filter is set to **Standard Class**.

---

## 💡 Business Benefits

- 📊 Makes important sales information easier to understand.
- 💰 Supports profit-performance analysis.
- 🌍 Helps compare regional performance.
- 🛍️ Supports category-level exploration.
- 🎯 Makes interactive filtering simple.
- 📌 Presents key business indicators in one report.

---

## 📁 Project File Structure

```text
Superstore-Sales-Dashboard/
│
├── superstore sales dashbord.pbix
└── README.md
```

---

## ⚠️ Notes & Limitations

- This documentation is based on the supplied PBIX report structure and visual definitions.
- The report contains one model table named `Sample - Superstore (2)`.
- The exact original dataset file, full row-level records, complete model schema and Power Query M script were not available as readable content in the inspected package.
- No sales, profit, quantity or discount totals have been invented or stated in this README.
- The dashboard page filter `Ship Mode = Standard Class` should be considered when interpreting results.

---

## 🙏 Acknowledgement

I would like to express my sincere gratitude to **Girsh Sir Gondiya** for his valuable guidance, support and encouragement throughout this project.

I am also thankful for the opportunity to learn practical data analysis and dashboard development using Microsoft Power BI as part of my **B.Com First Year** learning journey.

---

## 👨‍💻 Created By

**Vishvas Solanki**  
🎓 B.Com FY Student  
📊 Power BI Dashboard Project

**Guided By:** Girsh Sir Gondiya

---

<p align="center">
  ⭐ <b>Thank You for Visiting This Project!</b> ⭐<br>
  <i>Turning Data into Insights with Power BI.</i>
</p>
