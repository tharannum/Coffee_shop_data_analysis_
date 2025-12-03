 
## ☕ Coffee Shop Data Analysis Dashboard Project Documentation

This document provides a comprehensive overview of the Coffee Shop Data Analysis project, detailing the data used, the analysis performed, key insights, and actionable recommendations derived from the Excel dashboard.

[📊 View Live Excel Report](https://1drv.ms/x/c/aaacf1147212301a/EZJSX4--lD5Ang_lzQwIBQoBFQzwbuCFP4oYo2SQitwoLw?e=PrsGfp)

---
## 🚀 Project Overview

The Coffee Shop Data Analysis Dashboard project is designed to provide **actionable Business Intelligence (BI)** by visualizing sales and transaction data from multiple coffee shop locations.

### Business Problem Solved

The primary business problem addressed is the need for timely, clear, and location-specific performance monitoring. Store managers and executives previously relied on raw, unwieldy transaction logs. This dashboard transforms that data into a **single-source, interactive view** to quickly identify top-performing products, peak transaction times, and location-based trends, allowing for smarter inventory, staffing, and marketing decisions.

---
## 📊 Data Description

The analysis is based on raw **transactional data** from the coffee shops.

| Data Field | Description | Example |
| :--- | :--- | :--- |
| **Date/Time** | Timestamp of the transaction. | 08:29:26 |
| **Location** | The specific coffee shop branch (e.g., Lower Manhattan, Astoria). | 8 Hell's Kitchen |
| **Product Category** | The general type of item sold (e.g., Coffee, Tea, Bakery). | Coffee |
| **Product** | The specific item purchased. | Brewed Chai tea |
| **Quantity** | Number of units sold in that transaction. | 1 |
| **Unit Price** | Price of a single unit of the product. | 3.00 |
| **Transaction ID** | Unique identifier for each transaction. | 45 |

---
## 🔬 Analysis Performed

The dashboard leverages several key Excel functions and tools to convert raw data into meaningful insights.

### 1. Data Cleaning and Preparation
The raw transactional data was first cleaned to ensure consistency and correctness. This included:
* **Time Extraction:** Separating the date and time from the primary timestamp column to allow for **`Transaction by Day of Week`** and **`Transaction by Hour of Day`** analysis.
* **Calculated Field (Revenue):** A formula was used to calculate the **Total Revenue** for each line item: $Revenue = Quantity \times Unit\ Price$.

### 2. Pivot Tables and Aggregation
**Pivot Tables** were the core tool used to aggregate and summarize the data along different dimensions:
* **Time-Series Analysis:** Calculating total revenue by **Month**, **Day of Week**, and **Hour of Day**.
* **Product Performance:** Summarizing total revenue and transaction count by **Product Category** and individual **Product** to identify top sellers.
* **Geographic Performance:** Grouping data by **Location** (e.g., Hell's Kitchen, Lower Manhattan) to compare branch performance.

### 3. Visualizations and Interactivity
**Charts** were generated from the pivot table outputs to make the data visually accessible:
* **Line Chart:** Used for **`Total Revenue by Month`** to easily spot growth trends or seasonal dips.
* **Bar Charts:** Used for **`Transaction by Day of Week`** and **`Transaction by Hour of Day`** to pinpoint peak demand periods.
* **Slicer Integration:** **Slicers** were added for **`Location`** and **`Product Category`** to make the dashboard interactive, allowing users to filter all charts and tables with a single click (e.g., view only Manhattan sales or only Coffee category sales).

****

---
## ❓ Business Questions Answered

The dashboard provides clear answers to the following critical business questions:

1.  **Revenue Performance:** How has total revenue trended month-over-month?
2.  **Peak Demand:** What are the busiest days of the week and the busiest hours of the day for transactions?
3.  **Top Performers:** Which individual products generate the most revenue?
4.  **Category Mix:** Which product categories (e.g., Coffee vs. Tea vs. Bakery) contribute the most to overall revenue?
5.  **Location Performance:** How does each coffee shop location perform compared to the others in terms of revenue and transaction volume?

---
## 💡 Insights & Interpretation

The analysis reveals key operational and sales patterns:

### High Revenue and Transaction Periods
* **Busiest Day:** The analysis shows that **Saturday** has the highest number of transactions, followed closely by Friday. This suggests weekend demand is significantly higher.
* **Peak Hours:** Transactions peak dramatically between **8 AM and 10 AM**, representing the morning rush/commute. A second, smaller peak occurs around **1 PM** (lunch hour).

**Interpretation:** Staffing should be maximized during the 8 AM - 10 AM window, especially on Fridays and Saturdays, to minimize customer wait times.

### Top-Selling Products
* The top revenue-generating products are **Brewed Chai Tea**, **Barista Espresso**, **Gourmet Brewed Coffee**, and **Hot Chocolate**. Brewed black tea and Brewed herbal tea also make the top 15.

**Interpretation:** Focus on optimizing the preparation and stocking of these high-demand items. Given that **Hot Chocolate** is a top seller, there may be an opportunity for seasonal or specialized hot beverage promotions.

### Product Category Split
* The **Coffee** category, including Espresso, dominates the overall revenue contribution, but **Tea** and **Bakery** also contribute substantial revenue.

**Interpretation:** While coffee is the main revenue driver, the strong performance of Tea and Bakery items indicates successful diversification. Ensure these secondary categories are well-stocked and promoted, particularly in the afternoons.

****

---
## 🎯 Recommendations

Based on the derived insights, the following data-driven actions are recommended:

1.  **Optimize Staffing for Peak Times:**
    * **Action:** Increase staff on **Friday and Saturday** to handle the high transaction volume.
    * **Action:** Implement **"power shifts"** with maximum staff between **8:00 AM and 10:00 AM** daily to ensure fast service and throughput during the rush hour.

2.  **Product Promotion & Inventory Focus:**
    * **Action:** Increase inventory levels for the **Top 5 Revenue Products** (Brewed Chai Tea, Barista Espresso, Gourmet Brewed Coffee, Hot Chocolate) by **15%** to prevent stockouts during peak times.
    * **Action:** Develop a **"Hot Beverage Feature"** marketing campaign, capitalizing on the high sales of Hot Chocolate. This could include limited-time specialty hot cocoa flavors during the winter months.

3.  **Location-Specific Strategy:**
    * **Action:** Conduct a deep-dive analysis on the **Manhattan** location (if shown to be a top performer) to document best practices and metrics, which can then be shared and implemented at other locations to boost overall performance.

---
## 🛠️ Skills Used

| Skill | Description |
| :--- | :--- |
| **Excel** | Core environment for data storage, manipulation, and analysis. |
| **Pivot Tables** | Used to summarize and aggregate transaction data by multiple dimensions (time, product, location). |
| **Data Cleaning** | Converting raw date/time stamps and creating the derived Revenue column. |
| **Dashboard Design** | Laying out charts, tables, and slicers in a clear, cohesive, and interactive format. |
| **Business Intelligence** | Translating raw data into meaningful metrics, insights, and actionable recommendations. |

---
## ✅ Outcome

The project successfully generated an **Interactive Excel Dashboard** that serves as a robust BI tool.

* **Key Output:** A dynamic, one-page dashboard summarizing sales performance.
* **Decision-Making Value:** Executives and store managers can now instantly filter data by location and category to understand performance drivers and operational needs, enabling **faster, more informed decisions** regarding staffing, marketing spend, and inventory management. This shift from static reporting to interactive analysis empowers the business to react swiftly to changes in customer demand.
 
