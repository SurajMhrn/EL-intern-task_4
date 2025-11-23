# Sales Performance Dashboard: Executive Review

## 📌 Project Overview

This project provides an interactive Business Intelligence (BI) dashboard tailored for executive-level review of global sales performance. It serves as a **single source of truth** for financial insights, enabling strategic and data-driven decision‑making.

## 📂 Deliverables

### 1. **Interactive Dashboard (.pbix)**

* Single-page Power BI dashboard
* Incorporates filters, KPIs, time-series insights, and product/geographic breakdowns
* **Status:** ✔️ Completed

### 2. **Executive Summary (.pptx)**

* 5‑slide concise presentation
* Summarizes performance, insights, and strategic recommendations
* **Status:** ✔️ Completed

## 🛠 Technology Stack

* **Data Source:** `sales_data_sample.csv`
* **BI Tool:** Power BI
* **Language:** DAX for all calculated measures and KPIs

## 📊 Key Performance Indicators (KPIs)

The dashboard includes the following DAX-driven metrics:

* **Total Sales** – Aggregated revenue
* **Total Proxy Profit** – `Sales − (Quantity Ordered × Price Each)` (proxy due to missing COGS)
* **Order Count** – Unique order IDs
* **YoY Sales Growth** – Year-over-Year % change in sales

## 🖥 Dashboard Layout & Interactivity

### **Left Sidebar**

* Slicers for **Year**, **Product Line**, **Country**

### **Top Section: KPI Cards**

* Total Sales
* Proxy Profit
* Order Count
* YoY Growth

### **Center Section: Time-Series Line Chart**

* Tracks Sales & Profit trends
* Hierarchical drill-down: **Year → Quarter → Month**

### **Additional Visuals**

* **Top N Products** – Bar chart
* **Geographic Sales Density** – Filled map
* **Customer Segmentation** – Donut chart

## 📝 Executive Summary Highlights

### **1. Overall Performance**

* **Total Sales:** $10.02M
* **Proxy Profit Margin:** 31.5%
* **Recommendation:** Prioritize top-performing products & high-value geographies.

### **2. Product Insights**

* **Classic Cars = 33.9% of total sales**
* **Recommendation:** Target Small Deal customers and convert to Medium Deals using volume-based offers.

### **3. Geographic Insights**

* **USA:** 33.8% of total sales (dominant market)
* **Germany:** 15% YoY growth (high momentum)
* **France:** Sales decline observed → strategy reassessment needed

### **4. Future Considerations**

* Strong **Q4 sales spike** and **Q1 drop** indicate seasonality
* Need a deeper analysis of **Order Status** to reduce Cancelled/On Hold orders

## 📁 Repository Structure

```
📦 Sales-Dashboard-Project
 ┣ 📄 sales_data_sample.csv
 ┣ 📄 Sales_Performance.pbix
 ┣ 📄 Executive_Summary.pptx
 ┗ 📄 README.md
```

## 🚀 How to Use

1. Open the `.pbix` file in Microsoft Power BI Desktop.
2. Interact with slicers to filter performance by year, geography, or product line.
3. View time-series and product/category insights.
4. Refer to the Executive Summary slides for high-level recommendations.

## 📞 Contact

For queries or collaboration, feel free to reach out.

---

✨ *This project is designed to simplify decision-making and provide actionable insights at a glance.*
