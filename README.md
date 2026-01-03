# 🥛 Dairy Inventory Analysis – Power BI Dashboard

## 📌 Project Overview
This project presents an **interactive Power BI dashboard** built on a dairy inventory dataset to analyze **stock levels, product performance, expiry trends, and risk areas**.  
The dashboard helps stakeholders **monitor inventory health**, **reduce wastage**, and **make data-driven stocking decisions**.

The project focuses on **inventory analytics**, **expiry management**, and **operational insights** using **DAX measures** and **Power BI visuals**.

---

## 📂 Repository Structure
📁 Dairy-Inventory-PowerBI
│── Dairy.pbix # Power BI dashboard file
│── dairy_dataset.csv # Raw dataset used in the report
│── README.md # Project documentation


---

## 📊 Dataset Description
The dataset contains structured information related to dairy products, including:

- Product details (category, type)
- Quantity in stock (liters / kg)
- Manufacturing date
- Expiration date
- Supplier and pricing information
- Stock status indicators

> The dataset primarily contains records from **2020 and nearby years**, so expiry analysis is performed with contextual assumptions rather than real-time expiry alerts.

---

## 📈 Dashboard Pages & Insights

### 🔹 Page 1: Inventory Overview
**Purpose:** High-level view of current inventory health.

**Key Insights:**
- Total quantity available across products
- Product-wise stock distribution
- Category-level comparison
- Identification of high-volume items

**Visuals Used:**
- KPI Cards
- Bar charts
- Column charts
- Category-wise summaries

---

### 🔹 Page 2: Stock & Expiry Analysis
**Purpose:** Analyze stock risk and expiration trends.

**Key Insights:**
- Products nearing expiry (historical context-based)
- Expiry year distribution
- Stock quantity vs expiration timeline
- Low-stock product identification

**Visuals Used:**
- Heatmap (Expiry vs Product)
- Tables with conditional formatting
- Line and area charts

---

### 🔹 Page 3: Advanced Inventory Insights
**Purpose:** Deeper analytical understanding for decision-making.

**Key Insights:**
- Low stock count across categories
- Quantity contribution by products
- Patterns in stock depletion
- Supplier and product risk identification

**Visuals Used:**
- Count-based measures
- Comparative bar charts
- Analytical tables

---

## 🧮 Key DAX Measures Used
Important DAX measures implemented in the dashboard include:

- Total Quantity in Stock
- Low Stock Count
- Expiry Year Calculation
- Product Count by Status
- Category-wise Aggregations

> Measures are written using proper aggregation logic to avoid ambiguity errors such as:  
> **“A single value for column cannot be determined.”**

---

## 🛠 Tools & Technologies
- Microsoft Power BI
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Modeling & Visualization

---

## 🎯 Objectives Achieved
- ✔ Clear inventory visibility  
- ✔ Identification of low-stock products  
- ✔ Expiry trend analysis  
- ✔ Clean and interpretable visuals  
- ✔ Industry-relevant Power BI practices  

---

## 🚀 How to Use
1. Clone or download this repository
2. Open `Dairy.pbix` using **Power BI Desktop**
3. Ensure `dairy_dataset.csv` is available or update the data source path
4. Refresh the data
5. Explore the dashboard interactively

---

## 👤 Author
**Rahul Agarwal**  
Power BI | Data Analytics | DAX | Visualization  

*Academic & Portfolio Project*

