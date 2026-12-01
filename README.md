
# 📊 Sales Performance Dashboard - Power BI Analytics

## 📌 Project Overview

This project presents an interactive **Sales Performance Dashboard** developed in Power BI. It is designed to provide a comprehensive overview of sales performance, customer activity, product categories, branch performance, sales channels, and payment methods.

The dashboard helps businesses monitor key performance indicators, identify sales trends, analyze customer behavior, evaluate product profitability, and make data-driven decisions.

### 📈 Key Performance Indicators (KPIs)

* **Total Sales:** 278.46 billion UZS
* **Total Customers:** 4,494
* **Total Products:** 150
* **Total Orders:** 38,161
* **Units Sold:** 81,508
* **Total Profit:** 23.63 billion UZS
* **Profit Margin:** 8.48%
* **Repeat Customers:** 3,900
* **Repeat Customer Rate:** 87%
* **Average Order Value:** Approximately 7 million UZS
* **Prior-Year Comparison:** KPI comparison labels for annual performance.

**Reporting Period:** January 2025 – October 2026.

---

## 🛠️ Technical Stack & Tools

* **Tool:** Microsoft Power BI Desktop
* **Modeling:** Star Schema Architecture
* **DAX:** Business KPI calculations and dynamic measures
* **Data Source:** CSV files
* **ETL:** Power Query
* **Version Control:** Git & GitHub
* **Visualization:** Interactive charts, KPI cards, and conditional formatting

---

## 📐 Data Engineering & Modeling

The project is based on a fact-and-dimension data structure, with a central sales fact table, five business dimension tables, and a date dimension.

| Table | Description |
|-------|-------------|
| Fact_Sales | Sales transactions |
| Dim_Customer | Customer information |
| Dim_Product | Products and categories |
| Dim_Branch | Branch and city information |
| Dim_Channel | Sales channels |
| Dim_Payment | Payment methods |
| DIM_DATE | Date and time-based analysis |
| DIM_MEASURES | Centralized DAX measures |

This architecture supports multidimensional analysis, interactive filtering, and business performance reporting.

---

## 📊 Dashboard Features

### 01. Sales Overview

* **Sales Trend:** Monthly sales performance analysis.
* **Product Category Analysis:** Sales distribution across electronics and household appliances.
* **Branch Performance:** Comparison of sales across cities.
* **Sales Channel Analysis:** Performance of offline stores, online websites, and marketplaces.
* **Payment Method Share:** Analysis of customer payment preferences.
* **Dynamic KPIs:** Sales, customers, products, and orders.

### 02. Customer Analysis

* **New vs. Returning Customers:** Analysis of customer acquisition and returning customer trends.
* **Customer Segmentation:** Distribution of Standard, Silver, Gold, and VIP customers.
* **Top 5 Customers by Sales:** Identification of high-value customers.
* **Customers & Sales Trend:** Quarterly comparison of sales and customer activity.
* **Customers by Branch:** Customer distribution across branch types.
* **Repeat Customer Rate:** Analysis of customer loyalty.
* **Average Order Value:** Measurement of average spending per order.

### 03. Product Analysis

* **Top 5 Products by Sales:** Identification of the highest-revenue products.
* **Top 5 Brands by Sales:** Brand performance analysis using a Treemap visualization.
* **Sales & Units Sold by Category:** Comparison of product revenue and sales volume.
* **Product Performance Details:** Detailed product-level performance table.
* **Total Profit:** Calculation of product profitability.
* **Profit Margin:** Percentage-based profitability analysis.
* **Conditional Formatting:** Visual data bars for product profit margins.

### Interactive Filtering

* Year and month
* Date range
* Branch
* Sales channel
* Product category
* Payment method
* Customer segment

---

## 💡 Key Business Insights

* Electronics accounts for **79.34%** of total sales.
* Household appliances contribute **20.66%** of total sales.
* Tashkent leads the displayed cities with **96.8 billion UZS** in sales.
* Offline stores represent the largest sales channel with **54.7%**.
* Online websites account for **30.5%** of the sales channel share.
* Marketplaces account for **14.8%**.
* Bank cards are the most popular payment method, representing **62.11%**.
* December 2025 recorded the highest monthly sales in the displayed period.
* The business has **3,900 repeat customers**, representing approximately **87%** of total customers.
* A total of **81,508 product units** were sold during the reporting period.
* Total product profit reached **23.63 billion UZS**.
* The overall profit margin is **8.48%**.
* Samsung leads the displayed brands with approximately **40 billion UZS** in sales.

---

## 📸 Dashboard Preview

### 01. Sales Overview

Provides a comprehensive overview of sales performance, revenue trends, branch performance, sales channels, and payment methods.

![Sales Overview](assets/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202026-11-24%20201230.png)

---

### 02. Customer Analysis

Provides insights into customer behavior, customer segmentation, repeat customer rates, purchasing patterns, and average order value.

![Customer Analysis](assets/customer_analysis.png.png)

---

### 03. Product Analysis

Provides insights into product performance, top-selling products, brand performance, units sold, total profit, and profit margins.

![Product Analysis](assets/product_analysis.png.png)

---

## 📁 Repository Structure

```text
sales/
├── assets/
│   ├── Снимок экрана 2026-11-24 201230.png
│   ├── customer_analysis.png.png
│   └── product_analysis.png.png
├── data/
│   ├── Dim_Branch.csv
│   ├── Dim_Channel.csv
│   ├── Dim_Customer.csv
│   ├── Dim_Payment.csv
│   ├── Dim_Product.csv
│   └── Fact_Sales.csv
├── src/
│   └── Sales Performance Dashboard.pbix
└── README.md
```

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/Doniyor-Roziqulov/sales.git
   ```

2. Open the `src` folder.

3. Open `Sales Performance Dashboard.pbix` using Power BI Desktop.

4. If necessary, update the CSV file paths in Power Query.

5. Refresh the data and explore the interactive dashboard.

6. Navigate between Sales Overview, Customer Analysis, and Product Analysis.

---

## 🎯 Project Objectives

* Transform raw sales data into meaningful business insights.
* Analyze sales performance across multiple dimensions.
* Identify top-performing products, branches, and sales channels.
* Understand customer behavior and purchasing patterns.
* Evaluate product profitability and profit margins.
* Develop an interactive and user-friendly business dashboard.
* Demonstrate data analysis, data modeling, DAX, and visualization skills.

---

## 🧠 Skills Demonstrated

* Data Cleaning & Transformation
* Exploratory Data Analysis
* Business Intelligence
* Star Schema Data Modeling
* DAX Calculations
* KPI Development
* Year-over-Year Analysis
* Customer Segmentation
* Profitability Analysis
* Dashboard UI/UX Design
* Data Visualization & Storytelling

---

## 👨‍💻 Author

**Doniyor Roziqulov**

* GitHub: [Doniyor-Roziqulov](https://github.com/Doniyor-Roziqulov)

---

⭐ If you find this project useful, feel free to star the repository!
