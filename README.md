#  Inventory Demand Analysis Dashboard

##  Project Overview

This project analyzes inventory data to understand product demand, availability, and potential supply shortages. The insights are presented through an interactive Power BI dashboard for better decision-making.

---

##  Tools & Technologies

*  SQL Server
*  Power BI
*  CSV Files

---

##  Dataset Details

* **Inventory Dataset**

  * Order Date
  * Product ID
  * Availability
  * Demand

* **Products Dataset**

  * Product Name
  * Unit Price

---

##  Data Processing (SQL)

* Explored data using `SELECT` queries
* Extracted unique order dates
* Joined datasets using `LEFT JOIN`
* Created a new table (`New_table`) for analysis

### 🔹 Sample Query

```sql
SELECT a.Order_Date_DD_MM_YYYY,
       a.Product_ID,
       a.Availability,
       a.Demand,
       b.Product_Name,
       b.Unit_Price
FROM [Test Environment Inventory Dataset] AS a
LEFT JOIN Products AS b 
ON a.Product_ID = b.Product_ID;
```

---

##  Power BI Dashboard

The dashboard provides:

*  Average Demand Analysis
*  Product Availability Insights
*  Supply Shortage Identification
*  Interactive Visual Exploration

---

##  Key Insights

* Detected gaps between demand and available stock
* Identified products with higher shortage risk
* Observed overall demand trends

---

##  Project Outcome

This project helps in understanding inventory performance and supports data-driven decision-making for stock management.


